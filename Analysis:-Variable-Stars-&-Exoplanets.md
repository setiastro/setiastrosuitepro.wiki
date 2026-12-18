Full differential-photometry pipeline for variable-star monitoring and ground-based exoplanet transit detection — calibration, field tracking, ensemble photometry, Lomb-Scargle + BLS period search, phase folding, SIMBAD/VSX identification, and AAVSO-compliant export in single or multi-band form. (Formerly the Exoplanet Transit Detector.)

> **The amateur-to-professional bridge.** This is the tool for a dark-sky amateur rig running differential photometry on candidate transit events and variable stars — the detection and vetting step whose output goes to professional databases, professional follow-up, or published papers where the final publication-grade fits are done in dedicated professional astronomy tools. Load a stack of light frames (raw or already-aligned), get differentially-calibrated light curves for every star in the field, run Lomb-Scargle and Box Least Squares to search for periodic signals, phase-fold candidate transits, identify the target via SIMBAD/VSX, and — the headline feature — export it all directly to AAVSO.

> **AAVSO integration — the bridge, out of the box.** **Export → AAVSO** produces WebObs-compliant Extended Format files directly from your light curves. This is the signature feature of this tool: the mechanism by which amateur photometry contributes to professional databases of variable stars and exoplanet transits. <br><br> The implementation does the hard parts right: a **three-tier photometric calibration cascade** (ensemble zero point when ≥3 catalog comparisons are available, single-comparison fallback, check-star last resort), **MAD-clipped sigma rejection** to drop bad catalog magnitudes before they poison the zero point, **Gaia XP comparison magnitudes from the local library** (Johnson B/V and Cousins R synthesized from Gaia XP spectra and calibrated on Landolt standards to 0.01–0.02 mag, offline) ahead of **APASS DR9 and UCAC4** for stars Gaia XP doesn't cover (Sloan r' acting as R proxy there, with honest NOTES annotation when it does), **MAD-based SEM** for the ZP uncertainty, **systematic error floor** added in quadrature (0.10 mag default, configurable), **per-filter interleaved TB/TG/TR output** for OSC (DSLR / color CMOS) data, or **transformed B/V/R** (`TRANS=YES`) with the color terms fitted from the field's own comparison stars, and automatic **MERR > 1.0 → "na" handling** so a single out-of-range row doesn't bounce the whole file at upload. The full math and tier logic are in the Technical section (§18.15-18.17); the single-click workflow is in §15.

> **Published science from the amateur side.** The **Backyard Eclipsing Exoplanet Project (BEEP)** is a citizen-science collaboration whose contributors use SASpro for amateur-side detection and candidate vetting. Their forthcoming paper *"Detection of a Long-Period Gas-Giant Candidate With Citizen Scientists"* (K. Lynch, D. Anderson, D. Chaton, N. Fritz, F. Thill, F. Marek, T. Traub) reports a transit candidate around TIC 358943696.01 with P = 13.5627337 ± 0.0000204 days, central transit duration T<sub>14</sub> = 8.847 ± 0.110 hours, and R<sub>p</sub> = 1.82 ± 0.08 R<sub>Jup</sub>, seen in TESS Sectors 17, 57, and 84. <br><br> **SASpro's role in that work is the amateur-detection side** — ground-based follow-up frames from citizen-science contributors going through differential photometry here to flag the candidate for the professional team. The publication-grade fits in the paper are done in dedicated professional astronomy tools; SASpro's job is bringing amateur data up to the quality bar where it's usable alongside those fits, and getting it there via AAVSO submission is the standard handoff.

> **Join the planet hunters.** There's an active SASpro planet-hunter group running on Discord — amateur and professional observers using this exact tool to vet TESS candidates, follow up long-period transit events, and contribute to published papers. New members welcome. [Join the SASpro Exoplanet Hunters Discord channel](https://discord.com/channels/1257377319765413961/1363285854524674259).

## 1. The two modes

At the top of the dialog, pick which stage you're starting from:

| Mode | Input | Workflow |
|---|---|---|
| **Calibrated Subs** (default) | Frames already calibrated (dark + flat), registered or not — e.g. Stacking Suite's `Calibrated` or `Aligned_Images` folder. Unregistered frames are the better input: the tool tracks the field in every frame itself (§2). | One-click **Load, Measure & Photometry** button — loads, detects stars, runs full photometry pipeline. |
| **Raw Subs** | Uncalibrated raw light frames | Three-step: **Load Raw Subs** → load Master Dark / Master Flat → **Calibrate & Align Subs** → **Measure & Photometry**. |

Mode switching shows and hides the relevant controls. Raw mode exposes the master-dark / master-flat loaders and calibration button; Calibrated mode hides them because the frames are already calibrated.

> **Binning on load.** Every frame — raw or calibrated — is software-binned the moment it's loaded. **Auto** (the default; Settings → Software binning) picks the factor from the stars on the first frame: 1×1 when they are under 3 px FWHM, otherwise the largest of 2–4 that keeps the binned FWHM at least 2.5 px. It divides memory and time by b² and costs nothing photometrically while stars stay a few pixels wide (§2). The WCS is tracked with a `_wcs_bin_factor` so pixel-to-sky conversions apply the correct scaling regardless of whether the WCS came from a header (full-resolution) or the solver (binned).

## 2. Loading frames

Both modes present a multi-select file picker (FITS, FIT, XISF, TIFF, TIF supported). A file picker shows one folder at a time, so for nights kept in separate folders load the first, then Load again: with frames already loaded you are asked whether to **Add** the new ones to them or **Replace** them. Adding measures every frame again; to combine nights you have already measured, export each to AAVSO and open the files together in **AAVSO Light Curves** (§16b). Files are read in parallel for header metadata, then sorted chronologically before loading pixel data. The time parsing hierarchy is:

1. `UT-OBS` if present (already in UTC)
2. `DATE-OBS` (treated as ISO-UTC; timezone offsets like `-0700` are auto-normalized to `-07:00`)
3. `DATE-END` as fallback
4. `MJD-OBS` as the most robust final fallback

XISF files have their `FITSKeywords` block queried for the same keys. Any frame that fails to parse a time ends up at the end of the sort, after all time-stamped frames. The resulting ordered list drives everything downstream — the light curve x-axis, the reference frame selection, and the AAVSO JD field.

Each loaded frame also harvests two more fields:

- **Exposure time** from `EXPOSURE` or `EXPTIME`. Needed for AAVSO export (per-frame integration).
- **Airmass** from `AIRMASS` directly, or computed from altitude keys (`OBJCTALT`, `ALT`, `ALTITUDE`, `EL`) via X = 1/sin(h). Defaults to 1.0 if nothing is found.

### How frames are loaded

- **In parallel.** Frames are read, binned, checked for saturation and (without a GPU) star-detected in worker processes, one per core. SEP holds Python's GIL, so the old thread pool ran detection one frame at a time.
- **Software binning.** Frames are averaged in b×b blocks as they load. **Auto** measures the stars on the first frame: 1×1 when they are under 3 px FWHM, otherwise the largest of 2–4 that keeps the binned FWHM at least 2.5 px. Raw colour mosaics always bin by an even factor. Binning does *not* raise photometric signal-to-noise — an aperture sums the same photons and read noise either way — but it divides memory and time by b² and costs nothing while stars stay a few pixels wide.
- **Bayer (OSC) frames are debayered as they load.** Raw subs from a color camera — one color per pixel, with a `BAYERPAT` card, or a Bayer camera RAW file — are debayered in the worker processes, so R, G and B are measured separately (§18.14). This is what the multi-band and transformed B, V, R AAVSO exports need (§15). The saturation map and the ADC check still read the raw mosaic, whose pixels are what clips. The bin factor is the one the mosaic would get, so only the channels are added: the frames take three times the memory and disk. The method is Bilinear by default, set in the settings (§4). With **Bayer (OSC) frames** set to **Measure as mono**, the mosaic is binned by an even factor and measured as one band, as before. If the temp folder hasn't room for the color frames, they are measured as mono and a message says so. Fujifilm X-Trans RAW files are measured as mono.
- **Off the heap.** The binned frames go to a temporary file that every process maps, so a large set no longer has to fit in RAM. The file is created sparse — space is taken only as frames are written — and deleted when the window closes.
- **Startup work overlaps the file dialog.** Starting the worker processes and the GPU takes 10–20 s the first time in a session. It begins when you click Load, while you pick the files, instead of freezing the window afterwards.
- **GPU star detection.** With a CUDA, DirectML or MPS device, per-frame star catalogues (tracking and frame quality) come from the GPU detector as each frame arrives. SEP still measures the reference frame for the star list and the FWHM.

> **Which frames to load.** **Calibrated (dark + flat), unregistered frames are best**: the tool tracks the field itself, so nothing needs to be resampled. Measured on NGC660, the author's own data set of 412 frames over 7 nights (Newtonian, ASI294MM). It is the real-data example quoted throughout this page; it is not distributed and you don't need it:
>
> - **Calibrated** and **calibrated + normalised + registered** frames gave the same comparison-star scatter, 5.8–5.9 ppt. A per-frame normalisation scale cancels in the differential ratio, and resampling costs little in a \~1.5×FWHM aperture.
> - **Raw frames** (no flat) were clearly worse: 14 ppt, with 80–190 ppt steps across a meridian flip, because every star moves across \~20% vignetting when the field turns.
>
> The status line notes when raw or registered frames are loaded.

## 3. Calibration (Raw mode)

In Raw mode, two buttons let you load Master Dark and Master Flat files. Status labels flip from ❌ to ✅ when a master is successfully loaded. The dark and flat shapes must be compatible; mismatches surface as a warning and refuse the load. The masters are kept unbinned and binned to the frames' software bin when calibration runs.

**Calibrate & Align Subs** runs the full raw-to-aligned conversion on every loaded frame:

1. Subtract master dark (if loaded).
2. Divide by master flat (if loaded) via Numba-accelerated per-pixel division.
3. Expand mono to RGB-equivalent if the input is 2D.
4. Use the first processed frame as the reference, then astroalign-align every subsequent frame to it with an affine transform. See [Stellar Alignment](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stellar-Alignment) for the alignment engine details.

**Bayer (OSC) frames debayered on load** are calibrated before they are debayered, because a demosaic doesn't commute with subtraction and division. The dark and flat go on the full-size raw mosaic as each frame loads, and the frame is then debayered and binned. So the masters must be full-size raw (Bayer) masters from the same camera; a master that doesn't match a frame's size is left off that frame, with a warning. Load the masters before **Load Raw Subs** and this happens during the load. Load them afterwards and **Calibrate & Align Subs** first loads the frames again with the masters applied (the status line says so). Steps 1 and 2 are then skipped, since the frames are already calibrated.

**Save Aligned Frames** writes the calibrated and aligned stack back to disk — useful if you want to inspect intermediate frames or feed them to a different downstream tool.

## 4. The Settings dialog (wrench icon)

The orange wrench button at top-right opens the full configuration panel, organized into three sections:

> **Photometry** <br>• **SEP detection σ** (default 5.0) — threshold for star detection. Lower → more stars (including faint). Higher → only bright, well-detected sources. <br>• **Border fraction** (default 0.10) — fraction of each frame edge to exclude from detection. Stars within this border are dropped to avoid PSF truncation at frame edges and aperture-at-edge artifacts. <br>• **Aperture radius** (default Auto) — every star is measured at eight radii (0.75–3 × the median FWHM). Auto uses the radius that minimises the comparison stars' mutual scatter; or pin a multiple of the FWHM. The transit fit re-optimises the radius for its own target. <br>• **Recentre apertures** (default on) — apertures always follow the field from frame to frame; with this on, stars bright enough for a reliable centroid are also individually recentred. <br>• **Camera gain (e-/ADU)** (default Auto from EGAIN) — electrons per ADU at the gain setting you imaged with, read off the camera maker's gain chart (ZWO unity gain = 1.0); not the gain setting itself. It sets the stars' own shot noise in the error bars. It applies to calibrated float frames too, which are taken at SASpro's 0–1 = 0–65535 ADU scale. LCO/BANZAI frames (float, BUNIT = electron) are recognised automatically. <br>• **Camera ADC** (default Auto) — gain charts and EGAIN count the ADC's own steps, but a 12-bit ADC is written into a 16-bit file ×16 (14-bit: ×4), so the gain is divided by that factor. Auto reads it from raw 16-bit frames, where a 12-bit camera writes only multiples of 16. Calibrated or registered float frames can't show it, so set it by hand for those. Example: the ASI294MM is 12-bit unbinned (unlocked mode) and 14-bit at bin 2; on the NGC660 frames (unity gain, EGAIN 0.99) the sky noise measures \~0.06 e⁻ per file ADU, which is 0.99 ÷ 16. With the gain wrong, the error bars come out too small, and the per-frame noise measured from the comparison stars (§18.5b) and the fit's χ² scaling make up for it. <br>• **Software binning** (default Auto) — see §2. <br>• **Bayer (OSC) frames** (default Debayer on load) — debayer raw color frames as they load, for per-channel photometry, or measure them as mono. See §2. <br>• **Debayer method** (default Bilinear) — RCD, AHD, VNG, Edge-aware or Bilinear, the same demosaics as the Debayer tool. Use Bilinear for photometry: it builds each color only from that color's own pixels, so star colors keep their full spread. RCD, AHD and VNG make sharper images to look at, which is why stacking uses RCD, but on small stars they blend the channels and squeeze star colors together (Edge-aware slightly). On real raw subs RCD kept less than half of the stars' blue–green color spread. Squeezed colors inflate the transformation coefficients, and the transform multiplies each frame's noise by them, so transformed magnitudes come out noisier. A method saved as RCD by version 2.2.1, where it was the default, is moved to Bilinear once. <br>• **Use the GPU for star detection** (default on) — see §2. <br><br> **Ensemble Normalization** <br>• **Max comparison stars** (default 10) — size of the weighted comparison ensemble. Candidates are the brightest unsaturated stars; each is weighted by its measured stability, variables are rejected, and the best k are kept. <br><br> **Screening** <br>• **Flag only stars that stand out from the field** (default on) — see §9. <br>• **Field outlier threshold** (default 5σ) — how many robust σ above stars of similar brightness a star's statistic must be. <br>• **Flag night-to-night variability (long-period variables)** (default off) — see §7. <br><br> **Analysis (period search)** <br>• **LS samples / peak** (default 10) — Lomb-Scargle frequency grid density. <br>• **BLS min / max period** (defaults 0.05 / 2.0 days, up to 100 days) — period search range for Box Least Squares. The max is held to 95% of the time the frames span; the status line says so when that happens. <br>• Analyze sizes the BLS period grid itself (see §13, "Several nights"), so there is no "BLS # periods" setting here. <br>• **BLS min / max duration fraction** (defaults 0.01 / 0.5) — the box durations tried, as fractions of each trial period. Boxes down to 1 h are tried at every period, since a transit at a long period lasts well under 1% of it. <br>• **BLS # durations** (default 20) — number of duration samples.

## 5. Measure & Photometry — the main pipeline

Once frames are loaded (and calibrated if raw), **Measure & Photometry** runs the full detection, aperture photometry, plate-solving, and ensemble normalization pipeline. In Calibrated mode, **Load, Measure & Photometry** combines the load and run into one click.

Progress updates stream in real-time. The pipeline:

1. Pass 1: SEP detection on every frame in parallel (80% of CPU cores), with no-data (0.0) pixels masked. Records star count, FWHM and background per frame.
2. Picks the best reference frame by quality metric (highest star count / FWHM / background).
3. Plate-solves the reference frame to establish WCS. If a WCS already exists in the header, you're asked whether to use it or re-solve. XISF files always get re-solved because the embedded WCS is PixInsight's TPS approximation and can be off by 10-30" at frame corners.
4. Filters the reference-frame SEP catalog to the interior (dropping stars within the border fraction).
5. **Tracking**: an affine transform from the reference to every frame, matched on the star catalogs. The apertures follow the stars; frames are never resampled for photometry. Drift, small rotation and a 180° meridian flip are all handled; a frame that can't be matched is rejected and reported.
6. Pass 2: aperture photometry of every star on every frame at eight radii, with a sigma-clipped annulus *median* sky and per-measurement flags for saturation, frame edge / no-data borders and bad sky.
7. Weighted comparison ensemble with automatic rejection of variable comparison stars; frames where the comparison light collapses (cloud) are rejected; isolated outliers (cosmic rays, satellites) flagged.
8. Stars unusable in more than half the frames (off the edge, in no-data borders) are dropped. Saturated stars are kept and tagged so a saturated target is reported rather than silently missing.
9. For color inputs (RGB frames, and Bayer frames debayered on load), a per-channel R/G/B pass at the same tracked positions.
10. Detrending and screening of every light curve (§8, §9), then the star list and overlay.

> **LCO and other observatory data.** Rice-compressed `.fits.fz` files (BANZAI output) load directly. Times are mid-exposure from DATE-OBS/MJD-OBS + EXPTIME/2; the site comes from LATITUDE/LONGITUD/HEIGHT (or SITELAT/SITELONG and the other common spellings); SATURATE/MAXLIN mark saturated stars. Frames do not need to be pre-aligned.

## 6. The reference overlay

A second window appears showing the reference frame with every detected star circled. Click any circle to select that star in the main dialog's list. Shift-click adds to the selection. Click the main-dialog list and watch the overlay highlight update in real time (red = currently selected, yellow = flagged for dip, blue = normal). Closed it? The **Reference Frame** button (beside Find Star) opens it again without measuring again.

> **Overlay controls** <br>• **Zoom In / Zoom Out / Reset Zoom / Fit to Window** — standard zoom controls. Pan with left-click drag anywhere outside a star circle. <br>• **Stretch: ON/OFF** — toggle an automatic log-based stretch for viewing faint stars. The pixel data isn't modified; only the preview.

## 7. The star list and light curve plot

Each detected star appears in the left-column list showing its index, x,y pixel position and its robust scatter σ in ppt. Tags: **\[COMP\]** — in the comparison ensemble; **\[SAT n%\]** — saturated in n% of frames; **\[DIP …\]** / **\[VAR\]** — flagged by the screening (§9). Click one or more entries (Ctrl-click to multi-select) and the right-side plot updates with the selected light curves in distinct colors. Drag the divider between the list and the plot to give either one more room; the split is remembered. A star named by Identify Star or Find Star (§10, §11) shows its name after its number.

The plot shows:

- **Points** — the per-frame differential flux, detrended as selected.
- **Bins** (5, 10, 15 or 30 minutes, or off; 5-frame bins without timestamps) — inverse-variance weighted means with their propagated error, scaled up when the points in a bin scatter more than their error bars allow.
- For a single selected star: rejected measurements as red **×** (saturated, edge, bad frame, outlier), and the best detected dip shaded when the star is flagged. The title carries σ and the best dip's depth, significance and duration.

The x-axis shows hours since the first frame (mid-exposure UTC) when timestamps are available, or frame index when they aren't.

### Graphical and Scientific plot styles

The **Plot** selector above the chart switches between two views of the same data:

- **Graphical** — the interactive dark plot, built for browsing many stars quickly.
- **Scientific** — a publication-style figure: white background, inward ticks on all four sides, serif type, every point with its ±1σ error bar, and binned points with error bars on top. The time axis is BJD<sub>TDB</sub> at mid-exposure when the field is plate-solved (JD<sub>UTC</sub> otherwise), with a whole-day offset in the label. With all nights shown (up to six), each night gets its own panel on a broken axis with a shared flux scale; longer campaigns use one continuous axis. **Y** switches between relative flux and differential magnitude (−2.5 log<sub>10</sub> of the relative flux, brighter up). Several selected stars are stacked with vertical offsets listed in the legend instead of drawn on top of each other. The toolbar zooms and pans.

**Save Plot…** saves what is shown: the Scientific figure as a 300 dpi PNG, a PDF or an SVG (the vector formats keep text and axes sharp; the many unbinned points are rasterised to keep the file small), the Graphical plot as a PNG screenshot. The choice of style and bin width is remembered and shared with Fit Transit.

### What the error bars mean

Each point's error bar combines two terms:

- **The CCD equation** — photon noise of the target and the comparison ensemble, sky and read noise (§18.5). This needs the camera gain (§4); without it only the sky term is known.
- **Per-frame noise measured from the comparison stars** — scintillation, thin cloud, seeing-driven aperture losses, flat-field errors as the field drifts. The CCD equation knows nothing about these, but the comparison stars show them frame by frame: in a frame where they scatter more than their own photon noise allows, every star in that frame gets the extra noise (§18.5b). A passing cloud or the high-airmass end of the night therefore shows larger error bars exactly where the data are worse.

Slow, correlated systematics are not part of a point's error bar; the transit fit handles them with the red-noise factor β (§18.9b).

## 7b. Data sets spanning several nights

Frames are grouped into **observing nights**: local noon to local noon from the site longitude in the headers (or, without one, split at gaps longer than 6 h), and separately per telescope, since an LCO sequence can hand off between sites with no daytime gap. Load every night's frames together, in one Load or with **Add** when the nights sit in different folders (§2); they don't need to be registered to one another, since every frame is tracked. When there is more than one night a **Night** selector appears next to Detrend:

- **All nights** (default) — every night on one axis with the daytime gaps collapsed; dashed lines and dates mark each new night, and no line is drawn across a gap.
- **A single night** — that night alone, hours since its first frame. The list's σ and flags, the overlay highlights and the status line all switch to that night.

Detrending is fitted over all nights at once and removes only what happens *within* each night (one airmass coefficient shared by every night, or per-night time terms); each night's level is fitted but never divided out, so a long-period variable's change from night to night survives. The screening gives each night its own level, so the step between two nights is never mistaken for a dip, and, with **Settings → Screening → Flag night-to-night variability** on, flags **VAR night-to-night** when a star's night levels vary well beyond the comparison stars' own night-to-night scatter. That test is for long-period variables (Miras, semiregulars) and is off by default: a transit happens within one night, and a flat-field residual that changes from night to night trips it too. On the NGC660 data 6 of the 18 stars along one edge of the frame were flagged that way, against 7 of the other 297. Variables flagged on any night stay out of the comparison and check stars. Analyze Star uses every night (each normalised to its own median for the BLS search); Fit Transit fits one night — it opens on the selected night, or on the night that covers the predicted transit once the planet is looked up — or, with **All nights — fit together**, every night that covers a predicted transit at once (§13c).

### Meridian flips

After a meridian flip the field is turned 180° on the sensor, so every star lands on a different part of it, and any flat-field or vignetting error turns into a per-star step in brightness. On the NGC660 data that step was 8–20 ppt with a flat and 80–190 ppt without one. Each frame's pier side is read from, in order:

1. a `PIERSIDE` keyword;
2. Sequence Generator Pro's `FLIPPED` keyword, when it changes within the set;
3. the registration matrix SASpro writes into frames it registered;
4. the tracked 180° rotation of the field.

Registered frames all face the same way, so tracking alone can't see the flip in them. Every (night, pier side) segment then gets its own level in the detrending, the dip search and the outlier test. The step is divided out, and each night's level is kept. A dip box must leave enough baseline in every segment it touches, so a box can't swallow a short segment and pass its level off as a dip. Fit Transit fits a flux step for the far pier side (**fs**) when the night contains a flip, which is AstroImageJ's meridian-flip offset. The status line says when a flip was found and how.

## 8. Detrending

The **Detrend** combo in the top-right offers four options. Changing it re-screens every star immediately.

