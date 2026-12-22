Physics-grounded colour calibration. SASpro detects stars in the plate-solved frame, matches each one to a **Gaia XP calibrated spectrum** (or a Pickles library template as fallback), integrates its spectrum through the telescope's filter/sensor/light-pollution curves to predict the expected `R/G, B/G` ratios, measures them in the image, fits a correction model, and applies it.

> **SSSC supersedes SFCC.** [SSSC](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-SSSC-%28Spectrophotometric-Standard-Star-Calibration%29) (Spectrophotometric Standard Star Calibration) gives more accurate colour. SFCC stays for existing workflows, and its window opens with a banner whose **Open SSSC** button switches over; for new images, use SSSC.

## 1. Using the tool

The window is the settings for your optical chain and one button. Pick the chain once (it is remembered), make the image you want calibrated the active view, and press **Calibrate**. SASpro finds the stars, looks up their spectra, measures them, fits the correction and applies it, then shows a one-line summary and every chart beside the settings. On a 12 Mpx frame that takes about 6–10 seconds; the first run of a session is the slower one, because SIMBAD is checked and the curve files are read once.

The image needs a plate solution. If it has none, Calibrate offers to run the plate solver first. **Undo** reverts the calibration like any other edit, so trying a different white reference is just Undo and Calibrate again.

### The settings

The **White Reference** picks the SED that defines “neutral grey” (default `G2V`, the Sun; Vega / A0V is the usual alternative). The calibrated colours are relative to it: a star with this spectrum comes out R = G = B (§2.5).

Then the actual optical chain: **R Filter**, **G Filter**, **B Filter**, **Sensor (QE)** and up to two **LP/Cut Filter** curves (e.g. an IR-cut and a light-pollution filter). `(None)` is a flat-unity curve. These are read from the shipped `sasp_data.fits` plus a per-user `usercustomcurves.fits`, and every choice is remembered. Each of the R, G and B lists shows only that channel's filters: names ending in R, G or B go to that channel, and other curves go by where their light is (below 500 nm blue, below 590 nm green, else red). Single-band narrowband filters appear in all three, so any SHO or HOO mapping works. The LP/Cut lists show luminance, UV/IR-cut, light-pollution and multi-band filters, plus single-band narrowband ones (an OSC camera with an Hα clip-in filter puts it there), but not R, G or B filters. Your own curves are placed by the **Category** and **Channel** you gave them in the [Curve Manager](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Filter-&-Sensor-Curve-Manager), or by an R, G or B at the end of the name; one with neither shows in every list. A filter a saved setting or preset puts in another list's slot still loads and stays shown there.

**Camera** picks *Mono camera + filters* or *One-shot colour (OSC) camera*. For an OSC camera, DSLR or smart telescope, choose it in **OSC camera** (type part of the name to search, e.g. `533` or `Seestar`). Its own R, G and B curves fill the R/G/B rows, greyed out, and the **Sensor (QE)** row shows `100%_QE_CURVE`: the camera's curves already hold the sensor's QE and its Bayer filters, so the sensor must not count twice. Cameras with the same sensor share its curves; each entry's tooltip names the sensor, the camera's front window and where the curves came from.

