Science-grade optical diagnostics for your telescope and sensor — grid-mosaic star inspection, physical FWHM² tilt paraboloid, focal-plane heatmaps, SIP distortion grid.

> **Diagnostic tooling with a thesis.** Image Peeker exists to answer four specific questions about your optical train with the same frame you took last night: *are my corners sharp* (grid mosaic), *is my sensor tilted* (physical paraboloid FWHM² fit), *is my focal plane flat* (per-position FWHM / ellipticity / orientation heatmaps), and *is my field well-corrected* (SIP astrometric distortion grid with per-star residual histogram). Each analysis trades the usual guessing for a measured, defensible number — tilt reported in µm, FWHM in µm, distortion in arcseconds — so you can tell whether that soft corner is a tilted sensor, a decentred corrector, poor seeing, or just a bad sub. Original work by **Franklin Marek** for SetiAstro Suite Pro, with substantial recent upgrades to the tilt model (see §8.2).

## 1. Overview

Image Peeker opens on the active document and shows a **grid-mosaic preview**: it samples a *grid × grid* array of equally-spaced panels across the full frame and tiles them in the preview with a configurable separation gap. This single view lets you look at corners, edges, and center at full native resolution without panning around a multi-megapixel frame — the fastest way to spot asymmetric star elongation that signals tilt or decentring.

From the top of the preview you can run one of three analyses (described in §4-§6), each of which pops a dedicated results dialog without closing the Peeker. Below the preview, a parameters panel controls both the mosaic layout and the physical constants (pixel size, focal length, aperture) that the analyses need in order to report real-world numbers.

## 2. The grid-mosaic preview

The preview tiles a square grid of equally-spaced panels pulled from across the frame. Three controls shape it:

- **Grid size** — how many panels per side, from 2×2 up to 10×10. For most focus/tilt checks, 3×3 is the sweet spot: center plus eight edges and corners.
- **Panel size** — pixel width of each tile (32-512). A 256 px panel at an arcsecond-per-pixel scale gives you \~4 arcminutes of sky per tile, enough to show a handful of stars in each corner.
- **Separation** — the gutter (0-50 px) between tiles. A visible gutter makes it immediately obvious which stars live in which tile.

> **Preview controls.** <br>**Left-click drag** — pan the mosaic inside the scroll area. <br>**Zoom slider** — continuous zoom (1-400%). <br>**Zoom In / Zoom Out** — step zoom. <br>**Fit to Preview** — reset to fit the viewport. <br>**AutoStretch** — display-only stretch so faint stars are visible; never affects measurements.

The AutoStretch button operates on the stored high-bit-depth source (not on the 8-bit display buffer), so when you toggle it on you see a correctly-stretched preview of the full linear data range, not a stretch of an already-quantized version. The underlying measurement path for the analyses runs on the linear float32 image regardless of the stretch state.

### Star statistics on each panel

With **Show star statistics** ticked (the default), every panel carries three numbers measured from the stars inside it:

- **FWHM**, large: the median star size, in arcseconds (in pixels if the image scale is unknown).
- **Stars**: how many stars were found in the panel, saturated ones included. Hot pixels and cosmic rays are not counted.
- **ecc**: the eccentricity of the panel's typical star, 0 for round. It appears once a panel has at least three stars resolved enough to have a shape.

On a 3×3 grid the panels are tagged TL, T, TR, L, C, R, BL, B, BR. On larger grids only the corners, edge midpoints and centre get tags. When the grid has a centre panel it is outlined. The line under the mosaic compares centre and corners, for example *FWHM: centre 3.36″ · corners 4.27″–4.65″, worst TL (+38% vs centre)*. Field curvature lifts all four corners together; tilt lifts one side more than the other.

A panel with fewer than three measurable stars shows — instead of an FWHM. At long focal lengths in narrowband a 256 px panel can hold only a handful of stars; raise the **Panel size**.

