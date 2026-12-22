**No-QE-curve color calibration.** SSSC solves the camera's true effective response `R(λ)` from the stars already in the image — compared against real measured spectra from the Gaia mission — rather than taking a sensor QE curve as an input. Filter curves stay as inputs; everything else (sensor QE at operating temperature, AR coating, optics, atmosphere) is absorbed into `R(λ)` and solved empirically. Each run's solution is kept in a per-rig session history.

> **Published method.** SSSC is a SetiAstro invention, documented in a formal whitepaper: <br> Marek, F. (2026). *Spectrophotometric Standard Star Calibration: An Empirical System-Response Approach to Astrophotographic Color Calibration*. Zenodo. [doi:10.5281/zenodo.23107662](https://doi.org/10.5281/zenodo.23107662). Wiki page: [GitHub Wiki](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-SSSC-%28Spectrophotometric-Standard-Star-Calibration%29).

## 1. Using the tool

The window is the settings for your optical chain and one button. Pick the filters once (they and the **Camera / Rig** label are remembered), make the image you want calibrated the active view, and press **Calibrate**. SSSC finds the stars, looks up their spectra, measures them, solves the system response, applies the correction, and shows a summary and every chart beside the settings. On a 12 Mpx frame that takes about 6–11 seconds; the first run of a session is the slower one. Continuing a long-term calibration on the same equipment is just “open, Calibrate”.

SSSC needs a plate solution to map pixels to sky coordinates. If the active document already has a WCS it's used directly; otherwise Calibrate offers to run the plate solver first. **Undo** reverts the calibration like any other edit.

### The settings

- **White Reference** — the star that should come out white (R = G = B). Default G2V, the Sun. The correction divides every star's expected colour by this star's, through the same filter curves (§2.4). It does *not* affect the solved R(λ).
- **Camera** — *Mono camera + filters*, or *One-shot colour (OSC) camera*. For an OSC camera, DSLR or smart telescope, choose it in **OSC camera** (type part of the name, e.g. `533` or `Seestar`): its own R, G and B curves fill the R/G/B rows, greyed out. Those curves are the Bayer filters times the sensor's QE (and the camera's UV/IR-cut window, where it has one), so SSSC solves for what the published curves leave out rather than for the whole QE. A camera with a clear (AR) window passes infrared: put the UV/IR-cut or light-pollution filter you use in an LP/Cut row. Each camera's tooltip names its sensor, window and the curves' source; switching back to mono brings your filters back. The [SPCC help](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Spectral-Flux-Color-Calibration-%28SFCC%29) (§1, The settings) has the details.
- **R / G / B Filter** — the channel filter curves. Reliable interferometric data for these is published by every reputable filter vendor, so filter curves *are* an input to SSSC — the only input it takes about the optics. Each of the R, G and B lists shows only that channel's filters: names ending in R, G or B go to that channel, and other curves go by where their light is (below 500 nm blue, below 590 nm green, else red). Single-band narrowband filters appear in all three, so any SHO or HOO mapping works. The LP/Cut lists show luminance, UV/IR-cut, light-pollution and multi-band filters, plus single-band narrowband ones (an OSC camera with an Hα clip-in filter puts it there), but not R, G or B filters. Your own curves are placed by the **Category** and **Channel** you gave them in the [Curve Manager](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Filter-&-Sensor-Curve-Manager), or by an R, G or B at the end of the name; one with neither shows in every list. A filter a saved setting or preset puts in another list's slot still loads and stays shown there.
- **LP/Cut 1 & 2** — any light-pollution or cut filters in the light path. These multiply into all three channels.
- Notice there is **no sensor QE picker** — that's the whole point. SSSC is *solving* for the QE, so it can't be an input.
- **Filter / Sensor Curves…** opens the [Curve Manager](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Filter-&-Sensor-Curve-Manager) — paste a curve, import a CSV, digitize a datasheet chart or generate a bandpass; new curves appear in the filter lists immediately. **SASP Viewer** opens the curve explorer on SSSC's optical chain (see the SPCC documentation for details). SSSC's chain has no sensor curve, so the viewer starts with **Sensor (QE)** at *(None)*; pick your sensor there to see it. It is also the quick way to sanity-check a custom filter curve you just added.
- **Session History → Camera / Rig** — free-text label such as `IMX492 · EdgeHD f/7`. Together with the filter selections this uniquely identifies the imaging train, and separates the saved `R(λ)` history per sensor/optical train so that solutions from different rigs sharing a filter set don't mix. Leave blank if you only have one setup. See *Session memory* below. <br>The **▾** button next to it lists every rig you have named, newest first, with its filters and number of runs. Pick one and SSSC fills in its name, its camera (mono + filters, or the OSC camera) and its R, G, B and LP/Cut filters from its latest run, so switching between setups doesn't mean picking everything again. A rig name used with two filter sets is listed twice. Typing a new name still starts a new rig.
- **Background Neutralization** (default on) — before calibrating, removes each channel's pedestal and makes the sky neutral gray, from the Background Neutralization tool's automatic sky sample. The stars are then measured on that image and the correction is applied to it, holding each channel's median fixed, so the sky stays gray. Untick it if you have already neutralized the background with a sky sample you picked. Look at the result with a linked stretch: an unlinked stretch balances each channel on its own and hides the calibration.
- **Advanced** (folded away; click to open):
  - **Star σ** + **Auto** — identical to the SFCC detection threshold control. Auto is on by default.
  - **R(λ) ctrl pts** — resolution of the Stage-3 solved response curve, per channel: **8** (default, good for 200–600 stars), **12** (finer, ∼600+ stars), **16** (high resolution, ∼1000+ stars). More points on too few stars fits noise, not your system. Leave at 8 unless you have a dense field.
  - **Max stars** — max stars used for photometry (default 500). Stars are chosen brightest-first with Gaia-spectrum stars prioritized; dim stars add noise, not accuracy. Saturated and nearly saturated stars are left out before the count is filled.

