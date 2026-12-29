# Architecture & Georeferencing Math

This document explains **how to build a general, automatic, verifiable pipeline** that converts any airport chart PDF into accurate JSON + an interactive map.

---

## 1. End-to-End Pipeline

```text
  PDF Upload (1 or more pages)
           │
           ▼
  [Stage 1] Page Triage & Dual Extraction
           ├─ Native PDF text spans + bounding boxes (PyMuPDF)
           ├─ Targeted vector geometry (lines, rects, circles, colors)
           └─ High-DPI PNG render (base overview + overlapping zoomed tiles)
           │
           ▼
  [Stage 2] Structured Feature & Table Extraction (Hybrid)
           ├─ Table/Note crops ──► Vision LLM / OCR ──► Runway metadata,
           │                        DMS thresholds, displaced thresholds,
           │                        variation, hot-spot legend
           ├─ Map tiles        ──► Vision LLM / CV  ──► Buildings, hot spots,
           │                        lights, missing outlined labels
           └─ Native text + CV ──► Exact PDF [x, y] centroids for stands,
                                    taxiway labels, symbols & circles
           │
           ▼
  [Stage 3] Anchor Matching & Per-Page Georeferencing
           ├─ Convert DMS strings ──► WGS84 [lat, lon]
           ├─ Locate drawn runway threshold bars on PDF (accounting for displacedM!)
           ├─ Fit 2D Similarity Transform (s, R, t) via SVD Procrustes in local ENU meters
           └─ Reject/flag outlier anchors if residual > threshold (e.g. 25 m)
           │
           ▼
  [Stage 4] Projection & Deterministic Verification
           ├─ Project all PDF [x, y] points & polylines ──► [lat, lon]
           ├─ Check geodesic chord length vs printed lengthM (+ displacedM)
           ├─ Check computed true bearing - mag var vs printed heading
           ├─ Check hot-spot points fall inside detected circle bounds
           ├─ Check lat/lon sanity vs ARP / airport cluster radius
           ├─ Emit null for unverified/unreadable fields (never guess)
           └─ Generate missing-items & confidence diagnostics report
           │
           ▼
  [Stage 5] Export & Interactive Map View
           ├─ Validate strictly against schema/airport_chart.schema.json
           ├─ Serve JSON download
           └─ Render on OpenStreetMap (Leaflet) with click-to-inspect + audit overlay
```

### Core Design Principle: "AI Proposes, Geometry Verifies"
- **Use Vision AI** for what brittle regex/heuristics are bad at: reading vector-outlined tables (`VIDP` coordinates, `UBBB` bearings), parsing varied AIP note styles (*"RWY 35 THR is displaced by 135m"*), reading rotated building names (`TERMINAL 1`, `ATC TOWER`), and classifying legend symbols.
- **Use Deterministic Code** for what AI is bad at: exact decimal math, DMS parsing, sub-point `[x, y]` centroids, 2D rotation/scale fitting, vector line tracing, geodesic distance checks, and schema validation.

---

## 2. Georeferencing Math (Step-by-Step)

You must solve a separate transform **for each chart page** (`pageNumber = 1, 2, ...`) because an aerodrome chart and a parking chart have completely different scales, crops, and possibly rotations.

### Step 2.1 — Convert Anchor `[lat, lon]` to Local Tangent-Plane Meters (ENU)

Do **not** run least-squares directly on raw `(lat, lon)` degrees! At `40° N`, `1°` of longitude is `~85.4 km` while `1°` of latitude is `~111.0 km` — fitting directly in degrees skews rotation and scale!

Instead, pick an origin `(lat₀, lon₀)` (e.g., mean of the anchor coordinates on that page) and project to **local East–North meters** `(E, N)`:

- **Preferred (exact):** WGS84 geodesic projection using `pyproj` (local azimuthal equidistant `aeqd` centered at `(lat₀, lon₀)`, or `pyproj.Geod(ellps="WGS84")`).
- **Simple fallback / intuition (good to < 1 m within ~10 km):**
  - `M ≈ 111,132.92 - 559.82·cos(2φ₀) + 1.175·cos(4φ₀)` (meters per deg latitude)
  - `P ≈ 111,412.84·cos(φ₀) - 93.5·cos(3φ₀)` (meters per deg longitude)
  - `E = (lon - lon₀) · P`, `N = (lat - lat₀) · M`

### Step 2.2 — Account for PDF Coordinate Handedness (Huge Trap!)

- In **PDF space**, `x` increases **right**, `y` increases **down**.
- In **ENU map space**, `E` increases **right** (East), `N` increases **up** (North).

Before fitting a proper rotation (determinant `+1`, **no accidental mirror flip!**), flip PDF `y`:

```text
p_i = [x_i, -y_i]     (PDF points, right-handed)
q_i = [E_i,  N_i]     (local meters, right-handed)
```

Why? Because a real map sheet is a **rigid similarity** (scale + rotation + translation) — **never** a reflection! Constraining `det(R) = +1` prevents a degenerate 2-anchor mirror flip.

### Step 2.3 — Fit 2D Similarity Transform (SVD / Umeyama–Procrustes)