- **A camera with a UV/IR-cut window** (ZWO's colour cameras, and others whose maker says so; the tooltip tells): the window is part of its curves. Put only extra filters, such as a light-pollution or dual-band filter, in the LP/Cut rows.
- **A camera with a clear (AR-coated) window**, or one whose maker doesn't say, passes infrared, and its curves do too: put the UV/IR-cut or light-pollution filter you image through in an LP/Cut row. Left empty, the calibration assumes the infrared reached the sensor.
- **Smart telescopes** (Seestar, DWARF, Vespera, …) have one entry per built-in filter: pick the one you imaged through, e.g. *ZWO Seestar S50 (duo-band LP filter)*. Makers publish only the passbands of these filters, so their shapes are modelled from those numbers. Two sensors have no published curve at all (the DWARF DRACO's and the Seestar S30 Plus's); their entries use the typical curve of modern Sony sensors, and SSSC's later stages correct what is left. The old `IMX462_SEESTAR` sensor curve is gone; settings and presets that named it now use *ZWO Seestar S50 (UV/IR-cut filter)*.
- **DSLRs and mirrorless cameras** are whole-camera curves with the stock filter in place. A full-spectrum (modified) Canon has its own entries.

All sensor and camera curves are stored as photon QE. Sensor makers' "relative response" charts are per unit of energy, so those were converted (× 550 nm / λ), because the calibration counts photons.

Switching back to *Mono camera + filters* brings back the sensor and filters you had chosen there.

- **Filter / Sensor Curves…** — opens the [Curve Manager](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Filter-&-Sensor-Curve-Manager), the one place to add, label, edit, share and delete curves: paste columns straight from a spreadsheet or web page, import a CSV/TXT, digitize a datasheet chart (screenshot, scan or web graphic), or generate a narrowband / multi-band / broadband filter from its CWL / FWHM / peak specs. It opens with your current R/G/B, sensor and LP choices plotted, and anything you save shows up in these lists immediately. (It replaces the old *Add Custom* / *Remove* buttons.)
- **Open SASP Viewer** — plots the chain against any star; see below.
- **Background Neutralization** (default on) — before calibrating, removes each channel's pedestal and makes the sky neutral gray, from the Background Neutralization tool's automatic sky sample. The stars are then measured on that image and the colour correction is applied to it, holding each channel's median fixed, so the sky stays gray. Untick it if you have already neutralized the background with a sky sample you picked. Look at the result with a linked stretch: an unlinked stretch balances each channel on its own and hides the calibration.
- **Star detect σ** with **Auto** (default on) — the detection threshold. Auto finds it for you (§2.1); uncheck Auto to force a value.

### Narrowband filters

For narrowband data, [NBExtract](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Narrowband-Channel-Extractor-%28NBExtract%29) is still the better route: it splits the image into its lines and you treat each one as a mono image. When you do want SPCC on a narrowband image, **Narrowband…** (next to **Filter / Sensor Curves…**) builds the filters from their line and bandwidth:

- **Mono camera: one narrowband filter per channel** — pick each channel's line and FWHM, or click **SHO** / **HOO**. The filters are named by line and width (`NB_SII_3NM`, `NB_HA_3NM`, `NB_OIII_3NM`) and the camera switches to *Mono camera + filters*.
- **Multi-band filter** (dual, tri or quad band, e.g. on an OSC camera) — tick its lines and set each FWHM. It goes in an LP/Cut row, e.g. `NB_OIII_7NM+HA_7NM`, and the OSC camera stays chosen.

Use the FWHM the filter's maker publishes. In fast optics (about f/4 and faster) the passband shifts a few nm to the blue and widens: use the maker's fast-optics figures, or add 1–2 nm. The curves are flat-topped with steep sides and a 95 % peak. They are saved to your curve library, where the Curve Manager can edit them. A preset, shortcut or command line that names an `NB_` filter this computer doesn't have builds it from the name.

**Narrowband balance** appears when every channel has one narrowband filter on a mono camera:

- **White stars** (default) — the White Reference star comes out white, as with broadband filters. Each filter sees only a sliver of the star's spectrum, so the balance is set by starlight at three wavelengths.
- **Equal line flux** — the same emission-line flux through each filter gives the same signal in each channel, so the nebula shows its real line ratios (Hα usually dominates). Stars come out tinted.

Through a narrow Hα or Hβ filter (15 nm or narrower), hot stars (B−V below 0.4, or Gaia BP−RP below 0.6) are left out. Their Balmer absorption is deeper than the Gaia XP spectra show at XP's resolution, so they read fainter than their spectra predict. The cut is skipped if it would leave fewer than 20 stars.

### What Calibrate does

- **SEP detection** on the frame's luminance, with the Auto σ search of §2.1. Detections are kept only when their flux-radius is in `(0.2, 10] px`. The stars are found **once**, and the photometry later measures these same stars. (The old two-step window found them all over again in Step 2.)
- **WCS projection** of every surviving source to RA/Dec, using the header's own WCS (deprecated `RADECSYS` and `EPOCH` keywords are normalized first).
- **Bulk Gaia match** against SASpro's local Gaia library at a 3 arcsec tolerance; each hit carries a Gaia source id for its XP spectrum. The matches also check the plate solution: one that matches Gaia no better than chance stops the run and offers a blind re-solve.
- **SIMBAD region query** over a circle covering the field (with mirror failover and bounded timeouts), to tag matched stars with spectral type, main id, Johnson B/V/R magnitudes and SIMBAD's identifier list. A star SIMBAD knows but the positional Gaia match missed gets its Gaia DR3 id from that list. If SIMBAD is down, the run carries on with Gaia XP alone.
- **Pickles template match** for every SIMBAD spectral type (§2.3). Stars without a spectral type but with B and V get their letter class inferred from `B−V` (§2.3). Gaia-matched stars get **synthetic Johnson B/V/R from their XP spectrum** via `gaiaxpy.generate(system=JKC)` (cached), and a letter class from the synthetic `B−V` where SIMBAD had none.
- **Calibrators**: the stars with a Gaia XP spectrum when there are at least 50 of them; Pickles templates fill in only below that. A template picked from a SIMBAD type is a dust-free spectrum, so in a reddened field it predicts the star too blue (on ngc1333, measured/expected R/G had an IQR of 1.21–1.79 for templates against 1.02–1.05 for XP).
- **Photometry** of the **brightest 500** matched stars that have a spectrum: annulus-background-subtracted aperture sums per channel. Saturated and nearly saturated stars are left out first (§2.4).
- **The model** (§2.4) is fitted and **applied** (§2.5).

### Reading the results

The line above the charts gives the number of stars used, split into Gaia XP spectra and Pickles templates, the time the run took, the **model chosen** (slope-only / affine / quadratic) and the net R and B scalings at `x = 1`. Four charts follow.

**The residuals, before and after** (top row). Both panels plot the **fractional residual** `(measured_ratio / expected_ratio) − 1` on the y-axis against the **expected ratio** on the x-axis. Red circles are the `R/G` channel, blue squares are `B/G`. The shaded bands behind each colour are the **Q1–Q3 interquartile range** — the central half of the scatter. Grey × marks are stars **left out of the fit** as outliers (§2.4); one far off the rest is drawn at the chart's edge.

- **BEFORE (left)** — the raw situation. A horizontal cloud centred on zero means the camera is already close to right. A *sloped* trend (points high on the left, low on the right or vice versa) says the camera's response doesn't scale linearly with the true colour — precisely what SFCC is fixing. A big vertical offset (whole cloud shifted away from zero) is a flat colour cast, trivially corrected by any of the three models.
- **AFTER (right)** — the same stars after the correction. Both colours should collapse to a tight horizontal band around zero. If they do, calibration worked. If a residual tilt or curvature remains, the chosen model couldn't fit the shape — usually because the camera's response has a sharp spectral feature the quadratic can't track (narrowband interference, uncoated filter wobble). A big vertical spread with no trend means noisy photometry (short exposure, undersampled stars) rather than a bad model.
- **Shaded Q1–Q3 band shrinking vs the before panel** is the clearest sign the fit removed systematic colour error. If it doesn't shrink, the fit found nothing it could straighten — your frame was already colour-flat, or the model is wrong for your data.

**The stars** (bottom row) show the *quality* of what the field gave you.

- **Left: spectral-type histogram.** Blue bars are stars with a Pickles template matched from a SIMBAD type; orange bars overlay stars whose letter class came from `B−V` inference (SIMBAD or Gaia synthetic) because no spectral type was published. A healthy astrophotography field is bell-shaped around F / G / K with tails to A and M; a histogram that's all one letter usually means the SIMBAD query failed or the field is pathologically narrow (star cluster, galactic plane crowding). Blue dominating is good; a lot of orange means SASpro had to fall back to colour-only typing for most of the field. With dozens of types, every few bars are labelled.
- **Right: calibration-source pie.** Four mutually-exclusive buckets: **Gaia XP** (green — the star has its own calibrated spectrum, the gold standard), **Pickles via SIMBAD** (blue — typed by SIMBAD, approximated with a library SED), **Pickles via B−V** (orange — typed from colour, same approximation) and **no spectrum** (grey — not used). More green is strictly better: Gaia XP uses the star's actual spectrum. If grey dominates, your field is outside Gaia's XP coverage or your local Gaia library doesn't have the right spatial group installed — the calibration still runs, but on fewer stars.

### Shortcuts and Function Bundles

The grip at the bottom of the settings column carries the window's current settings. Drag it to the canvas for a shortcut, or into a Function Bundle for a step; drop it on an image to calibrate that image straight away, with no window. To change a step's settings, use **Edit Preset**: the form opens on the settings saved in the SPCC window. A shortcut or step keeps the settings it was made with; a step with an empty preset uses whatever the SPCC window has saved. A run from a shortcut or bundle plate-solves an image that isn't solved yet. Scripts can call it as `ctx.run_command('sfcc', {})`.

From the command line, with no window: `setiastrosuitepro process spcc -i stack.fits -o spcc.fits`. Options left out take the settings saved in this window, so a chain set up here needs none; `--sensor`, `--r-filter` and the others override them, and `setiastrosuitepro process spcc --list-curves` lists the names they take. `--osc-camera "ASI2600MC Pro"` picks an OSC camera instead of the sensor and R/G/B filters (a unique part of the name is enough; `--osc-camera mono` goes back to the filters). An unsolved image is plate-solved first.

Narrowband filters are named by line and width and need no curve: `--r-filter NB_SII_3NM --g-filter NB_HA_3NM --b-filter NB_OIII_3NM`, or `--lp-filter NB_OIII_7NM+HA_7NM` for a dual-band filter. The lines are `HA`, `HB`, `OIII`, `SII` and `NII`, or a wavelength in nm (`NB_589.0_10NM`). `--nb-balance line` picks Equal line flux, `white` White stars.

### The SASP Viewer — see your optical chain against any star

Click **Open SASP Viewer** (under the filter lists) to open a window that sends any star from the Pickles library through an optical chain and shows what each channel collects. It doesn't touch the image. It opens on SPCC's current chain (camera, sensor, filters, LP/cut filters and white reference), and pressing the button again while it is open brings it back to that chain. Changes made in the viewer are for the plot only; they never change SPCC.

SSSC opens the same viewer. SSSC solves the sensor's response from the stars, so its chain has no sensor curve and the viewer starts with **Sensor (QE)** at *(None)*; pick your sensor there to see it.

#### Controls

- **Star** — any Pickles template. Main-sequence (V) stars come first, O to M, then subgiants, giants, bright giants and supergiants; galaxies are last.
- **White reference** — the star that comes out white after calibration, as in SPCC: G2V (solar), Vega (A0V), or any other template.
- **Optical Chain** — the same rows as SPCC: **Camera** (mono camera + filters, or a one-shot colour camera from the camera list), **Sensor (QE)**, **R / G / B Filter**, **LP/Cut 1** and **LP/Cut 2**, and **Narrowband…**. An OSC camera fills R, G and B with its own colour curves and greys them out.
- The plot redraws on every change; there is no Plot button. The toolbar above the plot zooms, pans and saves the figure. Narrowband passbands are a few nm wide: zoom in to see their shape.

#### What the plot shows

**Top panel** (wavelength in nm, 350–1050):

- **Grey line** — the star's spectrum in photons (F<sub>λ</sub> × λ), scaled to its peak. A hot O or B star climbs into the blue; an M dwarf is nearly dark in the blue and climbs through the red and near infrared.
- **Solid red / green / blue lines** — each channel's system throughput, `filter × QE × LP₁ × LP₂` (with an OSC camera, the camera's curve × the LP/cut filters). These are the instrument, independent of the star.
- **Shaded areas** — the photons this star puts into each channel: the throughput times the star's photon spectrum, all three on one scale, so their areas compare. Where a shaded area sits is where that channel's signal really comes from for this star, which is often off the filter's nominal centre.
- **Dotted markers** (Hβ, O III, Hα, S II) when the chain is narrowband.