### Narrowband filters

For narrowband data, [NBExtract](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Narrowband-Channel-Extractor-%28NBExtract%29) is still the better route: it splits the image into its lines and you treat each one as a mono image. When you do want SSSC on a narrowband image, **Narrowband…** (next to **Filter / Sensor Curves…**) builds the filters from their line and bandwidth:

- **Mono camera: one narrowband filter per channel** — pick each channel's line and FWHM, or click **SHO** / **HOO**. The filters are named by line and width (`NB_SII_3NM`, `NB_HA_3NM`, `NB_OIII_3NM`) and the camera switches to *Mono camera + filters*.
- **Multi-band filter** (dual, tri or quad band, e.g. on an OSC camera) — tick its lines and set each FWHM. It goes in an LP/Cut row, e.g. `NB_OIII_7NM+HA_7NM`, and the OSC camera stays chosen.

Use the FWHM the filter's maker publishes. In fast optics (about f/4 and faster) the passband shifts a few nm to the blue and widens: use the maker's fast-optics figures, or add 1–2 nm. The curves are flat-topped with steep sides and a 95 % peak. They are saved to your curve library, where the Curve Manager can edit them. A preset, shortcut or command line that names an `NB_` filter this computer doesn't have builds it from the name.

**Narrowband balance** appears when every channel has one narrowband filter on a mono camera:

- **White stars** (default) — the White Reference star comes out white, as with broadband filters. Each filter sees only a sliver of the star's spectrum, so the balance is set by starlight at three wavelengths.
- **Equal line flux** — the same emission-line flux through each filter gives the same signal in each channel, so the nebula shows its real line ratios (Hα usually dominates). Stars come out tinted.

Through a narrow Hα or Hβ filter (15 nm or narrower), hot stars (B−V below 0.4, or Gaia BP−RP below 0.6) are left out. Their Balmer absorption is deeper than the Gaia XP spectra show at XP's resolution, so they read fainter than their spectra predict. The cut is skipped if it would leave fewer than 20 stars. SSSC stops at Stage 1 with narrowband filters: its later stages fit how the response changes with a star's broadband colour, which a narrowband filter barely sees (§2.2).

