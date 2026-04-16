# Vietnam Land Development Dashboard — MVP

A first working slice of the platform described in
`Vietnam_Urban_Planning_Map_Research_Report.docx`. It's a single-page,
pragmatic, "open the file and it works" prototype — no build step, no
backend, no database. The goal is to validate the UI/UX and zoning
visualization on real urban geography before investing in the full
stack (PostGIS + Martin + Next.js etc.).

## What's in it

```
index.html                       # the app (MapLibre GL + Tailwind via CDN)
data/
  districts-hcmc.geojson         # 12 HCMC quận (hexagonal approximations)
  districts-hanoi.geojson        # 12 Hà Nội quận (hexagonal approximations)
  zones-hcmc.geojson             # 71 mocked zoning polygons
  zones-hanoi.geojson            # 82 mocked zoning polygons
  zoning-categories.json         # QCVN 01:2021/BXD color palette
README.md                        # this file
```

## Features

- **Interactive MapLibre GL map** with OpenStreetMap raster basemap.
- **Two cities in one view** — Hồ Chí Minh City + Hà Nội, with a
  three-way switcher (TP.HCM / Hà Nội / Both).
- **8 zoning categories** from QCVN 01:2021/BXD, each individually
  toggleable in the legend:
  - Dân cư (Residential) — `#E8B4D0`
  - Thương mại (Commercial) — `#FFD966`
  - Công nghiệp (Industrial) — `#A64D79`
  - Công cộng (Public Services) — `#92D050`
  - Cây xanh (Green Space) — `#70AD47`
  - Mặt nước / thủy hệ (Water) — `#4472C4`
  - Giao thông / đường (Transport) — `#999999`
  - Hỗn hợp (Mixed Use) — `#F4B183`
- **District search** — diacritic-insensitive (e.g. `can tho` matches
  `Cần Thơ`, `q1` matches `Quận 1`).
- **District list** in the sidebar — click to fly to.
- **Click a zone** → right-side info panel with category, FAR
  (hệ số SDĐ), mật độ xây dựng, chiều cao tối đa, khoảng lùi, diện tích,
  and a mocked planning-decision reference.
- **Hover tooltip** showing district + category.
- **Layer toggles** for district boundaries, zoning fill, and district
  labels.

## What's real vs. mocked

| Piece | Status | Notes |
|-------|--------|-------|
| Basemap | **Real** | OSM raster tiles via `tile.openstreetmap.org`. |
| Map library | **Real** | MapLibre GL JS 4.7 via `unpkg.com`. |
| District centroids | **Approximate-real** | Hand-placed from public knowledge of each quận's rough location. Good enough to read as the right city. |
| District polygons | **Mocked** | Jittered hexagons around each centroid — **not** official cadastre. Real admin boundaries were not reachable from this sandbox (network allowlist blocks Overpass API + GitHub raw); the research report explicitly permits this fallback for MVP. |
| Zoning polygons | **Mocked** | Pie-slice tessellations of each district, category picked from a weighted distribution (e.g. central districts get more commercial/mixed, Tây Hồ gets water, Thủ Đức gets more industrial). |
| Zoning attributes (FAR, density, height, setback, plan ref) | **Mocked** | Plausible ranges drawn from the research report §6.3; every feature has `"mocked": true` in its properties and the info panel surfaces a visible disclaimer. |
| Glyph/labels | **Real** | MapLibre demo-tile glyph server for district labels. |

## How to run

### Option A — just open the file
Most browsers now allow `file://` to load sibling JSON files, but some
(Chrome-on-Mac with strict CORS) don't. If you see "failed to load
data", use Option B.

### Option B — tiny HTTP server (recommended)
```sh
cd "Vietnam Land Development Dashboard"
python3 -m http.server 8765
# then open http://localhost:8765/ in your browser
```
Any static file server works (`npx serve`, `caddy file-server`, etc.).

You need internet access on first load for the two CDNs:
`unpkg.com` (MapLibre), `cdn.tailwindcss.com` (Tailwind), and the OSM
tile servers. Everything else is local.

## How it's built

- `index.html` is a single file with three `<script>` tags: MapLibre GL
  JS, Tailwind, and the app itself (all inline). Styling is Tailwind
  utility classes plus a dozen lines of custom CSS.
- Data is loaded with `fetch()` at boot, then added as two MapLibre
  GeoJSON sources:
  - `districts` — the 24 district polygons across both cities, merged.
  - `zones` — the 153 zoning polygons, with `promoteId: "zone_id"` so
    hover/select states work.
- Layer stack (bottom to top): OSM raster → `zones-fill` (colored by
  category via `match` expression) → `zones-outline` → `districts-fill`
  (invisible, for hit-testing) → `districts-line` → `districts-label`
  → `zones-selected-outline` (filtered to the selected zone).
- Zone filtering is done with `setFilter` expressions combining the
  active city with the set of visible category keys.

## Known limitations

- **Not official data.** The district polygons are hexagonal
  approximations, not cadastre. Don't use this for any planning,
  investment, or legal decision.
- **No 1/500, no time-slider, no AI assistant, no export, no versioning.**
  Those are Phase 1+ items in the roadmap (§8.1 of the report).
- **No address or parcel lookup.** Search only matches district names.
- **No data residency story.** All data is static and local; when real
  cadastre + user accounts are introduced, Decree 53/2022 + Decree
  13/2023 apply (see report §7.2).
- **No basemap fallback.** If OSM tiles are blocked or slow, the map
  looks blank. A production build would add a Vietnam-hosted basemap
  (VTC Map / VinMap) per the report's recommendation.
- **No Hoàng Sa / Trường Sa annotations** — the report notes these are
  mandatory on published Vietnamese maps; the MVP's bounds include them
  via OSM but we don't highlight or label them yet.

## Suggested next steps

1. **Swap mocked district boundaries for real OSM admin_level=6
   polygons** via Overpass. Export to PMTiles for performant serving.
2. **Add one real 1/2000 phân khu layer** for HCMC's District 1 as a
   proof-of-concept, sourced from `thongtinquyhoach.hochiminhcity.gov.vn`
   under a data-access MoU.
3. **Parcel-level lookup** — even a small PostGIS instance with 10k
   real parcels in one ward would make this feel like a product.
4. **Time-slider** comparing 2015 vs 2025 zoning (mockable with two
   GeoJSON versions).
5. **PDF export of the current view** — branded, with a watermark and
   the mocked-data disclaimer until real data lands.
6. **Authentication + audit log** before any enterprise pilot (report
   §7.2).

## Attribution

- Basemap © OpenStreetMap contributors, ODbL.
- MapLibre GL JS, BSD-3.
- Tailwind CSS, MIT.
- Zoning color palette: QCVN 01:2021/BXD (national building code).
- Polygon geometry and all attribute values are synthetic — generated
  by `gen_data.py` (kept in the scratchpad, not shipped with the app).