**Bottom panel — main-sequence star colours after calibration.** R/G and B/G for every main-sequence template from O5 to late M, once the white reference has been made white (log scale; 1 = white). The circled points are the chosen star. Steep curves mean the chain separates star colours well; flat curves mean it can't tell those stars apart. A narrowband SHO chain, for example, gives an almost flat R/G.

**Numbers under the plot**, per channel:

- **Effective wavelength** — the photon-weighted mean wavelength of this star's signal in the channel.
- **Share beyond 700 nm** — the share of the channel's photons that are near infrared. A large number on G or B points to an IR leak, such as a chain without an IR cut.
- **Signal relative to G** — this star's raw counts, before calibration.
- **After calibration** — this star's colour once the white reference comes out white: the colour SPCC aims to give it.
- With a narrowband chain, a line lists each channel's passbands; with an OSC camera, a line names its sensor and filter window.

The numbers use the same photon-count integrals as SPCC and SSSC (∫F<sub>λ</sub>·λ·T dλ on a 1 Å grid from 300 to 1100 nm). The old window's Vega magnitudes are gone: the colours after calibration answer the same question directly.

#### Things worth doing with it

- **See why cool stars are blue-poor.** Pick `M5V` with an ordinary RGB + IR-cut chain: the blue shaded area is nearly empty while red is tall, and the circled B/G point sits far below 1. That's why red stars look blue-starved before any colour correction.
- **Compare two filter sets on the same sensor.** Keep G2V, switch between two brands' R filters, and watch the effective wavelength and the colour track move. A steeper track separates star colours better.
- **Find your OSC camera.** Set **Camera** to one-shot colour and type part of its name (533, Seestar, Draco) to see its curves and how much near infrared each channel takes in.
- **Preview an LP filter before you buy.** Put a duo-band or broad LP filter in an LP/Cut slot and watch which star light survives. With a duo-band filter on an OSC camera, green and blue both collect O III, and the bottom panel shows how little colour is left between them.
- **Sanity-check a curve you just added.** A curve written by the [Curve Manager](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Filter-&-Sensor-Curve-Manager) or by **Narrowband…** shows up in the viewer's lists straight away. Plot it against an A0V: spikes, dropouts or a wrong-side slope mean the import captured something wrong, and you can re-run it before you calibrate with it.
- **Watch where green sits as the star cools.** Step the star from early B to late M: the green shaded area slides toward the red, because the spectrum tilts toward red through the same green filter. That's why the colour correction has to depend on the star's own colour, which is what SPCC does.

