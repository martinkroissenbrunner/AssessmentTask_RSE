<script setup lang="ts">
import { ref, computed, watch, nextTick, onBeforeUnmount } from "vue";
import L from "leaflet";
import "leaflet/dist/leaflet.css";

/** --------- Types for the list view (match /persons JSON) ---------- */
type SourceList = { label?: string; source: string };
type Person = { uuid: string; sources?: SourceList[] };
type PersonsResponse = {
  items: Person[];
  page: number;
  size: number;
  total: number;
  pages: number;
};

/** --------- State: Search & List ---------- */
const query = ref(""); // Search term
const allResults = ref<Person[]>([]); // Complete result list (loaded once)
const loading = ref(false);
const error = ref("");

/** Server metadata (debug/visibility only) */
const serverPage = ref<number | null>(null);
const serverSize = ref<number | null>(null);
const serverTotal = ref<number | null>(null);
const serverPages = ref<number | null>(null);

/** Client-side pagination (UI only) */
const page = ref(1);
const size = ref(20);
const total = computed(() => allResults.value.length);
const pages = computed(() => Math.max(1, Math.ceil(total.value / size.value)));

const paginatedResults = computed(() => {
  const start = (page.value - 1) * size.value;
  return allResults.value.slice(start, start + size.value);
});

/** Search (load a lot at once, paginate locally) */
async function search() {
  if (!query.value.trim()) return;

  loading.value = true;
  error.value = "";
  allResults.value = [];
  page.value = 1;

  try {
    const url = new URL("/api/persons", window.location.origin);
    url.searchParams.set("label", query.value);
    url.searchParams.set("page", "1"); // don't rely on server pagination here
    url.searchParams.set("size", "100"); // fetch many (server typically caps at ~100)

    const res = await fetch(url.toString());
    if (!res.ok) throw new Error(`HTTP ${res.status}`);

    const data: PersonsResponse = await res.json();

    // Metadata
    serverPage.value = data.page ?? null;
    serverSize.value = data.size ?? null;
    serverTotal.value = data.total ?? null;
    serverPages.value = data.pages ?? null;

    // Items
    allResults.value = Array.isArray(data.items) ? data.items : [];

    // Debug
    console.log("Server meta:", {
      requested: { page: 1, size: 100, label: query.value },
      reported: {
        page: serverPage.value,
        size: serverSize.value,
        total: serverTotal.value,
        pages: serverPages.value,
      },
      itemsLength: allResults.value.length,
    });
    console.table(
      allResults.value.slice(0, 10).map((p) => ({
        uuid: p.uuid,
        firstSourceLabel: p.sources?.[0]?.label ?? "—",
      }))
    );
  } catch (e: any) {
    error.value = e?.message ?? "Unknown error";
  } finally {
    loading.value = false;
  }
}

function prev() {
  if (page.value > 1) page.value -= 1;
}
function next() {
  if (page.value < pages.value) page.value += 1;
}

/** --------- Detail view (no router) ---------- */
const selectedPersonId = ref<string | null>(null); // bare UUID (last path segment)
const detail = ref<any>(null);
const detailLoading = ref(false);
const detailError = ref("");

/** Extract bare UUID from a full URI or pass-through an ID */
function extractId(uuidOrUri: string) {
  const s = uuidOrUri.trim();
  return s.includes("/") ? s.split("/").pop() ?? s : s;
}

async function loadDetail(uuidOrUri: string) {
  const id = extractId(uuidOrUri);
  selectedPersonId.value = id;
  detailLoading.value = true;
  detailError.value = "";
  detail.value = null;

  try {
    const url = new URL(
      `/api/person/${encodeURIComponent(id)}`,
      window.location.origin
    );
    const res = await fetch(url.toString());
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    detail.value = await res.json();
    console.log("Detail:", detail.value);
  } catch (e: any) {
    detailError.value = e?.message ?? "Unknown error";
  } finally {
    detailLoading.value = false;
  }
}

