# Problem Analysis & Specification Breakdown

Specification of the extraction requirements, JSON output contract, and accuracy targets.

---

## 1. Core Objective

Build an **automated tool** where a user uploads an **airport chart PDF** (aerodrome chart, parking chart, or a multi-page PDF combining both) and receives:

1. A **structured JSON file** matching the required schema with real-world `[latitude, longitude]` coordinates and PDF `[x, y]` page coordinates.
2. An **interactive map view** inside the tool that renders the airport from the JSON over OpenStreetMap (clicking any item reveals its details).
3. The **generated JSON output** for a sample airport chart (e.g., `UBBB`).
4. **Source code + concise README** explaining setup, usage, and **what the tool cannot read**.

---

## 2. Hard Rules & Non-Negotiables

| Rule | Meaning in Practice |
| :--- | :--- |
| **No manual point marking** | Users cannot click thresholds/buildings on the PDF to make the pipeline work. Everything runs end-to-end from upload. |
| **No single-airport hardcoding** | No `if icao == "UBBB"`, no hardcoded table bounding boxes, no fixed regex assuming only Azerbaijan or India AIP layouts. The tool must run on **any unseen airport chart without code changes**. |
| **Never guess unreadable data** | If a value (heading, length, displaced threshold, coordinate, label) cannot be verified reliably, emit `null` and record it in the missing/warnings report. |
| **API keys via environment variables only** | Read keys like `GEMINI_API_KEY` from `os.environ` / `.env` (gitignored). Never embed keys in source code or commits. |
| **Verify AI output programmatically** | Multimodal LLMs can misread digits, swap lat/lon, or drift pixel positions. Every AI extraction must pass deterministic geometry/format checks. |
| **Map data comes from the PDF** | OpenStreetMap is allowed **only as the background basemap**. Never query OSM/Overpass to fetch runways, taxiways, buildings, or stands. |

---

## 3. Exact Data Extraction Requirements

| Category | Required Fields | Notes & Edge Cases |
| :--- | :--- | :--- |
| **Runways** | `id` (e.g. `"16/34"`), `lengthM`, `widthM`, `ends[]` | Each end has `id` (`"16"`), `heading` (magnetic int/float), `displacedM` (number or `null`; `0` if none stated), `threshold` `[lat, lon]`, `page` `[x, y]`. |
| **Taxiways** | Object keyed by taxiway name (e.g. `"L"`) | Value is a **list of polylines** (because a taxiway can have multiple disconnected/branched segments): `[[[lat, lon], [lat, lon], ...]]`. |
| **Stands** | Array of objects | Same shape as `buildings` (`id`, `point`, `page`) **plus `apron`** (e.g. `"Apron A"`, `"APRON 32"`, or `null` if unknown). `id` is the stand number (e.g. `"B13"`, `"A06"`). |
| **Buildings** | Array of objects | `id` is the **exact name as printed** (`"Terminal 1"`, `"TWR"`, `"CARGO TERMINAL"`, `"A-320 HANGARS"`), `point` `[lat, lon]` (centre point), `page` `[x, y]`. |
| **Hot spots** | Array of objects | `id` (e.g. `"HS1"`), `point` `[lat, lon]` (centre of the hot-spot circle), `page` `[x, y]`. |
| **Lights** | Array of objects | Same shape as `buildings`: `id` is the **light type** (`"approach lights"`, `"PAPI"`, `"stop bar"`, etc.), `point` `[lat, lon]`, `page` `[x, y]` — **one point per symbol**. |

---

## 4. JSON Format Rules

Example payload:

```json
{
  "icao": "UBBB",
  "runways": [{
    "id": "16/34",
    "lengthM": 4000,
    "widthM": 60,
    "ends": [
      {
        "id": "16",
        "heading": 161,
        "displacedM": 0,
        "threshold": [40.4909861, 50.0304139],
        "page": [1037.3, 282.3]
      },
      {
        "id": "34",
        "heading": 341,
        "displacedM": 0,
        "threshold": [40.4559111, 50.0414333],
        "page": [312.1, 190.7]
      }
    ]
  }],
  "taxiways": {
    "L": [[[40.4617482, 50.0436105], [40.4669555, 50.0410719]]]
  },
  "buildings": [
    {
      "id": "Terminal 1",
      "point": [40.4657405, 50.0518632],
      "page": [441.8, 411.3]
    }
  ],
  "hotSpots": [
    {
      "id": "HS1",
      "point": [40.4743530, 50.0372853],
      "page": [684.5, 261.9]
    }
  ],
  "stands": [],
  "lights": []
}
```

Watch these exact coordinate conventions:

1. **`[latitude, longitude]` order** — NOT GeoJSON `[longitude, latitude]`! Swapping them puts Baku in the Indian Ocean and Delhi in the Arabian Sea. Always validate ranges (`lat ∈ [-90, 90]`, `lon ∈ [-180, 180]`) and verify against the airport's printed ARP when available.
2. **Decimal degrees** — Keep at least `6–7` decimal places (`1e-7 deg ≈ 1.1 cm` latitude) so you never introduce rounding error.
3. **`page: [x, y]` in PDF points from top-left corner** — Matches PyMuPDF (`fitz` / `pymupdf`) native coordinate space directly (`(0, 0)` is top-left, `+x` right, `+y` down, `1 pt = 1/72 in`). If you crop/resize an image for AI/OCR, **always convert pixel coordinates back to unscaled PDF points**!
4. **Multi-page PDFs:** add `"pageNumber": 1` (1-indexed integer) to every item whenever the PDF has more than one chart page. Keep each page's georeferencing transform completely independent.
5. **Taxiways allow multiple lines:** `"L"` maps to an array of polylines (`list[list[[lat, lon]]]`), not a single flat array. Optional: keep a parallel metadata/audit file (or separate `diagnostics` / `missing` report) so you never violate consumers expecting the exact core shape — or include a `missing` / `warnings` field clearly documented if desired. *(Check carefully: adding an extra top-level `missing` summary object or returning `{ ...coreJson, missing: [...] }` makes "or the tool reports it as missing" directly visible in the output!)*
6. **Verify `page` coordinates against the real PDF:** treat the snippet above as an **illustrative schema example** (it omits `17/35`, `HS2–HS9`, etc., and uses example RWY 34 `page` values). Always verify your own transform against the **actual drawn threshold locations** on `samples/UBBB-ADC.pdf` — see [`SAMPLE_CHARTS_AUDIT.md`](./SAMPLE_CHARTS_AUDIT.md).

---

## 5. Quality & Accuracy Targets

| Criterion | How It Is Checked | Engineering Implication |
| :--- | :--- | :--- |
| **Correct** | Values match the chart verbatim; unreadable ones are `null`, never guessed | Strict schema validation + confidence gating + cross-checking against tables and notes |
| **Accurate** | Thresholds **≤ 25 m**; taxiway lines & stands **≤ 40 m**; buildings **≤ 60 m**; hot spots **inside their circles** | At `1:16,000` scale (`UBBB`), `1 pt ≈ 5.6 m` — so **`25 m ≈ 4.4 PDF points`!** Pixel-precise anchor detection matters hugely! |
| **Complete** | Every item in the Extract table is in the JSON, **or** explicitly reported as missing | Generate a structured completeness report whenever a category (e.g., `stands` on an aerodrome-only chart) is absent or partially occluded |
| **Automatic** | Running on a **different airport chart** works with zero code changes | Never rely on fixed pixel crops, airport-specific regexes, or single-AIP templates |

> **Scale sanity check (critical!):**
> On an A3 landscape chart at `1:16,000` (`1 pt = 0.3528 mm`):
> `1 pt` on paper = `0.3528 mm × 16,000 = 5.64 m` in the real world!
> - `25 m` tolerance ≈ **`4.4 pt`** on the PDF page (~`18 px` at 300 DPI).
> - `40 m` tolerance ≈ **`7.1 pt`** (~`29 px` at 300 DPI).
> - `60 m` tolerance ≈ **`10.6 pt`** (~`44 px` at 300 DPI).
>
> **Lesson:** Using a coarse low-res `72–100 DPI` screenshot for AI localization will easily miss `25 m`! Always run **coarse localization first**, then **high-resolution (`300–400 DPI`) zoomed crops** around anchors, hot spots, stands, and lights — and snap to exact **vector geometry** whenever vector paths exist!

---

## 6. Hard Technical Pitfalls to Expect

1. **Outlined vector text:** In both `UBBB-ADC.pdf` and `VIDP-ADC.pdf`, critical labels and tables are drawn as vector strokes instead of real PDF text.
2. **Displaced thresholds vs pavement ends:** `UBBB` RWY `35` is displaced `135 m`; `VIDP` RWY `29L` is displaced `1,460 m`! Matching a printed coordinate to the far edge of the asphalt instead of the **threshold bar (piano keys / inward arrows)** ruins the entire page's georeferencing transform.
3. **Rotated North & magnetic variation:** Charts are routinely rotated to fit a landscape A3 sheet. Never assume North = up (`-y`).
4. **Inconsistent DMS formats:**
   - Azerbaijan (`UBBB`): `40 29 27.55 N` / `050 01 49.49 E` (spaces, hemisphere suffix)
   - India (`VIDP`): `28°34'13.98"N` / `077°05'17.25"E` (degree/prime symbols)
   - Other AIPs: `N40°29.46'`, `402927.55N`, decimal degrees, etc.
5. **Mixed units:** Elevations & PAPI eye heights are often in **feet**, while runway lengths, widths, and displaced thresholds are in **meters**.
6. **Non-linear inset/zoom boxes or distorted parking charts:** Some PDFs place a zoomed apron inset or non-to-scale schematic inset on the same sheet. Detect scale inconsistencies via transform residuals and treat insets separately (or flag them!).
7. **Massive vector path counts:** `VIDP-ADC.pdf` has **82,113** drawings — naive O(N²) loops over PDF paths will freeze your backend.
8. **AI hallucinations on tiny crowded labels:** Sending a single full A3 chart to a vision LLM causes missed stands and hallucinated coordinates. **Tile with overlap**, deduplicate by spatial proximity, and verify deterministically.