### What Calibrate does

Finding the stars and their spectra is mechanically identical to SFCC (same auto-σ SEP search, same bulk Gaia-library match and plate-solution check, same SIMBAD query, same B−V letter inference, same synthetic Johnson B/V/R via `gaiaxpy`) — see the SFCC doc. The stars are found once and measured where they were found; the old two-step window detected them all over again for the solve. The calibrators are the stars with a Gaia XP spectrum; Pickles templates (from SIMBAD spectral types) fill in only when there are fewer than 50 of them, because a template is a dust-free spectrum and predicts a reddened star too blue. Saturated and nearly saturated stars are left out before the **Max stars** count is filled, with the same test as SPCC's (see the SPCC doc, §2.4): a clipped core gives the star a wrong colour, and a few of them tilt the fit. The log line “Left out N saturated or nearly saturated stars” gives the count. Then the calibrators are measured, the response is solved at the highest bootstrap stage the field supports (§2.2), the correction is applied, and the solution is saved to the session history.

### Session memory — the long game

SSSC accumulates calibration quality across runs. Every solve is saved, keyed on the filter + camera combination, into the Gaia XP sqlite cache:

- The **Session History** box always shows which session the current settings select, and follows every filter or Camera / Rig change as you make it:
  - the 8-character **session id**, the filter set, any LP filters and the camera / rig name;
  - how many runs it holds over how many nights (nights come from each image's DATE-AVG / DATE-OBS) and the best run so far;
  - the last run: its image, stage, star count and residual RMS.
  For example: *“Session 7a3f2b1c · ANTLIA\_V\_PRO\_SERIES R/G/B · ‘IMX492 · EdgeHD’ / 4 runs, 3 nights · best: Stage 3 from 487 stars / Last: ngc1333.fits · Stage 3 · 487 stars · RMS 0.0175”*. A new camera name starts a new session. When a name has no runs yet but the same filters have runs under another name, the box says so, so a typo or a renamed rig does not silently start over.
- **View History…** opens every saved run of the session (and of the others, from the Session list at the top): a table of date, image, stage, stars, B−V range, RMS, the R and B gains, white reference and airmass; a plot of every Stage 3 run's `R(λ)` control values with their ±1σ bars and, once there are two or more, their weighted mean (§2.6); and the R/B gains run by run. **Delete Run** removes the selected run(s) only, for one bad night that should not count.
- Every Stage 3 solve is stored with the uncertainty of each control value, ready for the multi-night Stage 4, which will combine sessions and separate the hardware from the atmosphere (§2.7). Each run is solved exactly on its own stars; an earlier session does not change it.
- **Clear History** wipes all saved solutions for the current session id (with confirmation). Use it when the optical train changes and the accumulated curve is no longer physically valid.

Over several nights of imaging with the same rig, the history builds the data for your actual rig-specific R(λ) — a measurement no datasheet could give you. See §2.7 for the endgame.

### Reading the results

The lines above the charts give the star count (Gaia XP spectra and Pickles templates), the time the run took, the stage reached, the B−V range, the residual RMS, how many runs the session has, the gains, and how many more stars (if any) stand between you and Stage 3. The report below has six panels: the four diagnostics, and in the right-hand column the same two star charts SFCC shows (the spectral-type histogram and the calibration-source pie; see the SFCC doc for reading them). The suptitle names the stage reached, star count, and per-stage RMS waterfall.

An amber warning under the summary means the stars do not follow the chosen filter curves (the scalar Stage 1 fit leaves more than 8 %; about 2 % is normal). The usual cause is a colour camera whose curves don't match how it was used: pick the camera under **Camera**, and if it has a clear window, add the UV/IR-cut or light-pollution filter you image through as LP/Cut.

#### Panel 1 — Measured response per channel

The headline plot. For **Stage 3** each channel's measured response is drawn as a solid colored line (R red, G green, B blue): its filter curve times the solved `R(λ)`, scaled so that where the stars agree with the filter curve the solid line lies on the dotted one. Where it leaves the dotted curve, the stars say the channel responds more or less there than the curve does. The three filter curves are dotted and shaded faintly behind. (Before 2026-12-21 the panel drew `R(λ)` by itself across each curve's whole range, held flat past its outer points, which looked as if light far outside a filter's band counted fully.) For **Stage 1/2** a single stitched dashed grey composite is drawn instead, because the stages don't solve for the detailed shape. If a manufacturer QE curve is passed in (not by default), it's overlaid in dashed amber for comparison. This panel is the plot that *replaces the QE datasheet*: it's what the solver saw, through this camera, on this night. A healthy Stage 3 result shows three smooth response lobes, one per channel, each following its own filter curve closely, without wild spikes or dropouts.

#### Panel 2 — Residuals before / after

Scatter of fractional residuals `(meas/exp − 1)` in R/G and B/G ratio space vs expected ratio, four series: dark circles for *before* correction (what the raw image showed), lighter triangles for *after*. The before clouds should sit off the zero line (that's the colour error SSSC is fixing); the after triangles should collapse to a tight band on zero. The horizontal dashed line is the perfect-calibration reference. If a residual slope or curvature remains, the curves (or the model) do not describe this camera well.

#### Panel 3 — Calibration quality by stage (the waterfall)

A horizontal bar chart with one row per bootstrap stage. Each bar is the stars' **colour error after that stage's correction**: every star's corrected R/G and B/G against its expected colour, the RMS of the fractional differences. **Shorter is better**. Every bar is the same measure on the same stars, so the bars compare directly (§2.3). Stages that ran show as coloured bars with their number. Stages that did not run show as faint placeholder bars with an italic note (*“need 142 more stars”* or *“DR4 + multi-night”*).

A Stage 3 run colours the image with Stage 2's colour model (§2.5, *What drives the pixel correction*), so its bar is the same length as Stage 2's and says so. What Stage 3 adds is the measured `R(λ)` in Panel 1. How well that fits the stars is on Panel 1's legend, beside the flat curves' fit to the same stars. That number is measured on the stars' measured colours, so it is not comparable with the bars. Until 2026-12-21 the Stage 3 bar *was* that number, on fewer stars, and it often drew longer than Stage 2's although the image was the same.

#### Panel 4 — Calibrator spectral coverage

Histogram of the `B−V` colour index of the valid calibrator stars, with the actual range used marked by two orange dashed lines. A good Stage 3 field looks like a broad hump covering roughly `-0.3` to `+1.8` — hot O/B stars pin the blue edge of each filter, cool K/M stars pin the red edge, together they triangulate the shape of `R(λ)`. If the title says *“need N more stars for Stage 3”* this panel is where you'll see whether to point at a denser field (add stars) or a wider colour spread (add span).

### After apply

Calibrate commits the calibrated image as an “SSSC Calibrated” step; the metadata records the stage reached, star count, residual RMS, gains, B−V range and session id for traceability.

### Shortcuts and Function Bundles

The grip at the bottom of the settings column carries the window's current settings. Drag it to the canvas for a shortcut, or into a Function Bundle for a step; drop it on an image to calibrate that image straight away, with no window. To change a step's settings, use **Edit Preset**: the form opens on the settings saved in the SSSC window. A shortcut or step keeps the settings it was made with; a step with an empty preset uses whatever the SSSC window has saved.

A run from a shortcut or bundle plate-solves an image that isn't solved yet, and is saved to the session history like a run from the window. Scripts can call it as `ctx.run_command('sssc', {})`.

From the command line, with no window: `setiastrosuitepro process sssc -i stack.fits -o sssc.fits`. Options left out take the settings saved in this window; `--camera-label` names the session history the run is saved to, and `setiastrosuitepro process sssc --list-curves` lists the filter and camera names. `--osc-camera "ASI533MC Pro"` picks an OSC camera instead of R/G/B filters (a unique part of the name is enough). An unsolved image is plate-solved first.

Narrowband filters are named by line and width and need no curve: `--r-filter NB_SII_3NM --g-filter NB_HA_3NM --b-filter NB_OIII_3NM`, or `--lp-filter NB_OIII_7NM+HA_7NM` for a dual-band filter (see *Narrowband filters* above). `--nb-balance line` picks Equal line flux, `white` White stars.

## 2. Technical details

*RGB only. The core departure from SFCC: SSSC never multiplies by a sensor QE curve. Instead it treats the per-channel system response `R_c(λ)` as the unknown and solves it from the measured photometry of stars with known Gaia XP spectra. The *filter* transmission is the only published optical datum that enters the solver.*

> **Third-party data used.** Gaia DR4 XP calibrated spectra (ESA/DPAC; DR3 in libraries installed earlier) via `gaiaxpy` (DR4 sampled with GaiaXPy 3.0.0, doi:10.5281/zenodo.24749625); the Pickles 1998 stellar flux library and SIMBAD (CDS Strasbourg) as fallbacks when a field has fewer than 50 XP stars; SEP for source extraction. The empirical system-response solver, the bootstrap-stage machinery, the hat-basis control-point parameterisation, the Stage 3 least-squares solve with its per-star grey factor, the session history, and every SSSC-specific guard below are SetiAstro's own work — see the [published whitepaper](https://doi.org/10.5281/zenodo.23107662) for the formal derivation.

### 2.1 The model

For every star `i` and channel `c ∈ {R, G, B}`:

```math
\mathrm{measured}_c \;=\; k_c \,\int f_{\mathrm{star}}(\lambda)\,T^{c}_{\mathrm{filter}}(\lambda)\,R(\lambda)\,d\lambda
```

(integrated photon-counting, `∫ f λ T R dλ`: a sensor counts photons, each of energy `hc/λ`; until 2026-11-28 the integrals were energy, a difference of about 1 % once the white reference divides out) where `f_star(λ)` is the Gaia XP calibrated spectrum (interpolated onto the 3000–11000 Å, 1 Å grid), over the **whole** filter curve, `T_filter^c` is the published filter transmission (combined with any LP/cut filters), `R(λ)` is the *unknown* effective system response the solver is after, and `k_c` is a per-channel scalar gain. R(λ) absorbs everything the manufacturer QE curve cannot tell you — true sensor QE at operating temperature, AR coating transmission, mirror and lens throughput, flattener, and atmospheric extinction at the time of observation.

### 2.2 Bootstrap-stage selection

The solver automatically picks the richest stage the data supports. Two numbers decide: `N` = valid calibrator stars, and `Δ(B−V) = (B−V)_max − (B−V)_min` = colour span of the population:

```text
Stage = 3   if  N ≥ 200  AND  Δ(B-V) ≥ 1.5
         2   if  50 ≤ N < 200
         1   if  N < 50
```

With narrowband filters in the chain (§1, *Narrowband filters*) the solve stops at Stage 1: Stages 2 and 3 fit how each channel's response changes with a star's broadband colour, and a narrowband filter sees too little of the spectrum for that.

Stage 3 is kept unless its `R(λ)` fits its own stars more than 1.25× worse than flat curves do (§2.5). With a field of 50 or more Gaia XP stars, `N` counts only those: Pickles templates fill in below that.

### 2.3 Stage 1 — scalar per-channel gains

The baseline. Compute measured and expected band ratios `meas_RG = R_meas/G_meas`, `exp_RG = S_R/S_G` (and likewise for B/G); the scalar gain that minimises per-star residual is the median ratio of ratios:

```math
k_c=\mathrm{median}_i\!\left(\frac{\mathrm{meas}_{c/G}^{(i)}}{\mathrm{exp}_{c/G}^{(i)}}\right)
```

with `k_G = 1` (G is the reference), each gain clipped to `[0.1, 10]`. Equivalent to a traditional scalar SPCC white balance — but computed with no QE curve.

Every stage's RMS is the stars' colour error after its correction, a fractional residual on the same 3σ-clipped stars: for Stage 1, `(m/k)/exp − 1`; for Stage 2 and for a Stage 3 run (which applies Stage 2's model), `p(m)/exp − 1`. (Until 2026-11-28 Stage 1 used `k·m` and Stage 2 `m/p(m)`, which measure the gain, not the fit: 0.31 and 0.17 on ngc1333, where the true numbers are 0.018 and 0.017.) A Stage 1 RMS above 0.08 raises the curve-mismatch warning.

### 2.4 Stage 2 — color-dependent band response

Same three-model fit as SFCC §2.4 (slope-only closed form, affine least-squares, quadratic polyfit), scored by fractional-residual RMS and selected per channel. The important difference is that the expected integrals `S_c` are now computed with **filter × LP only** — no QE curve enters anywhere.

Two SSSC-specific guards protect against the pathological-field blow-ups that can occur with very wide B−V populations (carbon stars, extreme mismatches):

- **Quadratic validation** — the fitted quadratic must stay positive on both the sigma-clipped subset *and* the full population; coefficients must be finite and bounded (`|a_q| < 10^6`). If any check fails, quadratic is rejected and the slope/affine winner stands.
- **Degenerate-fit fallback** — if the chosen model's final RMS exceeds `10^6` or is non-finite, SSSC reverts to the Stage-1 scalar RMS so the reported number stays meaningful rather than reporting a bogus explosion.

#### Applying it: the white reference

The fit maps a star's measured ratio `m` to its *expected* ratio `p(m) ≈ S_c/S_G`. An expected ratio is not a colour: through the Antlia R/G/B filters a G2V star's expected (R/G, B/G) is about (0.85, 1.12), because the bands differ in width and the spectrum in brightness. The corrected ratio is therefore the expected ratio *relative to the white reference's*, computed through the same curves:

```math
\mathrm{gain}_c(m)=\frac{p_c(m)}{m\;\cdot\;S^{\mathrm{ref}}_c/S^{\mathrm{ref}}_G}
```

applied per pixel around the channel median (the background stays where it is). Each pixel's own ratio `m` is read as SPCC reads it (since 2026-12-22): through a small pedestal (0.05) in the calibrators' typical colour, then held between the 5th and 95th percentiles of the calibrators' ratios, so sky noise and faint nebula get the same correction as the stars and the quadratic is never extrapolated. On ngc1333 that left the stars' colours unchanged (within 0.1 %) and brought faint nebula, which had come out up to 10 % bluer than the stars in B/G, in line with them. Stage 1 is the same with `p(m) = m/k_c`. Anything that scales a whole band — the unknown QE, exposure, the scale of a curve — scales the star and the reference alike and cancels, which is why SSSC needs no QE curve. On ngc1333 the corrected star colours match each star's colour relative to G2V through the full filter × QE system to within 1–2 %. (Before 2026-11-28 the division was missing: stars were driven to their raw expected ratios, which left them about 8 % short in R/G and 20 % over in B/G — a purple cast.)

### 2.5 Stage 3 — full R(λ) solver

The main SSSC contribution. For each channel SSSC solves for a piecewise-linear `R_c(λ)` parameterised by `N_ctrl` control points on the filter's main lobe:

```math
R_c(\lambda)=\sum_{j=1}^{N_{\mathrm{ctrl}}} a_j^{(c)}\,\phi_j(\lambda)
```

where `φ_j` are tent (hat) functions on the `ctrl_wl` grid, held flat beyond the outer control points (never zero). The per-channel gain `k_c` is folded into `a^(c)`. Each star's spectrum and its measured fluxes are divided by its own G integral, and precomputed weight matrices turn the spectral integrals into one matrix-vector product per channel, over the **whole** filter curve:

```math
\hat{S}^{c}_i=\sum_{j} W_{ij}^{(c)}\,a_j^{(c)}\,,\quad W_{ij}^{(c)}=\int \tilde f_i(\lambda)\,\lambda\,T^{c}_{\mathrm{filter}}(\lambda)\,\phi_j(\lambda)\,d\lambda
```

#### Where the control points sit

On each channel's main lobe: the contiguous run around the peak where `T_filter^c` is above a fraction of its peak.

| Channel | Threshold | Rationale |
|---|---|---|
| R | `0.30` | Covers the steep rolloffs of astro filters. |
| G | `0.707` (half-power) | Keeps the control points off an OSC Bayer green's secondary red lobe. The lobe is still *in the integral*: its light reaches the green pixels, so R(λ) there holds the nearest control value. |
| B | `0.30` | Same as R. |

Until 2026-11-28 the green integrals (Stages 1–3) used only the half-power core, and Stage 3 integrated only inside these thresholds. The camera records the shoulders and the lobe, so the model left out flux the data contains. On real Gaia XP spectra with a simulated OSC camera (`SONY_COLOR_SENSOR_*-UVCUT`) that put star colours off by a factor of about 1.8; with the whole curve they came out within 1–2 %. On mono filters with no lobe it made no difference. A camera whose IR cut removes the lobes is described by choosing the UV/IR-cut curves, or by adding the cut filter as LP/Cut.

#### The solve

For star `i` and channel `c`:

```math
m^{(c)}_i \;\approx\; s_i\,\hat{S}^{c}_i
```

`s_i` is a per-star **grey factor**: anything that scales all three channels of one star alike (aperture loss, the XP flux zero point, a passing cloud). Given `s`, each channel is a bounded linear least-squares problem (`a ≥ 0`) whose coefficients are exact (spectrum × filter × basis) and whose noise is only on the right-hand side; given `a`, `s_i` is the mean over channels of `m/Ŝ`. Six passes alternate the two. Rows are weighted by the model, so each residual is a fractional error; a mild second-difference penalty keeps `R(λ)` smooth; stars beyond 3σ (MAD) are dropped on each pass, and only stars Stage 2's clip kept take part at all. One overall level is free and is fixed by mean(`a^(G)`) = 1, which keeps the channels' relative levels: the camera's channel balance.

**Held to the filter curves.** The smoothness penalty only charges for curvature, so a straight tilt across a band was free, and star colours pin the shape inside a band only weakly. On a real 2600MC frame with the right curves, `R(λ)` came out as ramps from 2.2 down to 0 that predicted stars the fit had not seen no better than a flat `R(λ)`. A second penalty now pulls each channel toward a flat `R(λ)`, which is the filter curve's own shape. Its strength is chosen on every run by held-out stars: the solve is repeated five times, each time on four fifths of the stars and scored on the fifth it left out, and the flattest shape that scores within one standard error of the best is kept. A small but steady gain can still come from something in the frame that goes with star colour (a colour error that changes across the field, for example), so the shape is also kept within ±50 % of each channel's mean. A camera's own departures from its curves (QE, atmosphere) stay well inside that; in simulations they reached about 22 %. The log line “Stage 3: R(λ) held to the filter curves' shape” gives the strength chosen.

This replaced (2026-11-28) a coordinate descent in colour-ratio space, which stepped control values by ±10–20 %. That is about 1 % in an integral, coarser than the colour signal it chases, so the curve stayed at its flat start; and the ratio form puts the noisy measurements into the coefficients, a bias more stars do not remove. On real Gaia XP spectra with a known simulated response (1.5 % noise, 2 % grey per star) the new solve recovers `R(λ)` to about 1–3 % from 87 stars and about 1 % from 2000; the old one stayed at the flat curve's 3–10 % error. (Simulations check the arithmetic; the real test is your own data.)

#### Sessions

A convex solve has one answer whatever it starts from, so earlier sessions no longer seed it. Each session's control values are stored with their covariance (§2.6); that is what the multi-session Stage 4 needs to combine sessions, each weighted by how well it was measured.

#### How well R(λ) fits, and the guard

The fit is scored on the stars the solve kept, by their measured colours: each star's measured R/G and B/G against what `R(λ)` predicts, as an RMS of the fractional differences. The same stars are scored with a flat `R(λ)` (the filter curves as they are, one gain per channel: Stage 1's model). The log line “Stage 3 R(λ) fits N stars' measured colours to … (flat filter curves: …)” and Panel 1's legend give both. On an NGC 6819 2600MC master with the right curves: 10.7 % against 13.5 % flat.

A flat `R(λ)` is one of the shapes the solve can return, so fitting its own stars clearly worse than flat means the solve failed:

```math
\mathrm{if}\;\mathrm{RMS}_{R(\lambda)}>1.25\,\mathrm{RMS}_{\mathrm{flat}}\;\Rightarrow\;\mathrm{keep\ Stage\ 2}
```

and nothing from the rejected solve is saved. Until 2026-12-21 the guard compared the `R(λ)` fit with Stage 2's colour error, two different measures on different stars; on real data it threw out nearly every Stage 3.

#### What drives the pixel correction

Even for a Stage 3 solve, the per-pixel correction applied to the image uses the **Stage 2 quadratic coefficients** with the white reference (§2.4). Stage 3's `R(λ)` is the measurement: the diagnostics panel and the session history. This is deliberate: a piecewise-linear `R(λ)` on 8–16 control points can have mild oscillation that is harmless in integral space but would be loud when evaluated per pixel; the Stage 2 quadratic is well-conditioned and carries all the gain information that matters for colour.

### 2.6 Session identity & the response cache

Each solve is tagged with an 8-character session id derived from the filter+camera configuration:

```math
\mathrm{session\_id}=\mathrm{SHA256}\!\left([R,G,B,\mathrm{LP}_1,\mathrm{LP}_2,\mathrm{cam}]\right)[:8]
```

Deliberately independent of any QE curve name — SSSC is solving for QE, so it cannot be a key. The `SessionResponseCache` is a table in `gaia_xp_cache.sqlite` storing the full JSON-serialised `SystemResponse` for every run (gains, control points, per-stage RMS, timestamp, B−V range). Since 2026-11-28 each run also stores the covariance of its control values and what it was measured on: the filters, LP filters and camera label, the white reference, the image name and the header's DATE-AVG / DATE-OBS, AIRMASS and altitude (the observations Stage 4 needs). Each save appends; **Clear History** issues a `DELETE WHERE session_id = ?` and **Delete Run** deletes the one row.

The History window's combined curve is the inverse-variance weighted mean of the runs' control values, taken control point by control point, with σ<sub>k,i</sub> from the diagonal of run *i*'s covariance:

```math
\bar a_k=\frac{\sum_i a_{k,i}/\sigma_{k,i}^2}{\sum_i 1/\sigma_{k,i}^2}
```

It is a display of agreement between nights, not yet Stage 4: it does not separate the atmosphere, so nights at very different airmass will disagree in the blue.

### 2.7 Stage 4 (future) — hardware/atmosphere separation

Not yet shipped. With Gaia DR4 (fainter XP coverage, so ∼10× more calibrators per field) and multi-session data spanning a range of airmasses, `R(λ)` decomposes as:

```text
R(λ)  =  R_hardware(λ)  ×  R_atmosphere(λ, X)
```

Hardware stays stable night-to-night (sensor, coatings, optics, filters); atmosphere varies with airmass `X` and conditions. Imaging the same rig across many nights at different airmasses lets the solver isolate `R_hardware(λ)` and lock it in permanently. From then on every calibration is Stage 2 speed with Stage 3+ accuracy, using *your* measured hardware curve instead of a datasheet guess. The curve also tracks aging naturally — mirror oxidation, filter wear, and optical changes appear as drift in `R_hardware(λ)` over time.

DR4 migration points in the code (filter-list bump to G ≤ 16.5, `gaiadr3 → gaiadr4` query change, lowered Stage-3 star threshold, Stage-4 solver path, airmass header ingestion) are flagged in the module header for the forthcoming port.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
