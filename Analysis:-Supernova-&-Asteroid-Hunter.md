Difference-imaging transient detector. Takes a reference frame and one or more search frames of the same field, optionally registers and background-flattens them in parallel, puts every search frame onto the reference's photometric system from the flux of shared stars, subtracts, matched-filters the difference at the point-spread-function scale, and flags the compact sources that got brighter — candidates for supernovae, novae, asteroids, comets, variable stars, or anything else that appeared or brightened between frames. An optional minor-body path plate-solves the reference, reads the catalogue at the exact observation time, propagates each found body to every frame's own epoch so moving objects track through the blink, and labels the candidates that are already-known asteroids and comets — so what's left over is the *interesting* set. Any catalogued body can be opened in the in-app **3D Orbit Explorer**.

> **Original work for SetiAstro Suite Pro, rebuilt from the ground up.** This is a from-scratch overhaul of the original SASv1-era hunter. The orchestration is Franklin Marek's design: run **load, cosmetic correction, binning, star alignment, background extraction, photometric match and difference** across a **process pool** driven off the GUI thread, detect on **linear** data (never the stretched display copy), put each search frame onto the reference's photometric system with a **star-flux gain**, matched-filter the difference at the **PSF scale**, threshold at a **noise-relative sigma** measured per frame on valid pixels only, reject residuals that sit on a **reference star**, and split detection into a cheap re-runnable stage so the knobs can be swept against cached differences in well under a second. The **minor-body cross-match** is also original: a usability-checked WCS (with on-demand plate solve on the binned linear reference), a DST-aware observation-time model, ephemerides evaluated at exactly the verified epoch, **per-frame propagation** so each sub shows the body where it actually was, topocentric parallax, and a plate-scale-aware cross-match radius. The **blink results viewer**, the **metadata-preserving Push to New View**, and the **3D Orbit Explorer** hand-off are all original work.

> **Workflow**<br> **Select a reference image** — usually the earlier session, or a stacked master. **Add one or more search images** — the frames to hunt in. Leave **Align search images to reference** ticked unless the frames are already pixel-registered. Tune the pipeline options if you like (the defaults are good), then click **Run Hunter**. The pipeline runs in the background with a live progress bar and a **Cancel** button; when it finishes, the **Anomaly Results** window opens. Step or **Play** through the frames to watch moving objects drift, flip between **Search / Reference / Difference**, and sweep the detection knobs with **Re-detect** (sub-second, no reprocessing). Click **Catalogue Minor Bodies in Field** to identify known asteroids and comets, and **Explore Orbit (3D)** to open any of them in the 3D viewer.

> The signature move is **detecting on linear, photometrically-matched data and matched-filtering at the PSF scale**:
>
> ```math
> D  = (I_search − bg_search)·gain + bg_ref  −  I_ref          (star-flux gain, linear)
> D_f = D ∗ G(σ_psf)                                     (PSF matched filter)
> detect where  D_f > median(D_f) + k·σ(D_f)            (σ clipped, valid pixels only)
> ```
>
> Two ideas carry the detector. First, the gain that puts the search frame onto the reference's brightness scale comes from the *flux of stars present in both frames*, not from a noise statistic — so a thin-cloud or transparency change rescales real light correctly and stars subtract to nothing. Second, a faint point source is not best found pixel-by-pixel: convolving the difference with a Gaussian matched to the star PSF is the optimal linear detector for a point source and buys roughly 3× in signal-to-noise, which is the difference between a 16th-magnitude asteroid being invisible and being obvious. Everything the detector touches is **linear**; the stretched image exists only so you have something to look at.

## 1. Reference and search frames

- **Reference image** — a single file (PNG, TIFF, FITS, FIT, XISF). The “before” frame that every search frame is measured against, and the frame whose WCS and observation time drive the minor-body path.
- **Search images** — one or many. Each is independently aligned, matched, differenced and searched, so a whole night of subs can run in one pass. Add with **Add Files…**, prune with **Remove Selected** / **Clear**. The reference folder and the search folder are remembered separately between runs.