> **Why these numbers can differ from other tools.** The FWHM is the size of the best-fitting Gaussian, so it does not depend on how bright a star is. Most star-moment tools read faint stars small and bright stars large. Here that spread would make a panel that happened to catch a bright star look worse, for no optical reason. The eccentricity is the shape of the panel's *average* star, not the median of each star's own eccentricity. Noise alone makes a faint round star read 0.2–0.35. That noise points every which way and cancels in the average shape, while a real elongation survives. So round stars read lower here than in per-star tools, and a high value means a real elongation.

Measuring runs in the background after you change the grid, panel size or image. Separation, zoom and AutoStretch only redraw. Statistics are measured on the image's own pixels, never on the stretched display.

## 3. Setting your physical constants

Three values let the analyses report real-world units. When the image header records them, Image Peeker fills them in from the image: pixel size from `XPIXSZ`, focal length from `FOCALLEN`, and aperture from `APTDIA` (or `FOCALLEN` ÷ `FOCRATIO`, which N.I.N.A. writes). A line under the fields says which came from the image. Hover a field for its header keyword. Anything the header does not have keeps the value you entered last time. Values that came from an image are not remembered as yours; only values you type are.

`XPIXSZ` is used exactly as written. Capture software writes it already binned: SGP writes 4.63 µm with `XBINNING=2` on the 2.315 µm ASI294MM. PixInsight and SASpro also scale it when they drizzle or resample, so it is the size of one pixel of the image in front of you.

**Image scale** shows the arcseconds per pixel used for the FWHM labels. A plate solve (WCS) is used when the image has one, because it is measured, not assumed. Otherwise it is 206.265 × pixel size ÷ focal length. If the image is solved and the two disagree by more than 5%, a warning appears under the scale. The usual cause is a drizzled or resampled image whose header still describes the camera, and then the µm figures in Tilt and Focal Plane Analysis would be off by the same factor.

- **Pixel size (µm)** — your sensor's pixel pitch. Needed for FWHM in µm, tilt magnitudes in µm, and distortion in arcseconds when WCS is absent.
- **Focal length (mm)** — your telescope's focal length. Combined with aperture, this gives the f-number N for the tilt paraboloid model.
- **Aperture (mm)** — your telescope's clear aperture. Needed only for the tilt model (which uses N = f/D).

> **These matter.** The tilt analysis uses the f-number directly in the paraboloid blur equation. If you have the wrong focal length or aperture here, you'll get the right *pattern* of tilt (which corners are high vs low) but the wrong *magnitude* (how many µm). Common pitfall: a focal reducer changes the effective focal length; punch in the reduced value, not the native OTA.

## 4. Analysis — Focal Plane

Pick **Focal Plane Analysis** from the Analysis dropdown and press **Analyze**. The analysis runs on a background thread (the status line reports progress) and produces **three heatmap windows** covering the whole frame:

- **FWHM Heatmap (µm)** — fitted FWHM surface across the frame, in physical microns. Uniform = flat and well-corrected; a bowl or saddle shape reveals field curvature or tilt.
- **Ellipticity Map (1 − b/a)** — fitted star-shape surface. Zero means circular stars; higher values mean elongated. Radial elongation increasing toward corners points at coma or field curvature; one-directional elongation points at tilt or guiding error.
- **Orientation Map** — fitted direction of star elongation (hue). Uniform orientation means an elongation that's the same everywhere (guiding, periodic error); a radial pattern that rotates around the center points at coma or decentring.

Each window shows the heatmap under a colormap (viridis for FWHM, magma for ellipticity, hsv for orientation) with a vertical colorbar and a span readout showing the real min and max values on the frame. All three windows persist until you close them, so you can tile them for side-by-side inspection.

> **Reading the three maps together.** A flat telescope at good focus with no tilt and good seeing looks like: FWHM uniform at your seeing-limited value (2-4 µm at typical scales), ellipticity near zero, orientation random. A perfectly-collimated but curved field: FWHM bowl-shaped (minimum at center, highest at corners), ellipticity rising toward corners with radial direction. Pure tilt: FWHM ridge across the frame (one diagonal sharp, the other soft), ellipticity oriented along the tilt axis. Coma: FWHM rising toward one direction more than the others, orientation rotating around a decentered point.

## 5. Analysis — Tilt

