# Sample Charts Audit (`UBBB-ADC.pdf` & `VIDP-ADC.pdf`)

Every number and behavior below was verified directly against the two PDFs inside [`../samples/`](../samples/).

---

## 1. Quick Comparison

| Property | `samples/UBBB-ADC.pdf` | `samples/VIDP-ADC.pdf` |
| :--- | :--- | :--- |
| **Airport** | Baku / Heydar Aliyev (`UBBB`), Azerbaijan | Delhi / Indira Gandhi International (`VIDP`), India |
| **Chart Type** | Aerodrome Chart — ICAO (`UBBB AD 2.24.1-1`) | Aerodrome Chart — Hot Spot (`AD 2 VIDP 1-201`) |
| **AIRAC / Date** | `AIRAC AMDT 03/2026` (`09 JUL 2026`) | `AMDT 04/2026` (`14 MAY 2026`, updated `12FEB2026`) |
| **Pages** | `1` | `1` |
| **Page Size (PDF pts)** | `1190.0 × 841.0 pt` (A3 landscape) | `1191.0 × 842.0 pt` (A3 landscape) |
| **Selectable Text Length** | `2,546` chars | `5,788` chars |
| **Vector Drawing Paths** | `1,968` | `82,113` |
| **Embedded Raster Images** | `0` | `2` tiny compass/north images (`36×91`, `52×84`) |
| **Scale Bar** | `1 : 16000` (metric: `160–640 m`) | Graphic scale bar (`0–1000 m` & `0–3000 ft`) |
| **Magnetic Variation** | `VAR 6° E (2025)`, `+0.06° E/yr` | `TRUE` / `MAG` north arrow, `2° E` annual rate |
| **Runways** | `2` (`16/34`, `17/35`) | `4` (`09/27`, `10/28`, `11R/29L`, `11L/29R`) |
| **Hot Spots** | `HS1–HS9` (orange circles labeled `1–9`) | `HS 1–HS 16` (yellow callout boxes + bottom-right table) |
| **Stands** | **None drawn individually** (only Apron labels `A–G`) | **Hundreds of individual stand labels** (`A01–A14`, `B15–B26`, `C27–C36`, `D37–D62`, `E64–E84`, `R01–R12`, `901–956`, etc.) |
| **Recommended Role** | **Primary Development Chart** | **Holdout / Generalization Stress Test** |

---

## 2. Selectable Text vs Outlined Vector Text (Critical Discovery)

Both PDFs look like clean digital vector charts — **but critical labels are NOT in `page.get_text()`**:

### `UBBB-ADC.pdf`
| Query | Present in `get_text()`? | Note |
| :--- | :---: | :--- |
| `40 29 27.55 N`, `050 01 49.49 E`, etc. | **Yes** | All 4 threshold lat/lon pairs are selectable text |
| `TWY L`, `TWY J`, `TWY P`, `TWY E`, `TWY H`, `TWY S`, `PAPI 3°`, `Stop bar` | **Yes** | Note: some matches come from `WARNING` text, not just map labels |
| `TERMINAL` (`TERMINAL 1`, `TERMINAL BAW`) | **No** | Vector-outlined on the chart! |
| `APRON` (`APRON A`–`G`) | **No** | Vector-outlined on the chart! |
| `161`, `341`, `173`, `353` (magnetic bearings) | **No** | Vector-outlined inside the runway table! |
| `SILK WAY` (`SILK WAY TECHNICS`) | **No** | Vector-outlined on the chart! |

### `VIDP-ADC.pdf`
| Query | Present in `get_text()`? | Note |
| :--- | :---: | :--- |
| Individual stand numbers (`A06`, `E84`, `901`, etc.) | **Yes** | Huge win — native text gives exact `[x, y]` centroids for stands! |
| `HS 1`–`HS 16` + Hot-Spot descriptions | **Yes** | Both map tags and legend table are selectable |
| `T-1`, `T-2`, `T-3`, `CARGO`, `HANGAR`, `APRON 32`, `APRON 34`, `FIRE STATION 1/2` | **Yes** | Useful for direct anchoring |
| `RWY 09/27 - 2816m x 45m`, `RWY 10/28 - 3813m x 45m`, `RWY 29L - 4430m x 60m`, `RWY 11R - 4110m x 60m`, `RWY 11L - 3670m x 45m` | **Yes** | Runway text appears inline along the runways |
| Threshold DMS table (`28°34'13.98"N`, etc.) | **No** | Outlined vector strokes! |
| Displaced-threshold table (`DISPLACED`) | **No** | Outlined vector strokes! |
| `ATC TOWER` | **No** | Outlined vector strokes! |