Given `n ≥ 2` matched anchor pairs `{(p_i, q_i)}`:

1. **Compute centroids:**
   `p̄ = (1/n) Σ p_i`,  `q̄ = (1/n) Σ q_i`
2. **Center points:**
   `P_i = p_i - p̄`,  `Q_i = q_i - q̄`
3. **Compute cross-covariance matrix (`2×2`):**
   `H = Σ P_i Q_iᵀ`  (or `Pᵀ Q` with row vectors)
4. **SVD:** `U, Σ, Vᵀ = svd(H)`
5. **Enforce proper rotation (`det = +1`):**
   ```text
   R = V · diag(1, sign(det(V Uᵀ))) · Uᵀ
   ```
   *(For 2 points only, compute exact angle `θ = atan2(Q_y, Q_x) - atan2(P_y, P_x)` — same result, zero ambiguity!)*
6. **Uniform scale (`meters per PDF point`):**
   ```text
   s = trace(diag(1, d) · Σ) / Σ ||P_i||²
   ```
   *(Sanity check: on a `1:16,000` chart, expect `s ≈ 16000 × 0.00035278 ≈ 5.64 m/pt`!)*
7. **Translation:**
   `t = q̄ - s · R · p̄`
8. **Forward projection for ANY page point `[x, y]`:**
   ```text
   [E, N]ᵀ = s · R · [x, -y]ᵀ + t
   [lat, lon] = ENU_to_WGS84(E, N, origin=(lat₀, lon₀))
   ```

### Step 2.4 — Anchor Error & Outlier Detection

- Compute per-anchor residual: `r_i = || (s·R·p_i + t) - q_i ||` (in meters).
- **Ideal target:** `r_i < 5–10 m` (accuracy target: `25 m`).
- **If `n ≥ 3` and one anchor has high residual (e.g. `> 25 m`):** run **leave-one-out / RANSAC** to identify which anchor was misplaced (often a displaced threshold snapped to the pavement end!) or misread by OCR, report it clearly, and refit cleanly on verified inliers.
- **If only `2` anchors exist on a page** (e.g., single-runway airport): validate `s` against any printed scale bar (`1:16000`, graphic bar) AND verify `heading` matches the rotated runway axis minus magnetic variation!
- **Note on non-threshold anchors:** If a **parking chart page** has NO runway thresholds printed, look for printed **stand coordinates** or **ARP + scale bar + north arrow** as secondary anchors (and clearly warn if fewer than 2 anchors are found instead of silently guessing!).

---

## 3. Finding Each Feature Type Reliably

| Feature | Recommended Extraction Strategy |
| :--- | :--- |
| **Runway table & notes** | Locate table/warning regions (via text keyword hints + low-res layout scan), crop at `300+ DPI`, send to Vision LLM with strict JSON schema + regex DMS parser. Cross-check end IDs differ by `18` (`16/34`, `17/35`, `11R/29L`) and headings differ by `~180°`! |
| **Runway threshold `[x, y]`** | Detect long parallel runway rectangles / centrelines in vector space (filtered by stroke width/fill & aspect ratio to handle `82k` paths fast). Match each runway axis to its printed bearing via North arrow rotation. **Apply `displacedM / s` offset inward along the runway axis** when a displaced threshold is present — and confirm against the drawn threshold piano-keys/arrows! |
| **Taxiways** | Combine printed taxiway labels (`TWY L`, `TWY H`, `A`, `B`, `C`...) from native text + tiled OCR with **vector centreline extraction** (thin dark/yellow continuous lines inside taxiway corridors, graph skeletonization if raster/double-lined). Group connected segments under each taxiway name as multiple polylines (`[[[lat, lon], ...]]`). Snap lines to pass within `<< 40 m` of their printed label! |
| **Stands** | First check native PDF text with general regexes matching stand patterns near apron polygons (excluding runway IDs, frequencies, elevations, distances like `2400m`). Use tiled Vision LLM only for outlined labels or ambiguous apron assignments. Pair each stand with its enclosing/nearest apron zone (`APRON A`, `APRON 32`, `CARGO APRON`, etc.). |
| **Buildings** | Combine native text + tiled Vision LLM over terminal/apron regions to read exact printed names (`TERMINAL 1`, `CARGO TERMINAL`, `TWR`, `A-320 HANGARS`, etc.). Find the centre of the enclosing shaded/hatched building polygon when available; otherwise use the label box centre (verified within `60 m`). Exclude non-building markers (`ARP`, `RVR`, `DME`, `VOR`). |
| **Hot spots** | First parse legend/table to know expected IDs (`HS1–HS9`, `HS 1–HS 16`). Detect highlighted circles/rounded callouts via color/stroke clustering + Hough circles + text label proximity. Use the **circle geometric centre** as `[x, y]` so the projected point lands strictly **inside** the circle! |
| **Lights** | Identify light legend symbols first (approach lights, PAPI, stop bar, REL). Combine text labels (`PAPI`, `Stop bar`, `APPROACH LIGHTS`) with **vector/template symbol matching** (e.g., short red/colored stop-bar ticks across taxiway intersections, feathered approach-light bars beyond thresholds, PAPI 4-dot bars alongside touchdown zones). Output one point per symbol with light type as `id`. |