The frames do not need to be co-registered going in — the **Align** option (§3.2) registers them for you — but they must be the same field at roughly the same scale.

## 2. Run, Cancel, Re-detect

- **Run Hunter** — runs the full pipeline (load → optional cosmetic → optional bin → optional align → optional ADBE → photometric match + difference → detection) in a background thread driving a process pool. The progress bar and status line update live and the dialog stays responsive.
- **Cancel** — requests a clean stop between stages.
- **Re-detect (cached)** — re-runs *only* the detection stage against the difference images cached from the last run, using the current detection settings, and reopens the results. No reload, no re-align, no ADBE, no re-match — typically under a second for a large set. This is what makes the sigma, min-area, PSF and star-mask knobs things you sweep while watching the result rather than parameters you commit to and wait on.

## 3. Pipeline options

All of these have sensible defaults; most runs only ever touch **Detection σ** and **PSF σ** afterwards via Re-detect.

### 3.1 Cosmetic correction

**Cosmetic correction (hot/cold pixel suppression)** — default **off**. Cleans hot and cold pixels on every frame before anything else, using SASpro's shared Numba kernel at `5σ` hot / `5σ` cold with a 3-pixel window. Turn it on when the search frames are raw single subs — a hot pixel present in a search sub but not the reference is a single-pixel “transient.” Leave it off for already-stacked integrations, whose rejection has done this. Cosmetic correction runs at full resolution *before* binning, because hot pixels are single-pixel events and binning would smear them below the sigma filter.

### 3.2 Align search images to reference

Default **on**. Registers every search frame to the reference before differencing, using the same `astroalign` star-matching and anti-ring warp stack as SASpro's Star Alignment tool. **Leave this on unless your frames are already pixel-registered** — pixel-wise subtraction of unregistered frames produces a false anomaly around every star and is the single biggest correctness trap in difference imaging. The alignment leaves a zero-valued wedge at the frame edge; that wedge is detected and excluded downstream (§9.7).

### 3.3 ADBE background removal

Default **on**, with **Degree** (polynomial degree 0–6, default `2`) and **RBF refinement** (default on). Runs SASpro's modern Automatic Dynamic Background Extraction (`abe_run`) on every frame so a sky gradient on either side does not print itself into the difference. It samples away from stars, fits a low-order polynomial (optionally refined with a radial-basis function), and is told to ignore the no-data wedge an aligned frame leaves at its edges, so the fit is not dragged toward zero there. Degree 2 handles ordinary gradients; raise it only for strong, structured backgrounds.

### 3.4 Detection controls

These feed the detection stage and can all be re-tuned after a run with Re-detect:

| Control | Default | What it does |
|---|---|---|
| **Detection σ** | 5.0 | Threshold in units of the measured noise of the *matched-filtered* difference, sigma-clipped and computed per frame on valid pixels only. With true photometric matching the noise floor is real, so 3–4σ is usable for faint objects. |
| **Min area (px)** | 5 | Minimum number of significant pixels, counted on the matched-filtered image *before* the connectivity dilation. Raise to suppress marginal noise clumps. |
| **PSF σ (matched filter)** | 1.5 | Width of the Gaussian the difference is convolved with before thresholding, in binned pixels (≈ star FWHM / 2.35). The single most important faint-object control — worth about 3× in SNR over raw-pixel thresholding, and it rejects single-pixel cosmic rays for free. Set `0` to threshold the raw difference. |
| **Max bbox dim (px)** | 200 | Rejects large structures (nebulosity, aircraft or satellite trails) that are not point sources. |
| **Border exclude (%)** | 5.0 | Zeroes a margin on each edge so any residual misregistration there cannot masquerade as transients. |

### 3.5 Resource controls

| Control | Default | What it does |
|---|---|---|
| **Parallel workers** | ≈ ½ CPU count (max 16) | Processes used for each pipeline stage. Defaults leave headroom for the GUI and OS; raise it on headless or benchmark runs. |
| **Bin factor** | 2 | Downsamples every frame on load by N×N block averaging. `2` drops a 45 MP frame to \~11 MP, cuts memory and inter-process traffic \~4×, and slightly *raises* transient detection SNR (block averaging compresses read noise). Recommended for 24 MP+ sensors unless you need sub-pixel bounding boxes. The WCS is rescaled to the binned grid so minor-body positions still land correctly. |