### Gradient extraction (Beta, hidden)

Not in the window: the **Run Gradient Extraction** button and its **method combo** (`poly2`, `poly3`, `rbf`) were always hidden, and the one-click window leaves them out. The code path remains (`run_gradient_extraction`). It uses the same spectra and photometry to measure a per-channel **spectrophotometric gradient** and remove it — see §2.7.

The result pane shows three side-by-side panels, one per channel, each a **divergent red/blue heatmap** of the fitted gradient surface in *magnitudes*. Panel titles report the peak magnitude for that channel so you can tell at a glance how aggressive the correction was — a 0.03 mag peak is a cosmetic tweak, a 0.3 mag peak was clamped (§2.7) because the fit tried to go further. **Yellow dots** overlay the star positions used for that channel's fit after sigma-clipping; sparse corners mean the surface is extrapolating there and should be treated with caution. The three channels usually show similar *shape* (same corner darker, same edge brighter) with different *amplitudes* — that's a real optical gradient. If the three channels show unrelated patterns, the fit is chasing noise and `poly2` is probably the right method to retry with.

## 2. Technical details

*RGB only; no narrowband. The core idea: use each star's real spectrum as a photometric standard. SIMBAD + Pickles can approximate the spectrum from a type label; Gaia XP gives you the actual observed spectrum of that star. SFCC uses XP where it has it and falls back to a hierarchical Pickles match where it doesn't.*

