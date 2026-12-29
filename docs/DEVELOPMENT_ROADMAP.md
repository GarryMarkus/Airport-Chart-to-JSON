# Development Roadmap (Phases 0 → 6)

Follow these phases strictly in order. Each phase produces a **working, testable artifact** before moving on — avoiding the classic trap of wiring an LLM and frontend before the math works.

---

## Phase 0 — Environment Setup & Ground Truth (`0.5 day`)

**Goal:** Lock down tooling, secret handling, and objective test targets before coding extraction logic.

- [ ] Copy `.env.example` → `.env` and choose your Vision AI provider (e.g. Gemini API). Never commit `.env`.
- [ ] Create Python virtual environment (`python -m venv .venv`), install `pymupdf`, `numpy`, `pyproj`, `shapely`, `opencv-python-headless`, `pillow`, `pydantic`, `jsonschema`, `fastapi`, `uvicorn`, `pytest`.
- [ ] Record a small **manual verification fixture** (`tests/fixtures/ubbb_truth.json`) for `UBBB-ADC.pdf` (solely for automated testing — NEVER imported by production code!):
  - Verified DMS coordinates for `16`, `34`, `17`, `35` (see [`SAMPLE_CHARTS_AUDIT.md`](./SAMPLE_CHARTS_AUDIT.md)).
  - Expected lengths/widths/displaced thresholds (`35: 135 m`).
  - Spot-check 2–3 points on Google Maps / OpenStreetMap visually *only to verify your accuracy metric in tests*!
- [ ] **Exit criterion:** `pytest` runs cleanly; `.env` is ignored by git; `schema/airport_chart.schema.json` parses with `jsonschema`.

---

## Phase 1 — Geodesy, Transform Math & Schema Validator (`1 day`)

**Goal:** Build the rock-solid deterministic core first — zero AI involved yet.

- [ ] Implement `dms_to_decimal()` supporting all common AIP formats (`40 29 27.55 N`, `28°34'13.98"N`, `N40°29.46'`, compact `402927.55N`, decimal degrees).
- [ ] Implement WGS84 geodesic helpers (`distance_m`, `initial_bearing_deg`, `destination_point`) and local `ENU ↔ WGS84` projection using `pyproj`.
- [ ] Implement **2D Similarity Transform (Umeyama/SVD Procrustes)** with explicit `det(R) = +1` enforcement and PDF `y`-flip handling (`[x, -y]`).
- [ ] Implement outlier handling (leave-one-out / RANSAC when `n ≥ 3`).
- [ ] Implement `Pydantic` models + `jsonschema` validator matching [`../schema/airport_chart.schema.json`](../schema/airport_chart.schema.json).
- [ ] Write unit tests in `tests/test_georeference.py`:
  - Round-trip `PDF → ENU → WGS84 → PDF` error `< 1e-6 pt`.
  - Rotated synthetic chart (`North ≠ up`, e.g. `113°` rotation) recovers exact scale, rotation, and projected coordinates.
  - `UBBB` 4 threshold geodesic lengths match `4000 m` and `3070 + 135 = 3205 m`!
  - Deliberately corrupted anchor (`+200 m` error) gets flagged as an outlier.
- [ ] **Exit criterion:** 100% passing unit tests for DMS, transform, validation, and outlier rejection.

---

## Phase 2 — PDF Ingestion & Hybrid Extraction (`1.5–2 days`)

**Goal:** Extract text, vectors, and high-res image crops from **any** airport chart PDF quickly — including `82,113`-path charts like `VIDP`.

- [ ] Build `pdf_ingest.py`:
  - Page metadata (`width_pt`, `height_pt`, `pageNumber`, path count, image count).
  - Native text span extraction with exact PDF `[x0, y0, x1, y1]` bboxes.
  - Configurable high-DPI rendering (`150 DPI` overview, `300–400 DPI` cropped tiles with overlap) + exact pixel↔PDF-point conversion helpers.
  - Fast path pre-filtering for dense vector charts (clip to map frame, discard noise glyphs).