> **Why binning helps rather than hurts.** For point-source *detection* you are not trying to resolve the object, only to find it above the noise. Averaging 2×2 blocks keeps the source flux while halving the read-noise standard deviation, so a transient that is marginal at full resolution is clearer at bin 2 — and the whole run uses a quarter of the memory.

## 4. Results window

When the run finishes, a non-modal **Anomaly Results** window opens. It is a single zoomable viewer fed on demand — not one tab per frame — so a 120-frame run opens instantly instead of building thousands of widgets.

### 4.1 The viewer and its three modes

Three mode buttons flip the single viewer without disturbing the playback:

- **Search** — the stretched search frame with overlays. The frame the drift animation plays over.
- **Reference** — the shared reference, for comparing a flagged spot against the “before.”
- **Difference** — the signed difference, MAD-scaled for display so a bright transient does not blow out the view.

Overlays: a **red box** marks an anomaly with no catalogue match (the interesting case — supernova, nova, variable, uncatalogued or faint asteroid, satellite, or artefact); a **green box** marks one that matched a catalogued minor body, labelled with the designation and absolute magnitude; a **yellow circle** marks every predicted minor body in the field whether or not an anomaly fell on it, so you can see which known bodies the threshold missed. Unmatched candidates are labelled with their peak significance in σ. Labels avoid colliding with one another and can be toggled off in a crowded field.

### 4.2 Blink / Play

**Play** cycles the search frames in sequence at the chosen **Rate (ms)**, so an actual moving object drifts visibly across the field while a static anomaly stays put — the whole reason to blink. Your zoom and pan are preserved across frames, so you can zoom into a corner, press Play, and watch the asteroid drift past it. Step one frame at a time with the **◀** / **▶\|** buttons. Double-clicking a row in the tree pauses playback and jumps to that frame.

### 4.3 Detection controls (in-window Re-detect)

The detection knobs are repeated here, next to what they found, because tuning a threshold is something you do *while* looking at the result. **Re-detect** re-thresholds the cached difference images with these settings in a fraction of a second. In addition to Detection σ, Min area, PSF σ and Max dim, the window exposes:

- **Star mask grow** (default `4`, range 0–50) — grows the reference star mask by N pixels before it rejects detections. Turn this up when a star's halo or diffraction spikes shift slightly between frames and light up a ring of false positives around every bright star; a wider mask swallows that ring. This value is the full margin the mask extends past each star: `0` masks only the star cores, larger values reach further into the halo. Too wide and the mask starts covering real objects passing near a field star, so grow only as far as the residuals actually reach. Active only while **Reject at ref stars** is on.
- **Reject at ref stars** (default on) — suppresses detections that land on a reference-frame star. Turn *off* when hunting a supernova inside a galaxy or an object passing very close to a field star.

### 4.4 Toolbar, mouse and summary tree

- **Zoom +** / **Zoom −** / **Fit** / **1:1** on the toolbar; the mouse wheel zooms around the cursor with no modifier, **Shift + wheel** scrolls horizontally, and left-drag pans.
- **Labels** toggles the designation / significance text.
- **Push to New View** creates a new SASpro document from the frame currently shown, overlays included (§9.14).
- The **summary tree** at the bottom lists every search frame, its anomaly count, the peak σ in it, and any identification. Expand a row to see each anomaly's bounding box, area and σ; double-click to show that frame.

## 5. Minor-body cross-match

Click **Catalogue Minor Bodies in Field** in the results window. This is a deliberate, explicit step — a catalogue-plus-ephemeris query is not something to run on every frame automatically — and it opens a setup dialog first. A mirrored progress strip appears in the results window so you see activity even while it covers the main dialog.

### 5.1 Observation time — the thing that most often goes wrong