- **No Detrend** — differential flux as measured.
- **Linear** — slow drifts across the night.
- **Quadratic** — curvature as well. Can absorb part of a transit that sits mid-night; prefer Airmass or Linear when hunting transits.
- **Airmass** (default) — a term in airmass, the physical shape of residual differential extinction (EXOTIC's systematics model). Falls back to Linear when the frames carry no airmass information.

Trends are fitted in *time* with iterative 3σ clipping and divided out; a trend that would go non-positive or swing by more than 2× is refused rather than applied. The detection statistics in §9 don't use the divided curve at all — the dip search fits the same baseline jointly with the dip.

## 9. Dip and variability detection

Every star's light curve is screened for two kinds of signal, and flagged when it clears both controls:

> **Min depth / amplitude (ppt)** (default 5) — a **DIP** must be at least this deep; a **VAR** star's 10-minute-binned curve must span at least this much (5–95% range). Hot Jupiters are typically 5–25 ppt deep. <br>**Min significance (σ)** (default 7) — DIP: signal-to-noise of the best box-shaped dip, fitted jointly with the detrend baseline, against white noise *plus* the red noise measured at the dip's own duration. VAR: significance of smooth variability from the von Neumann ratio.

**Relative to the field** (on by default; Settings → Screening). Each star's dip significance, von Neumann statistic and amplitude are also compared with stars of similar brightness: the median and robust spread (1.4826 × MAD) of the same statistic among stars within ±0.5 mag, widened to at least 30 stars. A star is flagged only if it stands that many σ above them (default 5). DIP needs the dip significance to stand out; VAR needs both the von Neumann statistic and the amplitude to. This is the survey practice of Sokolovsky et al. (2017, the VaST study). Systematics shared by the whole field — seeing-dependent aperture loss, flat-field error, a meridian flip, thin cloud — raise every star's statistics together. A fixed cut then flags everything, which happened on real data before this: 281 of 321 stars flagged. The DIP entry shows how far above the field the star stands ("field +9σ").

**One night at a time.** With several nights loaded, the dip search runs on each night alone, with that night's own baseline and red noise, and All nights shows the best night's dip. A transit happens within one night, and one search across every night let the noisiest night's red noise set the bar for all of them. On NGC660 that turned a 40 ppt, 17.8σ dip into a diluted 2-hour box of 22 ppt at 6.6σ, so All nights and the single-night view showed different boxes.

**Aperture test.** Every dip candidate is re-measured at the largest aperture (3 × FWHM) against the same comparison stars. A real eclipse dims the whole star, so its depth is the same in any aperture. Light smeared out of the aperture by a change in the star's image — the telescope settling after a meridian flip, a focus shift, coma toward a corner — makes a "dip" that fades as the aperture grows. A dip whose depth at the large aperture is under half its depth at the photometry aperture, by more than 3σ, is withdrawn; the list shows it as **dip ✗ PSF** with both depths (hover over the entry for the explanation), and the plot title says so. A brighter neighbour inside the large aperture also dilutes a dip, so check blends by eye.

> **What this caught on NGC660.** A 12th-magnitude star in a corner of the frame showed a clean 40 ppt, 25-minute dip that started on the first frame after a meridian flip. Its depth was 417 ppt at r = 3.7 px, 76 ppt at the 7.4 px photometry aperture and 7 ppt at 14.7 px, and its peak brightness fell by 45% while its total flux fell by 7%: the telescope settling after the flip, not a planet. The EW eclipsing binary in the same field measured 189, 188 and 185 ppt at the same radii. Two more stars along the same edge showed the same post-flip dip on three nights, and a star on the opposite edge did it just before each flip. All of them are withdrawn; on the 485 registered frames that leaves 4 flagged stars, three of them catalogued variables.

Stars usable in fewer than half the frames (saturated or off the edge most of the time) are not judged. A flagged star with a neighbour at least a quarter as bright within two aperture radii is tagged **blend?**: the apertures share light, and the share changes with seeing, which is a common source of false variability.

Flagged stars are highlighted yellow in the list and the overlay, with the dip depth and significance in the list entry; the status bar reports the counts.

> **Checked against known variables.** On 412 NGC660 frames over 7 nights (Newtonian, ASI294MM), 13 of 315 stars were flagged on calibrated frames and 16 of 270 on calibrated + normalised + registered frames. Before these changes it was 281 of 321. Matched against VSX on a plate-solved WCS:
>
> - Both strong catalogued variables in the star list were flagged in both runs, each as DIP and VAR: an RRab (0.64 mag) and an EW eclipsing binary (0.23 mag).
> - So were the two 0.03 mag Gaia rotators that rise above the noise.
> - A saturated 8.8 mag δ Scuti was correctly kept out.
> - Five other 0.02–0.04 mag Gaia variables sit at the noise level and were not flagged.
> - Most of the remaining flags were night-to-night candidates on faint stars, many clustered along one edge of the frame. That is why the night-to-night test is now opt-in; with it off, the calibrated run flags 5 stars: the RRab, the EW, the 15.65 mag rotator, and two uncatalogued within-night dips.

> **Why red noise matters.** Ground-based light curves wander on hour timescales (transparency, seeing, guiding). Judged against white noise alone, that wander produces "dips" at high nominal significance on stars that are perfectly constant. Charging every candidate dip with the correlated noise measured at its own duration (Pont et al. 2006) is what keeps the default 7σ meaningful. On simulated 4-hour, 2-minute-cadence curves with 2 ppt white plus correlated noise, about 0.7% of constant stars exceed 7σ, while 2-hour dips of 5 ppt or more are recovered every time.

## 10. Identify Star — SIMBAD / VSX lookup

Select exactly one star, click **Identify Star…**. The tool projects the star's pixel position through the WCS to RA/Dec, queries SIMBAD within 15" of that position, and returns the best match. For contested regions where multiple catalog entries fall nearby, a scoring system prefers:

- Variable-star otypes (V\*, Mi\*, EB\*, EA\*, EW\*, RR\*, Ce\*, dS\*, SX\*, Sr\*, SR\*, LP\*, LPV, Ir\*, Pu\*, Ro\*, RS\*, BY\*, Er\*, FU\*, TT\*, Y\*O, and more) — +100 to score
- Named catalog designations (V\*, V, NSV, HD, HR, HIP, TYC, BD, CD, ASAS, ASASSN, ZTF, OGLE, GSC, PPM, SAO, WDS, WISE) — +30
- Generic Gaia designations (Gaia DR4, DR3, DR2, DR1, EDR3) — –30

Angular offset is subtracted from the score as a tiebreaker. If the best SIMBAD match still isn't flagged as variable, a VSX cone search within the same radius looks for a variable-star designation to upgrade to. The result dialog shows the ID, otype, V magnitude, and offset, with a one-click button to open the full SIMBAD page in your browser.

**The name sticks.** Once a star is identified, its name replaces "Star #N" in the plot titles and legends, the list, the Analyze Star window and Fit Transit, with the list number kept in brackets: *CSS\_J014208.2+135125 (#82)*. A match only names the star when it lies within 5″ of it; the lookup prefers a variable anywhere within 15″, and that can be a neighbour. The Gaia DR3 fallback names it when the Gaia source is within 3″. Find Star (§11) names the star it selects with the name you typed. Names last until the next Load & Measure, which numbers the stars afresh.

## 11. Find Star by name

The reverse operation: enter any SIMBAD-resolvable name (e.g. "V336 Aps", "HD 12345", "TYC 9256-617-1", "Gaia DR3 ...") and the tool resolves the name to RA/Dec, projects back through the WCS to detector pixel coordinates, and selects the nearest detected star in the list.

The matching tolerance adapts to the data: it's the maximum of 2× the median FWHM in detector pixels, 10 arcseconds converted to detector pixels using the WCS plate scale, and a 6-pixel floor. If no star is within tolerance, you get a specific diagnostic — "resolves to pixel (X,Y) but closest detected star is N pixels away" — so you know whether SEP dropped the star (faint, border, saturated) or the target isn't in frame at all.

> **When CDS is down.** Every lookup fails over across mirrors through SASpro's shared CDS health check (the same one WIMI, SFCC and the Magnitude tool use). Find Star tries SIMBAD on each mirror (Strasbourg, Harvard, IDIA), then Sesame name resolution on cds.unistra.fr and the VizieR mirrors. Identify Star tries SIMBAD, then SIMBAD's TAP endpoints directly, then VSX. If none of them names the star, it reports the nearest Gaia source — from the local Gaia library the plate solver uses (offline, instant; the name carries the library's own release, DR4 or DR3), else from Gaia DR3 on the VizieR mirrors — with its G magnitude and offset, and says whether SIMBAD was unreachable or simply has no entry. Most field stars are not in SIMBAD at all, and the Gaia offset also confirms the plate solution put the star in the right place. VSX, APASS, UCAC4 and the limb-darkening tables come from whichever VizieR mirror is answering (Strasbourg, CfA, IDIA, NAOJ, …), and a mirror that answers a catalog lookup with no rows is passed over for one that has them. For the AAVSO check star, the nearest UCAC4 star (with its APASS V) stands in when SIMBAD can't name one. The AAVSO export takes its comparison-star magnitudes from the local Gaia XP library first (the one SFCC and the Magnitude tool use), so a CDS outage doesn't touch them for stars down to G 17 (G 15 in a Gaia DR3 library installed earlier); and when neither SIMBAD nor UCAC4 answers, the library also supplies the check star, named by its position (J*hhmmss.s±ddmmss*, inside AAVSO's 20-character KNAME limit). Settings → CDS / SIMBAD → **Test now** shows which mirrors are answering.

## 12. Show Ensemble Members

All stars are normalised against one weighted comparison ensemble (§18.6) — the stars tagged **\[COMP\]**. **Show Ensemble Members** highlights them in light blue. A comparison star's own light curve is computed against the ensemble *without* itself, so a comparison can never cancel its own variability. Stars rejected from the ensemble as variable or noisy are counted in the status line.

## 13. Analyze Star — the period search

Select exactly one star, click **Analyze Star…**. A tabbed window opens with these panels:

| Tab | Shows |
|---|---|
| **Lomb-Scargle** | LS periodogram covering frequencies from 1/T<sub>span</sub> to the Nyquist limit. Peak marked in yellow. Best for continuous variability (sine-like signals, pulsators). |
| **Variable Star Fold** | The light curve folded at a period you choose: the Lomb-Scargle peak (default), twice it, the BLS period, twice that, or one you type (Custom). An EW binary's two minima put both periodograms at half its period, so use a 2 × choice for one. Phase 0 is minimum light and two cycles are shown, with 50 phase bins per cycle (yellow). The line above the plot gives the period in days and hours, the JD (UTC) of a minimum, the binned amplitude in magnitudes and how many cycles the data cover. By default the curve is the differential flux before detrending, every night at its own level, because a trend fit can take part of a slow variation with it; **Detrended** uses the main window's curve instead, which also divides out the step at a meridian flip. |
| **BLS Periodogram** | Box Least Squares periodogram, whitened (running-median background subtracted) and plotted on a per-period axis. Best peak marked in red. Best for sharp transit-shaped dips. |
| **Phase Fold** | The light curve folded at the best BLS period, in hours from mid-transit, laid out like Fit Transit: detrended points, binned means with error bars (yellow), the limb-darkened transit model (red), the BLS box (dashed) and the residuals underneath. It opens on the transit; zoom out, or click the A button, for the whole orbit. |
| **Odd / Even** | Shown when the fold has transits at both odd and even epochs. The odd and even transits are plotted side by side on shared axes, each with the model scaled to its own depth (red) and the joint model (dashed). |
| **Light Curve** | Raw calibrated curve with predicted transit centers marked by vertical dashed lines at integer multiples of the found period from t₀. |

The window title summarizes the result: `Analysis: Star #42 | P = 1.4237 d | SDE = 8.3`. Underneath, the first line is the BLS result: box duration (hours), box depth (ppt), SDE, alias penalty, and number of per-night dips detected. The second line is the transit model fitted to the fold: Rp/R\*, depth with limb darkening, T14, impact parameter b, a/R\*, Tc, how far the model stands above a flat line (σ) and the residual scatter. The third line counts the points inside the transit and the separate transits they come from. Further lines appear when they apply: the odd/even depths, nights left out of the fit, and the flip-step correction.

**A single transit.** This is the usual case: one dip, then the hunt for the next one weeks, months or years later. Analyze reports it as a result. Tc, depth and T14 are the measurement. The period is not: with one transit, the BLS period is just one of the periods the other nights don't rule out, so the summary says so.

**Box versus transit model.** BLS fits a box: the flux drops instantly, stays flat and comes straight back up. That is how it finds the period quickly, but it isn't the shape of a transit. On the fold, Analyze fits the transit model Fit Transit and EXOTIC use, at the BLS period. The planet's disc takes time to cross the edge of the star, so ingress and egress are slopes; limb darkening rounds the floor; and the model is averaged over each exposure. Before the fit, the systematics (airmass, per-night levels, the pier-side step) are refitted with the transit frames masked, so the baseline can't absorb part of the dip, and every night is set to its out-of-transit median. Limb darkening is fixed at u1 0.465, u2 0.257. For a published transit time use Fit Transit, which also runs the MCMC; the fold is for judging the candidate.

**Warnings (orange).** Analyze warns about three things:

- **Odd and even transits differ** by more than 3σ: alternating depths. That is the signature of an eclipsing binary found at half its period, whose primary and secondary eclipses fall on alternate epochs. It can also mean the period is wrong and one set of "transits" isn't a dip at all. The test needs at least one transit of each parity.
- **The aperture test fails** (§9): each transit is checked, and one that fades in a bigger aperture is a PSF change. On NGC660 the post-flip dip of #20 folds into a smooth, 18σ "transit" at 0.265 d, from one night. Its depth falls from 62 to −2 ppt between the 7.4 and 14.7 px apertures.
- **Deep or V-shaped** (Rp/R\* ≥ 0.3 or b ≥ 0.9): this is typical of an eclipsing binary. Look at 2 × P, since a W UMa's two eclipses fold onto one.

**Several nights.** The BLS period grid has to get finer as the data span grows: its step is the shortest trial duration divided by the span squared. That's about 2,000 trial periods for one night, but about 16 million for a 27-day span, which would take more than a day to compute. Analyze scans at most 100,000 periods, then re-scans each of the strongest peaks at the full resolution. The scan runs on all CPU cores, and a long one shows its progress with a Cancel button. On the 7-night NGC660 data it takes about 17 s. The W UMa binary CSS\_J014208.2+135125 (VSX period 0.31167 d) comes out at 0.15583 d, half its period. That is the expected BLS result for an eclipsing binary with two nearly equal eclipses per orbit.

> **Reading the SDE.** Signal Detection Efficiency: how many sigma above the noise floor the BLS peak sits, after whitening. SDE > 7 is a strong candidate; 5-7 is marginal (worth phase-folding to inspect); below 5 is noise-dominated. The reported SDE already has the alias penalty subtracted — alias-contaminated peaks near 0.5, 1.0, 2.0, or 3.0 days get downweighted so true planetary signals win over nightly-cadence artifacts.

## 13b. Fit Transit — EXOTIC-style transit timing

Select the host star, click **Fit Transit…**. This is the workflow of NASA JPL's Exoplanet Watch pipeline EXOTIC, implemented independently inside SASpro:

1. **Priors.** If the frames are plate-solved, known planets at the star's position are looked up automatically in the NASA Exoplanet Archive; or type a planet/host name and **Look up**. Period, reference Tc, Rp/R\*, a/R\*, inclination and eccentricity are filled in with their uncertainties, along with the predicted mid-transit time for this night. Everything stays editable.
2. **Limb darkening.** Quadratic coefficients from Claret & Bloemen (2011) for the star's Teff / log g / \[Fe/H\] and the filter (read from the FILTER keyword; LCO names like `rp` are recognised). Clear, luminance, ExoPlanet-BB and z-short have no standard band: their coefficients are averaged over that filter on your kind of camera (§18.9c), and change when you pick another filter. Luminance and UV/IR-cut filters go to AAVSO as CV.
3. **Selection.** Every aperture radius × a family of comparison sets (the weighted ensemble, its best-n subsets, and each of the best single comparisons) is fitted by least squares, and the combination with the lowest residual scatter wins — EXOTIC's selection metric.
4. **Fit.** Transit × systematics, with Tc, Rp/R\* and (by default) inclination free. Systematics default to **Auto**: every model (none, EXOTIC's airmass term a1·exp(a2·X), linear or quadratic in time, airmass + linear) is fitted, and the lowest BIC wins (§18.9b). Any model can also be picked by hand. Airmass alone can't follow a steady drift through the night: when the run is centred on the meridian, airmass is U-shaped in time. Outliers are clipped against their neighbours. Posteriors come from an affine-invariant ensemble MCMC; the photometric errors are first scaled by √χ²<sub>red</sub> (only ever inflated) and by the red-noise factor β.
5. **Results.** Tc in BJD\_TDB with its uncertainty, O–C against the ephemeris, Rp/R\*, depth, impact parameter, T14, airmass coefficients, residual RMS per point and per 10 minutes, β, and which aperture and comparison set were used.

> **Exports** <br>• **AAVSO Report…** — AAVSO Exoplanet Database format (the layout EXOTIC submits: #PRIORS / #RESULTS lines with their JSON forms, DIFF / ERR / airmass / detrend columns, BJD\_TDB). <br>• **CSV…** — time, flux, error, airmass, model, transit, systematics, detrended flux, residual, used/clipped. <br>• **Save Plot…** — Graphical: PNG screenshots of the light-curve and residual panels. Scientific: one publication figure — detrended flux with error bars, binned points and the transit model, residuals in ppt underneath, Rp/R\*, Tc, O–C and the scatter printed on the plot — as a 300 dpi PNG, PDF or SVG.

The **Plot** selector above the chart switches the dialog between the Graphical and Scientific styles (§7). The point errors in the fit carry the same per-frame noise measured from the comparison stars, re-measured for each aperture tried; the summary reports its median.

> **Times.** Every timestamp is mid-exposure (DATE-OBS + EXPTIME/2, or DATE-AVG when present) converted to BJD\_TDB for the target with the observatory site from the header. Without a site the geocentre is used (at most 21 ms error). No download is needed: astropy's bundled Earth-rotation table is used however old it is, which moves BJD by microseconds. (Up to 1.24.7 the conversion failed for any data taken more than a month after the installed astropy's table was built; such fits were in JD\_UTC, and their O–C was off by up to 9.5 min.) If the site correction fails for any other reason, the geocentre is used and the window says so. Without coordinates — no plate solve and no planet lookup — the times stay JD\_UTC and the window says so; timing databases require BJD\_TDB.

> **No known planet?** **Unknown planet: start from detected dip** seeds Tc, depth and duration from the screening's best dip, sets a nominal 3-day period and frees a/R\*. Only Tc, depth and duration are meaningful in that mode.

## 13c. Fit Transit — all nights together

When the frames span several nights (§7b), Fit Transit's **Night** list has **All nights — fit together**. Every night that covers a predicted transit is fitted at once: one transit shape shared by all of them, and each night's own mid-transit time, drifts and errors. This is the coupled fit of TransitFit (Hayes et al. 2024, MNRAS 527, 4936), built on the same transit model and sampler as the single-night fit. Several nights pin Rp/R\* and the orbit better than any one of them, a partial transit still gets a good Tc because the shape comes from the full ones, and the new ephemeris gives the windows for the next transits.

It needs the planet's **period** and **reference Tc**, from **Look up** or typed under Priors: they find each night's transit. A night is in the fit when at least 3 of its frames fall inside the predicted T14, widened by the prediction's 1σ. The others are listed under **Not in the fit** with the reason.

1. **Selection, per night.** Each night gets its own aperture and comparison set, picked as for a single night (§13b).
2. **Each night alone.** A least-squares fit per night: its own systematics model (Auto picks per night), outlier clip and error scaling (√χ²<sub>red</sub> and β).
3. **Fold.** Each night is divided by its drifts and lined up on its *own* fitted Tc, not the ephemeris, so an ephemeris that has drifted, or a real timing variation, can't smear the shape. The shared shape (Rp/R\*, and a/R\*, inclination and limb darkening where ticked) is fitted on the fold, the nights are refitted under it, and the fold is fitted again.
4. **Joint MCMC.** One sampler over the shared shape *and* every night's Tc, systematics and meridian-flip step. Each night keeps its own error model. Sampling the drifts together with the shape is what makes the shape's errors honest (§18.9d).
5. **Ephemeris.** A linear ephemeris P, T0 from the nights' Tc: from these nights alone (two or more transit epochs), and from the reference ephemeris plus these nights, where the long baseline back to the archive's Tc pins the period. When the times scatter more than their errors (χ²<sub>red</sub> > 1) the errors are scaled up to match; above 2 the summary says so: check each night's fit, or the planet's timing really varies. The next three transits are listed for both, in BJD\_TDB and UTC.

**Show** (next to Plot) switches the result between **All nights, folded** — every night divided by its own drifts, on hours from its own mid-transit, one colour per night, with the shared model — and any single night: its light curve, Tc and O–C under the shared shape. The folded summary has a table of the nights: epoch, Tc and its error, **O–C ref** (against the reference ephemeris under Priors), **O–C new** (against the ephemeris fitted to these nights), systematics model, RMS and β. Before the fit, the All nights preview shows each night on hours from its predicted mid-transit.

> **Exports in All nights mode** <br>• **AAVSO Report…** — from the folded view, one report per night into a folder you pick (the Exoplanet Database takes one transit per file); the observer details are asked once. Each report carries that night's own Tc, detrended light curve and photometry, the shared Rp/R\*, a/R\* and inclination, and a note saying they come from an N-night fit. From a single night's view, that night's report alone. <br>• **CSV…** — adds night, epoch and hours-from-mid-transit columns; every night from the folded view, the shown night otherwise. <br>• **Save Plot…** — the view shown.

Run time grows with the number of nights: the sampler carries every night's parameters, so five nights take a few minutes at the default 2000 steps, about 1.5× fitting each night on its own. Click **Cancel** (the Run Fit button while it runs) to stop.

> **When to use it.** Candidates and planets with poorly known shapes, where the shape has to come from your own nights; timing campaigns (ExoClock-style), where every Tc benefits from the shared shape; partial transits next to full ones. For a single well-characterised planet on one good night, the single-night fit gives the same Tc.

## 14. Export CSV / FITS

Standard data export of every star's light curve across every frame. The file format follows the dialog's suffix: `.csv` gets Pandas-formatted CSV with one row per frame, columns for MJD (mid-exposure UTC), AIRMASS and TRANSPARENCY (the comparison ensemble's relative throughput — clouds show up here), then STAR\_i / STAR\_i\_ERR / FLAG\_i / STAR\_i\_RA / STAR\_i\_DEC per detected star. FLAG is a bit mask: 1 edge / no-data, 2 saturated, 4 rejected frame, 8 outlier, 16 invalid flux, 32 bad sky. `.fits` gets a proper multi-HDU FITS with a LIGHTCURVE table (MJD + per-star flux + flag columns) and a STARS table (index, x, y, RA, Dec per star), plus original-header metadata (OBJECT, TELESCOP, DATE-OBS, EXPTIME, FILTER) and pipeline parameters (SEP threshold, border fraction, reference frame index, median FWHM).

## 15. Export → AAVSO — the real deliverable

Produces an AAVSO Extended Format text file ready for WebObs submission. This is where the tool stops being an analysis plaything and starts producing data someone else can use. Two export paths:

### Single-band export

For mono data or when you want one filter at a time. The flow:

1. Select one target star in the list.
2. Target name auto-resolved via SIMBAD/VSX (editable).
3. AAVSO observer code (persisted across sessions).
4. Submission format. **Exoplanet Report** opens the Transit Fit window (§13b) — the exoplanet report is written from a fit.
5. Check star auto-identified from the target's ensemble members (first with a known SIMBAD V magnitude). Fallback to manual entry if auto-ID fails.
6. Filter code chosen from AAVSO's band list, each code shown with what it means: Johnson, Cousins, tri-color (DSLR / OSC), clear, Sloan, Strömgren, Optec Wing, Pan-STARRS, near-infrared, H-alpha. AAVSO's R and I are Cousins; Johnson R and I are RJ and IJ. The FITS FILTER keyword preselects the code when it names a photometric band (V, Johnson B, Sloan r', Ha); otherwise the last code you used is preselected.

### Multi-band export (OSC color data)

Measurements the photometry rejected (saturated, edge, rejected frames, outliers) are excluded from the zero point and the reported rows.

When OSC per-channel photometry is available, Export → AAVSO offers three choices. Raw OSC subs qualify: they are debayered as they load (§2). With **Bayer (OSC) frames** set to **Measure as mono** there is no per-channel photometry, so the export goes straight to the single filter code, and its prompt says how to get B, V and R.

- **Transformed B, V, R** (recommended) — one file of B, V and R rows with `TRANS=YES`: the channels transformed to the standard Johnson B, V and Cousins R system, which is what AAVSO asks multi-filter observers to submit.
- **Untransformed TB, TG, TR** — one file of the three channels as measured, interleaved: TB (Blue), TG (Green standardized to V), TR (Red), `TRANS=NO`.
- **Single Band** — the single-band flow above.

Either multi-band file is one upload with three bands, standardized against catalog B / V / R magnitudes. The difference is color. A camera's channels are not Johnson-Cousins passbands, so without transformation a star redder or bluer than the comparison stars comes out a few hundredths to a few tenths of a magnitude off, in a different direction in each channel. On a real Dwarf mini stack (IC 63, 510 × 60 s, Astro filter), untransformed TB was off by 0.6 mag for every 1 mag of B−V. Bright held-out stars scattered 0.175 mag about their catalog B before transformation and 0.054 after.

### Transformed B, V, R

AAVSO's usual route is TG (Transformation Generator), which fits transformation coefficients from images of a standard field such as M67 or NGC 7790, and TA (Transform Applier), which applies them. Here the coefficients come from the target field itself: the local Gaia XP library gives every comparison star down to G 17 (G 15 with a DR3 library) Johnson B/V and Cousins R calibrated on Landolt standards, so every star field is a standard field. They are fitted over every frame of the export and applied frame by frame (§18.17b), and they keep TG's names (Tbv, Tb\_bv, Tv\_bv, Tvr, Tr\_vr), so you can compare them with a TG set.

- **Coefficients** are listed in the export's summary with their errors, r² and the color range of the stars that set them, and written into NOTES the way TA writes them: `|Tbv=2.2550|TbvErr=0.0250|Tb_bv=…` at the end of the field.
- **Saved per camera.** Each field's fitted set is saved under the camera, telescope and filter from the FITS header. A later field with too few comparison stars to fit its own (each coefficient needs 10 stars spanning 0.3 mag of color) uses the saved set; NOTES then says "color terms saved &lt;date>".
- **Checked at the target.** A transformation can make things worse. On a camera whose channels barely separate colors (Tbv of 4 or 5 instead of about 1, typical of a color sensor without a UV/IR-cut filter), the color term multiplies every frame's noise by that factor: it pays for bright stars and costs faint ones. So before writing a transformed band, SASpro transforms comparison stars that were held out of the fit, the ones nearest the target in brightness and color, and compares them with their catalog magnitudes, transformed and untransformed. A band is transformed only if that is no worse (within 5%); otherwise it stays TB, TG or TR with `TRANS=NO` and the summary gives both errors. Each transformed band's NOTES carry the check, e.g. "held-out check rms 0.041 vs 0.101 untransformed (N=50)". With fewer than 8 comparison stars the check can't run, and the summary says so. On David0944's ASI585MC masters of M67 and NGC 3532, this kept B untransformed for faint targets, where transforming had tripled the error, and transformed it for bright ones (§18.17c). Then the target itself is checked. A band left as measured is off from B, V or R by the color correction the transformation would apply. A transformed band carries the noise the color term adds. AAVSO asks for transformed data, so a band stays TB, TG or TR only where transforming makes each of the target's points clearly less accurate. That is when the color term adds more noise than the color error it removes, which happens when the target's color sits close to the comparison stars' on a camera with compressed colors. The summary then gives the scatter both ways and the size of the correction. A star well away from the comparison stars' colors transforms however much noise the color term adds, because the correction outweighs it.
- **Bands it can't transform stay as measured.** For example, when the comparison stars' R comes only from APASS or UCAC4, which give Sloan r', not Cousins R, R stays TR with `TRANS=NO` and the summary says why. With no usable coefficients at all, the whole file is TB/TG/TR.
- **Very red or blue targets.** If the target's color lies outside the color range of the comparison stars, its transformation is an extrapolation, and the summary says so. Expect this for Miras near minimum.
- **Check star.** KMAG is the check star transformed through the same equations, so it can be compared with its catalog B, V or R.

For each band, the calibration pipeline tries three tiers in order:

1. **Ensemble zero point** (preferred) — requires ≥3 comparison stars with catalog magnitudes in that band. Computes ZP(t) = median<sub>i</sub>(V<sub>cat,i</sub> + 2.5 log<sub>10</sub> F<sub>i</sub>(t)) per frame with MAD-based 3σ clipping. Delivers a proper AAVSO ENSEMBLE entry.
2. **Single-comparison** — when only 1-2 catalog comparisons are available in that band. Picks the brightest of them for best SNR and does classic differential photometry.
3. **Check-star fallback** — last resort when no catalog comparisons exist in that band. The check star doubles as the comparison; AAVSO can still accept the row but the CMAG and KMAG fields reflect that compromise.

Catalogs are tried in order: the local Gaia XP library, the MagTool cache (if available from a prior Magnitude Tool session on this frame), APASS DR9 (Johnson V/B + Sloan r'), then UCAC4 (same with slightly different coverage); each later tier only fills stars the earlier ones lack. Gaia XP leads because it is the better comparison catalog: it synthesizes Johnson B/V and a true Cousins R from each star's Gaia XP spectrum, calibrated against Landolt and Clem & Landolt standard stars to 0.010–0.020 mag (Magnitude tool help, §9.5), for stars from G 4 to G 17 (G 2.2 to 15 in a Gaia DR3 library installed earlier), with no network. APASS sits about 0.04 mag brighter in V with field zero points that wander by 0.01–0.09 mag, and its R is Sloan r', which put TR about 0.18 mag faint of Cousins R in testing. NOTES names the catalog behind each zero point, e.g. "vs catalog V (Gaia DR4 XP synthetic)", naming the release of the installed library, and every row that uses Gaia XP comparison magnitudes says what they are. When Sloan r' is used as the R anchor, the NOTES field includes "R anchor = Sloan r' (APASS/UCAC)" so a reviewer knows exactly what was done. Sloan r' and Cousins R differ by about 0.2 mag, so one R zero point never mixes the two: it uses whichever system more comparison stars have.

> **MERR > 1.0 handling.** AAVSO Extended Format rejects any row with MERR > 1.0 at upload — the whole file bounces. When a frame produces a valid MAG but an uncertainty outside this limit, the tool emits `MERR=na` rather than dropping the row entirely. The summary dialog at export completion reports the count per filter so you know how many rows got the na-flag treatment.

## 16. Query TESScut

If TESS has observed your target during one of its sectors, click **Query TESScut** after selecting a star. The tool downloads the target pixel file (10 arcminute cutout centered on the selected RA/Dec), builds a 2.5-pixel-radius circular aperture, extracts the light curve, clips extreme outliers, and shows the normalized flux via Lightkurve. Results are cached locally so re-querying the same target skips the download.

Useful for cross-checking ground-based variability against the much higher-cadence TESS data — if your 20-ppt dip shows up in TESS at the same period, that's independent confirmation; if TESS shows a flat line, your "candidate" is probably your own systematics.

## 16b. AAVSO Light Curves — no frames needed

**AAVSO Light Curves…** (top row, beside the Load buttons) opens a window that starts from magnitudes already measured instead of from frames. Process each night once and export it with **Export → AAVSO**; from then on the nights are combined here in seconds, so a set of thousands of subs is never measured again to add one more night. Nothing needs to be loaded in the main window. If a star is selected and named (Identify Star, Find Star), the window opens on that name.

| Source | What it reads |
|---|---|
| **Open AAVSO Files…** | AAVSO Extended Format files (what Export → AAVSO writes, single-band or TB/TG/TR, or anyone's WebObs submission), AAVSO Visual Format files, the CSV from the AAVSO website's data download, and files written by this window's **Save Data…**. Pick any number at once; opening more adds to what is loaded. Exoplanet reports carry relative flux, not magnitudes, and are refused with that reason. |
| **Download from AAVSO** | Every observation of the star in the AAVSO International Database between the two dates (or **All**), through the VSX API, which needs no login. Your own submissions are there too. The star's VSX record supplies its position, variability type, period and epoch. |

Loaded data are listed as one **series** per observer and band (and star, when there is more than one), with point and night counts; checked series are plotted and searched, and the plots show up to 8. The same observation arriving from a file and from AAVSO counts once. Fainter-than estimates (limits, not measurements) and AAVSO observations that failed validation (flag T) are left out, and the status line says how many.

- **Times.** Once the star's position is known (VSX, or the `#RA`/`#DEC` lines Export → AAVSO writes), every time is converted to BJD<sub>TDB</sub>, so JD and HJD rows share one standard — HJD − JD reaches 8.3 minutes, a sizeable phase error for a 3-hour period. Without a position the times stay as recorded, and the axis says so.
- **Light Curve tab.** The Scientific style on one magnitude scale, with optional bins (never across nights) and one panel per night for 2–6 nights. **Align series** moves every series onto the first one's median, removing the zero-point offsets between observers, bands and comparison stars. The scale ignores the most extreme 0.2 % of the points, so one wild point can't flatten the curve; the number left off scale is noted in the corner.
- **Periodogram tab.** **Find Periods** runs a Lomb–Scargle periodogram of the checked series between the two periods (the maximum is held to the span of the data), each series first centred on its own median, because observers and bands sit at different zero points. The strongest peaks are listed; click one, or click the plot, to fold at it. The VSX period is marked when known.
- **Remove nightly offsets.** Centres every night of every series on its own median before the search and the fold. Use it for short-period stars (δ Scuti, RR Lyrae, short eclipsing binaries) whose zero point drifts from night to night, never for slow variables (Miras, semiregulars), whose change from night to night is the signal. On the V336 Aps set in AAVSO, the night levels of one observer's 3.4-hour nights span 0.13 mag: unaligned, the periodogram peaks at 2.1 days; with nightly offsets removed the 0.1322-day δ Scuti period is back among the top three peaks, level with its one-cycle-per-day aliases. Long nights don't need it: another observer's 8-hour nights give 0.1320 days either way.
- **Phase Fold tab.** Two cycles with 50 binned points per cycle. Phase 0 sits at minimum light, maximum light, or the VSX epoch (maximum for a pulsator, minimum for an eclipsing binary). ×2 and ÷2 fix the usual factor of two for an eclipsing binary, whose two minima put the strongest peak at half its period; **VSX Period** folds at the catalogue value.

**Save Plot…** writes the open tab as a 300 dpi PNG, PDF or SVG; **Save Data…** writes the checked series as CSV in the AAVSO data-download layout, for opening again offline or in other software. When you publish AAVSO data, AAVSO asks for this acknowledgment: *"We acknowledge with thanks the variable star observations from the AAVSO International Database contributed by observers worldwide and used in this research."*

## 17. Workflow recipes

> **Variable-star monitoring across a session.** A session's worth of frames of a known-variable target. Mode: Calibrated Subs (e.g. Stacking Suite's Calibrated frames). Load, Measure & Photometry → the target star shows up in the list → select it → the light curve plots → the VAR flag and the list's σ show at a glance whether it varied → run Analyze Star for the LS period and its Variable Star Fold → compare to AAVSO VSX historical data → Export AAVSO to contribute your night's data.

> **TESS candidate follow-up.** A known TESS Object of Interest (TOI) with a predicted transit tonight. Image through the predicted window. Run through the full pipeline → Find Star by TOI name to select it → **Fit Transit…** — the archive lookup fills the ephemeris and shows the predicted Tc → Run Fit → **AAVSO Report…**. A null or shallow result is still useful: report it with your notes. Query TESScut after your observation for cross-validation.

> **Blind survey for new variables.** A deep stack of ordinary field frames. Load, Measure & Photometry → lower Min depth to 3-5 ppt and keep significance near 7σ (drop toward 5σ only if you are prepared to vet more false positives) → every yellow-highlighted star gets a sanity-check Analyze → the real variables show clean LS peaks and coherent phase folds; the false positives show nothing in LS and messy phase diagrams → Identify Star on each real detection → cross-check against VSX for existing designation → report any genuinely new ones via AAVSO.

> **Long-period transit vetting (BEEP-style workflow).** Multiple nights of a known candidate, from a known TESS TOI, with a predicted period and expected transit time. Load all nights' calibrated frames (Add for each further folder) → Measure & Photometry on all of them → Find Star by TOI name → Analyze Star with BLS min period set near the TESS-reported value (both period limits go to 100 d; the frames must span at least P/0.95, about 14.3 d for 13.56 d. With a narrow period window the SDE reads low, about 2.5: judge the fold and the transit model instead) → verify the detected period matches TESS to within the expected uncertainty → phase-fold → compare duration to TESS → Export AAVSO. This is the workflow that produced the Lynch et al. (2025) long-period gas-giant paper — the citizen-science confirmation of TIC 358943696.01 at P = 13.56 days.

> **Many nights of one variable, without re-measuring.** Measure each night as it comes in (Load, Measure & Photometry → select the star → Export → AAVSO) and keep the files. To see every night together, open **AAVSO Light Curves…** → Open AAVSO Files… → pick all the nightly files → optionally type the star and Download from AAVSO to put other observers' data beside yours → Find Periods → click the top peak → the Phase Fold shows all nights on one cycle. Thousands of subs are measured once, and adding a night is a few seconds.

> **Multi-band DSLR / OSC color photometry.** OSC imager (DSLR, color CMOS). Mode: Raw with masters, or Calibrated Subs if already calibrated. Load, Measure & Photometry runs the per-channel R/G/B pass automatically. Select target → Export AAVSO → opt in to multi-band export → get TB + TG + TR rows in one file, calibrated against Johnson B / V and Cousins R from the local Gaia XP library (APASS fills in stars it lacks, with Sloan r' as the R proxy and an honest NOTES annotation). One upload = three bands.

## 18. Technical details

*Star detection, aperture photometry, ensemble normalization, the period search algorithms, the AAVSO calibration tiers, and the plate-solve integration.*

### 18.1 SEP detection pipeline

Every frame is run through SEP (Barbary 2016, port of SExtractor by Bertin & Arnouts 1996) in parallel across a thread pool sized to 80% of available CPU cores. Per frame:

1. No-data (0.0) and non-finite pixels masked.
2. SEP background map and global RMS computed on the masked frame.
3. Source extraction with the user's σ threshold (default 5.0), minarea 9, deblending threshold 32; catalog sorted brightest first.
4. Per-source FWHM via FWHM = 2.3548 · √(a·b) from SEP's semi-axis measurements:

```math
\mathrm{FWHM} = 2.3548 \cdot \sqrt{a \cdot b}
```

And ellipticity:

```math
e = \sqrt{1 - (b/a)^2}
```

Per-frame stats recorded: star count, mean level, and the median FWHM of the brighter half of the unflagged detections.

### 18.2 Reference frame selection

The best reference frame is chosen by a quality metric:

```math
Q_i = \frac{N_{\mathrm{stars}}}{\mathrm{FWHM} \cdot \langle I \rangle}
```

which rewards frames with many detections, small PSFs, and low background. The frame with highest Q becomes the detection template for the rest of the pipeline — its SEP catalog defines which stars get photometered, its WCS gets plate-solved, and its star positions are carried onto every other frame by the tracking transform (§18.4).

### 18.3 Plate-solving integration

The reference frame goes to the plate solver. Three paths:

- **Existing WCS in header, non-XISF, not forcing** → user asked whether to use the header WCS (fast) or re-solve (fresh). Default is "yes, use it".
- **XISF source** → always re-solve. The XISF format embeds a TPS (thin-plate spline) WCS approximation computed by PixInsight that can be off by 10-30 arcseconds at frame corners — too imprecise for star-matching tolerances. SIP and CD/CDELT headers are stripped from the seed, keeping only CRVAL / OBJCTRA / OBJCTDEC / FOCALLEN / XPIXSZ as hints.
- **Header WCS synthesised from the mount pointing** (SASpro's `SASWCSSY` marker, or a reference point identical to the mount's RA/DEC with no solver keywords) → plate-solved without asking. Such a WCS is arcminutes off: on the NGC660 frames it put stars \~190" from their catalogue positions, which names the wrong star in VSX/SIMBAD and pulls the wrong comparison magnitudes. If the solve fails it is still used, with a warning, because it is good enough for BJD and airmass.
- **Force blind solve** enabled or no existing WCS → straight plate solve from scratch.

The `_wcs_bin_factor` is tracked throughout: a header WCS is full-resolution (so bin\_factor = the software bin when applied to our binned coordinates), solver WCS is already in binned coordinates (so bin\_factor = 1). Every pixel-to-sky conversion downstream respects this.

### 18.4 Tracking

For every frame, an affine transform from reference to frame pixels is estimated from the two SEP catalogs (brightest 60 stars): every reference–frame star pair votes for an offset, the densest offset bin wins, stars are matched within 1.5 × FWHM, and an affine is fitted to the matches by least squares with 3σ clipping. If the vote fails, the same is tried with a 180° rotation (meridian flip), then astroalign on the catalogs. A frame that can't be matched is rejected for every star.

Bright stars (centroid SNR ≥ 15) are additionally recentred with an iterative flux-weighted centroid inside 1.2 × FWHM, accepted only if it stays within 1 FWHM of the prediction. Fainter stars use the transform's prediction, which — fitted on dozens of stars — is better than their own noisy centroid.

*Before this, every frame was measured at the reference positions. Any drift walked stars out of their apertures at different times, which is how a light curve ends up swinging between zero and several times its median.*

### 18.5 Apertures, sky and errors

Radii r<sub>k</sub> = m<sub>k</sub> · FWHM with m ∈ {0.75, 1, 1.25, 1.5, 1.75, 2, 2.5, 3} (EXOTIC searches 1.5–6 Gaussian σ, the same range), minimum 1.5 px, fixed across frames. The annulus starts 2 px (or 0.5 FWHM) beyond the largest aperture and is at least 5 px wide.

Sky is the median of the annulus pixels after iterative 3σ clipping (stars and cosmic rays in the annulus are clipped out); no-data pixels never enter it. The aperture sum uses exact pixel overlap (SEP, subpix = 0):

```math
F = \sum_{\mathrm{ap}} I - A\,\tilde{s}, \qquad \sigma_F^2 = \frac{F}{g} + A\,\sigma_s^2\left(1 + \frac{A}{n_s}\right)
```

with A the aperture area, s̃ and σ<sub>s</sub> the sky median and robust scatter, n<sub>s</sub> the number of sky pixels and g the gain in electrons per data unit (§4).

**Saturation.** Saturated pixels are located on the unbinned frame, since binning averages a clipped core away. A measurement whose aperture contains one is flagged, and a star saturated in any frame can't be a comparison star. The level comes from `MAXLIN` / `SATURATE`, or from a plateau of pixels sharing the frame maximum (raw data). Calibrated, normalised or registered frames have neither: a clipped core sits at (full well − dark) / flat, which varies across the field with the flat. For those, the flat-topped star cores themselves are found: several pixels within 0.3% of a core's maximum, which an unsaturated PSF can't produce. The level is set 10% under the lowest of them, because CMOS response is already non-linear there. Before this, flat-fielded frames reported no saturation at all. On NGC660 every comparison star was then saturated, and almost every star in the field was flagged variable.

### 18.5b Per-frame noise from the comparison stars

Model: in frame j every star carries an extra fractional variance s<sub>j</sub><sup>2</sup> beyond the CCD equation, independent from star to star. A transparency change common to the whole field cancels in the differential and never appears. For each comparison star's leave-one-out curve r, the second difference d<sub>j</sub> = r<sub>j</sub> − (r<sub>j−1</sub> + r<sub>j+1</sub>)/2 removes slow trends (colour-dependent extinction, a slowly varying comparison) and has variance

```math
\mathrm{Var}(d_j) = V_{\mathrm{ccd}} + 1.5\, s_j^2 (1 + q), \qquad q = \frac{\sum w_k^2}{(\sum w_k)^2}
```

over the other comparison stars (their averaged excess). s<sub>j</sub><sup>2</sup> ≥ 0 is solved so that the median of d<sup>2</sup>/Var(d) over the comparison stars in a 5-frame window equals the median of a χ²<sub>1</sub> variable (0.455). Because it is a median, one variable comparison star or one cosmic ray can't set it. Windows never cross from one night into the next. A star's relative-flux error then becomes

```math
\sigma^2 = \sigma_{\mathrm{ccd}}^2 + f^2 s_j^2 (1 + q)
```

— its own excess plus the weighted ensemble's. The AAVSO magnitude errors add the same term (×2 in the single-comparison fallback). Binned points use the inverse-variance weighted mean, with error 1/√Σw scaled by √χ²<sub>red</sub> of the bin when that exceeds 1.

Synthetic check (simulated data only): a field with photon noise plus per-star scintillation that grows with airmass and a cloudy stretch, gain known. Normalised residuals of constant stars came out at std 0.97–1.15 in clear, cloudy and high-airmass stretches with these errors, against 1.3–2.5 with the CCD equation alone. With the gain unknown (no Poisson term), they improved from 10–24 to 1.2–1.5. The remaining excess is brightness-dependent noise that a single fractional term can't fully represent, and the transit fit's χ² scaling absorbs it.

### 18.6 Weighted comparison ensemble

Candidates are the brightest stars that are never saturated and usable in ≥ 90% of frames. Each comparison j is normalised to its own median, f<sub>j</sub>, and weighted by the inverse variance of its scatter against the ensemble of the *other* comparisons (Broeg, Fernández & Neuhäuser 2005):

```math
A(t) = \frac{\sum_j w_j f_j(t)}{\sum_j w_j}, \qquad w_j = \sigma_j^{-2}, \quad \sigma_j = \sigma_{\mathrm{rob}}\!\left[\frac{f_j}{A_{-j}}\right]
```

Comparisons whose scatter is far in excess of their photometric error (variables, blends, stars on a bad column) are rejected and the weights recomputed until the set settles; the best k are kept. Every star's differential flux is f(t)/A(t), with A<sub>−i</sub> (leave-one-out) for comparison stars. Frames where A(t) &lt; 0.25 (heavy cloud) or most comparisons are unusable are rejected.

### 18.7 Detrending

Least-squares fit of the chosen baseline (constant, linear or quadratic in time, or linear in airmass) with iterative 3σ clipping, divided out, re-normalised to unit median. Refused if the trend would leave \[0.5, 2\] over the data.

### 18.8 Measurement flags

Each (star, frame) carries a bit mask: edge / no-data in the aperture (1), saturated pixel within the largest aperture (2) — located on the *unbinned* frame from MAXLIN/SATURATE or a clipped-ADC plateau, since binning averages a clipped core away — rejected frame (4), isolated outlier (8), invalid flux (16), bad sky (32). Outliers are points more than 5σ from the median of their two neighbours on each side: a linear ramp such as ingress has zero residual against that median, so steep eclipse branches are never clipped.

### 18.9 Detection statistics

**Box search.** For trial durations D from 0.5 to 5 h and centres across the night, the model y = B·c + δ·box is solved by least squares (B = the detrend baseline), all trials at once from cumulative sums. The best box per duration is re-scored with red noise measured on the residuals of that model (box included, so a real dip does not inflate its own noise):

```math
\mathrm{SNR} = \frac{-\delta}{\sqrt{\sigma_w^2\,(G^{-1})_{\delta\delta} + \sigma_r^2(D)}}, \qquad \sigma_r^2(D) = \max\!\left(0,\; \sigma_{\mathrm{bin}}^2(D) - \frac{\sigma_w^2}{N_D}\right)
```

σ<sub>w</sub> is the point-to-point (white) noise and σ<sub>bin</sub>(D) the RMS of the residuals averaged in bins of length D (Pont, Zucker & Queloz 2006).

**Variability.** The von Neumann ratio η = δ²/s² of the baseline residuals is ≈ 2 for white noise and falls toward 0 for smooth variability; its significance is z = (2 − η)·√N / 2.

### 18.9b Transit model and fit

The model is a quadratic limb-darkened star occulted by an opaque disc, I(μ) = 1 − u<sub>1</sub>(1 − μ) − u<sub>2</sub>(1 − μ)², integrated over the occulted arcs with end-clustered Gauss–Legendre quadrature (exact to 4·10<sup>−13</sup> for a uniform disc; agrees with brute-force 2-D integration to the grid's resolution). Circular or eccentric orbits (Kepler's equation solved per point); the model is averaged over the exposure when an exposure is a significant fraction of ingress. Systematics multiply the transit:

```math
F(t) = T(t)\; c_0\, e^{a_2 (X - X_0)}\,(1 + c_1\tau + c_2\tau^2)
```

reported in EXOTIC's convention a<sub>1</sub> = c<sub>0</sub>e<sup>−a<sub>2</sub>X<sub>0</sub></sup>. Starting point: a Tc grid scan, then bounded least squares. Priors: Tc uniform within max(10σ<sub>pred</sub>, ½T<sub>14</sub>, 1 h) of the prediction; Rp/R\* uniform; inclination within ±5° (Gaussian if the archive gives an error); a/R\* fixed or Gaussian; b &lt; 1 + Rp/R\*. Errors are scaled by √χ²<sub>red</sub> (never down) and by the time-averaging red-noise factor β (Winn et al. 2008, bins of 10–30 min), then the posterior is sampled with the Goodman & Weare (2010) affine-invariant ensemble sampler; medians and 16/84th percentiles are reported.

**Automatic systematics.** Before the full fit, each systematics model (none, airmass, linear, airmass + linear, quadratic) gets a least-squares transit fit on the same points. A point that is an outlier under any model is left out of all of them, so the χ² values compare. The model is chosen by

```math
\mathrm{BIC} = \chi^2/s^2 + k \ln n
```

the criterion AstroImageJ uses for its detrend parameters. k is the number of free parameters, and s² scales the errors so the most flexible model has χ²<sub>red</sub> = 1 (never scaled down). With red noise the photometric errors are too small, and every extra term would otherwise look significant. Within ΔBIC 2 of the lowest, the model with the fewest terms wins: a term has to earn its place. Time trends are only offered when there's out-of-transit baseline on both sides of the transit (at least max(5, 10% of the points) each). With baseline on one side only, a slope trades against the depth. The summary lists every model's ΔBIC and marks the winner. If the winner isn't airmass, the AAVSO report's notes name the model; DETREND\_2 is the fitted systematics in every case.

Synthetic check (simulated only), on a night shaped like a WASP-12 b observation: −4 to +5 h around the transit, 4-min cadence, 2.2 ppt noise, meridian-centred airmass, 20 noise draws per case. A flat baseline chose none 20/20 times; an airmass extinction term chose airmass 20/20; a 4 ppt linear drift chose linear 20/20. On that drifting night the airmass-only fit put Tc 1.4 min early on average, with 58% of the true Tc values inside its 1σ errors. Auto put it 0.1 min early, with 92% inside 1σ (12 draws). Runs ending mid-transit never got a time trend.

### 18.9c Limb darkening for clear, luminance, ExoPlanet-BB and z-short

Claret & Bloemen (2011) tabulate quadratic coefficients for standard bands (Johnson–Cousins, Sloan, 2MASS) and two space missions, but not for the unfiltered and broad filters most amateur transit work uses. For those, SASpro computes the coefficients for the passband itself, in the spirit of LDTk (Parviainen & Aigrain 2015, the tool TransitFit uses), with Claret's band coefficients standing in for model spectra. Claret's u<sub>1</sub>, u<sub>2</sub> for the star's Teff / log g / \[Fe/H\] in Sloan u′g′r′i′z′ and J are interpolated linearly in wavelength (355–1235 nm) and averaged over the photon response

```math
S(\lambda) = F(\lambda)\; QE(\lambda)\; A(\lambda)\; O(\lambda)\; \lambda B_\lambda(T_\mathrm{eff})
```

F is the filter (clear: none; luminance: 400–700 nm; ExoPlanet-BB: long-pass from 500 nm; z-short: 826–920 nm; half-power points, with 15–20 nm sloped edges), QE a typical sensor (back-illuminated CMOS, IMX455/571 class, or front-illuminated CCD, KAF-8300/16803 class; DSLRs get the luminance band for their IR-cut filter), A the atmosphere at airmass 1.3, O a glass cut-off below 340 nm, and λB<sub>λ</sub> the star's photon spectrum. Each wavelength is weighted by its disc-centre intensity, I(1) ∝ S / (1 − u<sub>1</sub>/3 − u<sub>2</sub>/6), because a sum of quadratic profiles normalised at the centre is again quadratic with exactly those weights. The camera is the header's CMOS match or the camera type last chosen for an AAVSO report.

**Check.** Run over the real Kepler response, the method reproduces Claret's own Kepler coefficients (computed from model spectra) to within 0.0001 in I(μ = 0.5) at 5750 K, 0.005 at 6500 K and 0.01–0.02 at 4000–5000 K; Johnson V and Cousins R come out within 0.01 at 5750 K. On a K dwarf (4500 K) that residual moves Rp/R\* by 0.25–0.4 %, and under 0.02 % for a Sun-like star. The old stand-in — Claret's R band for any clear filter — put Rp/R\* 0.3–0.5 % low for a Sun-like star on a CMOS camera. Timing (Tc) is unaffected either way.

### 18.9d All-nights fit

The posterior sampled in §13c's joint step is

```math
\ln p = \sum_k \ln L_k(\theta,\, T_{c,k},\, s_k) + \ln \pi(\theta) + \sum_k \ln \pi(T_{c,k},\, s_k)
```

θ is the shared shape (Rp/R\*, and a/R\*, inclination, u<sub>1</sub>, u<sub>2</sub> where free), T<sub>c,k</sub> and s<sub>k</sub> night k's mid-transit time and systematics (including its flip step), and L<sub>k</sub> night k's likelihood with its own errors, already scaled by its own √χ²<sub>red</sub> and β. The shape prior is counted once. The sampler starts from the fold's least-squares shape and each night's refitted Tc and systematics, with max(24, 4 × the parameter count) walkers. Each night's result is read from the same chain: its Tc, O–C and depth carry the shape's uncertainty, and its curves come from the full night, clipped points included.

The ephemeris is a weighted least-squares line T<sub>c</sub>(n) = T<sub>0</sub> + P·n through the nights' Tc, epochs counted from the reference Tc; the combined one adds the reference Tc and period as two more measurements with their archive errors. T<sub>0</sub> is quoted at the epoch where it and P are uncorrelated, and both errors are scaled by √χ²<sub>red</sub> when that is above 1.

**Simulated check** (synthetic only; real data not yet compared). A HAT-P-32 b-like planet, Rp/R\* 0.150, five nights at 90 s cadence: four full transits, one partial, and one night with no transit. Noise: 3 ppt white plus 0.8 ppt red (AR(1), 15 min), with airmass extinction and a linear drift. The archive ephemeris was set stale, 1.5σ off in Tc and 2σ in P. Sixteen noise draws, pull = (fit − truth) / quoted error, ideally mean 0 and spread 1:

| Quantity | Pull mean | Pull spread | Single-night fit, same nights |
|---|---|---|---|
| Tc (80 transits) | −0.19 | 1.35 | 1.32 |
| Rp/R\* | \+1.0 (fit high) | 1.48 | 1.84 |
| P, these nights alone | \+0.31 | 1.02 | — |
| P, reference + these nights | \+0.21 | 0.91 | — |
| T0, these nights alone | −0.39 | 1.26 | — |
| T0, reference + these nights | −1.09 | 0.74 | — |

The partial night was always fitted and the night without a transit always left out. Sampling the drifts with the shape matters: an earlier version that froze each night's detrending and fitted the shape on the fold alone gave an Rp/R\* spread of 1.63. Under red noise all the errors still run small — the single-night fit's Tc by 1.3× and its Rp/R\* by 1.8× — and the all-nights fit inherits that from the same error model rather than adding to it. Rp/R\* comes out about 0.001 high, as it does in the single-night fit; the cause is Auto's systematics choice under red noise (it vanishes when the true systematics model is forced). The combined T0 inherits part of the stale archive's offset, the case χ²<sub>red</sub> scaling is for; the ephemeris from these nights alone does not.

### 18.10 Lomb-Scargle periodogram

Frequency grid from 1/baseline to Nyquist:

```math
\nu \in [1/T_{\mathrm{span}},\; 0.5/\Delta t]
```

Via astropy's `LombScargle.autopower` with configurable samples-per-peak density (default 10). Peak period marked on the display. Best for sinusoidal variability — pulsators, eclipsing binaries at frequency-doubled signatures, rotational signals.

### 18.11 BLS pipeline with whitening and alias penalties

Box Least Squares is where the real transit search happens. The pipeline:

1. Clean light curve: sort, positive-only, median-normalize, 6σ upper-outlier clip, re-normalize.
2. Duration grid: fractions of each trial period. The trial periods are grouped in bands 25% wide (1.25<sup>k</sup> ≤ P &lt; 1.25<sup>k+1</sup>), each searched with N durations spaced geometrically over:

```math
d \in [\min(d_{\min}\, 1.25^{k},\; 1\,\mathrm{h}),\; \min(d_{\max}\, 1.25^{k+1},\; 0.99\cdot 1.25^{k})]
```

1. BLS with SNR objective, 10× oversampling. Within each band the step is the band's shortest box / T<sub>span</sub>²; above the 100,000-period cap each band is stepped at a fixed fraction (≤ 1) of its peak width, shortest box / (T<sub>span</sub>·P) (see §13, "Several nights").
2. Whiten the raw power spectrum by subtracting a running median:

```math
P_w(T) = P(T) - \mathrm{medfilt}(P(T),\, w)
```

This removes slow trends in the periodogram baseline that would otherwise dominate SDE calculations.

1. Find the top 12 local maxima in the whitened spectrum. Peaks within 1% of each other in period are merged (same signal at different grid points).
2. For each candidate peak, do a local refinement BLS on a dense grid ±20% around that peak, picking the best SNR point. When the cap applied, the refinement covers ±1.5 coarse steps around the peak at the full resolution, measured against the coarse spectrum's background so the SDEs stay comparable.
3. Compute SDE for each refined candidate:

```math
\mathrm{SDE} = \frac{P_w - \mathrm{median}(P_w)}{\sigma_{\mathrm{MAD}}(P_w)}
```

1. Compute the alias penalty — downweighting periods near 0.5, 1.0, 2.0, 3.0 days (the diurnal cadence aliases that plague ground-based observing):

```math
\pi_{\mathrm{alias}} = \max_{a \in \{0.5, 1, 2, 3\}} \max\left(0,\; 1 - \frac{|P/a - 1|}{\tau}\right)
```

with tolerance τ = 0.02 (within 2% of an alias).

1. Final adjusted SDE:

```math
\mathrm{SDE}_{\mathrm{adj}} = \mathrm{SDE} - 1.5 \cdot \pi_{\mathrm{alias}}
```

The best SDE\_adj across all candidates wins. This is the design that prevents the "every ground-based BLS peaks at 1.0 day" problem — a true planetary signal at some real period beats a 1-day sidereal alias even if the raw BLS power at 1.0 day happens to be slightly higher.

### 18.12 Phase folding and binned curves

At the chosen period P and epoch t<sub>0</sub>, fold to \[-0.5, +0.5\]:

```math
\phi = \left(\frac{t - t_0}{P} + 0.5\right) \,\mathrm{mod}\, 1 - 0.5
```

The plot is in hours from mid-transit, φ·P·24, with the fitted Tc as the epoch. The data come from the raw target/ensemble ratio:

1. Frames within 0.75 × the box duration of a predicted mid-transit are masked. The within-night systematics (§18.7) are then refitted on the remaining frames. A baseline level is only ever fitted from out-of-transit frames; fitting a level to transit frames erased a 48 ppt eclipse in testing. So:
   - A night with fewer than 5 out-of-transit frames has no baseline and is left out.
   - When the meridian flip falls inside the transit, one pier side can be left with fewer than 5 out-of-transit frames. That night is treated as one segment, and its far-side frames are divided by the flip step. The step is the median ratio between the two sides, measured on the nights that have at least 5 out-of-transit frames on each side.
   - If no night gives a flip step, that side's frames are left out.
   The summary lists what was left out or corrected.
2. Each night is divided by the median of its out-of-transit frames.
3. A quadratic limb-darkened transit (§18.9b), averaged over the exposure, is fitted by bounded least squares, starting from a Tc grid scan. Tc, Rp/R\*, a/R\*, inclination (60–90°) and a level are free; P is fixed at the BLS period and u1, u2 at the Fit Transit defaults. A 4σ neighbour-median clip is followed by a refit. The errors quoted are from the least-squares covariance, scaled by √χ²<sub>red</sub> when the scatter exceeds the photometric errors.
4. Steps 1–3 are repeated once, with the mask set to ±(T14/2 + max(T14/4, 10 min)) from the fit. A box shorter than the transit otherwise leaves the ingress and egress in the "baseline".
5. The model's significance is √(Δχ²/χ²<sub>red</sub>), where Δχ² is the χ² of a flat line minus that of the model.

**Odd/even test** (the Kepler vetting test). Every transit epoch with at least 3 points in transit counts. The fitted shape s(t) = 1 − T(t) is kept, and only a depth scale is fitted, separately for each transit. This is linear least squares, a = Σw(1−y)s / Σws², so partial transits count.

- **Errors:** each transit's error is multiplied by √χ²<sub>red</sub> and by the red-noise β (§18.9). Both are measured on residuals with each parity at its own depth, so the difference being tested doesn't count as noise. β uses bins of ¼ to 1 × T14, because a depth averages over the whole transit and 10–30 min bins understate its error.
- **Combining:** odd and even transits are each combined into a weighted mean. Both errors are then multiplied by the Birge ratio √(χ²/dof) of the transits about their own parity's mean, with dof = transits − 2. So the errors are as large as transits of the same parity actually scatter.
- **Warning:** \|a<sub>odd</sub> − a<sub>even</sub>\| above 3σ is flagged.

Synthetic check, injected into three quiet NGC660 stars on the real timestamps, folded at half the binary's period:

- **48 / 30 ppt binary:** flagged at 4.4–10σ on all three stars.
- **48 / 44 ppt binary:** 3.2σ on the quietest star, 1.4–2.4σ on the others.
- **Equal 48 / 48 ppt binary:** 0.4–1.7σ, never flagged.
- **13 ppt planet:** 0.3–2.2σ, never flagged.

Bins are 10 minutes. For a transit shorter than 50 minutes they shrink to T14/5, but never below two exposures. Each bin is the inverse-variance mean with its propagated error, inflated when the bin scatters more than its errors (the Fit Transit binning). The BLS box is drawn dashed, centred where BLS put it. If the fit finds no transit (b ≥ 1 + Rp/R\*, or Rp/R\* &lt; 0.003), the fold shows the BLS input and the box only, and says so.

### 18.13 Night dip event detection

Independent of BLS, a per-night dip detector segments the light curve by observational gaps (default > 0.2 days):

```math
\delta = \mathrm{OOT} - \min(\mathrm{smooth}(f))
```

where OOT is out-of-transit (segment median of the smoothed curve). Required to be > max(2σ<sub>segment</sub>, 0.0008). Transit-shaped dips (down then up) get event entries. Reports per-event center time, depth, SNR, and duration. The summary line in the Analyze window reports the count — if your "candidate" shows 0 night-dip events but has a strong BLS peak, that peak is probably an alias; if it shows 5 events across 5 nights at consistent timing, you've got something real.

### 18.14 Multi-band R/G/B photometry (OSC inputs)

For color inputs, a secondary photometry pass runs the same measurement (tracked per-frame positions, the chosen aperture radius, clipped annulus sky, flags) on each R, G, B channel separately; flagged measurements are left empty. A "color" set whose three channels are identical is mono stored as RGB and is treated as mono. Bayer frames count as color inputs once debayered on load (§2): the worker debayers each mosaic with its own `BAYERPAT` (XBAYROFF / YBAYROFF applied; a camera RAW uses the pattern read from the first file), flipping a mosaic still stored bottom-up in and out as the Debayer tool does. The Bayer cards are then dropped from the frame's header, with a HISTORY line, so a frame saved from the window isn't taken for a mosaic. The result is a 3D array `raw_flux_rgb` shaped (3, n\_stars, n\_frames) with corresponding errors. Both are set to None when the input is mono, and the AAVSO exporter falls through to single-band mode.

### 18.15 AAVSO calibration — ensemble zero point

When ≥3 comparison stars have catalog magnitudes in the target band, compute a per-frame ensemble zero point:

```math
\mathrm{ZP}(t) = \mathrm{median}_i\{V_{\mathrm{cat},i} + 2.5 \log_{10} F_i(t)\}
```

Target magnitude:

```math
m_T(t) = -2.5 \log_{10} F_T(t) + \mathrm{ZP}(t)
```

The comparison set is first MAD-clipped (robust 3σ on each star's run-median ZP, with a 0.05 mag floor to prevent over-clipping tight ensembles): comparison stars with discrepant catalog magnitudes get dropped before the per-frame ZP is computed. SEM per frame:

```math
\mathrm{SEM} = \frac{1.4826 \cdot \mathrm{MAD}}{\sqrt{N}}
```

Final MERR combines target instrumental uncertainty, ZP SEM, and a systematic floor:

```math
\sigma_m = \sqrt{\left(\frac{2.5}{\ln 10} \cdot \frac{\sigma_F}{F}\right)^2 + \mathrm{SEM}^2 + \sigma_{\mathrm{floor}}^2}
```

Default floor is 0.10 magnitudes — a defensive estimate of unmodeled systematics (color terms, atmospheric variations, aperture scatter). Can be reduced to 0.05 or 0.0 if you've characterized your rig and know your actual systematic contribution. The ensemble zero point approach is standard practice for professional transit surveys and gives photometric accuracy within 0.01-0.03 magnitudes under good conditions, limited mainly by catalog magnitude accuracy.

### 18.16 AAVSO calibration — single-comparison fallback

When only 1-2 comparison stars have catalog magnitudes, pick the brightest (highest median flux — best SNR, most stable anchor):

```text
m_T(t) = c_mag - 2.5·log10(F_T(t) / F_C(t))
```

Error propagated through both flux measurements plus systematic floor. The AAVSO row's CNAME field points at the chosen comparison; KMAG field holds the independent check-star value for post-upload sanity checking.

### 18.17 AAVSO calibration — check-star fallback

Last resort when no comparison stars have catalog magnitudes in the target band. The check star doubles as the comparison. CNAME points at the check star, KMAG field is "na" because there's no independent check anymore. The NOTES field documents the tier used so a reviewer can see exactly what was done.

### 18.17b AAVSO transformation — color terms from the field

With b, g and r the instrumental magnitudes of the blue, green and red channels (g stands in for TG's v), the coefficients are those of AAVSO's TG, each fitted against the comparison stars' catalog colors:

| Coefficient | Fit |
|---|---|
| Tbv | 1 / slope of (b − g) against (B − V) |
| Tb\_bv | slope of (B − b) against (B − V) |
| Tv\_bv | slope of (V − g) against (B − V) |
| Tvr | 1 / slope of (g − r) against (V − R) |
| Tv\_vr | slope of (V − g) against (V − R) |
| Tr\_vr | slope of (R − r) against (V − R) |

Each fit uses every frame at once, with a free zero point per frame so that clouds and airmass changes can't leak into the slope:

```math
q_{ij} = Z_j + T\,c_i
```

Here q is the quantity on the left of the fit for star i in frame j, and c the star's catalog color. The fit alternates between the per-frame zero points (medians over the stars) and a weighted straight line through each star's level. A star's weight comes from its frame-to-frame scatter plus a 0.02 mag catalog color error. Stars beyond 3 robust σ of the line are clipped. Comparison stars are used only for −0.3 ≤ B−V ≤ 1.7 and −0.2 ≤ V−R ≤ 1.0, because a linear color term stops describing very red stars. A coefficient is used only if at least 10 stars set it, their colors span at least 0.3 mag (10th to 90th percentile), and its 1σ error is at most 0.05 (times \|T\| when that is above 1). The coefficient's error is the weighted-fit error, scaled up by √χ²<sub>red</sub> when the scatter exceeds the weights.

They are applied as TA applies them, with the comparison ensemble's per-frame zero points in place of a single comparison star:

```math
(B-V) = T_{bv}\,(b-g) + Z_{bv}\,,\qquad (V-R) = T_{vr}\,(g-r) + Z_{vr}
```

```math
B = b + Z_b + T_{b\_bv}\,(B-V)\,,\qquad V = g + Z_v + T_{v\_bv}\,(B-V)\,,\qquad R = r + Z_r + T_{r\_vr}\,(V-R)
```

Each Z is a per-frame ensemble zero point: for example, Z<sub>v</sub>(t) is the median over the comparison stars of V − g − T<sub>v\_bv</sub>(B − V), with the same MAD clipping and SEM as §18.15. In frames where the target has no usable blue measurement, V comes from V − R through Tv\_vr instead of being dropped. MERR carries the target's photon noise through every term, the zero points' SEMs, and each coefficient's error multiplied by the target's color offset from the comparison stars' median color. The comparison-noise and systematic-floor terms of §18.15 are added in quadrature on top.

Every field whose coefficients pass the checks saves them (QSettings `AAVSO/transform_sets`, keyed by INSTRUME \| TELESCOP \| FILTER). A coefficient the next field can't fit is taken from that saved set, and NOTES records which ones were.

### 18.17c AAVSO transformation — the held-out check

A coefficient's error says how well its slope is known, not whether transforming helps. Transforming removes a color error of about T × (the star's color offset from the comparison stars) and adds the instrumental color's noise multiplied by the coefficients, for example Tb\_bv × Tbv × σ(b − g) for B. Which is larger depends on the star. Each band is therefore checked by cross-validation before it is written. The comparison stars are ranked by brightness and dealt into folds (leave-one-out below 10 stars, 5 folds up to 60, then 3). Each fold is transformed by coefficients and zero points fitted on the other folds, exactly as the export fits them, gaps filled from the saved set. Its untransformed magnitude takes the other folds' per-frame ensemble zero point with no color term. The comparison stars nearest the target, in the band's instrumental magnitude and color (b − g for B and V, g − r for R, each scaled by the stars' robust spread; n/3 stars, 15 to 50), are compared by a robust RMS per frame about their catalog values:

```math
\mathrm{RMS} = 1.4826\;\mathrm{median}_{i,j}\,|m_{ij} - M_i|
```

Here m<sub>ij</sub> is comparison star i's magnitude in frame j, transformed or not, and M<sub>i</sub> its catalog magnitude. Unlike a standard deviation, this grows with a bias as well as with scatter, which is what matters in a report. The band is transformed when RMS<sub>transformed</sub> ≤ 1.05 × RMS<sub>untransformed</sub>. Ties go to transforming because AAVSO asks for transformed data, and a band its color term barely moves (Tr\_vr ≈ 0.05) shows the same RMS either way. Long runs are checked on 400 evenly spaced frames, since color terms are properties of the stars. The check adds about 1.5 s for 300 comparison stars.

Tested on David0944's ASI585MC + WO Zenithstar 61 masters (30 s OSC) against AAVSO standard-field photometry. Gaia XP B/V/R matched AAVSO's M67 standards to −0.003 / −0.001 / +0.003 mag with 0.006–0.008 scatter. The camera's b − g moved only 0.2 mag per magnitude of B − V (Tbv 4.3 in M67, 5.5 in NGC 3532), and turned over for the reddest stars. In NGC 3532, with 7,600 comparison stars, Tbv passed the coefficient checks, and transforming every standard star gave B errors of 0.65 mag, against 0.50 with the held-out check. In M67, with the coefficient checks loosened so that B would transform, the check kept B untransformed for 148 of 152 standards (0.10 mag, against 0.49 if all were transformed).

**Target check.** The held-out check judges the comparison stars nearest the target. Their colors spread around the target's, so it can misjudge the target itself. A band it passes is therefore checked on the target too, on the standard system. Read against B, V or R, the band as measured (TB, TG or TR) is off by the color correction the transformation would apply: the median over the run of (transformed − as measured), which is well determined however noisy the frames are. The transformed band carries the noise the color term adds. Each one's per-frame scatter comes from consecutive differences over the frames in time order, clipped at 4 MAD-sigma for cosmic rays and bad frames:

```math
\sigma = \mathrm{std}_j\left(\Delta m_j\right) / \sqrt{2}, \qquad \Delta m_j = m_{j+1} - m_j
```

The as-measured series is the target's channel plus the comparison stars' per-frame ensemble zero point against catalog B, V or R, as the TB/TG/TR rows are written. With c the color correction, the band is left as measured when

```math
\sigma_{\mathrm{transformed}} > 1.25\,\sqrt{c^2 + \sigma_{\mathrm{measured}}^2} \quad\text{and}\quad \sigma_{\mathrm{transformed}} > 0.01\ \mathrm{mag}
```

That is, each transformed point would be clearly less accurate than the as-measured one. AAVSO asks for transformed data, so near-ties transform: the 25% margin covers a color term that barely moves the band (Tr\_vr ≈ 0.05), which the scatter estimates could otherwise tip either way, and anything under 0.01 mag per frame transforms. Below 50 frame pairs it isn't checked. Consecutive differences cancel the star's slow real change. A fast change (a large-amplitude pulsator at a slow cadence) leaks into both series alike. The check fires when the target's color sits close to the comparison stars' on a camera with compressed colors, where the color term mostly adds noise. On a synthetic compressed-color camera (b − g = 0.2 (B − V)), a faint target at the comparison stars' median color scatters several times more transformed and has almost no correction to gain, so it stays TB. A bright blue target on the same camera transforms: its scatter rises from 0.010 to 0.078 mag per frame, but the correction is 0.50 mag. The check was added after David0944's run on V336 Aps (ASI585MC with a clear AR window, RCD-debayered), whose transformed V reached WebObs far noisier than his TG. That V was about 0.28 mag from his TG and scattered about 0.18 per frame, so it was the better estimate of V and would still transform. Its noise came from the RCD debayer, which squeezes star colors (§4); Bilinear, now the default, fixed it.

### 18.18 SIMBAD / VSX name resolution scoring

Variable-star otype prefixes get +100 to the match score:

```text
V*, Mi*, EB*, EA*, EW*, RR*, Ce*, dS*, SX*, Sr*, SR*, LP*, LPV,
Ir*, IR*, Pu*, Ro*, RS*, BY*, Er*, FU*, GC*, Ta*, TT*, Y*O
```

Named catalog designations get +30:

```text
V*, V, NSV, HD, HR, HIP, TYC, BD, CD, ASAS, ASASSN, ZTF,
OGLE, GSC, PPM, SAO, WDS, WISE
```

Generic Gaia designations get -30:

```text
Gaia DR4, Gaia DR3, Gaia DR2, Gaia DR1, Gaia EDR3
```

Angular offset is subtracted (closer wins). This solves a real problem: without scoring, SIMBAD's "nearest match" would often return a Gaia DR3 identifier for a star that's actually catalogued as, say, V336 Aps — Gaia has an entry for literally everything, and a plain nearest-neighbor return pollutes the exported #NAME field. The scoring plus the VSX fallback produces the right answer (the variable-star designation) when one exists.

### 18.19 Thread parallelism

Both SEP detection (pass 1) and aperture photometry (pass 2) run in parallel across a thread pool sized to 80% of available CPU cores. SEP itself is single-threaded internally so this gives real linear speedup. Per-frame tasks are completely independent (no shared state), so there's no lock contention. On an 8-core machine, a 200-frame session processes in roughly the time it takes one frame × 32 — a 6× speedup over serial execution.

> **Credits.** SASpro Variable Stars & Exoplanets — the three-tier AAVSO calibration cascade (ensemble ZP → single-comparison → check-star fallback) with per-tier NOTES annotation, the Sloan r' → R proxy flag for honesty on OSC multi-band exports, the SIMBAD/VSX scoring system that prefers variable-star designations over generic Gaia IDs, the XISF plate-solve re-solve policy, and the BLS whitening + multi-peak scanning + alias penalty workflow — are original work by **Franklin Marek** for SetiAstro Suite Pro. The time-series pipeline follows published methods: weighted comparison ensembles with variable rejection (Broeg, Fernández & Neuhäuser 2005), pink-noise detection statistics (Pont, Zucker & Queloz 2006), the time-averaging red-noise factor (Winn et al. 2008), the affine-invariant ensemble sampler (Goodman & Weare 2010), quadratic limb-darkening coefficients from Claret & Bloemen (2011, VizieR J/A+A/529/A75), the Kasten & Young (1989) airmass formula, planet parameters from the NASA Exoplanet Archive, and the transit-fit workflow and AAVSO Exoplanet Database report layout of EXOTIC (NASA JPL Exoplanet Watch) — reimplemented independently, no EXOTIC code is used. The night-dip event detection, phase-fold binning, and BLS multi-peak merging patterns derive from Kyle Lynch's "exoplanet\_ground\_telescope\_script" (BEEP collaboration), ported and extended for the SASpro integration. Standard components credited: SEP (Barbary 2016, Python port of Source Extractor by Bertin & Arnouts 1996); astropy for WCS, Time, Lomb-Scargle, BoxLeastSquares, and SkyCoord; astroquery for SIMBAD and VSX queries; Lightkurve + MAST Tesscut for the TESS cross-reference path; Gaia DR4 XP spectra, sampled with GaiaXPy 3.0.0 (doi:10.5281/zenodo.24749625), and Gaia DR3 XP spectra in libraries installed earlier (ESA Gaia mission, Gaia Collaboration) for the comparison magnitudes, calibrated on the Landolt (1992, 2009) and Clem & Landolt (2013, 2016) standard stars; APASS DR9 and UCAC4 catalogs via VizieR; and the AAVSO Extended Format specification. The Lynch, Anderson, Chaton, Fritz, Thill, Marek, Traub *"Detection of a Long-Period Gas-Giant Candidate With Citizen Scientists"* paper documenting TIC 358943696.01 (P = 13.5627 d, R<sub>p</sub> = 1.82 R<sub>Jup</sub>) is where SASpro contributes on the amateur-detection side through the Backyard Eclipsing Exoplanet Project (BEEP); the publication-grade fits in that paper are done in dedicated professional astronomy tools.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