function closeDetail() {
  selectedPersonId.value = null;
  detail.value = null;
  detailError.value = "";

  // Clean up Leaflet instance so it can be recreated next time
  if (map) {
    map.remove();
    map = null;
    markers = null;
  }
}

/** --------- Derived detail data (from sources[].events[]) ---------- */

/** 1) Primary label: from first detail source; fallback to UUID */
const personLabel = computed(() => {
  const src0 = Array.isArray(detail.value?.sources)
    ? detail.value.sources[0]
    : null;
  return src0?.label ?? selectedPersonId.value ?? "";
});

/** 2) Source list for detail (detail uses 'subject' instead of 'source') */
type SourceView = { label: string; subject: string };
const sourcesView = computed<SourceView[]>(() => {
  const srcs = Array.isArray(detail.value?.sources) ? detail.value.sources : [];
  return srcs.map((s: any) => ({
    label: s?.label ?? s?.subject ?? "—",
    subject: s?.subject ?? "#",
  }));
});

/** 3) Timeline from sources[].events[] — deduplicated */
type TimelineItem = { date?: string; label: string; place?: string };
const timeline = computed<TimelineItem[]>(() => {
  const out: TimelineItem[] = [];
  const seen = new Set<string>();
  const srcs = Array.isArray(detail.value?.sources) ? detail.value.sources : [];

  for (const s of srcs) {
    const evs = Array.isArray(s?.events) ? s.events : [];
    for (const ev of evs) {
      const date = ev?.startDate ?? ev?.endDate ?? undefined;
      const item: TimelineItem = {
        date: typeof date === "string" ? date : undefined,
        label: ev?.label ?? "Event",
        place: ev?.relatedPlace?.label ?? undefined,
      };
      // Unique key for deduplication
      const key = `${item.date ?? ""}|${item.label}|${item.place ?? ""}`;
      if (!seen.has(key)) {
        seen.add(key);
        out.push(item);
      }
    }
  }

  // Sort by date; items without date go last
  out.sort((a, b) => {
    if (!a.date && !b.date) return 0;
    if (!a.date) return 1;
    if (!b.date) return -1;
    return a.date.localeCompare(b.date);
  });

  return out;
});

function prettyDate(s?: string) {
  if (!s) return "—";
  return s.length >= 10 ? s.slice(0, 10) : s; // keep YYYY-MM-DD, otherwise as-is
}

/** 4) Map points from events[].relatedPlace (longitude often 'long') — deduplicated */
type Pt = { label: string; lat: number; lon: number };
const points = computed<Pt[]>(() => {
  const pts: Pt[] = [];
  const seen = new Set<string>();
  const srcs = Array.isArray(detail.value?.sources) ? detail.value.sources : [];

  for (const s of srcs) {
    const evs = Array.isArray(s?.events) ? s.events : [];
    for (const ev of evs) {
      const rp = ev?.relatedPlace;
      const lat = Number(rp?.lat);
      const lon = Number(rp?.long ?? rp?.lon ?? rp?.lng);
      if (Number.isFinite(lat) && Number.isFinite(lon)) {
        const key = `${lat.toFixed(5)}|${lon.toFixed(5)}`;
        if (!seen.has(key)) {
          seen.add(key);
          pts.push({ label: rp?.label ?? ev?.label ?? "Place", lat, lon });
        }
      }
    }
  }
  return pts;
});

/** --------- Leaflet map (use circleMarker -> no icon assets required) ---------- */
const mapEl = ref<HTMLElement | null>(null);
let map: L.Map | null = null;
let markers: L.LayerGroup | null = null;

function ensureMap() {
  if (map || !mapEl.value) return;
  map = L.map(mapEl.value);
  L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
    maxZoom: 19,
    attribution: "© OpenStreetMap contributors",
  }).addTo(map);
  markers = L.layerGroup().addTo(map);
}