---

## 4. Handling Large Vector PDFs (`VIDP-ADC.pdf` with `82,113` Paths)

Never iterate blindly over all `82,113` drawings in Python without pruning!

1. **Clip to chart frame** (exclude legend margins, borders, title block).
2. **Pre-filter by geometry/style**: drop tiny glyph-outline segments (`bbox < 1.5 pt` unless clustering text) or hatch ticks before running line/rectangle pairing.
3. **Raster-assisted fallback**: render the chart at `200–300 DPI` to a NumPy/OpenCV array and run fast C++ morphological ops (line detection, connected components, circle detection, color masks) in milliseconds — then convert detected pixel coords back to PDF points via `x_pt = x_px * (72 / dpi)`, `y_pt = y_px * (72 / dpi)`.
4. **Spatial indexing (`rtree` / grid hash / `shapely.STRtree`)** for associating labels to nearest taxiways, aprons, and polygons in `O(N log N)`.

---

## 5. Deterministic Validation Checklist

Run every check automatically before returning JSON:

1. **Schema validation:** Validate against [`../schema/airport_chart.schema.json`](../schema/airport_chart.schema.json).
2. **DMS range & sanity:** `lat ∈ [-90, 90]`, `lon ∈ [-180, 180]`, all points within e.g. `15 km` of the airport centroid / ARP.
3. **Runway pair consistency:** Complementary end IDs (`|end1 - end2| == 18`), headings differ by `180° ± 5°`.
4. **Geodesic length check:** `geodesic_m(thr1, thr2) + displaced1 + displaced2 ≈ lengthM` (tolerance `±2%` or `±50 m`).
5. **Transform residual check:** Every inlier anchor residual `≤ 25 m` (target `< 10 m`), scale `s` matches printed scale bar when detected (`±5%`).
6. **Bearing vs heading check:** `true_bearing(thr1 -> thr2) - mag_variation ≈ heading` (`±5°`).
7. **Taxiway label proximity check:** Each taxiway polyline group lies near (`≤ 40 m`) its printed taxiway label.
8. **Hot-spot containment check:** Projected centre falls inside the detected PDF circle radius.
9. **Missing-item report:** Explicitly record any missing/low-confidence category (e.g. `stands: []` when chart is ADC-only, or any `null` field and *why*).

---

## 6. Recommended Repo Layout When Implementation Begins

```text
Airport Chart to JSON/
├── samples/                           # Reference sample PDFs (read-only)
├── docs/                              # These analysis, math & roadmap docs
├── schema/
│   └── airport_chart.schema.json      # Canonical JSON Schema
├── backend/
│   ├── app/
│   │   ├── main.py                    # FastAPI server (/api/extract, /api/health)
│   │   ├── pipeline.py                # Orchestrates Stages 1 -> 5
│   │   ├── pdf_ingest.py              # PyMuPDF text/vector/tile rendering
│   │   ├── ai_extract.py              # Env-configured Vision LLM client + caching
│   │   ├── georeference.py            # DMS parser, ENU projection, SVD Procrustes
│   │   ├── features/                  # runways.py, taxiways.py, stands.py, buildings.py, hotspots.py, lights.py
│   │   ├── validate.py                # Deterministic checks + diagnostics/missing report
│   │   └── models.py                  # Pydantic models matching schema
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── App.jsx                    # Upload + status + split map/JSON view
│   │   ├── components/AirportMap.jsx  # Leaflet + OpenStreetMap + click-to-inspect
│   │   ├── components/AuditPanel.jsx  # Residuals, warnings & missing items
│   │   └── components/PdfOverlay.jsx  # Optional side-by-side PDF debug overlay
│   └── package.json
├── tests/
│   ├── fixtures/                      # Small synthetic & UBBB/VIDP ground-truth fixtures
│   ├── test_georeference.py           # DMS, ENU, SVD, displaced-threshold unit tests
│   └── test_validate.py               # Schema & accuracy tolerance tests
├── outputs/                           # Generated JSONs (e.g., UBBB.json, VIDP.json)
├── .env.example
└── README.md
```

---

## 7. Interactive Map View Design

Keep the UI clean, fast, and easy to inspect:

- **Upload bar:** Drag-and-drop any chart PDF → runs `/api/extract` → displays progress stages.
- **OpenStreetMap basemap (`Leaflet`):** Automatically `fitBounds` to extracted runways/features.
- **Layer toggles:** Runways, Taxiways, Stands, Buildings, Hot Spots, Lights (color-coded clearly).
- **Click-to-inspect panel/popup:** Clicking any runway end, taxiway, stand, building, hot spot, or light shows all extracted fields (`id`, `heading`, `lengthM`, `widthM`, `displacedM`, `apron`, `[lat, lon]`, `page: [x, y]`, `pageNumber`).
- **Diagnostics drawer:** Shows transform scale (`m/pt`), rotation angle, anchor residuals (`m`), and any missing/null items reported by the validator.
- **One-click JSON download** (plus optional **PDF page overlay view** showing detected markers directly on the rendered chart page — huge debugging superpower!).