- [ ] Build `ai_extract.py` (provider-agnostic wrapper):
  - API key strictly from environment variable (`GEMINI_API_KEY`).
  - Disk cache keyed by `(pdf_sha256, page, crop_bbox, prompt_version)` so iterating costs zero extra API calls and is reproducible!
  - Structured JSON output enforcement + automatic retry on invalid JSON.
  - **Table/Notes prompt:** Extract ICAO code, runway IDs, lengths, widths, headings, displaced thresholds, printed threshold DMS coords, ARP, magnetic variation, scale ratio, and hot-spot legend IDs — strictly returning `null` if unreadable.
  - **Overview/Tile prompt:** Locate buildings (exact printed names), aprons, outlined taxiway names, and light legends.
- [ ] **Exit criterion:** Given `UBBB-ADC.pdf`, extracted table JSON matches all 4 thresholds (`16/34`, `17/35`), `135 m` displacement on `35`, magnetic variation `6° E`, and `HS1–HS9`.

---

## Phase 3 — Automatic Anchor Matching & Page Calibration (`1.5–2 days`)

**Goal:** Automatically find the drawn `[x, y]` threshold position for every runway end and fit the per-page transform accurately (`< 25 m` error!).

- [ ] Detect runway rectangles / centrelines automatically (vector-first + OpenCV raster fallback for dense/scanned PDFs).
- [ ] Determine approximate chart North rotation from magnetic/true North arrow + runway heading matching (`axis angle` vs `heading - magVar`).
- [ ] Match each printed runway end to its drawn threshold bar:
  - Locate the pavement end on the correct side of the runway axis.
  - Shift inward by `displacedM / estimated_scale` when `displacedM > 0`, and refine using local `300 DPI` crop (threshold piano keys / displaced arrows).
- [ ] Fit the per-page 2D similarity transform (`s, R, t`), log anchor residuals in meters, and auto-reject outliers.
- [ ] Build a **debug overlay PNG** showing every anchor `[x, y]` drawn on top of the PDF page (makes spotting a 15-point offset take 2 seconds!).
- [ ] **Exit criterion:** On `UBBB-ADC.pdf`, all 4 converted threshold coordinates land well within **25 m** (ideally `< 10 m`) of the printed coordinates, and the overlay aligns visibly on OpenStreetMap!

---

## Phase 4 — Extract Remaining Features (`2–3 days`)

**Goal:** Complete every category in the Extract table cleanly with deterministic verification.

- [ ] **Hot spots (`hotSpots`):**
  - Match expected IDs from legend (`HS1–HS9`, `HS 1–HS 16`).
  - Detect circle / callout shapes (color mask + Hough/contour fit + label proximity).
  - Return exact circle centre `[x, y]` and verify projected point falls inside its circle.
- [ ] **Buildings (`buildings`):**
  - Combine native text + tiled Vision LLM names (terminals, cargo, tower, hangars, etc.).
  - Exclude non-buildings (`ARP`, `VOR`, `DME`, `RVR`, notes).
  - Snap `[x, y]` to enclosing building polygon centroid when present (verify `≤ 60 m`).
- [ ] **Taxiways (`taxiways`):**
  - Extract taxiway labels from native text + tiled OCR/LLM (`TWY L`, `TWY H`, `A`, `B`, etc.).
  - Trace taxiway centreline vector strokes / skeletonized paths inside taxiway corridors; split/group into multi-polyline arrays per taxiway name.
  - Check each taxiway polyline passes within `40 m` of its printed label; flag unmapped labels in the missing report.
- [ ] **Stands (`stands`):**
  - Detect apron zone polygons/labels (`APRON A`, `APRON 32`, `CARGO APRON`, etc.).
  - Extract numbered stand labels (preferring native text spans for exact `[x, y]` + tiled vision fallback when outlined).
  - Assign each stand its enclosing/nearest `apron` and filter out false positives (frequencies, distances, runway IDs, elevations).
  - When a chart has no stands (e.g. `UBBB-ADC.pdf`), return `"stands": []` and report it clearly in diagnostics.
- [ ] **Lights (`lights`):**
  - Match legend types (`approach lights`, `PAPI`, `stop bar`, etc.) to drawn symbols using template/vector detection + label anchoring.
  - Emit one point per symbol with the light type as `id`.