An ephemeris is only as good as its timestamp, and a silently wrong `DATE-OBS` looks *exactly* like “no objects in this field.” The dialog therefore shows the header value, where it came from, and the effective UTC and Julian Date it will actually use, recomputed live as you change the settings:

- **Header time is** — how to interpret `DATE-OBS`: UTC as written (the FITS standard); local time in *this computer's* timezone (converted with the daylight-saving rule in force on the night of the exposure, not today's); local time in a *named observing-site* timezone (DST resolved for that zone on that date, so it keeps working across the site's next DST change); or a fixed UTC offset for a site that does not observe DST. When the header carries a separate `DATE-LOC`, SASpro knows `DATE-OBS` is UTC by construction and says so.
- **Use mid-exposure** — evaluate the ephemeris at the middle of the exposure rather than its start. Minor bodies move during an exposure; the midpoint is where the predicted centroid should land.
- **Additional offset (hours)** — a manual nudge, shared with the WIMI tool through the same setting, for a camera that wrote local time or a DST slip.

The anchor epoch is the frame **you are looking at**, not the reference — inspecting frame 108 of a night while anchoring on frame 1 would be a multi-hour epoch error, hundreds of pixels for a main-belt asteroid.

```text
effective time = header time  (± exposure/2 if mid-exposure)  − zone offset  + manual offset
JD = effective time in UTC, as a Julian Date
```

### 5.2 Astrometry

Minor-body prediction needs a real astrometric solution on the reference. SASpro checks the attached WCS for genuineness — a header with no WCS keywords yields a *default* object pointing at RA 0, Dec 0 at one degree per pixel, which looks valid and silently projects the whole sky off-frame — and rejects anything whose derived scale or centre is implausible. If no usable solution is present, SASpro plate-solves on demand, running its full chain (in-house Gaia DR3 → ASTAP seeded → ASTAP blind → Astrometry.net local then web). The solve runs on the *binned linear reference* — the exact pixel grid the anomaly coordinates live on — so no post-hoc rescaling is needed.

### 5.3 Observer site (topocentric parallax)

Read from the acquisition header (`SITELAT` / `SITELONG` / `SITEELEV`) or SASpro settings, and editable in the dialog. With a site set, positions are topocentric rather than geocentric — worth about `4″` on a main-belt asteroid at 2 AU and `18″` at 0.5 AU, enough to make a marker miss when confirming a specific object against a plate solution.

### 5.4 Catalogue limits

- **Asteroid H ≤** (absolute-magnitude cap, default `20`) and **Max asteroid** (row cap, default `50000`).
- **Comet H ≤** (default `15`) and **Max comet** (default `5000`).

### 5.5 Results and tracking

When the query returns, every anomaly that falls within the match radius of a predicted body is labelled with its designation. Crucially, each found body is then propagated to **every frame's own epoch**, so as you Play through the subs its yellow circle tracks it across the field — the drift that was the whole point of the hunt. Frames without a usable timestamp keep the anchor frame's positions. The progress bar reports through opening the database, selecting bright bodies, propagating orbits (the slow per-object step), and projecting onto pixels.

## 6. 3D Orbit Explorer

With bodies catalogued, **Explore Orbit (3D)** opens the in-app heliocentric orbit viewer for a chosen body at the frame's exact observation time — the Sun, the inner planets (plus Jupiter and beyond as the orbit requires), and the body with its full orbit, placed at that instant. Detection-matched bodies float to the top of the chooser. The viewer draws the body's current position, a drop line to the ecliptic plane (so its inclination reads at a glance), and the Earth→body sight line (the direction you imaged along), with its elements, perihelion/aphelion, period and current Sun/Earth distances in a side panel. It uses the same `pyqtgraph.opengl` renderer as the Gaia Stellar Neighborhood Explorer and shares the two-body geometry with the catalogue, so the marker lands where the cross-match placed the body. See the Orbit Explorer's own help for its controls.

> The Orbit Explorer reads the body's orbital elements straight from the minor-body catalogue row, so any body the cross-match found can be explored — whether or not it also appears on an external site.

## 7. New Instance

Clears both selections, resets every option to its default, drops the cached images and differences, and clears the WCS / JD / minor-body state. Equivalent to reopening the dialog but keeping its position.

## 8. Technical details

*The parallel pipeline, the linear detector, and the minor-body path, in order.*

### 8.1 Parallel pipeline architecture

The whole run executes in a `QThread` that drives a `ProcessPoolExecutor` (with a thread-pool fallback for frozen builds), emitting progress signals so the GUI never blocks and Cancel is honoured between results. Each per-frame operation — load/cosmetic/bin, align, ADBE, photometric match + difference, display building — is a top-level worker function dispatched across the pool. Binning is applied inside the load worker so the full-resolution buffer never crosses the process boundary, cutting inter-process traffic by the bin factor squared on top of the memory drop.

### 8.2 Load, cosmetic correction, binning — order matters

Each frame is loaded, optionally cosmetic-corrected at full resolution, then optionally binned by integer-factor block averaging. The order is deliberate: hot pixels are single-pixel events, and binning first would smear them so the sigma filter could no longer catch them cleanly. Every later stage runs on the binned buffer. Each frame's own observation time is read while the file is open.

### 8.3 Star alignment

When enabled, each search frame is registered to the reference with `astroalign` (asterism matching with a robustness back-off), and warped with SASpro's shared anti-ring warp so resampling does not ring around bright stars. Registration leaves a zero / non-finite wedge at the frame edge wherever rotation moved data out of frame; that wedge is tracked as invalid (§8.7).

### 8.4 ADBE background removal

`abe_run` fits the background with a low-order polynomial (degree 0–6) and an optional radial-basis-function refinement, sampling away from stars with anchored median rescaling. It is run with no-data detection on (`ignore_nodata`): without it the polynomial would sample the dark alignment wedge — the dimmest pixels in the frame — and try to pull the real sky toward zero at the nearest edge. Running the same extraction on both sides matches their gradients to the same flat-zero reference, so the difference sees only local structure.

### 8.5 Photometric matching

Each search frame is put onto the reference's photometric system before subtraction:

```text
matched = (search − bg_search) · gain + bg_ref
gain    = sigma-clipped median of  f_ref(i) / f_search(i)  over shared stars i
```

`bg` is each frame's sigma-clipped sky level (an additive pedestal); `gain` is a multiplicative throughput ratio measured from the aperture flux of bright, compact, unsaturated stars found in the reference and measured in both frames. The aperture radius scales with the bin factor. When fewer than five clean stars are available (sparse field, heavy cloud, bad alignment) it falls back to a noise-ratio gain and the log says so.

> **Why this replaced the old approach.** The original matched frames by the ratio of their MAD (a *noise* statistic) on *stretched* data. Both were fatal for faint work: the MAD ratio tracks sky and read noise, not throughput, so a 10% transparency drop left a \~13% residual on every star — the size of a 16th-magnitude object; and a per-frame nonlinear stretch gives two frames with slightly different skies different curves, leaving a curvature residual largest exactly at the background where a faint asteroid lives. That stretch-mismatch floor sat far above the noise floor, which is why lowering the threshold used to hit random noise before it reached the real signal. Matching from star flux on linear data removes both.

### 8.6 Linear detection, display-only stretch

Detection runs entirely on linear data. A separate, compact 8-bit stretched copy (target median 0.25) is built *only* for the results viewer. Keeping the stretch out of the mathematics is the central correctness fix of this revision; keeping the display copy as 8-bit mono rather than float RGB is what holds a large results set to a few hundred megabytes instead of tens of gigabytes.

### 8.7 Validity mask

Pixels where either frame has no data — the alignment wedge, or a NaN — are marked invalid and eroded to drop the resampling fringe at the wedge edge. Invalid pixels are excluded from both the noise estimate and detection; leaving the wedge in would inflate the noise and desensitise the whole frame.

### 8.8 Difference and noise

The linear difference is `diff = matched − I_ref`, zeroed outside the valid region. Its noise is estimated by iterative MAD clipping on valid pixels only, so stars and genuine transients do not inflate the threshold. This cached `(diff, valid, σ)` per frame is all the detection stage needs.

### 8.9 Matched filtering

A faint point source clears a few-sigma pixel cut on only one or two pixels, which then die to the min-area filter — too faint to pass on area, too bright to ignore. Convolving the difference with a Gaussian matched to the PSF is the optimal linear detector for a point source:

```text
D_f = D ∗ G(σ_psf)
```

It attenuates the source peak by about 2× but suppresses pixel-to-pixel noise far more, a net SNR gain near 3× for typical seeing, and it rejects single-pixel cosmic rays for free. The noise is **re-measured on the filtered image** — filtering changes it by the root-sum-square of the kernel, roughly 6× smaller for a σ = 1.5 kernel — so reusing the raw-difference noise would set the threshold about six times too high and find nothing. Set PSF σ = 0 to threshold the raw difference instead.

### 8.10 Reference star mask

A mask of the reference's stars (threshold at median + k·σ, k = 10) is stored undilated. At detection time it is dilated by the **Star mask grow** value and subtracted from the threshold mask, so alignment-residual and shifting-halo false positives at bright stars are removed. Storing it undilated means the grow margin is fully re-tunable per Re-detect without rebuilding the mask.

### 8.11 Thresholding, grouping, filtering

```text
raw = D_f > median(D_f) + k·σ(D_f)        then  ∧ valid  ∧ not star-mask  ∧ not border
label 8-connected components (dilated 1 px for connectivity only)
keep if  area ≥ min_area  and  width,height ≤ max_dim
```

The 1-pixel connectivity dilation only ensures a source that threshold-fragments into islands is labelled once; area is still counted on the undilated mask, so **Min area** keeps meaning “significant pixels,” not “pixels after inflation.” Each surviving component reports its bounding box, area, centroid, matched-filter peak significance (how detections are ranked) and raw-difference significance.

### 8.12 Two-stage detection and Re-detect

Stage A (expensive: align, ADBE, photometric match, difference) is cached per frame. Stage B (cheap: filter, threshold, group, filter) is a pure function of the cached arrays plus the knobs. Re-detect runs Stage B alone against the cache, so sweeping Detection σ, Min area, PSF σ, Star mask grow or Reject-at-stars costs tens of milliseconds per frame instead of a full reprocess.

### 8.13 WCS rescaling for binning

When binning is active the reference WCS is rescaled so pixel `(x,y)` in the binned frame still maps to the same sky position:

```text
CRPIX → (CRPIX − 0.5)/f + 0.5      CDELT → CDELT·f      CD → CD·f
SIP A_mn → A_mn · f^(1 − m − n)      NAXIS → NAXIS / f
```

Both the CDELT+CROTA and CD-matrix conventions are handled, and SIP distortion terms are adjusted so the mapping is invariant under the pixel rescale. Without this the minor-body cross-match would land one bin factor off.

### 8.14 Minor-body ephemerides

Positions are computed with astropy and a local two-body propagator — no network, no Skyfield frame issues. Mean-anomaly elements (asteroids) use the catalogue's own mean daily motion; perihelion elements (comets, including `e ≥ 1`) are propagated through Barker's equation or the hyperbolic Kepler equation as the conic requires. A light-time iteration places each body where it was when the light left it (12–17 minutes earlier for a main-belt asteroid, 6–9″ of motion); the result is the astrometric place, light-time corrected but not aberration corrected, which is the right quantity to compare against a WCS fitted to catalogue star positions.

### 8.15 Cross-match radius

Each anomaly's bounding-box centre is tested against every predicted body. The radius is given in arcseconds (60″ default) and converted to pixels from the actual plate scale of the reference WCS:

```text
s = √|det CD| · 3600   [arcsec/pixel]      r_pix = r_arcsec / s
match if  √((x_body − x_anom)² + (y_body − y_anom)²)  ≤  r_pix
```

Matching is done per frame against that frame's own epoch, because over a night a main-belt body drifts far beyond any sane radius. All matches inside the radius are kept, nearest first.

### 8.16 Preview rendering

Overlays are drawn with OpenCV onto a per-frame 8-bit cache built lazily the first time each frame is shown. Anomaly boxes carry a small margin; a catalogue match gets one combined designation + magnitude label on the box, and labels are pushed apart with leader lines so two never overlap. Predicted bodies get yellow circles, labelled unless the same body was already named on its detection box.

### 8.17 Push to new view

Pushing re-reads the original source file with its full metadata, substitutes the overlay-marked pixels, and creates a new SASpro document carrying the original FITS/XISF header, WCS and acquisition keywords intact. The result is a real astronomy image, not a screenshot — you can plate-solve it, feed it to another tool, or send it for independent confirmation.

> **Credits.** The rebuilt transient-hunt orchestration and minor-body cross-match are original work by **Franklin Marek** for SetiAstro Suite Pro. SASpro-exclusive content: the **parallel load → cosmetic → bin → align → ADBE → photometric-match → difference → matched-filter → threshold → group → area-filter → cross-match** pipeline on a `QThread`-driven process pool; **detection on linear data** with a display-only stretch; the **star-flux photometric match** (`matched = (search−bg)·gain+bg_ref`, gain from shared-star aperture flux) replacing the old MAD-ratio-on-stretched-data scaling; the **PSF matched filter** with noise re-measured on the filtered image; the **reference star mask** with its re-tunable grow margin; the **validity/no-data wedge** handling; integer-factor **binning** with full **WCS (including SIP) rescaling**; the **two-stage cached-difference detection** and sub-second Re-detect; the **single-viewer blink results window** (Search/Reference/Difference, drift-preserving zoom, lazy overlay cache); the **minor-body path** (genuine-WCS check that rejects the default unsolved solution, on-demand plate solve on the binned linear reference, DST-aware observation-time model with live effective-UTC/JD readout, mid-exposure handling, topocentric parallax, **per-frame propagation** so moving objects track through the blink, plate-scale-aware match radius); the **metadata-preserving Push to New View**; and the **3D Orbit Explorer** hand-off. <br><br> Reused SASpro primitives (also original SASpro work, cross-credited): **bulk cosmetic correction** (shared Numba kernel, 5σ hot + 5σ cold); **Automatic Dynamic Background Extraction** (`abe_run`, polynomial + optional RBF, no-data aware); **star alignment** (`astroalign` transform with robustness back-off plus the shared anti-ring warp); the **midtones-transfer stretch** used for the display copy; **unified image I/O** (`load_image` / `save_image`) for FITS, XISF, TIFF, PNG with metadata round-tripping; the **Plate Solver** fallback ladder (in-house Gaia DR3 → ASTAP seeded → ASTAP blind → Astrometry.net) reused for on-demand WCS; the **minor-body catalogue** infrastructure (`minorbodycatalog`, managed MPC + comet database, astropy/Kepler position computation); and the **3D Orbit Explorer** (`orbit_explorer`, `pyqtgraph.opengl`). <br><br> External algorithms and tools: **difference imaging for transient detection** is a classical time-domain technique, with the PSF-matched form due to **Alard & Lupton (1998, ApJ 503:325)**; the **matched filter** as the optimal linear detector for a known-shape signal in additive noise is standard detection theory. **Connected-component labelling** originates with **Rosenfeld & Pfaltz (1966, J. ACM 13(4):471)**, implemented here via OpenCV's two-scan `connectedComponentsWithStats`. Asterism-based registration follows **astroalign (Beroiz, Cabral & Sanchez 2020, A&C 32:100384)**. Mid-exposure epoch handling and light-time correction are standard IAU practice for moving-source astrometry. <br><br> Libraries: **OpenCV** (connected components, morphology, drawing, separable Gaussian filtering); **NumPy** (arrays, `linalg.det` for the plate scale); **Astropy** (`WCS`, `Time` with UTC↔TT scales and ISO-8601 parsing, units, FITS header I/O, and solar-system ephemerides for the position computation); **astroalign** (frame registration); **pyqtgraph** + **PyOpenGL** (the 3D Orbit Explorer); and **PyQt6** (the `QGraphicsView` viewer, the results tree, and the `QThread` + process-pool worker pattern).

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