Pick **Tilt Analysis** and press **Analyze**. The tool fits a physical defocus model to the per-star FWHM across the frame and pops a results dialog showing the fitted sensor plane with:

- The **signed defocus plane** as a color-ramped heatmap over the image.
- **Corner Δ µm table** — defocus at each corner relative to the frame center, in microns.
- **Tilt span** — the peak-to-peak corner difference, which is the single number you'd report as "my tilt is X µm."
- **Fit diagnostics** — baseline FWHM (seeing + optics floor), star count used, f-number assumed, and RMS residual of the FWHM² fit.

If the paraboloid model turns out ill-conditioned on your frame (not enough stars, or the fit's quadratic coefficients come out negative, which is physically impossible for a real paraboloid), the dialog falls back to a linear FWHM-vs-position plane fit and tells you clearly in an orange note: "paraboloid model is ill-conditioned, showing linear fallback, consider a longer sub." You still get a tilt estimate; it's just less reliable than the paraboloid version.

> **The sign of tilt is intrinsically ambiguous from one image.** A sensor tilted so that the top-left corner is high (closer to the objective) produces exactly the same blur pattern as one tilted so the top-left corner is low — because defocus blur depends only on *magnitude* of out-of-focus distance, not its sign. The dialog reports consistent corner magnitudes and a signed plane, but there's a global sign flip that can't be resolved from one frame. If you need to know which direction to shim, take a through-focus sequence (two or three frames at different focuser positions) and compare the blur patterns.

## 6. Analysis — Astrometric Distortion

Pick **Astrometric Distortion Analysis** and press **Analyze**. This analysis has three stages:

1. **Plate-solve** — if the image doesn't already have a WCS header, the tool runs ASTAP first and falls back to Astrometry.net if ASTAP fails. The resulting header (with SIP distortion terms) is stored back onto the document.
2. **Verify SIP terms exist** — if the solve succeeded but produced a WCS without A\_i\_j / B\_i\_j SIP coefficients, you get a dialog asking you to re-solve with distortion fitting enabled in ASTAP. A plain WCS without SIP tells you nothing about optical distortion.
3. **Open the Distortion Grid dialog** — a visualization with:
   - **Warped grid overlay** — a straight 10×10 grid of lines is warped by the SIP solution with a user-adjustable amplification slider (0-200×). At 1× the deformation would be invisible on most well-corrected optics; 20-60× is a readable default.
   - **Per-intersection labels** — each grid node shows the true (un-amplified) residual in arcseconds. The label position tracks the warped node position so you can see which grid line matches which number.
   - **Residual histogram** — distribution of per-star distortion in arcseconds across the top 1000 brightest well-shaped stars.
   - **Unwarp This Image button** — opens the Unwarp dialog, which resamples the image onto a distortion-free grid using this SIP solution.

> **What distortion looks like.** A pincushion pattern (grid bulges inward at corners) is the signature of positive distortion, common in short-focal refractors without a dedicated corrector. Barrel distortion (grid bulges outward) is less common but appears in some reducers. Asymmetric patterns point at tilt or decentre on top of the distortion. Residuals under 0.5 arcsec per corner on a modern well-corrected imaging train are typical; several arcseconds point at an uncorrected system and will cost you star shape in stacks.

## 7. Workflow recipes

> **Fast focus / tilt check on a single sub.** Load the sub, open Image Peeker, set grid 3×3 and panel 256. Toggle AutoStretch on if the sub is dark. Scan the nine tiles: are stars round in all nine, or elongated in some? If every corner shows the same elongation direction, suspect guiding or periodic error (not optics). If corners elongate radially outward, suspect field curvature. If one diagonal is sharp and the other soft, run the Tilt analysis.

> **Diagnosing a tilt problem.** After a 3×3 grid mosaic suggests tilt, run Tilt Analysis. Record the corner Δ µm values and the peak-to-peak span. A clean train usually shows &lt; 20 µm peak-to-peak at typical imaging scales; 50 µm starts to visibly cost star shape; 100 µm or more needs mechanical correction (shim the sensor, re-tension the focuser, check the connection between corrector and OTA). After each adjustment, re-image and re-run Tilt Analysis to confirm you're trending the right direction. Remember the sign ambiguity: your first shim might go the wrong way, so swap sides on the second iteration if the magnitude didn't improve.

> **Confirming a correction fix.** After installing a corrector/reducer/field flattener, image a star-rich field (a globular cluster or an open cluster works well), run Focal Plane Analysis, and inspect the FWHM and ellipticity maps. A properly-matched corrector produces uniformly-coloured heatmaps with no obvious radial trend. Edge-rising FWHM or ellipticity means the corrector-to-sensor distance is off (back-focus) — adjust spacers and repeat.

> **Measuring real distortion for stacking.** If stars at the corners of a stack look like streaks or doubles, the stack is suffering from distortion the registration couldn't match. Run Astrometric Distortion Analysis on a representative sub, confirm non-trivial residuals (several arcseconds), and use the Unwarp button to produce a distortion-free version of the full stack. Stack again from the unwarped subs for clean corner stars.

> **Seeing-limited vs optics-limited diagnosis.** On the same frame, run Focal Plane Analysis. If the FWHM map is uniform across the frame but sits at 4+ µm at a typical scale, your seeing is the limit — chasing optics will not help. If the center FWHM is low (seeing-limited) but corners climb sharply, your optics are the limit. The tilt baseline FWHM₀ from the Tilt dialog is the clean separation of these two: it's the FWHM you would have had if the sensor were perfectly placed, i.e. seeing + residual OTA aberration.

## 8. Technical details

*The math and algorithm choices behind every number the tool reports.*

### 8.1 Star detection and the descending-sigma waterfall

Every analysis starts with a star catalog. The tool runs SEP's background estimator once (that's the expensive step) and then re-extracts with progressively lower sigma thresholds — **100 → 50 → 25 → 12 → 6 → 3** — stopping as soon as the quality-filtered catalog has at least 1000 well-shaped stars.