> **Third-party data used.** SFCC relies on **Gaia DR4 XP calibrated spectra** (ESA/DPAC; DR3 in libraries installed earlier) via `gaiaxpy` (DR4 sampled with GaiaXPy 3.0.0, doi:10.5281/zenodo.24749625), the **Pickles 1998 stellar flux library**, **SIMBAD** (CDS Strasbourg), and **SEP** (Source Extractor as a Python library). The calibration pipeline, the three-model fit, the pivot-at-median application, and all SASpro-specific heuristics below are implemented in SASpro.

### 2.1 Star detection — Auto-σ waterfall

SEP runs on the mean of the three channels. Rather than fixing a detection threshold:

```math
\sigma\in\{100,50,25,12,8,5,3\}\,,\;\text{stop at first}\;N\geq 1200
```

If no rung reaches 1200 the lowest σ is kept so there's still something to work with. Detections are filtered by flux-radius to `(0.2, 10] px` to drop galaxies/plate flaws. Only `sep.extract` is retried per rung — the one-off background estimation runs once.

The search lands on the same σ as stepping down the ladder from the top, in two or three SEP passes instead of up to seven: detection counts only grow as σ drops, so the answer is the σ that reaches 1200 while the next stricter one does not, and a quick count of image peaks picks where to start. SEP's deblender draws random numbers, so the same frame used to come back with slightly different star sizes (and so aperture radii) from one run to the next; the generator is now reseeded before every pass, and the same image always gives the same stars and the same calibration.

