Generates a labelled finder chart for the current field by fetching a cutout of a published sky survey (DSS2, Pan-STARRS, SDSS, DESI Legacy, 2MASS, Gaia DR3, or SIMG's Northern-Sky Narrowband Survey) through the CDS `hips2fits` service, overlaying the user's own doc with a WCS-correct perspective warp, and annotating with bright-star names, deep-sky catalogue objects, an N/E compass, a scale bar, and optionally the imaging train's field-of-view rectangle. Two entry points: driven from an open SASpro doc (uses the doc's WCS to compute the chart's centre and FOV), or driven directly from RA/Dec (used by object-search workflows where no image exists yet).

> **Original work for SetiAstro Suite Pro.** The finder-chart orchestration, caching, overlay system, and UI are new work by **Franklin Marek** — the actual HiPS survey tiles are published by third-party surveys and are fetched through CDS's `hips2fits` HTTP service (see Credits), SASpro's job is to pick the right cutout, blend it with the user's data, and annotate it. SASpro-exclusive content: the **multi-survey HiPS dispatcher** with a canonical label → HiPS-ID map covering optical broadband (DSS2 color/red/blue/IR, Pan-STARRS DR1, SDSS9 color-alt, DESI Legacy DR10), infrared (2MASS J/H), Gaia DR3 flux-color, and the **Northern-Sky Narrowband Survey** (NSNS; TC8 true-colour, Hα DR0.1/DR0.2, \[OIII\] DR0.2, \[SII\] DR0.2) — the NSNS surveys are not on CDS, so SASpro routes them through hips2fits by passing the `simg.de` base URL directly as the `hips` parameter rather than using a CDS catalogue ID; the **overfetch-and-crop** strategy (fetch at `√2 · 1.02` larger FOV and resolution so a doc at any orientation is covered by the cutout, then centre-crop with the WCS adjusted by `CRPIX' = CRPIX - (x_0, y_0)`); the **three-tier cache** (HiPS raster cache keyed on survey+resolution+centre+FOV, base-raster cache for the composed HiPS+doc overlay keyed on HiPS-key+opacity+doc-identity, geometry cache for the doc's WCS/corners/centre/FOV); the **debounced render pipeline** that distinguishes *fetch-triggers* (survey, FOV, output size — immediate refetch) from *render-triggers* (grid, star names, deep-sky overlay, compass, scale bar, FOV box — 150 ms debounce, no network); the **WCS-correct doc overlay** that projects the user's doc through its own WCS to the sky and through the background WCS back to pixels, derives the `cv2.getPerspectiveTransform` from the four corner correspondences, warps the doc into the background, and alpha-blends on the warped-content mask; the **deep-sky catalogue loader** that merges a packaged `celestial_catalog.csv` covering Messier/NGC/IC/Abell/Sharpless2/LBN/LDN/PN-G with multi-encoding tolerance (latin-1 → UTF-8-BOM → UTF-8 → cp1252 fallback chain), BOM-tolerant column lookup, and **catalogue code canonicalisation** that collapses the five Sharpless variants (`SH2-`, `SH2 `, `SH-2`, `SH 2`, `SH_2`) and four PN-G variants (`PNG`, `PN-G`, `PN G`, `PN_G`) to canonical codes before filtering; the **grid-cell declutter** algorithm for both star and DSO labels (34 px cells for DSOs, 28 px cells for stars, first-in-cell wins after brightness-first sorting); the **in-bounds label placer** that places the label, measures its bounding box in display coordinates via `get_window_extent(renderer)`, computes the shift needed to stay inside the plot area, re-measures to confirm, and *drops* the label if a second measurement still exceeds the bounds rather than letting it clip at the edge; the **DSO size-circle renderer** that parses the Info field with the `"6.0x4.0"` arcmin-dimension regex and draws a cyan outline circle at the major-axis diameter in pixel scale; the **N/E compass** that constructs the North and East direction vectors by stepping a small sky offset from the field centre and projecting both to pixels (with `cos(δ)` compensation on the East step so it's a real arc-length step at the given declination); the **FOV-dependent scale bar** with four bar-length tiers (30′ / 20′ / 10′ / 5′) selected on the fetched FOV, pixel scale derived from `proj_plane_pixel_scales`, and the arcsec/pixel reported alongside the bar label; the **imaging-train FOV box** with angular half-sizes `atan(pitch · N / (2 · f))` computed per axis, four corners constructed in (East, North) offset space, rotated clockwise from north by the user's rotation angle, converted to RA/Dec with `cos(δ)` compensation on the East offset so the box lands correctly away from the equator, and projected to the chart's pixel coordinates; the **live FOV readout** that recomputes the width′ × height′ display whenever any of focal length / pitch / sensor dimensions changes; the **WCS recovery chain** that walks four fallback paths (prebuilt `wcs` object → nested `original_header`/`fits_header`/`header`/`FITS Header`/`FITS_HEADER` → flattened `FITS Header.KEY` export-style keys → return `None`) with non-FITS metadata key stripping and SIP-presence CTYPE patching; and the full QSettings-based persistence of every control for next-launch recall.

> **Workflow**<br> **Open the Finder Chart dialog** on a plate-solved SASpro view, or launch the coord variant from an object-search dialog. **Pick a survey** — DSS2 color is a safe default; swap to narrowband NSNS if the field is nebular. **Pick a scale** — 2× / 4× / 8× the current doc's FOV. **Toggle overlays** — bright stars, deep-sky objects, compass, scale bar, grid, imaging-train FOV box. **Save PNG** or **Send to New Document** to open the finished chart as a brand-new SASpro view.

> The signature move is the **WCS-correct perspective warp** of your own data onto the published survey:
>
> ```math
> (x_{\mathrm{doc}}, y_{\mathrm{doc}}) \overset{\mathrm{WCS}_{\mathrm{doc}}}{\to} (\alpha, \delta) \overset{\mathrm{WCS}_{\mathrm{bg}}}{\to} (x_{\mathrm{bg}}, y_{\mathrm{bg}})
> ```
>
> Your doc's four corners are projected through its own WCS to sky coordinates, then those sky coordinates are projected through the background's WCS back to pixels in the finder chart. The four corner correspondences give the homography, OpenCV warps the whole doc into the background frame, and an alpha-blend composite shows your image at any requested opacity. The result: the published survey tile and your own data occupy the same arcseconds of sky at the same pixel resolution, so your target lands exactly where you shot it — useful for publication figures (“here's my image, here's where it sits in the DSS”), for cross-checking a plate solve against a known survey, or for annotating your field with catalogue objects you can navigate.

> **Contents**<br> [1. What it's for](#1-what-its-for)<br> [2. Two entry points](#2-two-entry-points)<br> [3. Survey selection](#3-survey-selection)<br> [4. Size / FOV](#4-size--fov)<br> [5. Output resolution](#5-output-resolution)<br> [6. Image opacity](#6-image-opacity)<br> [7. Bright-star labels](#7-bright-star-labels)<br> [8. Deep-sky overlay](#8-deep-sky-overlay)<br> [9. Compass and scale bar](#9-compass-and-scale-bar)<br> [10. Grid](#10-grid)<br> [11. Imaging-train FOV box](#11-imaging-train-fov-box)<br> [12. Save and send](#12-save-and-send)<br> [13. Technical details](#13-technical-details)<br> [13.1 WCS recovery](#131-wcs-recovery)<br> [13.2 Footprint and FOV estimation](#132-footprint-and-fov-estimation)<br> [13.3 HiPS fetch](#133-hips-fetch)<br> [13.4 NSNS narrowband path](#134-nsns-narrowband-path)<br> [13.5 Overfetch + square crop](#135-overfetch-and-square-crop)<br> [13.6 Three-tier cache](#136-three-tier-cache)<br> [13.7 Debounced render pipeline](#137-debounced-render-pipeline)<br> [13.8 Doc overlay perspective warp](#138-doc-overlay-perspective-warp)<br> [13.9 Deep-sky catalogue loader](#139-deep-sky-catalogue-loader)<br> [13.10 Catalogue code canonicalisation](#1310-catalogue-code-canonicalisation)<br> [13.11 Angular + magnitude filters](#1311-angular--magnitude-filters)<br> [13.12 Declutter algorithm](#1312-declutter-algorithm)<br> [13.13 In-bounds label placer](#1313-in-bounds-label-placer)<br> [13.14 DSO size circles](#1314-dso-size-circles)<br> [13.15 Bright-star overlay](#1315-bright-star-overlay)<br> [13.16 Compass construction](#1316-compass-construction)<br> [13.17 Scale bar](#1317-scale-bar)<br> [13.18 FOV box math](#1318-fov-box-math)<br> [14. Sky chart overlay](#14-sky-chart-overlay)<br> [15. Drawn chart style](#15-drawn-chart-style)

## 1. What it's for

Finder charts have three main uses in astrophotography:

- **Publication figures** — showing your image in context next to or on top of a well-known survey (DSS2) so viewers can locate the target in the sky.
- **Target annotation** — labelling the catalogue objects visible in your field, so the viewer knows what each thing is.
- **Pre-session planning / cross-checking** — verifying that a plate-solved field actually corresponds to what the catalogue says is there, or planning a composition from a known RA/Dec before any data has been captured.

SASpro's Finder Chart handles all three. It pulls a cutout of a published sky survey centred on your field, overlays your own image onto it with the correct WCS alignment, and annotates with bright-star names, deep-sky objects, compass direction, pixel scale, and (optionally) the FOV rectangle of your imaging train.

## 2. Two entry points

### From an open doc (FinderChartDialog)

Opens with the current SASpro view's WCS as the reference. The chart's centre is the view's centre pixel projected to sky; the chart's FOV is derived from the view's four corners. Scale is a multiple of the doc's own FOV: 2×, 4×, or 8×. The doc image is overlaid onto the background at user-configurable opacity.

### From RA/Dec (FinderChartFromCoordDialog)

Driven by a (name, RA, Dec) tuple instead of a doc. Used by SASpro's object-search workflows (WIMS) where the user is browsing a catalogue and wants to see what a candidate target looks like before loading any data. No doc overlay — just the survey background and overlays. FOV is picked from a dropdown of standard values (0.25° to 10°).

## 3. Survey selection

Dropdown with 13 published surveys plus 5 NSNS narrowband bands, grouped by wavelength:

| Group | Survey | Notes |
|---|---|---|
| Optical broadband | DSS2 (Color / Red / Blue / IR) | Second-generation Digitized Sky Survey from STScI, the universal all-sky baseline. Depth \~21 mag, native scale \~1.7′′/px. |
| Pan-STARRS DR1 (Color) | Northern sky, \~0.25′′/px native. Much deeper than DSS2 but limited to `δ > -30°`. |   |
| SDSS9 (Color Alt) | Sloan Digital Sky Survey, high-latitude strips. Great for galaxy work. |   |
| DESI Legacy DR10 (Color) | Dark Energy Spectroscopic Instrument imaging surveys. Very deep (\~24 mag), broad sky coverage. |   |
| Infrared | 2MASS (J) | Two Micron All-Sky Survey, J band (1.25 µm). Useful for dust-penetrating views. |
| 2MASS (H) | H band (1.65 µm). |   |
| Gaia | Gaia DR3 (Flux Color) | Not a classical image survey — a synthesised false-colour image from Gaia DR3 BP/RP flux ratios. Perfect for sanity-checking star fields. |
| NSNS narrowband | DR0.1 True Color (TC8) | SIMG's Northern-Sky Narrowband Survey. Visually arresting narrowband at modest resolution. |
| DR0.1 / DR0.2 Hα | Hydrogen-alpha emission — the shape of HII regions, SNRs, planetary nebula halos. |   |
| DR0.2 \[OIII\] | Doubly-ionised oxygen — planetary nebula bodies, hot stellar winds. |   |
| DR0.2 \[SII\] | Singly-ionised sulphur — shock fronts, SNR filaments. |   |

Changing the survey triggers an immediate refetch (not debounced) because every pixel of the chart changes.

## 4. Size / FOV

**Doc-driven dialog**: **Size** dropdown with three multipliers of the current doc's FOV — 2× (zoom in, context around the frame), 4× (default, generous surround), 8× (wide context).

**Coord dialog**: **FOV** dropdown with ten absolute values from 0.25° to 10°. Default 4°.

Changes trigger a refetch because the request to the HiPS service has to be redone at the new angular size.

## 5. Output resolution

**Output px** spinbox (300 to 2400, step 100, default 900): the pixel size of the finished chart. The HiPS service is asked for this many pixels on a side; your doc gets resampled through the perspective warp to match. Higher is sharper but slower to fetch and heavier to save. For saving at publication quality, 1800–2400 px is typical.

## 6. Image opacity

(Doc-driven dialog only.) Slider from 0% to 100%, default 35%. Controls how much of your own data is blended onto the background:

- **0%** — pure survey background. Useful when you want a plain reference finder chart with your field outlined.
- **35%** — your data gently layered onto the survey. Useful for “this is my shot, here's its context” style figures.
- **100%** — your data at full strength over the survey. The survey still shows outside your frame as context.

Slider movements debounce the render (no refetch) and are additionally gated on `sliderReleased` for the final high-quality render.

## 7. Bright-star labels

Check **Star names** to label every bright star in the chart's area. Two parameters:

- **Star ≤** magnitude limit (-2.0 to 8.0, default 5.0). Dimmer stars are not labelled.
- **Max** label count (5 to 200, default 30). After radius and magnitude filtering, the brightest-first list is capped at this count.

The source is SASpro's packaged bright-star table (same used by other SASpro tools). Labels are placed with a gold dot marker and the star's common name (Vega, Altair, Betelgeuse, …). Decluttering keeps nearby bright stars from stacking their labels on top of each other.

## 8. Deep-sky overlay

Check **Deep-sky** to annotate the catalogued objects in the field. Three parameters:

- **Catalogue** dropdown: “All (DSO)”, Messier, NGC, IC, Abell, SH2 (Sharpless 2), LBN (Lynds Bright Nebulae), LDN (Lynds Dark Nebulae), PN-G (Planetary Nebula Galactic).
- **Mag ≤** magnitude limit (-2.0 to 30.0, default 12.0).
- **Max** label count (5 to 300, default 30).

DSOs get a cyan square marker, a label, and — where the catalogue entry includes a size — a cyan outline circle at the object's major-axis diameter in sky arcminutes converted through the chart's pixel scale. The circle gives a visual sense of how big the object is in your field.

## 9. Compass and scale bar

Check **Compass** to draw N/E direction arrows in the bottom-right corner. The arrows are built from the actual background WCS by stepping a small sky offset and projecting it to pixels, so they correctly point to true north and east on the chart including any rotation or near-polar distortion.

Check **Scale bar** to draw a labelled scale bar in the bottom-left corner. The bar's physical length is chosen from the FOV (30′ / 20′ / 10′ / 5′), and the label shows that length plus the pixel scale as `arcsec/px`.

## 10. Grid

Check **Show grid** to overlay an RA/Dec grid using Astropy's `WCSAxes`. The grid uses the background's WCS so it draws correctly curved near the poles and projects straight along the equator; tick labels are RA and Dec in standard decimal format.

## 11. Imaging-train FOV box

Check **Show FOV box** to draw a labelled rectangle showing where a specific imaging train would frame the field. Five parameters:

- **Focal length (mm)** — your scope's focal length.
- **Pixel pitch (µm)** — your camera's pixel pitch.
- **Sensor (px W×H)** — your sensor's dimensions in pixels.
- **Rotation (°CW)** — the camera rotation measured clockwise from north. 0° = sensor's long axis along east-west.

As you adjust any parameter, a live FOV readout appears next to the controls showing the resulting width × height in arcminutes. The box itself updates on the chart on debounce (no network required). Useful for pre-session planning: dial in different scope/camera combinations and see which gives you the composition you want.

## 12. Save and send

### Save PNG…

Writes the current chart as a PNG at the full output resolution. The last-used directory is remembered across launches.

### Send to New Document (doc-driven dialog only)

Opens the chart as a brand-new SASpro view, complete with metadata recording how it was generated (survey, scale multiplier, grid state, output resolution, overlay opacity). Useful when you want to further process the chart (annotate manually, crop, export at a different size).

## 13. Technical details

*WCS recovery, HiPS fetch and cache, overlay warp, and the overlay-rendering pipeline in order.*

### 13.1 WCS recovery

SASpro's metadata model stores WCS information in several possible forms depending on how a doc was created, so the Finder Chart walks a four-tier fallback chain:

1. A prebuilt `astropy.wcs.WCS` object under `meta["wcs"]` (fastest path — the Plate Solver stores one here after a successful solve).
2. A nested `astropy.io.fits.Header` under `meta["original_header"]`, `meta["fits_header"]`, `meta["header"]`, `meta["FITS Header"]`, or `meta["FITS_HEADER"]`.
3. Flattened keys like `"FITS Header.CTYPE1" = "RA---TAN-SIP"` coming from CSV-exported metadata — SASpro rebuilds a `Header` from these by stripping the prefix.
4. Return `None` — the finder chart renders with no WCS, which falls back to a plain pixel grid and no catalogue overlays.

When a header is reconstructed, SASpro strips a set of non-FITS metadata keys that are sometimes stored alongside real cards (`FILE_PATH`, `FITS_HEADER`, `BIT_DEPTH`, `WCS_HEADER`, etc.) so the resulting `WCS()` construction doesn't blow up on invalid keywords. The `celestial` subspace of the WCS is used when the full WCS has extra axes (spectral, polarisation).

### 13.2 Footprint and FOV estimation

Given a WCS and image dimensions, the four corner pixels `(0.5, 0.5), (W-0.5, 0.5), (W-0.5, H-0.5), (0.5, H-0.5)` are projected to sky through `pixel_to_world`, giving a SkyCoord array of corners and the centre pixel. Angular separations across opposite edges give the width and height:

```math
\cos\sigma = \sin\delta_1 \sin\delta_2 + \cos\delta_1 \cos\delta_2 \cos(\alpha_1 - \alpha_2)
```

Width is the average of top-edge and bottom-edge separations; height is the average of left-edge and right-edge separations. The final FOV used for the fetch is `max(width, height) × scale_mult`, so a highly rectangular doc still gets a square cutout that covers its longer dimension at the chosen scale.

### 13.3 HiPS fetch

SASpro fetches survey cutouts from CDS's `hips2fits` HTTP service, which renders HiPS-format sky tiles into a flat FITS cutout at the requested projection, FOV, and resolution. The request URL encodes the HiPS catalogue identifier, the output dimensions, the FOV, the TAN projection, ICRS coordinate system, the centre RA/Dec, and `format=fits`. Response is a FITS file in bytes; SASpro opens it from memory with `astropy.io.fits.open(BytesIO(data))`, extracts the first HDU's data and header, and builds a WCS from the header.

Data normalisation: NaN/inf scrubbed, converted to RGB (grey → grey×3, channel-first → channel-last if needed), percentile-stretched to 1st/99.5th percentile and clipped to `[0, 1]` float32. The stretch is appropriate for display; the normalised data is held as `float01` for every subsequent cache and overlay operation.

### 13.4 NSNS narrowband path

The Northern-Sky Narrowband Survey (NSNS) tiles live at `simg.de/nebulae3/...`, not at CDS. CDS's `hips2fits` service accepts an arbitrary HiPS base URL as the `hips` parameter, so SASpro routes NSNS fetches by handing hips2fits the `simg.de` URL directly. The internal survey ID uses an `SIMG/` prefix (`SIMG/simg.de/P/NSNS/DR0_1/tc8`, etc.) that the dispatcher detects, strips, and maps to the corresponding `http://www.simg.de/nebulae3/dr0_1/tc8` URL for the hips2fits call. From hips2fits' perspective it's a normal remote HiPS source; from the user's perspective they just picked “NSNS DR0.2 (Hα)” from the survey dropdown and SASpro figured out the plumbing.

### 13.5 Overfetch and square crop

A square cutout at exactly the requested FOV would leave the chart's corners unmapped once overlays apply any rotation or when the doc's footprint is rotated against the HiPS tile grid. SASpro overfetches at a factor of `√2` plus a 2% safety margin:

```math
s_{\mathrm{over}} = \sqrt{2} \cdot 1.02 \approx 1.44
```

and scales both the FOV and the pixel count by this amount:

```math
\mathrm{FOV}_{\mathrm{fetch}} = s_{\mathrm{over}} \cdot \mathrm{FOV}_{\mathrm{out}},\;\; N_{\mathrm{fetch}} = \lceil s_{\mathrm{over}} \cdot N_{\mathrm{out}} \rceil
```

which preserves the pixel scale (arcsec/pixel) across the overfetch. Then centre-crops back to the requested output size, with the WCS adjusted by the crop origin:

```math
\mathrm{CRPIX}' = \mathrm{CRPIX} - (x_0,\; y_0)
```

— a plain pixel offset, since the `CRPIX` axis convention matches between FITS and the Python array slice. The crop happens on the cached full-resolution raster, so overlays that redraw don't trigger a refetch.

### 13.6 Three-tier cache

Three independent caches, each keyed on exactly the parameters that invalidate it:

| Cache | Holds | Key | Invalidated by |
|---|---|---|---|
| HiPS raster | The fetched (and crop-corrected) background image + WCS + error string | survey, output px, centre RA/Dec, fetch FOV | Survey change, resolution change, FOV change, re-centre |
| Base raster | The composed `uint8` RGB array that goes into matplotlib's `imshow` — either plain background or background + warped doc overlay | HiPS cache key + opacity + doc identity | Any of the above, plus overlay opacity change or doc swap |
| Doc geometry | Doc's WCS, four sky corners, centre, FOV | Image shape, WCS object id, size multiplier | Doc change, size multiplier change |

Why three tiers: a user adjusting the deep-sky magnitude slider should not retrigger an HTTP fetch and a perspective warp of their image — both expensive. The matplotlib layer (markers, labels, compass, scale bar, grid) is cheap. Separating those costs lets interactive adjustments stay snappy. Changing a different parameter down the dependency chain invalidates everything above it; the three-tier structure means the right invariant level is kept whatever the change.

### 13.7 Debounced render pipeline

Each UI control is routed to one of two paths:

- **Fetch-trigger** — survey, size/FOV, output pixels. Immediate render with `force_refetch=True`, which invalidates the HiPS and base-raster caches.
- **Render-trigger** — grid, star names, deep-sky, compass, scale bar, FOV box, opacity. Scheduled on a 150 ms single-shot `QTimer`, no refetch. Multiple events inside the debounce window coalesce into a single re-render.

Opacity is a special case: the slider sends many `valueChanged` events during a drag, so SASpro additionally hooks `sliderReleased` for the final clean render once the user settles. Status label updates immediately on any debounced trigger so the user sees “Rendering…” feedback even before the timer fires.

### 13.8 Doc overlay perspective warp

When the user wants their data visible on the chart, SASpro overlays it by projecting the doc through its own WCS to sky coordinates, then through the background WCS back to pixels. The four corner pixels of the doc are the source points; their projection to the background's pixel grid gives the destination points. OpenCV's `getPerspectiveTransform` builds a 3×3 homography:

```math
\mathbf{H} \cdot \mathbf{p}_{\mathrm{src}} = \mathbf{p}_{\mathrm{dst}}
```

that maps every doc pixel to a background pixel, and `warpPerspective` renders the warped doc into the background's shape. Alpha blend using a content-presence mask:

```math
I_{\mathrm{out}} = (1 - \alpha \cdot M) \cdot I_{\mathrm{bg}} + \alpha \cdot M \cdot I_{\mathrm{doc,warped}}
```

where `M` is 1 where the warped doc has content and 0 elsewhere (so no artefact in the uncovered regions, and the alpha gives the opacity in the covered ones).

Why a homography and not a simple affine: the two WCS projections introduce a nonlinear plate-scale variation across the doc's footprint if either is far from the tangent point. The homography captures the first-order perspective distortion, which is what WCS projections look like locally over a few-degree FOV.

### 13.9 Deep-sky catalogue loader

SASpro ships a single `celestial_catalog.csv` that merges Messier, NGC, IC, Abell, Sharpless 2, LBN, LDN, and PN-G objects into one table with a `Catalog` column identifying each row's source. The loader opens the file with a decoding ladder — `latin-1` → `utf-8-sig` → `utf-8` → `cp1252` — so it works whether the file was saved from Excel on Windows, Numbers on Mac, or exported by a Python script. BOM-tolerant column lookup walks `"Name"`, `"NAME"`, and the UTF-8 BOM-prefixed `"\ufeffName"` for every expected field, so a BOM at the start of the first column doesn't lose that column.

Parsed fields per row: name, RA/Dec (degrees), magnitude (optional), Info / Diameter (optional, often contains size like “6.0x4.0” arcmin), Type / LongType (optional), Catalog (source), and a canonical catalogue code (see next section).

### 13.10 Catalogue code canonicalisation

Users (and catalogue sources) spell catalogue codes inconsistently:

| Catalogue | Variants seen in the wild | Canonical |
|---|---|---|
| Sharpless 2 | `SH2-`, `SH2 `, `SH-2`, `SH 2`, `SH_2`, `SHARPLESS` | `SH2` |
| Planetary Nebula Galactic | `PNG`, `PN-G`, `PN G`, `PN_G` | `PN-G` |

SASpro's `_canon_catalog_code` looks at both the `Catalog` column and the object's `Name` prefix and reduces every variant to the canonical form. The user's UI filter (dropdown with the clean canonical names) matches against this canonical code, so a mixed-source catalogue CSV filters correctly without hand-cleaning the data. Other catalogues (NGC, IC, M, Abell, LBN, LDN) are already consistent in their standard spelling and pass through unchanged.

### 13.11 Angular + magnitude filters

For every DSO (and bright star) in the catalogue:

1. **Fast cull**: skip if the declination differs from the chart centre by more than `radius + 2°` — a cheap pre-filter that avoids computing full angular separations for most objects.
2. **Angular separation**: compute `σ(obj, centre)` and keep if:

```math
\sigma(\mathrm{obj},\; \mathrm{centre}) \leq 0.75 \cdot \mathrm{FOV}
```

The 0.75 factor restricts labels to the inner three-quarters of the chart radius, since labels near the exact edge would clip against the chart boundary.

3\. **Magnitude cut**:

```math
m \leq m_{\max} \;\;\Rightarrow\;\; \mathrm{keep}
```

Objects with no magnitude in the catalogue get a sentinel score of 99 so they sort to the end and are kept only if the user's label cap allows.

4\. **Sort by brightness** and keep the top `4 × max_labels` — a bit extra over the user's cap, so the declutter step has candidates to pick from in dense regions.

### 13.12 Declutter algorithm

After brightness-sort, each candidate's chart-pixel position is reduced to a grid cell:

```math
\mathrm{cell}(x, y) = \left( \lfloor x / c \rfloor,\; \lfloor y / c \rfloor \right),\;\; \mathrm{keep\ first\ per\ cell}
```

with `c = 34` px for DSOs, `c = 28` px for stars. First object in each cell wins (which is the brightest, since the list was pre-sorted). This stops two bright nearby objects from stacking their labels on top of each other — the brighter one keeps the real estate, the dimmer one gets dropped. Simple, deterministic, no optimisation loop.

The grid-cell approach is deliberately coarser than labels can get. In an open star cluster with a dozen 4th-magnitude stars inside a 100-pixel region, labels would otherwise form an unreadable pile; the grid gives one label per 28-px cell maximum, which comes out at a readable spacing on a 900–2400 px chart.

### 13.13 In-bounds label placer

Even post-declutter, a label near the chart boundary can overflow because labels are drawn at a pixel offset from the marker and the text itself has width. SASpro's `_place_label_inside`:

1. Places the label at the default offset (6 px right, 4 px up from the marker).
2. Measures its bounding box in display coordinates via `get_window_extent(renderer)`.
3. Computes the shift needed on each axis to pull the box inside the chart with a 4-pixel padding margin.
4. Applies the shift.
5. Re-measures to confirm the result is inside.
6. If step 5 still shows the label outside the chart (long label that can't fit after a shift), **removes the label entirely** rather than letting it clip at the edge.

The renderer is obtained from a `fig.canvas.draw()` call that happens once per chart render, before any label is drawn. Running this check per-label on hundreds of labels is fast because the renderer is already warm.

### 13.14 DSO size circles

When the catalogue entry has an Info field with a size string like `"6.0x4.0"` or `"90x40"`, SASpro parses it as arcminute dimensions with a regex, takes the major axis as the honest diameter (since no PA information is available), converts to pixels at the chart's scale:

```math
d_{\mathrm{px}} = \frac{d_{\mathrm{arcmin}} \cdot 60}{s}
```

and draws a cyan outline circle at that radius centred on the object. The 60-factor converts arcminutes to arcseconds so it divides by `s` in arcsec/pixel. Circles under 4 px diameter are not drawn (would just look like a marker). The outline colour is a dark cyan (`#5145ff`) that's visible on bright and dark backgrounds alike.

### 13.15 Bright-star overlay

The bright-star table is SASpro's shared `BRIGHT_STARS` list (\~200 named stars with proper names, RA, Dec, V-magnitude). Same filter pipeline as DSOs: declination fast-cull, angular separation gate at 0.75×FOV, magnitude cut, sort by V-magnitude, cap at `max_labels`, declutter at 28-px cells, in-bounds label placement. Marker is a small amber dot (`#ffb000`) with the star name in the same amber.

Default magnitude limit 5.0: catches the eye-visible stars for naked-eye-scale charts and all the named bright stars (Vega, Deneb, Altair, Betelgeuse…). For wider-field charts with less busy backgrounds, raising to 6.0 or 7.0 catches more secondary stars.

### 13.16 Compass construction

The N/E arrows are built from the background WCS by stepping a small sky offset from the chart centre in two directions and projecting both to pixels:

1. Pick a step size: `step = max(0.01, min(0.15, FOV × 0.08))` degrees. Scales with the chart's FOV so the compass arrows always have a visible length regardless of zoom.
2. North endpoint: chart centre + step in Dec.
3. East endpoint: chart centre + `step / cos(dec)` in RA. The `cos(dec)` compensation makes it a real arc-length step on the sky at the current declination (so East looks east regardless of latitude).
4. Project the centre and both endpoints through the background WCS to chart pixels.
5. Normalise each vector to a fixed length (9% of chart width) and draw as arrow annotations.

```math
\hat{\mathbf{v}}_N = \frac{\mathbf{v}_N}{\|\mathbf{v}_N\|},\;\; \hat{\mathbf{v}}_E = \frac{\mathbf{v}_E}{\|\mathbf{v}_E\|}
```

Why not just “up and right”: the chart's pixel axes don't always align with sky North and East — a HiPS cutout can land rotated, and your doc's axes don't match the HiPS cutout either. Deriving the compass from the actual WCS projection guarantees correctness at any orientation.

### 13.17 Scale bar

Four-tier bar length based on fetch FOV:

| FOV ≥ | Bar length |
|---|---|
| 4° (240′) | 30′ |
| 2° (120′) | 20′ |
| 1° (60′) | 10′ |
| &lt; 1° | 5′ |

Bar length in pixels is `bar_arcmin × 60 / s` where `s` is the pixel scale derived from `proj_plane_pixel_scales` (median of the two axis scales, in degrees per pixel, converted to arcsec):

```math
s = \sqrt{\left| \det \mathrm{CD} \right|} \cdot 3600 \;\; [\mathrm{arcsec/pix}]
```

Drawn as a white horizontal line with end ticks and a label showing the bar's length in arcminutes plus the pixel scale in arcsec/pixel. Example: `"30′ (1.69′′/px)"` on a 4° DSS2 chart.

### 13.18 FOV box math

The imaging-train FOV rectangle is specified by focal length `f` (mm), pixel pitch `p` (µm), sensor dimensions `N_W × N_H` (pixels), and rotation `φ` (degrees clockwise from north). Angular half-sizes per axis:

```math
\frac{\theta_W}{2} = \arctan\!\left( \frac{p \cdot N_W}{2 \cdot f} \right) \;\; [\mathrm{deg}]
```

(same for height; the `pitch × N` gives sensor dimension in micrometres which divided by `2f` is the half-angle tangent). The four corners in East-North offset space are `(±θ_W/2, ±θ_H/2)`, then rotated clockwise about the field centre by `φ`:

```math
\mathbf{d}'_r = (d_E \cos\phi - d_N \sin\phi,\;\; d_E \sin\phi + d_N \cos\phi)
```

and converted to RA/Dec by compensating RA for the local cosine of declination (so East offset is a real arc-length step):

```math
\alpha_c = \alpha_0 - \frac{d_E'}{\cos\delta_0},\quad \delta_c = \delta_0 + d_N'
```

The minus sign on `d_E` is because +East is -RA in standard conventions. Each corner's RA/Dec is then projected through the background WCS to chart pixels, the four pixel points are connected and closed as a polygon, and the diagonal centre gets a text label showing `width′ × height′` arcminutes.

The `cos(δ)` compensation matters near the celestial poles. Without it, a 30′ East offset at Dec 80° would be plotted as a 30′ shift in RA, which is actually only \~5.2′ of arc at that declination; the FOV box would appear squashed. With compensation the box lands correctly at any declination.

## 14. Sky chart overlay

Check **Sky chart overlay** to draw an annotated star-chart layer over the survey image: constellation lines, borders and names; deep-sky objects drawn to scale as ellipses at their catalogued position angle (Messier, NGC, IC, the OpenNGC addendum, Sharpless, LBN, LDN, Abell and planetary nebulae); star names, Bayer letters and Flamsteed numbers; and, if you want them, the ecliptic, the galactic equator, and variable- and double-star marks. **Layers…** picks which of these are drawn.

The photograph already shows the stars, the nebulae and the Milky Way, so the overlay labels them and never paints over them: no star discs, no nebula fills, no background. Labels are placed so they don't collide, with a dark halo so they read against the sky.

The layer is drawn on the survey cutout's own WCS, so it lines up with the photograph pixel for pixel, and it is cached: toggling the compass, scale bar or grid does not redraw it.

The same layers can be drawn on any plate-solved image view, with the RA/Dec grid, when the view's WCS button is on. Pick them in **Settings → WCS + Chart Overlay → Layers…**, the same layer list, plus the faintest deep-sky object, the label size and the line weight. The image views keep their own choice, separate from Finder Chart's.

## 15. Drawn chart style

Switch **Style** from *Survey image* to *Drawn chart* for a full vector star chart instead of a photograph, in the style of a printed atlas page. It opens centred on the same target: on your image's centre, field, rotation and outline when Finder Chart was opened from a plate-solved image, or on the object's coordinates when it was opened from an object search.

- **Layers**: the Milky Way (integrated Gaia DR3 starlight), emission and dark nebulae traced from all-sky Hα and dust maps, nebula outlines, the grid, constellations, the deep-sky catalogues, bright stars with B−V colours and halos, fainter stars from your local Gaia DR3 library, star names, Bayer/Flamsteed labels, and variable and double stars. Each layer has its own marker (M) and label (L) switch.
- **Chart** tab: centre (or search by name: M 42, NGC 7000, Sh2-155, Vega, Lyra…), field of view, five azimuthal projections, rotation and mirroring, page size, title, and **From image…** to frame the chart on any open plate-solved image (or drag a plate-solved image's ⧉ tab onto that button).
- **Contents** tab: star and deep-sky magnitude limits (automatic by default; when framed on an image, the limit is measured from the stars actually detected in it), star density, sizes, halos and colours.
- **Rendering** tab: colours, fonts, black-and-white mode, label options and leader lines, and the style of each deep-sky symbol.
- **Output** tab: SVG and PDF (vector), PNG, or a new SASpro image with an exact astrometric solution attached. **Create Outputs** writes the ones selected.

Star colours for Gaia stars come from the local Gaia XP spectra when that library is installed; otherwise they are fetched once per patch of sky from the ESA Gaia archive and cached, which you can turn off in the Contents tab.

> **Credits.** The **finder-chart orchestration, overlay system, and UI** are new work by **Franklin Marek** for SetiAstro Suite Pro. SASpro-exclusive content: the multi-survey HiPS dispatcher with the canonical label → HiPS-ID map; the NSNS-via-simg.de routing through hips2fits with a non-CDS URL; the overfetch-and-crop strategy at `√2 · 1.02`; the three-tier cache (HiPS raster, base raster with doc overlay, doc geometry) with per-tier invalidation; the debounced render pipeline distinguishing fetch-triggers from render-triggers; the WCS-correct doc overlay via `cv2.getPerspectiveTransform` on the four corner correspondences and alpha blend on the warped-content mask; the deep-sky catalogue loader with the multi-encoding fallback chain and BOM-tolerant column lookup; the catalogue code canonicalisation that collapses Sharpless-2 and PN-G variants; the grid-cell declutter algorithm; the in-bounds label placer with `get_window_extent`-based bbox measurement and automatic drop on failed shift; the DSO size-circle renderer parsing the Info field with the arcminute-dimension regex; the WCS-correct N/E compass construction via sky-step projection and the `cos(δ)`-compensated East step; the four-tier FOV-dependent scale bar; the imaging-train FOV box with `atan(pitch · N / (2 · f))` per-axis angular half-sizes, CW rotation, and `cos(δ)`-compensated East offset conversion to RA/Dec; the live FOV readout; the four-tier WCS recovery chain with non-FITS metadata key stripping and SIP-presence CTYPE patching; and the QSettings-based persistence of every control. <br><br> **The HiPS survey tiles themselves are external data** provided by their respective survey projects and served through **CDS's hips2fits HTTP API** at `alasky.cds.unistra.fr` (Boch et al. 2020, Astronomical Data Analysis Software and Systems XXIX). The HiPS format itself is **Fernique et al. (2015, A&A 578:A114)**. Survey credits: **DSS2** is the Second-Generation Digitized Sky Survey (POSS-II/UKST plates digitised by STScI); **Pan-STARRS DR1** is **Chambers et al. (2016, arXiv:1612.05560)**; **SDSS DR9** is **Ahn et al. (2012, ApJS 203:21)**; **DESI Legacy Imaging Surveys DR10** is **Dey et al. (2019, AJ 157:168)**; **2MASS** is **Skrutskie et al. (2006, AJ 131:1163)**; **Gaia DR3** is **Gaia Collaboration (2023, A&A 674:A1)**; **NSNS** (Northern-Sky Narrowband Survey) is published by [simg.de](http://www.simg.de). <br><br> **Deep-sky catalogues**: **Messier** catalogue (Charles Messier, 1781); **NGC/IC** (**Dreyer 1888, MemRAS 49:1** and subsequent Index Catalogue supplements of 1895 and 1908); **Abell** (**Abell 1958, ApJS 3:211**, originally a cluster catalogue; the planetary-nebula entries used here come from the companion **Abell 1966, ApJ 144:259**); **Sharpless 2** (**Sharpless 1959, ApJS 4:257**); **Lynds Bright Nebulae** (**Lynds 1965, ApJS 12:163**); **Lynds Dark Nebulae** (**Lynds 1962, ApJS 7:1**); **PN-G** designations follow the **Strasbourg-ESO Catalogue of Galactic Planetary Nebulae** (Acker et al. 1992). <br><br> **Sky chart engine** (overlay and drawn chart): based on the **Sky Chart Generator** by **Jean d'Hooghvorst**, contributed to SASpro. Its data: **HYG Database v4.1** (David Nash, CC BY-SA 4.0); **OpenNGC** and its nebula outlines (Mattia Verga, CC BY-SA 4.0); **d3-celestial** constellations and Milky Way (Olaf Frohn, BSD-3); **Stellarium** *modern\_st* constellation figures (GPL-2.0-or-later); the **Washington Double Star Catalog** (USNO); the **Finkbeiner (2003, ApJS 146:407)** Hα and **Schlegel, Finkbeiner & Davis (1998, ApJ 500:525)** dust maps via NASA LAMBDA; and Milky Way starlight integrated from **Gaia DR3** (ESA/Gaia/DPAC). <br><br> Libraries: **Astropy** provides WCS construction (`astropy.wcs.WCS`, `celestial` subspace), coordinates (`SkyCoord`, degree units, angular separations), pixel-scale derivation (`astropy.wcs.utils.proj_plane_pixel_scales`), FITS I/O (`astropy.io.fits`), and the `WCSAxes` matplotlib projection used for the RA/Dec grid. **astroquery**'s `hips2fits` module is used as a fallback path for CDS surveys. **OpenCV** (`cv2`) provides the perspective transform estimation and warping for the doc overlay. **Matplotlib** handles rendering, including the Agg backend for off-screen draw and `patheffects.Stroke` for the dark text outlines that make labels readable on any background. **NumPy** provides array operations throughout. **PyQt6** provides the dialog UI, `QTimer`-based debouncing, and `QSettings` persistence.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
