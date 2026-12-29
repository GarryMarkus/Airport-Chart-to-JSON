# Airport Chart to JSON

An automated tool that converts any **aviation airport chart PDF** (aerodrome chart, parking chart, or multi-page AIP packet) into a **georeferenced, validated JSON file** — and visualizes every extracted feature on an interactive **OpenStreetMap** viewer.

> Reference sample charts included: **Baku / Heydar Aliyev (`samples/UBBB-ADC.pdf`)** and **Delhi / IGI (`samples/VIDP-ADC.pdf`)**.

---

## What Is This Project All About?

Aviation authorities publish official **Aeronautical Information Publication (AIP)** aerodrome charts as PDFs. These charts contain critical ground-operations data — runways, taxiways, parking stands, terminals, hangars, control towers, hot spots, and lighting systems — **but almost none of it is stored as structured, georeferenced data**.

Only a few anchor points (primarily the **runway thresholds**) have printed latitude/longitude coordinates. Everything else is just lines, symbols, and labels drawn on a rotated, scaled page.

This tool automates the entire conversion:

1. **Upload** an airport chart PDF (no manual clicking, no airport-specific hardcoding).
2. **Extract** structured features: runways, taxiways, stands, buildings, hot spots, and lights.
3. **Georeference** each chart page independently by matching printed threshold coordinates to their drawn PDF pixel/point positions, fitting a **2D similarity transform (shift + rotation + scale)**, and projecting every other feature to real-world `[latitude, longitude]`.
4. **Validate** every extracted number and projected coordinate with deterministic geometric checks (never trusting raw AI/OCR output blindly).
5. **Output** a strict JSON file plus an interactive **map view** where clicking any item shows its extracted details.

---

## Why Do We Build It?

- **Real-world aviation problem:** Airports update charts every 28-day AIRAC cycle (`AIRAC AMDT 03/2026`, `AMDT 04/2026`). Manually digitizing taxiways, hot spots, stands, and displaced thresholds into navigation/EFB/simulation databases is slow, expensive, and error-prone.
- **Safety & accuracy matter:** A bad coordinate or misread displaced threshold can shift a runway or hot spot by hundreds of meters. That is why the pipeline enforces **correctness (`null` over guessing)**, **meter-level accuracy**, **completeness**, and **zero-code-change generalization** across unseen airports.
- **Engineering value:** It combines PDF parsing, computer vision / multimodal AI, computational geometry (Procrustes / SVD similarity fitting), WGS84 geodesy, deterministic validation, and interactive web mapping in one focused product.

---

## What Gets Extracted

| Feature | Required Fields | Accuracy Target |
| :--- | :--- | :--- |
| **Runways** | `id`, `lengthM`, `widthM`, per-end `heading` (magnetic), `threshold` `[lat, lon]`, `displacedM`, `page` `[x, y]` | Converted thresholds within **25 m** of printed coordinates |
| **Taxiways** | Name (key) and centre line as one or more polylines (`[[[lat, lon], ...]]`) | Lines within **40 m** of printed taxiway names |
| **Stands** | `id` (stand number), `apron`, `point` `[lat, lon]`, `page` `[x, y]` | Points within **40 m** of printed stand labels |
| **Buildings** | `id` (exact printed name: terminals, cargo, tower, hangars), `point` `[lat, lon]`, `page` `[x, y]` | Points within **60 m** of printed building centres |
| **Hot spots** | `id` (e.g. `HS1`), `point` `[lat, lon]`, `page` `[x, y]` | Points fall **inside** their drawn hot-spot circles |
| **Lights** | `id` (light type: approach lights, PAPI, stop bars), `point` `[lat, lon]`, `page` `[x, y]` | One point per drawn/labeled symbol |

> Full field contract and edge cases: see [`docs/PROBLEM_ANALYSIS.md`](./docs/PROBLEM_ANALYSIS.md) and [`schema/airport_chart.schema.json`](./schema/airport_chart.schema.json).

---

## Key Discoveries From the Sample Charts

Inspecting both sample PDFs (`samples/UBBB-ADC.pdf` and `samples/VIDP-ADC.pdf`) surfaced critical constraints **before writing a single line of code**:

| Characteristic | `UBBB-ADC.pdf` (Baku) | `VIDP-ADC.pdf` (Delhi) | Why It Matters |
| :--- | :--- | :--- | :--- |
| **Pages & Size** | 1 page (`1190 × 841 pt`, A3 landscape) | 1 page (`1191 × 842 pt`, A3 landscape) | Must also support multi-page packets (`pageNumber`) |
| **Vector Complexity** | `1,968` drawings, `0` raster images | `82,113` drawings, `2` small raster images | Pure per-path Python loops on VIDP will be slow unless filtered/indexed |
| **Text Selectability** | **Partial** — `TERMINAL`, `APRON`, `161/341/173/353` are outlined vectors | **Partial** — entire runway & displaced-threshold tables and `ATC TOWER` are outlined vectors | Native PDF text alone **cannot** solve either chart — high-res rendering + vision/OCR is mandatory |
| **Runways** | `2` intersecting (`16/34`, `17/35`) | `4` incl. parallels (`09/27`, `10/28`, `11R/29L`, `11L/29R`) | Parallel runways require careful end-pairing and disambiguation |
| **Displaced Thresholds** | RWY `35`: `135 m` (stated in WARNING text) | RWY `27`: `151 m`, `29L`: `1460 m`, `11L`: `670 m`, `29R`: `750 m` (in table) | Never assume a landing threshold sits at the pavement edge |
| **Orientation** | North is **not** up (`VAR 6° E`) | Slightly rotated + True/Mag north arrows | Similarity transform must solve full 2D rotation, never assume axis-aligned |
| **Stands** | Not present on ADC (`"stands": []`) | Hundreds of numbered stands across multiple aprons | Must report missing feature categories instead of fabricating empty guesses |

> Deep audit with verified DMS conversions and chord-length math: [`docs/SAMPLE_CHARTS_AUDIT.md`](./docs/SAMPLE_CHARTS_AUDIT.md).

---

## How to Proceed (Quick Start Strategy)

1. **Read the docs in order:**
   - [`docs/PROBLEM_ANALYSIS.md`](./docs/PROBLEM_ANALYSIS.md) — Exact requirements, JSON schema rules, and accuracy targets.
   - [`docs/SAMPLE_CHARTS_AUDIT.md`](./docs/SAMPLE_CHARTS_AUDIT.md) — Ground-truth findings from `UBBB-ADC.pdf` and `VIDP-ADC.pdf`.
   - [`docs/ARCHITECTURE_AND_MATH.md`](./docs/ARCHITECTURE_AND_MATH.md) — Hybrid extraction pipeline, 2D similarity transform math, validation checks, and recommended stack.
   - [`docs/DEVELOPMENT_ROADMAP.md`](./docs/DEVELOPMENT_ROADMAP.md) — Step-by-step Phases `0` through `6` with milestones and exit criteria.
2. **Use `UBBB-ADC.pdf` as your primary dev airport** (simpler geometry, `1,968` drawings) and **keep `VIDP-ADC.pdf` as your unseen generalization test** (4 runways, `82,113` drawings, hundreds of stands, different AIP style).
3. **Build the core math + validation layer first** (before wiring AI prompts or the map UI): once your DMS parser, similarity transform, and haversine/residual validator pass unit tests, every downstream phase becomes dramatically easier to debug.
4. **Never trust raw AI output:** treat any vision LLM (`Gemini`, etc.) as a *noisy sensor* that proposes labels and bounding boxes, and let deterministic Python/geometry code verify every coordinate, runway length, heading, and transform residual.
5. **Keep API keys out of code:** copy `.env.example` to `.env` once you start Phase 2 and load keys exclusively from environment variables.

---

## Phases of Development at a Glance