**Design takeaway:** Build a **hybrid pipeline**:
1. Extract **all native text spans + bounding boxes** with PyMuPDF (fast, zero-cost, exact coordinates for every selectable stand, hot-spot label, and taxiway name).
2. Render the page + **cropped high-DPI tiles** and run a **vision LLM / OCR** pass specifically for tables, outlined headings, building names, compass/north info, lights, and missing labels — then map every detected item back to exact PDF points!
3. Extract targeted **vector geometry** (runway rectangles, threshold bars, hot-spot circles, stop bars, taxiway centrelines) to snap AI detections to sub-point accuracy!

---

## 3. Verified `UBBB` Threshold Coordinates & Geometry Check

Manually verified from the bottom-left runway table in `UBBB-ADC.pdf`:

| Runway | End | Magnetic Heading | Printed Length × Width | Displaced THR | Printed DMS | Decimal `[lat, lon]` |
| :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `16/34` | `16` | `161°` | `4000 × 60 m` | `0 m` | `40 29 27.55 N`, `050 01 49.49 E` | `[40.4909861, 50.0304139]` |
| `16/34` | `34` | `341°` | `4000 × 60 m` | `0 m` | `40 27 21.28 N`, `050 02 29.16 E` | `[40.4559111, 50.0414333]` |
| `17/35` | `17` | `173°` | `3200 × 45 m` | `0 m` | `40 29 07.05 N`, `050 03 46.11 E` | `[40.4852917, 50.0628083]` |
| `17/35` | `35` | `353°` | `3200 × 45 m` | **`135 m`** | `40 27 27.66 N`, `050 03 47.61 E` | `[40.4576833, 50.0632250]` |

### Built-In Sanity Check (Proof of Value!)
- **RWY `16` ↔ `34` chord distance (haversine):** **`4,010.0 m`** vs printed `4,000 m` (diff ≈ `10 m` / `0.25%` — within expected spherical-vs-ellipsoidal tolerance; use WGS84 `pyproj.Geod` for `< 1 m` precision!).
- **RWY `17` ↔ `35` chord distance (haversine):** **`3,070.1 m`**. Add the printed **`135 m` displaced threshold** on RWY `35` → **`3,205.1 m`** vs printed **`3,200 m`**!
  *(Notice how immediately powerful that self-check is: if an AI model forgot the `135 m` displacement or misread a single digit of latitude, this check flags it instantaneously!)*

### Additional `UBBB` Chart Details to Handle
- **Buildings:** `TERMINAL 1`, `TERMINAL BAW` (verify exact spelling on zoomed crop), `TWR`, `AIS, MET`, `Fuel STN`, `SILK WAY TECHNICS`, `ARP` marker (note: `ARP` is a reference point, not a building).
- **Hot spots:** Orange circles `1`–`9` (legend explicitly maps them to `HS1–HS9`). Notice the circle centre is cleanly detectable via HSV color mask + Hough circles!
- **Lights:** `PRECISION APPROACH CAT III LIGHTING SYSTEM` (16/34 & 17/35), `PAPI 3°` (4 ends), `Stop bar` symbols along taxiways, `Runway Entrance Light` legend/notes (Warning #8 lists `TWY H`, `H2`, `H4`, `S` intersections with `RWY 17/35`).
- **Stands:** None drawn individually on `UBBB-ADC.pdf` — emit `"stands": []` and log `"No individual stand positions on aerodrome chart (requires parking chart)"` in the completeness report.

---

## 4. `VIDP-ADC.pdf` Visual Inventory (Stress Test)

Use `VIDP-ADC.pdf` **only after** your `UBBB` pipeline works end-to-end — without writing a single line of `VIDP`-specific code! What it stress-tests:

1. **Performance:** `82,113` vector paths must process in seconds, not minutes.
2. **Outlined tables:** Reading the top-left runway threshold table + displaced threshold table (`RWY 27: 151 m`, `RWY 29L: 1460 m`, `RWY 11L: 670 m`, `RWY 29R: 750 m`) purely from rendered high-DPI crops.
3. **Parallel runways:** Distinguishing `11R/29L` from `11L/29R`, and verifying `4` runways → `8` threshold anchors (super strong overdetermined Procrustes fit with real residual diagnostics!).
4. **Mass stand extraction:** Pairing hundreds of native text stand labels with their nearest apron zone (`APRON 31–34`, `CARGO APRON`, `DOMESTIC CARGO`, `MAINTENANCE APRON`, `ALPHA DISPERSAL`, etc.) without blowing up AI token limits!
5. **Cross-airport style differences:**
   - Different DMS syntax (`° ' "` vs spaces).
   - Different hot-spot visual style (yellow rounded callout boxes `HS 1`–`HS 16` instead of orange numbered circles `1`–`9`).
   - Different legend layout and mixed feet/meter units.
   - Note: `VIDP` has **massive** displaced thresholds (`1460 m` on `29L`!) — an awesome test that your threshold-bar matcher never lazily snaps to the runway rectangle's outer corner!