function updateMarkers() {
  if (!map || !markers) return;
  markers.clearLayers();

  if (!points.value.length) return;

  const bounds: L.LatLngExpression[] = [];

  for (const p of points.value) {
    const m = L.circleMarker([p.lat, p.lon], { radius: 6, weight: 2 });
    m.bindPopup(p.label);
    markers.addLayer(m);
    bounds.push([p.lat, p.lon]);
  }

  if (bounds.length === 1) {
    map.setView(bounds[0], 10);
  } else {
    map.fitBounds(bounds, { padding: [20, 20] });
  }
}

// When a new detail is loaded -> (re)create and update the map
watch(detail, async (d) => {
  if (!d) return;
  await nextTick(); // wait until <div ref="mapEl"> exists

  // Just in case an old instance still exists
  if (map) {
    map.remove();
    map = null;
    markers = null;
  }

  ensureMap();
  updateMarkers();

  // Invalidate size in case the container just became visible
  setTimeout(() => {
    if (map) map.invalidateSize();
  }, 0);
});

// When points change -> refresh markers
watch(points, () => updateMarkers());

// Cleanup on unmount
onBeforeUnmount(() => {
  if (map) {
    map.remove();
    map = null;
    markers = null;
  }
});
</script>

<template>
  <div style="width: 1000px; margin: 2rem auto; font-family: sans-serif">
    <h1>PFP Person Search (Vue)</h1>

    <!-- Search (list view only) -->
    <div
      v-if="!selectedPersonId"
      style="display: flex; gap: 0.5rem; margin-bottom: 0.75rem"
    >
      <input
        v-model="query"
        placeholder="Keyword (e.g., Schnitz)"
        style="padding: 0.5rem; flex: 1"
        @keyup.enter="search"
        aria-label="Search keyword"
      />
      <button
        @click="search"
        :disabled="loading"
        style="padding: 0.5rem 0.8rem"
      >
        {{ loading ? "Searching…" : "Search" }}
      </button>
    </div>

    <!-- Status (list view only) -->
    <p v-if="!selectedPersonId && error" style="color: red" aria-live="polite">
      Error: {{ error }}
    </p>
    <p
      v-if="!selectedPersonId && !loading && allResults.length === 0 && !error"
      aria-live="polite"
    >
      No results.
    </p>

    <!-- Optional: server vs. client metadata (list view only) -->
    <div
      v-if="!selectedPersonId && allResults.length"
      style="font-size: 0.9rem; color: #555; margin: 0.25rem 0 0.75rem"
    >
      <table class="metadata">
        <tr>
          <th colspan="6">Metadata comparison — server vs. client</th>
        </tr>
        <tr>
          <th></th>
          <th>Total</th>
          <th>Pages</th>
          <th>items.length</th>
          <th>page</th>
          <th>size</th>
        </tr>
        <tr>
          <td>server</td>
          <td>{{ serverTotal ?? "–" }}</td>
          <td>{{ serverPages ?? "–" }}</td>
          <td>{{ allResults.length }}</td>
          <td>{{ serverPage ?? "–" }}</td>
          <td>{{ serverSize ?? "–" }}</td>
        </tr>
        <tr>
          <td>client</td>
          <td>{{ total }}</td>
          <td>{{ pages }}</td>
          <td>{{ paginatedResults.length }}</td>
          <td>{{ page }}</td>
          <td>{{ size }}</td>
        </tr>
      </table>
    </div>

    <!-- LIST (only when no detail is open) -->
    <table
      v-if="!selectedPersonId && allResults.length"
      class="persons"
      style="width: 100%; border-collapse: collapse"
    >
      <thead>
        <tr>
          <th scope="col">UUID</th>
          <th scope="col">Label</th>
          <th scope="col">Source</th>
        </tr>
      </thead>
      <tbody>
        <template v-for="p in paginatedResults" :key="p.uuid">
          <tr>
            <!-- UUID: clickable -> open detail -->
            <td
              :rowspan="p.sources && p.sources.length ? p.sources.length : 1"
              style="vertical-align: middle; padding: 0.4rem 0.2rem"
            >
              <button
                @click="loadDetail(p.uuid)"
                style="
                  all: unset;
                  cursor: pointer;
                  color: #06c;
                  text-decoration: underline;
                "
                title="Show details"
              >
                <code>{{ p.uuid }}</code>
              </button>
            </td>

            <!-- First source -->
            <template v-if="p.sources && p.sources.length">
              <td style="padding: 0.4rem 0.2rem">
                {{ p.sources[0].label || p.sources[0].source }}
              </td>
              <td style="padding: 0.4rem 0.2rem">
                <a
                  :href="p.sources[0].source"
                  target="_blank"
                  rel="noreferrer"
                  >{{ p.sources[0].source }}</a
                >
              </td>
            </template>

            <!-- No sources -->
            <template v-else>
              <td colspan="2" style="padding: 0.4rem 0.2rem"><em>–</em></td>
            </template>
          </tr>

          <!-- Additional sources -->
          <tr
            v-for="(s, i) in p.sources ? p.sources.slice(1) : []"
            :key="p.uuid + '-src-' + i"
          >
            <td style="padding: 0.4rem 0.2rem">{{ s.label || s.source }}</td>
            <td style="padding: 0.4rem 0.2rem">
              <a :href="s.source" target="_blank" rel="noreferrer">{{
                s.source
              }}</a>
            </td>
          </tr>
        </template>
      </tbody>
    </table>

    <!-- Pagination + items per page (list view only) -->
    <div
      v-if="!selectedPersonId"
      style="
        display: flex;
        align-items: center;
        gap: 0.75rem;
        margin-top: 0.5rem;
        flex-wrap: wrap;
      "
    >
      <div
        v-if="pages > 1"
        style="display: flex; gap: 0.5rem; align-items: center"
      >
        <button @click="prev" :disabled="page <= 1 || loading">
          ← Previous
        </button>
        <button @click="next" :disabled="page >= pages || loading">
          Next →
        </button>
        <span style="color: #555"
          >Page {{ page }} / {{ pages }} ({{ total }} results)</span
        >
      </div>
      <div
        style="
          margin-left: auto;
          display: flex;
          align-items: center;
          gap: 0.25rem;
        "
      >
        <label for="page-size">Items per page:</label>
        <select
          id="page-size"
          v-model.number="size"
          style="margin-left: 0.25rem"
        >
          <option :value="10">10</option>
          <option :value="20">20</option>
          <option :value="50">50</option>
          <option :value="100">100</option>
        </select>
      </div>
    </div>

    <!-- DETAIL VIEW -->
    <div v-if="selectedPersonId" style="margin-top: 1rem">
      <button @click="closeDetail" style="margin-bottom: 1rem">
        ← Back to list
      </button>

      <h2 style="margin: 0 0 0.25rem">Detail view: {{ personLabel }}</h2>
      <div style="color: #555; margin-bottom: 0.75rem">
        UUID: <code>{{ selectedPersonId }}</code>
      </div>

      <p v-if="detailLoading">Loading details…</p>
      <p v-if="detailError" style="color: red">Error: {{ detailError }}</p>

      <div v-if="detail">
        <div v-if="timeline.length" style="margin-top: 0.75rem">
          <h3>Timeline</h3>
          <ul style="padding-left: 0">
            <li
              v-for="(t, i) in timeline"
              :key="'t-' + i"
              style="list-style-type: none"
            >
              <strong>{{ prettyDate(t.date) }}</strong> — {{ t.label }}
              <span v-if="t.place"> ({{ t.place }})</span>
            </li>
          </ul>
        </div>

        <div v-if="points.length" style="margin-top: 0.75rem">
          <h3>Map</h3>
          <div
            :key="selectedPersonId"
            ref="mapEl"
            style="
              height: 320px;
              border: 1px solid #ddd;
              border-radius: 8px;
              overflow: hidden;
            "
          ></div>
        </div>

        <h3>Sources</h3>
        <ul style="padding-left: 0">
          <li
            v-for="(s, i) in sourcesView"
            :key="'src-' + i"
            style="list-style-type: none"
          >
            <a :href="s.subject" target="_blank" rel="noreferrer">{{
              s.subject
            }}</a>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>