The quality filter is strict: a detection is kept only if (a) SEP's blend/truncation/saturation flag is zero, (b) the pixel count is above a minimum, and (c) the shape ellipse is well-formed with major axis a > 0, minor axis b > 0, and b ≤ a. The surviving catalog is used across all surface fits so one SEP call powers the whole analysis.

The waterfall idea is a performance choice. On a rich field, SEP at 3σ can produce 30,000+ detections, most of which fail the shape quality filter anyway (they're noise, hot pixels, or faint stars whose ellipse measurements are too uncertain to constrain a smooth surface). Starting high and descending stops as soon as there are enough high-SNR stars to constrain the fit, which is usually after 2-3 extractions on a well-populated frame.

### 8.2 FWHM from SExtractor second moments

Each detection's shape is characterized by its second moments: semi-major axis **a**, semi-minor axis **b**, and orientation θ, all in pixels. The physically-correct Gaussian FWHM in microns is:

```math
\mathrm{FWHM} = 2\sqrt{2 \ln 2}\, \sqrt{a\,b}\, \cdot p_s
```

where p<sub>s</sub> is the pixel size in µm. The numerical factor evaluates to:

```math
\mathrm{FWHM} \approx 2.3548\, \sqrt{a\,b}\, \cdot p_s
```

The **geometric mean** √(a·b) is used instead of just a because an elongated star's FWHM in the equivalent circular-gaussian sense is set by the product of its axes, not the longer one alone. The older convention of FWHM ≈ 2·a that appears in some astronomical tools systematically underestimates the physical FWHM for round stars (which have a = b) by a factor of 1.18, and distorts the comparison between round and elongated stars. The tool uses the correct Gaussian conversion everywhere.

### 8.3 Ellipticity

The reported ellipticity is the PixInsight / SExtractor convention:

```math
e = 1 - \frac{b}{a}
```

which is zero for a circular star and approaches 1 for extremely elongated ones. The alternative definition e = √(1 - b²/a²) (astronomical eccentricity) produces larger numbers for the same shape and is not what this tool reports; "0.1" from this tool means the star's minor axis is 90% of the major axis, which is a mild elongation.

### 8.4 Orientation surface and the double-angle trick

Fitting a smooth orientation surface θ(x,y) directly from per-star θ values runs into the ambiguity that θ and θ + π describe the same ellipse — a star elongated east-west is the same shape whether you call its angle 0 or π. Averaging raw angles across stars near that wraparound would produce nonsense (two stars at angles slightly above and below π average to π/2, pointing north-south instead).

The fix is to fit the **double-angle** sine and cosine as independent smooth surfaces (both continuous across the wraparound because sin(2θ) and sin(2θ + 2π) are identical), then recover the orientation via atan2:

```math
\theta(x,y) = \frac{1}{2}\arctan 2\!\left(\overline{\sin 2\theta}(x,y),\ \overline{\cos 2\theta}(x,y)\right)
```

The resulting θ wraps correctly over \[-π/2, π/2\], which maps directly to a hue over \[0, 1\] for display. The hsv colormap used for the orientation map is cyclic, so stars whose fitted angle lies near either edge of the range appear in similar colors, preserving the natural wraparound.

### 8.5 Tilt — the physical FWHM² paraboloid model

The core improvement in the current tilt pipeline is the move from an older "fit a plane to blur" approach to a physical paraboloid model. Here's why the old approach was broken and the new one isn't.

**The physics.** For a sensor tilted relative to the focal plane, the distance-from-best-focus at pixel (x,y) is a plane:

```math
dz(x,y) = p\,x + q\,y + r
```

where p and q are the tilt slopes in µm per pixel and r is the overall defocus at the frame origin. The defocus blur caused by this at f-number N is *\|dz\|/N*, so the measured FWHM is the quadrature sum of a baseline (seeing + residual optics) FWHM₀ and the geometric defocus blur:

```math
\mathrm{FWHM}^2 = \mathrm{FWHM}_0^2 + \frac{(p\,x + q\,y + r)^2}{N^2}
```

where:

```math
N = \frac{f_{\mathrm{focal}}}{D_{\mathrm{aperture}}}
```

is your focal ratio. This is a true **paraboloid** in (x, y): a bowl whose minimum lies along the line px + qy + r = 0 (the "focus ridge") and that rises symmetrically on either side.

**Why the old plane-fit-to-blur was broken.** The old pipeline treated the measured FWHM itself as approximately linear in position and fit a plane. The problem: blur depends on *\|dz\|* not dz, so on a tilted sensor where the focus ridge crosses the frame, one side has positive dz and the other negative, but both sides have positive blur. The plane-fit then has to compromise between the positive-blur-on-the-left and positive-blur-on-the-right and *collapses toward zero* — reporting almost no tilt even when the real tilt is substantial. The old approach only recovered tilt correctly for the extreme case where the whole frame was defocused with the same sign (focus ridge off the sensor).

**The paraboloid fit.** The new pipeline expands the paraboloid as a general 2D quadratic in (x, y):

```math
\mathrm{FWHM}^2 = c_{00} + c_{10}x + c_{01}y + c_{20}x^2 + c_{11}xy + c_{02}y^2
```

and fits the six coefficients by iterated-sigma-clipped linear least squares on z = FWHM² treated as the dependent variable. Because dz enters squared, this is a linear problem in the c<sub>ij</sub> even though the underlying model is quadratic in position.

Once the coefficients are known, the physical defocus parameters come back directly:

```math
p = N\sqrt{c_{20}}, \quad q = \pm N\sqrt{c_{02}}
```

The sign of q is pinned by the cross-term c<sub>11</sub> (negative c<sub>11</sub> means p and q have opposite signs). The constant r comes out of the linear terms c<sub>10</sub> or c<sub>01</sub>, and the baseline FWHM is extracted from the constant c<sub>00</sub>:

```math
\mathrm{FWHM}_0 = \sqrt{c_{00} - \frac{r^2}{N^2}}
```

**Sign ambiguity.** The paraboloid is symmetric under the sign flip (p, q, r) → (-p, -q, -r) — physically, you cannot distinguish "sensor tipped so top-left is high" from "sensor tipped so top-left is low" from the blur pattern alone. By convention the tool pins r ≥ 0, so corner Δ µm values are reported consistently relative to the center but there's a global sign flip that only through-focus data can resolve.

**Well-defined vs ill-conditioned.** A valid paraboloid has both c<sub>20</sub> > 0 and c<sub>02</sub> > 0 (FWHM² is bounded below and grows away from best focus). When the fit returns negative values — because of noise, insufficient stars, or a frame that just doesn't have a clean paraboloidal pattern — the model is "ill-conditioned" and the tool falls back to a linear FWHM-vs-position plane fit, flagging the fallback in the dialog with an orange note so the user knows the number is less reliable.

### 8.6 Corner Δ µm reporting

Once (p, q, r) are known, the defocus at any pixel relative to the center (x₀, y₀) = (W/2, H/2) is:

```math
\Delta z_{\mathrm{corner}} = p\,(x_c - x_0) + q\,(y_c - y_0)
```

Evaluated at each of the four corners, these are the numbers shown in the corner Δ µm table. The peak-to-peak span (max minus min) is the single-number tilt magnitude.

### 8.7 Scattered-data surface fitting

The focal-plane analysis needs smooth surfaces for FWHM, ellipticity, and sin/cos(2θ) over the full image, from scattered per-star measurements. The tool fits a 2D polynomial of degree d:

```math
z(x,y) = \sum_{i+j \leq d} c_{ij}\, x^i\, y^j
```

by iterated 3σ-clipped linear least squares. The default degree is 3 for FWHM and ellipticity (enough shape to capture bowl, saddle, and radial-dominant patterns) and 1-2 for orientation (which varies smoothly across the frame for pure tilt or decentre).

The number of free parameters is (d+1)(d+2)/2 — 10 for degree 3 — so with 1000 well-shaped stars the fit is heavily overdetermined and robust against outliers. If a frame produces fewer than that many detections, the tool automatically reduces the fit degree so the polynomial remains well-posed.

**Fast rendering.** Full-resolution evaluation of a degree-3 polynomial on a multi-megapixel grid is wasted work: the fitted surface is smooth by construction, so values an integer pixel apart are nearly identical. The tool evaluates the polynomial on a coarse 128×128 grid and **bilinearly upsamples** to the full (H, W) size with scipy's ndimage.zoom. The result is visually identical to a full-resolution evaluation and roughly 1000× faster on a 24-megapixel frame — the difference between an interactive tool and a two-minute wait.

### 8.8 SIP astrometric distortion

The Simple Imaging Polynomial (SIP) convention stores astrometric distortion as two forward polynomials **A** and **B**, defined so that the distortion correction in pixels at image pixel (x, y) is:

```math
u = x - \mathrm{CRPIX}_1, \quad v = y - \mathrm{CRPIX}_2
```

```math
\Delta x = \sum_{i+j \leq o} A_{ij}\, u^i\, v^j
```

```math
\Delta y = \sum_{i+j \leq o} B_{ij}\, u^i\, v^j
```

where o is the polynomial order (typically 2-5) and (u, v) are pixel offsets from the SIP reference pixel CRPIX. The distortion grid dialog evaluates (Δx, Δy) at each node of a 10×10 line grid, amplifies by the user's slider setting for visibility, and draws the warped grid lines; the per-star residuals shown in the histogram are \|Δx, Δy\| converted to arcseconds using the WCS pixel scale.

The pixel scale is extracted from the solved WCS by taking the determinant of the CD matrix:

```math
s = \sqrt{|CD_{11}\, CD_{22} - CD_{12}\, CD_{21}|} \cdot 3600
```

which gives arcseconds per pixel directly. If the WCS uses the modern PC+CDELT representation instead, the CD matrix is reconstructed as CD = PC × diag(CDELT) first. If no WCS exists at all, the tool falls back to the user-supplied pixel size and focal length via s = 206.265 × (p<sub>s</sub> / f<sub>mm</sub>).

A WCS without A\_i\_j / B\_i\_j terms describes only the linear astrometric transformation (position, scale, rotation) and says nothing about optical distortion. The tool detects this case and tells you to re-solve with distortion fitting enabled in ASTAP rather than silently returning a flat grid.

### 8.9 Panel statistics: adaptive moments and the stellar locus

Each panel is read with a 48 px margin, converted to luminance, and gets its own SEP background. Pixels at exactly 0.0 are treated as no-data, so registration borders are ignored. Stars are detected at 5σ. All panels share a single SEP call, stacked into one strip with masked gutters and each panel's own noise as the error map. SEP allocates its whole pixel stack on every call (about 250 ms in SASpro), so one call per panel made a 3×3 grid take 2.3 s; sharing it takes about 0.4 s.

Star size comes from **adaptive moments** (Bernstein & Jarvis 2002), not from SEP's *a* and *b*. The weight is an elliptical Gaussian that is resized each pass to match the moments it measures, until it settles on the best-fitting Gaussian for that star. SEP's moments use only the pixels above the detection threshold. That cuts a faint star short and lets a bright star's wings in: on synthetic Gaussian stars 2.3548√(ab) read 0.69× the true FWHM at peak SNR 15 and 1.12× at SNR 600. Adaptive moments read 1.00× at both, and a steady 1.13× at every SNR on Moffat β=3 stars, whose wings a Gaussian under-weights. Each pixel is given to its nearest detection, so a bright neighbour cannot pull a star's moments. A star that outgrows its stamp is measured again on a bigger one (up to 81 px), so 10 px stars at long focal lengths are measured, not dropped. The pixel's own variance (1/12 px²) is removed.

Three kinds of detection are set aside:

- **Hot pixels and cosmic rays** collapse onto one pixel. They are dropped from the count too; on a raw sub most "stars" in a panel were these.
- **Clipped stars** have a plateau of six or more pixels within 2% of the peak, while an unclipped star has one or two even when bright. They are counted but not measured, because a clipped core's size is the clip's. The test looks at the star itself because calibrated and processed frames carry no saturation level.
- **Non-stellar objects.** A panel's stars share one PSF, so they cluster tightly in size, while nebula knots, galaxies and blends only add on the large side. The panel's FWHM is the median of the objects within 35% of the most common size (the half-sample mode). A plain median failed on a real drizzled master: stars at 7.7–8.5 px, knots at 15–24 px, and the median fell between them at 12.3 px.

Eccentricity is computed from the median of the polarisation components e1 and e2 of the stars resolved at 2 px FWHM or more: \|e\| = (a²−b²)/(a²+b²), ecc = √(2\|e\| / (1+\|e\|)).

### 8.10 Threaded execution

Focal Plane and Tilt analyses both run in a background QThread (`_AnalysisWorker`) that posts progress updates and results back to the GUI thread via signals. SEP's extract call plus the paraboloid or polynomial fit takes a few seconds on a typical multi-megapixel frame; running it on the GUI thread would freeze the whole app during that time. The background worker emits the "Detecting stars..." status, then the result dictionary (or None on failure, with a specific message in the error signal). The GUI thread picks up the result and opens the result dialogs.

The Astrometric Distortion analysis is *not* threaded because it may need to open a modal plate-solve dialog and mutate the document's metadata, both of which require main-thread execution. On a frame that already has a SIP solve, it's effectively instantaneous.

> **Credits.** Image Peeker — the grid mosaic workflow, the three-heatmap focal-plane analysis, the FWHM² paraboloid tilt model, the SIP distortion grid with amplification slider and per-intersection labels, and the Unwarp hand-off — is original work by **Franklin Marek** for SetiAstro Suite Pro. Standard components credited to the community: SEP (Source Extractor in Python) by Barbary (2016) for source detection and background estimation; the SIP distortion convention from Shupe et al. (2005); the WCS plate-solving via ASTAP (Han Kleijn) and Astrometry.net (Lang et al. 2010); the SExtractor second-moment / FWHM conversion from Bertin & Arnouts (1996); the double-angle orientation averaging is a standard technique in circular statistics (Mardia & Jupp). PreviewPane display uses SASpro's canonical `stretch_mono_image` / `stretch_color_image` pipeline. Surface rendering uses scipy's ndimage.zoom for bilinear upsampling.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