- [ ] **Multi-page support:** Loop Stages 1–4 independently per chart page; whenever `chart_page_count > 1`, attach `pageNumber` (1-indexed) to every item.
- [ ] **Exit criterion:** `UBBB.json` validates against `schema/airport_chart.schema.json`, covers all feature categories (or reports missing ones), and overlays cleanly on `UBBB` satellite/OSM tiles.

---

## Phase 5 — Web App & Interactive Map View (`1–1.5 days`)

**Goal:** Deliver a clean, intuitive interactive map UI.

- [ ] Build FastAPI endpoints:
  - `POST /api/extract` (multipart PDF upload → returns structured JSON + diagnostics + rendered page previews for debug view).
  - `GET /api/health` (checks env config without exposing secrets).
- [ ] Build clean React/Leaflet frontend:
  - Drag-and-drop PDF upload + live stage progress.
  - OpenStreetMap basemap auto-zoomed (`fitBounds`) to extracted airport.
  - Color-coded vector layers + toggles: Runways, Taxiways, Stands, Buildings, Hot Spots, Lights.
  - Click any feature → popup/side panel shows exact JSON details (`id`, `heading`, `lengthM`, `widthM`, `displacedM`, `apron`, `[lat, lon]`, `page`, `pageNumber`).
  - Toggleable **PDF Audit Overlay** tab (shows detected points directly over the PDF image so users can visually verify accuracy!).
  - Diagnostics drawer showing transform residual (`m`), scale (`m/pt`), warnings, and missing items.
  - One-click **Download JSON** button.
- [ ] **Exit criterion:** Uploading `UBBB-ADC.pdf` in the browser produces the JSON, draws the full airport accurately on OSM, and supports click-to-inspect + download.

---

## Phase 6 — Generalization Test, Polish & Release (`1 day`)

**Goal:** Prove the tool works automatically on an **unseen airport** without changing a single line of code.

- [ ] Run the exact unchanged tool on **`samples/VIDP-ADC.pdf`** (Delhi / IGI):
  - Check processing speed on `82,113` vector paths.
  - Check all `4` runways & displaced thresholds (`27: 151 m`, `29L: 1460 m`, `11L: 670 m`, `29R: 750 m`).
  - Check anchor residuals (`≤ 25 m`), `HS 1–HS 16` containment, taxiways, buildings, stands + aprons, and lights.
  - Fix any **general** bug discovered (never add a `VIDP`-specific rule!).
- [ ] Test a synthetic **multi-page PDF** (e.g. combining `UBBB-ADC.pdf` + `VIDP-ADC.pdf` into a 2-page PDF!) to confirm independent per-page transforms and `pageNumber` on every item!
- [ ] Export sample output JSON (`outputs/UBBB.json`) and double-check schema validity.
- [ ] Replace/update `README.md` with exact setup steps, run commands, sample screenshot, and an honest **"What It Cannot Read"** section.
- [ ] **Final security check:** confirm no API keys anywhere in repo history (`git grep` / manual check) and `.env` is ignored.

---

## Common Risks & How to Avoid Them

| Risk | Mitigation |
| :--- | :--- |
| Spending 2 days on UI before accuracy works | Do **Phase 1 → Phase 4** in CLI/pytest first; build UI in Phase 5. |
| AI misreads a digit in DMS coordinates | Parse strictly with regex + check geodesic runway length & bearing + leave-one-out residual check; emit `null` if still inconsistent. |
| Displaced threshold placed at pavement end | Always apply `displacedM / s` offset inward AND inspect `300 DPI` threshold crop in debug overlay. |
| Vision API rate limits / slow iteration | Cache every LLM response to disk by `(pdf_hash, page, crop, prompt_ver)`. |
| `VIDP` takes minutes due to `82k` paths | Prune paths by bbox/style first, or use OpenCV raster ops for line/circle detection. |
| Accidentally swapping `[lat, lon]` ↔ `[lon, lat]` | Validate bounds + Leaflet uses `[lat, lon]` natively (same order as output JSON!). |
| Hardcoding for `UBBB` and failing on unseen airports | Test continuously against `VIDP-ADC.pdf` AND a combined 2-page PDF (`UBBB + VIDP`). |