### 2.2 System throughput & expected integrals

The optical chain combines multiplicatively on a shared 3000–11000 Å 1-Å grid:

```math
T^{c}_{\mathrm{sys}}(\lambda)=T^{c}_{\mathrm{filter}}(\lambda)\cdot QE(\lambda)\cdot T_{\mathrm{LP}_1}(\lambda)\cdot T_{\mathrm{LP}_2}(\lambda)
```

For each star, the **expected** integrated flux through channel `c` is

```math
S^{c}_{\mathrm{star}}=\int f_{\mathrm{star}}(\lambda)\,\lambda\,T^{c}_{\mathrm{sys}}(\lambda)\,d\lambda
```

The `λ` makes it a photon count: a sensor counts photons, each of energy `hc/λ`. (Until 2026-11-28 the integrals were energy; once the white reference divides out, the difference is about 1 %.)

where `f_star(λ)` is either the Gaia XP calibrated spectrum (interpolated onto the grid) or the matched Pickles SED. Integrals are cached per `(source_id, system_key)` in an SQLite store so repeat runs are instant — `system_key` is an MD5 over the wavelength grid and the three throughputs so any filter change triggers a recompute. Reference integrals `S_ref_c` are the same formula applied to the chosen white reference (default G2V).

### 2.3 Spectral-type → Pickles template

SIMBAD spectral type (e.g. `K2III`, `B8/9V`, `M6/8III`) is matched against the available Pickles extensions by letter class, subclass, and luminosity — **exact match first**, then the nearest subclass in the same luminosity class. With no luminosity class, dwarfs come first (V, then IV, III, II, I); with no subclass, the middle of the library's subclasses for that letter. Pickles range names count as their midpoint (`B57V` is B6). Until 2026-11-28 ties went alphabetically, so a bare `G` or `K` became the supergiant `G0I` or `K01II`. When SIMBAD gives no type but SIMBAD or Gaia-synthetic Johnson magnitudes are available, the letter is inferred from `B−V`:

```text
letter = B   if B-V < 0.00
         A   if 0.00 ≤ B-V < 0.30
         F   if 0.30 ≤ B-V < 0.58
         G   if 0.58 ≤ B-V < 0.81
         K   if 0.81 ≤ B-V < 1.40
         M   if B-V ≥ 1.40
```

and the match runs again on the letter alone (so a B−V-only star picks, say, the main-sequence `K5V` rather than `K5III`).

### 2.4 Photometry & the three-model fit

The stars found at detection are measured where they were found (they are not detected a second time), capped to the brightest 500.