| Phase | Focus | Key Output |
| :--- | :--- | :--- |
| **Phase 0** | Setup & Ground Truth | Repo scaffold, env config, manually verified ground-truth checkpoints for `UBBB` |
| **Phase 1** | Core Geodesy & Schema | DMS parser, ENU/WGS84 converter, 2D similarity transform (SVD/Procrustes), JSON Schema validator |
| **Phase 2** | PDF Ingestion & Hybrid Extraction | High-res tiled renderer, selective text + vector extractor, AI vision extractor (tables, thresholds, labels, lights, hot spots) |
| **Phase 3** | Anchor Matching & Verification | Automated threshold-to-page-point pairing, residual checks, runway chord-vs-length & bearing checks, missing-item report |
| **Phase 4** | Taxiways, Stands, Buildings & Lights | Polylines for taxiway centrelines, hot-spot circle centres, stand-to-apron grouping, light symbol detection, multi-page `pageNumber` support |
| **Phase 5** | Web App & Interactive Map View | Upload UI, processing status, OpenStreetMap (`Leaflet`) layer showing extracted JSON with click-to-inspect + debug overlay |
| **Phase 6** | Generalization Test & Release | Zero-code-change run on `VIDP-ADC.pdf`, accuracy report against 25 m / 40 m / 60 m targets, generated `UBBB` JSON + updated README |

Detailed tasks, edge cases, and exit checks for every phase live in [`docs/DEVELOPMENT_ROADMAP.md`](./docs/DEVELOPMENT_ROADMAP.md).

---

## Recommended Tech Stack

| Layer | Recommended Choice | Reason |
| :--- | :--- | :--- |
| **Backend & Pipeline** | Python `3.11+` + `FastAPI` | Best ecosystem for PDFs, vision, geometry, and quick testing |
| **PDF & Image Processing** | `PyMuPDF` (`pymupdf`) + `Pillow` + `OpenCV` (`opencv-python-headless`) | Fast vector/text inspection, high-DPI cropped tiling, circle/line detection |
| **Geodesy & Transform Math** | `numpy` + `pyproj` (or exact WGS84/ENU math) + `shapely` | Rock-solid SVD Procrustes fitting, geodesic distances, polygon/circle containment |
| **Vision AI (Hybrid Sensor)** | `Gemini` API via env var (`GEMINI_API_KEY`) with structured JSON output | Reads outlined vector text, rotated labels, and varied AIP table layouts |
| **Validation** | `pydantic` v2 + `jsonschema` against [`schema/airport_chart.schema.json`](./schema/airport_chart.schema.json) | Guarantees strict output contract and `null` instead of hallucinated guesses |
| **Frontend & Map View** | `Next.js` or `Vite + React` with `Leaflet` (`react-leaflet`) + OpenStreetMap tiles | Simple, fast, zero paid map keys, clean click-to-inspect popups & JSON download |

---

## Folder Structure (Current + Planned)

```text
Airport Chart to JSON/
├── samples/                           # Reference sample charts (DO NOT modify)
│   ├── UBBB-ADC.pdf                   # Baku / Heydar Aliyev Aerodrome Chart
│   └── VIDP-ADC.pdf                   # Delhi / IGI Aerodrome Chart
├── docs/
│   ├── PROBLEM_ANALYSIS.md            # Requirements, JSON contract, accuracy targets & pitfalls
│   ├── SAMPLE_CHARTS_AUDIT.md         # Verified audit of UBBB and VIDP PDFs
│   ├── ARCHITECTURE_AND_MATH.md       # Pipeline design, transform math & validation checks
│   └── DEVELOPMENT_ROADMAP.md         # Phased execution plan (Phase 0 -> Phase 6)
├── schema/
│   └── airport_chart.schema.json      # Formal JSON Schema (Draft 2020-12)
├── .env.example                       # API key env template (never commit .env)
├── .gitignore                         # Ignores venvs, secrets, build caches & temp renders
└── README.md                          # You are here
```

*(When you start coding in Phase 0, add `backend/`, `frontend/`, `tests/`, and `outputs/` alongside these files.)*

---

## Known Limitations to Track

Maintain an honest, up-to-date list of **what the tool cannot read** as testing progresses — typical examples to track:

- Unlabeled or obscured lighting symbols when a legend uses identical tiny strokes at very low resolution.
- Parking stands missing from an aerodrome-only chart (must be reported as missing / `[]`, not invented).
- Partially legible or smudged scanned charts where printed coordinates fail DMS/length consistency checks (output `null` + report warning).
- Curved taxiway fillets or complex apron lead-in lines where centreline topology is ambiguous without a dedicated ground-movement chart.