**Saturated stars are left out before the cap**, so it still fills. A star is left out when its core is flat-topped in any channel (4 or more pixels within 0.3 % of the channel's peak) or reaches 95 % of the brightest cores' level in any channel; the brightest cores stand for the level the frame clips at, which after darks and flats is not 1.0. A clipped core loses a different share of its light in each channel, so its colour is wrong, and a few such stars tilt the fit. The log line “Left out N saturated or nearly saturated stars” gives the count (48 on an NGC 6819 2600MC master). When nothing is saturated this costs the brightest star or two. SSSC and NBExtract use the same test.

For each kept star the aperture radii scale with the SEP semi-major axis `a`:

```math
r=\mathrm{clip}(2.5\,a,\,2,\,12)\,,\;r_{\mathrm{in}}=\mathrm{clip}(3r,6,40)\,,\;r_{\mathrm{out}}=\mathrm{clip}(5r,r_{\mathrm{in}}{+}2,60)
```

Each channel's background-subtracted flux comes from an annulus-estimated pedestal:

```math
F_c=\sum_{\mathrm{ap}}I_c-\mu^{c}_{\mathrm{bg}}\cdot A_{\mathrm{ap}}\,,\qquad \mu^{c}_{\mathrm{bg}}=\frac{\sum_{\mathrm{ann}}I_c}{A_{\mathrm{ann}}}
```

Photometry runs for all stars in one pass; stars with any non-positive channel are dropped. The result is the two measured ratios per star compared against the predicted ratios from §2.2:

```math
\mathrm{meas}_{R/G}=\frac{F_R}{F_G}\,,\quad \mathrm{exp}_{R/G}=\frac{S^{R}_{\mathrm{star}}}{S^{G}_{\mathrm{star}}}
```

SASpro then fits **three models** independently for the R and B channels and keeps the best per channel. The slope-only solution is closed-form:

```math
m=\frac{\sum_i\mathrm{meas}_i\,\mathrm{exp}_i}{\sum_i\mathrm{meas}_i^{2}}
```

and affine / quadratic are standard least-squares and polynomial fits:

```math
\mathrm{exp}=m\cdot\mathrm{meas}+b\quad(\text{least-squares})
```

```math
\mathrm{exp}=a\cdot\mathrm{meas}^{2}+b\cdot\mathrm{meas}+c
```

Each is scored by the fractional-residual RMS:

```math
\mathrm{RMS}_{\mathrm{frac}}=\sqrt{\frac{1}{N}\sum_i\!\left(\frac{\mathrm{pred}_i}{\mathrm{exp}_i}-1\right)^{\!2}}
```

and the winner minimises the sum over both channels:

```math
\min_{M\in\{\mathrm{slope},\mathrm{affine},\mathrm{quad}\}}\;\left(\mathrm{RMS}^{R}_{\mathrm{frac}}+\mathrm{RMS}^{B}_{\mathrm{frac}}\right)
```

A fractional loss is used, not absolute, because stars span orders of magnitude in flux and residuals should be measured relative to the expected value. Quadratic is only entered when there are ≥ 6 valid stars, and only kept if it predicts a positive ratio for every star it was fitted on.

#### Outlier stars are left out of the fit

Before fitting, each star's colour error is measured against one gain per channel, `k_c = median(meas/exp)`, the R/G and B/G errors added:

```math
e_i=\left|\frac{\mathrm{meas}^{R/G}_i}{k_R\,\mathrm{exp}^{R/G}_i}-1\right|+\left|\frac{\mathrm{meas}^{B/G}_i}{k_B\,\mathrm{exp}^{B/G}_i}-1\right|
```

Stars with `e` past the median plus 3 MAD are left out of all three fits (never down to fewer than 6), the same rule SSSC uses. A blend, a variable or a wrong catalogue match sits far from the rest, and a quadratic follows it. On NGC1333 (2026-12-22) one calibrator 87 % off, among stars within 8 %, turned the B/G curve over and took the blue gain from 1.05 on the stars to 0.5 on the blue nebula. Six of 65 stars were left out, and SPCC's star colours then agreed with SSSC's within 0.7 %. The log reports `[SPCC] Fit on 59 of 65 stars: 6 left out`. (Before 2026-12-22 every star was fitted.)

### 2.5 Applying the correction — pivot at median

The winning polynomial `p_c` maps a *measured* ratio to the star's *expected* ratio through the system. An expected ratio is not a colour: through Antlia R/G/B × IMX492 a G2V star expects R/G 0.76, B/G 1.04. The corrected ratio is therefore the expected ratio relative to the white reference's, and a pixel with ratio `x` (`x_R = I_R/I_G`, `x_B = I_B/I_G`) gets the gain

```math
m_c(x)=\frac{\mathrm{clip}\!\left(a_c x^{2}+b_c x+c_c,\;0.25,\;4.0\right)}{x\;\cdot\;S^{\mathrm{ref}}_c/S^{\mathrm{ref}}_G}
```

Before 2026-11-28 the gain was the clipped polynomial itself and the reference integrals were never used: a star's ratio was multiplied by its own expected ratio, a colour-dependent stretch, and the White Reference choice made no difference. Measured against each star's colour relative to G2V through the full system (87 Gaia XP stars on ngc1333), the output went from R/G 0.87, B/G 0.83 to 0.98 and 0.97.

And applied with a **pivot at the channel median** rather than at zero, so the overall channel brightness is preserved and only the colour balance moves:

```math
\mathrm{out}_c=p_c+(I_c-p_c)\cdot m_c(x_c)\,,\quad p_c=\mathrm{median}(I_c)
```

Green is the reference channel and is left unchanged. The clip at \[0.25, 4\] on the polynomial prevents extreme ratios on bright or dark pixels from driving runaway gains (e.g. a saturated red core where `G→0`).

#### Near the noise floor: a small pedestal and the calibrators' range

The gain is read from each pixel's own ratio, and after background neutralization the sky sits near 0, where that ratio is noise over noise. The gain then turned sky noise into colour, and faint nebula got a different correction from the stars. On NGC1333 blue sky noise came out at ×0.57 and faint nebula lost two thirds of its blue. Since 2026-12-22 the ratio is read the way Luminance Recombination reads its luminance: add a small pedestal (`p = 0.05`), correct, and take it off again. The median pivot commutes with the pedestal, so the round trip changes only the ratio the gain is read from:

```math
x_c=\mathrm{clip}\!\left(\frac{I_c+p\,\tilde{x}_c}{I_G+p},\;x_c^{5\%},\;x_c^{95\%}\right)
```

- The pedestal goes in the calibrators' **typical colour** `x̃` (their median ratio), not gray. A pixel lost in the noise is corrected like a typical star; a bright pixel reads its own colour.
- The ratio is **held between the 5th and 95th percentiles** of the calibrators' ratios. The polynomial says nothing outside its data. On NGC1333 the gray sky and the blue reflection nebula were bluer than nearly every calibrator, where an extrapolated quadratic can go anywhere. A pixel past the range takes the gain at its edge.

On NGC1333 stars, faint and bright nebula and the sky noise now all get the same colour change, within 0.3 %. The log names the range: `[SPCC] Gains read at the calibrators' colours: R/G 1.050–2.127 (typical 1.358), B/G 0.557–0.823 (typical 0.696)`.

### 2.6 Optional 3×3 color matrix

> Off by default and hidden in the current UI. Rarely needed once per-channel scaling is applied; mostly useful for sensors with heavy cross-channel bleed. Not recommended for narrowband.

In ratio space, with G normalised to 1, each star gives a measurement vector and a target vector:

```text
M · [F_R/F_G,  1,  F_B/F_G]^T  ≈  [S_R/S_G,  1,  S_B/S_G]^T
```

SASpro solves this by least-squares row-by-row (per output channel), then **forces the G row to `[0, 1, 0]`** so green maps to itself exactly and the matrix stays near-identity. 3σ-MAD clipping on residuals removes outliers, and the solution is **rejected** if any of:

- condition number `κ(M) > 50`,
- `|M_ii| > 3` for any diagonal entry, or
- `|M_ij| > 1.5` for any off-diagonal entry.

Applied per pixel in ratio space with G held fixed, then a **per-pixel negative fix** (shift up by `min(channels)`) and a **luminance-pivoted ceiling compression** keep the output in gamut without hard-clipping any one channel.

### 2.7 Gradient extraction (Beta)

Removes a spatially-varying colour gradient per channel using the same star catalogue. For each star and channel the **differential magnitude** is computed (no annulus — raw aperture only, since the gradient *is* the pedestal we're after), then field-median-subtracted so only the spatial variation remains:

```math
\Delta m_c(x,y)=-2.5\log_{10}\!\left(\frac{F_c}{S^{c}_{\mathrm{star}}}\right)\;-\;\mathrm{median}(\Delta m_c)
```

A 2.5σ-MAD clip removes outliers, then a 2D surface (`poly2`, `poly3`, or RBF with a thin-plate-spline kernel) is fit per channel, re-centred, and clamped to `±0.3` mag so a bad fit can't blow up the image. The correction is multiplicative in flux:

```math
\mathrm{scale}_c(x,y)=10^{-0.4\,\Delta m_c(x,y)}\,,\quad \mathrm{out}_c=I_c/\mathrm{scale}_c
```

At least 10 stars are required post-clipping, and at least 5 per channel to proceed with the fit.

### 2.8 DR4 roadmap (not shipped)

The current pipeline trusts the manufacturer's published QE curve. That curve is a room-temperature bare-die measurement; a real system's response is the *product* of sensor QE, cover glass, AR coatings, telescope throughput, atmosphere and airmass. With Gaia DR4's \~10× denser XP coverage, the plan is to drop the QE combobox entirely and **solve the effective system response** `R(λ)` directly from the stellar population — the same approach Gaia uses internally for its own photometric calibration (Carrasco et al. 2021, Riello et al. 2021). Filters stay as inputs; QE becomes a solved output, with the matrix of star / channel observations providing the overconstrained system.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
