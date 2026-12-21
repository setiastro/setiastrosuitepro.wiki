The sister tool to SSSC, applied to a different problem. Where SSSC solves broadband colour calibration without published quantum-efficiency curves by using the stars in your own image as spectrophotometric references, NBExtract solves dual-band narrowband channel extraction the same way. Instead of relying on the filter × sensor QE product from the manufacturer's datasheet, it fits the empirical 3×2 mixing matrix directly from Gaia XP-spectrum stars in your frame, then inverts it per-pixel to separate the two emission lines into independent monochrome channels.

> **SASpro-exclusive — Franklin Marek's extraction method.** NBExtract is the dual-band narrowband counterpart to SSSC's spectrophotometric colour calibration. Both are built on the same core insight: for a well-defined linear problem (RGB ↔ emission lines, or RGB ↔ broadband colour), the stars in your own frame carry enough spectral information to fit the instrument's response *empirically*. Published filter and sensor QE curves are often promotional approximations and don't account for your specific optical train, filter angle-of-incidence shift, temperature, or dust — so NBExtract bypasses them entirely. The two tools share their star-fetching, SEP photometry, Gaia XP integration, and WCS infrastructure (NBExtract literally subclasses the SSSC dialog), differ only in what they're fitting on top of it.

## 1. What NBExtract does, and why it works

A dual-band narrowband filter (L-eXtreme, Antlia ALP-T, STC Duo, Optolong L-Ultimate, Askar ColorMagic, …) passes two emission-line windows: typically Ha (656.28 nm) and OIII (500.70 nm), sometimes SII (671.64 nm) or Hβ (486.13 nm). Shot through a one-shot colour (OSC) sensor, the Ha signal lands mostly in the red channel, the OIII mostly in green — but *both* leak into all three channels, by amounts that depend on the sensor's spectral response at those specific wavelengths, your filter's actual passband centres, and the way the Bayer filters attenuate off-peak signal. The job of a channel extractor is to invert that leakage so you end up with two clean emission-line channels suitable for processing (and for recombination into SHO/HOO/false-colour palettes) just like separately filtered mono subs would be.

The traditional way to do this uses published QE curves: pick a sensor model, pick a filter model, multiply their response curves at the two line wavelengths, build the mixing matrix from those numbers. This has three problems:

- **Published QE curves are often promotional approximations.** Vendor datasheets sometimes smooth, round, or outright redraw curves for presentation purposes. The real sensor response at 500.7 nm vs 656.28 nm can differ from the glossy PDF by more than enough to matter for narrowband extraction.
- **Your optical train is yours.** A corrector, a reducer, a coma corrector, UV/IR cut glass, dust on the sensor, the exact angle-of-incidence through the filter, filter temperature on a cold night — every one of these shifts the effective filter × sensor product in ways no datasheet can predict.
- **Narrowband filters shift with angle.** An f/4 cone through a 3 nm filter samples a different effective passband at the edge vs the centre of the frame; a pretty curve from the manufacturer doesn't know your focal ratio.

NBExtract sidesteps all of that by fitting the mixing matrix from your actual data. For every star in the field that has a known Gaia XP low-resolution spectrum (\~450 to 1050 nm continuum sampling), NBExtract integrates that known spectrum over the two filter windows to predict how much “line1 signal” and “line2 signal” the star should produce (even though the star isn't emitting those lines — its blackbody continuum passes through them), then compares to the actual R, G, B measured in the image. Do this for hundreds of stars with a wide range of spectral types and the mixing matrix falls out as a non-negative least squares fit. The system quantum efficiency uncertainty cancels out because you're fitting ratios against the same instrument that took the image.

## 2. When to use NBExtract

- You shot a dual-band or tri-band narrowband filter through an OSC (one-shot colour) sensor and want to split it into separate emission-line channels.
- You want to build SHO, HOO, or custom narrowband palettes from a single OSC capture without rolling out monochrome filter wheels.
- You're combining OSC narrowband with separately-captured mono Ha or OIII and want the extracted channels on the same linear intensity scale as the input.

**What NBExtract is not for.** Triband filters (Ha + OIII + SII in a single filter) will not be reliably separated into three lines by any three-equation two-unknown system; you still get two cleanly extracted channels but one is a blend. The dialog warns about this. Broadband (L-eNhance, UHC, CLS) filters are not supported — there is no well-defined pair of emission windows to extract.

## 3. Workflow: Calibrate, then Extract

The window works like SFCC and SSSC: the settings sit in a column on the left with two buttons under them, and the results open to the right after the first calibration.

1. **Calibrate.** One click. If the image isn't plate-solved yet it offers to solve it. It detects the stars with SEP, matches them to the local Gaia library and keeps the ones with Gaia XP spectra (the same star search SPCC uses, without SPCC's spectral typing: no SIMBAD query, no Pickles templates, since NBExtract calibrates on Gaia XP stars alone). It then measures the brightest of those stars (more of them when the fit hasn't settled, § 4), integrates each XP spectrum over the two filter windows, fits the 3×2 mixing matrix by iterative sigma-clipped NNLS (§ 11.3), and auto-derives the Q regularisation values from the result (§ 11.5). The summary (§ 5) and four charts (§ 6) appear beside the settings, and the button turns into a quiet **Calibrated ✓**.
2. **Extract.** Enabled once there is a calibration. Solves the per-pixel inverse system (§ 11.6), applies the Q-blended regularisation (§ 11.7), optionally matches each output median to the corresponding source channel, and creates two new monochrome documents (one per emission line). The button then reads **Extracted ✓** and NBExtract stays open so you can look at the result; close it when you're done.

Q only shapes the extraction, so you can open **Advanced**, change Q (§ 7) and Extract again without calibrating again: the button turns back into Extract as soon as Q or the median match changes, and each Extract makes a new pair of documents to compare. Changing the filter type, a centre or bandwidth, Max cal stars or the star detection settings drops the calibration: Calibrate turns bright again and Extract waits for it.

Extract always works on the image you calibrated (the summary names it), whichever view is active. Switching to another RGB view turns Calibrate bright again, to calibrate that one instead. If the calibrated image has been closed, Extract asks you to Calibrate again.

### From the command line

`setiastrosuitepro process nbextract -i duoband.fits -o m16.fits` runs Calibrate and Extract with no window and writes `m16_Ha.fits` and `m16_OIII.fits`. The filter type is read from the image as it is here (`--filter` sets it), an unsolved image is plate-solved first, and `--bw1-nm` / `--bw2-nm` give a narrower filter's bandwidths. Options left out take NBExtract's defaults, not this window's last settings, and a run never changes this window's settings. `setiastrosuitepro process nbextract --help` lists every option.

## 4. Narrowband Filter Configuration

### Filter type presets

The combo at the top of the configuration group picks the dual-band preset:

- **Ha / OIII** — the common case (L-eXtreme, Antlia ALP-T, STC Duo). Line1 = Ha at 656.28 nm, Line2 = OIII at 500.70 nm.
- **SII / OIII** — the tri-band variant where SII at 671.64 nm replaces Ha in the red window.
- **SII / Hβ** — uncommon but correctly handled. Line2 = Hβ at 486.13 nm.
- **Custom** — freely editable line names and centres for anything that isn't on the preset list (NII at 658.3 nm, HeI at 587.6 nm, HeII at 468.6 nm, Na D at 589.0 nm, …). The Line 1 and Line 2 name text boxes become visible so your extracted documents are named sensibly.

Picking a named preset snaps the centre spinners to the canonical rest wavelengths and the bandwidth spinners to typical narrowband FWHM values (7 nm for Ha/SII, 6.5 nm for OIII/Hβ); these are starting points and you should edit them to match your actual filter's spec sheet. Picking Custom leaves whatever you had set before.

### Centre and FWHM spinners

Two rows, one per line. **Centre (nm)** is the emission line rest wavelength (set automatically for presets; freely edit for Custom). **Bandwidth (FWHM)** is the filter's full-width at half-maximum in nm — use the number from your filter's spec sheet, not the marketing “7 nm narrowband” label. Internally these define a top-hat integration window of `centre ± FWHM/2` that each Gaia XP spectrum is integrated over to produce the per-star `Sline1` and `Sline2` predictions (§ 11.2). Approximating the real filter transmission as top-hat is coarse but adequate: because the fit is empirical and ratiometric, systematic shape mismatches are absorbed into the fitted matrix coefficients.

### Max calibration stars

Spinner, 6–2000, default 300: how many Gaia XP stars, brightest first, Calibrate starts with (bright stars have the cleanest photometry and the best XP spectra). After the fit it checks whether the fit has settled, that is, whether another draw of as many stars would give the same cross-talk: how much of each line leaks into the channels other than its main one (§ 11.3). If a leak could still move by more than 2 % of the line's main channel, it measures the next brightest stars too, doubling the count, until the fit settles or the field runs out of XP stars. The status line gives the result (“cross-talk settled to ±1.1 %”), and the magnitude histogram among the charts (§ 6) shows how deep the measured stars went. 300 settles on most fields; starting from 30, a squid nebula master needed 120.

A leak that hasn't settled is what over- or under-subtracts one line from the other. Too much Ha in G leaves dark Ha shapes in the OIII; too little leaves faint bright ones.

### Star detect σ

The SEP detection threshold, shared with SPCC. **Auto** (on by default) steps down from σ = 100 until the field yields enough stars; untick it to use the number in the box.

## 5. Calibration summary

Above the charts, Calibrate sums up the calibration (this one is from a dual-band master of the Squid and Bat nebulae, Ou4 and Sh2-129, on an IMX571 colour camera):

```text
Calibrated squid.fit from 234 Gaia XP stars (5,757 matched · 53 outliers clipped) in 4.4 s.
Condition number 2.21: well-conditioned — channels separate cleanly. Auto Q₁ 0.82 · Q₂ 0.24.
R    65.0% Ha   35.0% OIII
G     9.0% Ha   91.0% OIII
B     5.1% Ha   94.9% OIII
```

What to read here:

- **Star counts** — how many Gaia XP stars the fit kept after its iterative outlier rejection, how many detected stars matched a Gaia XP spectrum, and how many the rejection clipped. 200+ stars after clipping is healthy; dropping below 50 after clipping is a sign of a problematic frame.
- **Per-channel sensitivity rows** — the percentage of each channel's response that comes from each line. In a clean Ha/OIII extraction R is mostly Ha and G mostly OIII; B typically picks up some OIII and little Ha. Big deviations from this pattern are diagnostic of filter/sensor behaviour your QE curves wouldn't have told you about.
- **Condition number** — separation quality, see § 9.
- **Q⊂1⊂, Q⊂2⊂** — the automatically derived regularisation blend factors, see § 7.

## 6. The charts

Calibrate draws four charts beside the settings. They stay until the next calibration, so after you change a setting they show the last calibration, not the new settings.

### Top left: Filter channel sensitivity bar chart

Two bars per RGB channel (red: line1, blue: line2), each *normalised to its own line's peak channel* so the plot shows the *shape* of each line's response across R/G/B rather than their absolute levels. The number above each bar is still the absolute percentage of that line's total sensitivity, so you can read both at once.

What to look for:

- **Line1 (Ha/SII)** — one tall bar at R, two short ones at G and B. This is what you want.
- **Line2 (OIII/Hβ)** — usually a tall G and a medium-tall B, with R near zero. OIII leaking into both G and B is normal (and is where Q⊂2⊂'s row-similarity penalty earns its keep, § 11.5.3).
- **Red flag** — if any line's three bars are close to equal (all around 33%), the system has no meaningful preference for a dominant channel and the extraction will be noise-limited. Expect a bad condition number alongside.

### Top right: Fractional residual histogram

Distribution of `(measured − predicted) / predicted` across every star and every channel after the matrix fit, with the display range set to ±3σ around the median (uncapped so outliers appear as a natural tail rather than piling on the edge). The dashed vertical lines mark zero (white) and the median residual (red/tomato). The title shows the fit's standard deviation and the count of stars beyond ±3σ.

What to look for:

- **Tight symmetric peak near zero**, σ &lt; 0.15 — healthy fit, matrix well-constrained.
- **Offset median** (not at zero) — residual gradient or background bias; apply ADBE before NBExtract for cleaner results.
- **Wide distribution**, σ > 0.3 — low SNR photometry, high read noise, or a frame with lots of star trails or saturated cores. Still usable but increase Max cal stars.
- **Many outliers in a long tail** — sigma clipping found and rejected them, so the fitted matrix is already trimmed. But a very long tail suggests catalogue cross-matching problems (double stars, bad astrometry).

### Bottom left: Gaia XP stars by magnitude

Every star in the field with a Gaia XP spectrum, by Gaia G magnitude, with a dashed line where the stars Calibrate measured end (Max cal stars, or more when the fit needed them, § 4). The calibration uses roughly the stars to the left of the line (it takes the brightest by measured flux, which tracks G closely).

### Bottom right: Calibration star spectra and the filter windows

The Gaia XP spectra of the brightest calibration stars (up to 80, each scaled to its own peak) in grey, their median in green, and the two integration windows shaded in the line colours at `centre ± FWHM/2`: the part of each star's spectrum the centre and bandwidth settings select.

## 7. Auto-Q and the Advanced panel

Pure NNLS extraction (Q = 1) is mathematically ideal but noise-sensitive: when the mixing matrix is ill-conditioned, the inverse amplifies noise in the fainter line far more than the signal. The classical regularisation trick is to blend the NNLS result with a safer prior — in NBExtract's case, the raw dominant channel for each line. The blend factor Q controls where on the spectrum between “perfect NNLS” and “just use R for Ha, G for OIII” the output lands.

NBExtract derives Q⊂1⊂ and Q⊂2⊂ *independently* after calibration based on how well-conditioned each line's direction is in the fitted matrix (§ 11.5). Q⊂1⊂ depends on global conditioning; Q⊂2⊂ is additionally penalised when the two channels that are *not* dominant for line2 carry nearly identical line2 sensitivity — a common pathology that would otherwise amplify noise with no signal gain. The Advanced panel displays the auto-derived values with their explanation and lets you override:

- **Q⊂1⊂ override** — blend between the raw dominant channel for line1 (0.0) and the full NNLS extraction (1.0). Lower it if the extracted line1 shows dark halos or over-subtraction artefacts around bright stars.
- **Q⊂2⊂ override** — same for line2. Lower it if the extracted line2 shows dark holes in the nebula where line1 is strong.

Overriding Q doesn't require calibrating again; the matrix fit stays, only the final blend changes. Change Q and press Extract again to get a second pair of documents to compare with the first.

## 8. Match output median to source

Checkbox under Options, on by default. When enabled, each extracted channel is statistically stretched so its median matches the corresponding source channel's median — so the output documents sit at the same linear intensity level as the input and pair naturally with downstream Combine, Blend, or recombination steps. Off is for callers (like a stacker) that will do their own normalisation across many subs.

## 9. Condition number and three-tier fallback

As soon as Calibrate has fitted the matrix, NBExtract classifies the calibration by the matrix's condition number κ (§ 11.4) and either proceeds, flags a caution, or offers a fallback:

| κ range | Severity | Behaviour |
|---|---|---|
| κ &lt; 25 | OK | Clean separation. Extract is enabled. |
| 25 ≤ κ &lt; 100 | Caution | Moderate channel overlap. Auto-Q is conservative; the summary shows a warning glyph. Extract is still enabled. |
| κ ≥ 100 | Severe | Noise would be amplified by roughly κ². NBExtract offers the stellar-flux color-mixing fallback (§ 11.9). |

The same fallback is offered when too few Gaia XP stars are found (fewer than six) or the NNLS fit fails. Accepting it creates the two documents straight away. After a severe-κ prompt the NNLS calibration is kept either way, so Extract stays available if you want to compare.

The fallback uses the same star-based 3×3 colour-mixing approach that white-balance uses, then picks the dominant channel for each line by wavelength (&lt; 520 nm → B, > 600 nm → R, else G). Less precise than NNLS extraction but far more noise-robust when the matrix is singular (e.g. a synthetic HOO image where G = B exactly, or data from a sensor where G and B pixels respond identically at the OIII wavelength).

## 10. Fun applications

- **SHO from OSC in two steps.** Capture SII/OIII or Ha/OIII duo subs, extract both lines, recombine with your Ha from another session.
- **HOO without the compromise.** OSC Ha+OIII filters are usually processed by picking the red channel for Ha and averaging G+B for OIII; NBExtract gives a mathematically cleaner separation that doesn't throw away cross-channel information.
- **Isolating NII from Ha-dominated regions.** With a Custom preset at 658.3 nm and a narrow bandwidth, NBExtract can pull apart NII from Ha in supernova remnant data (whether the separation is *reliable* depends on the condition number — narrow spacing means a tough matrix).
- **Diagnosing a filter.** The sensitivity bar chart tells you exactly what fraction of each colour channel in your specific setup actually comes from each emission line. If the numbers are far off the vendor's QE-curve prediction, that's real information about your optical train.
- **Batch processing.** The `calibrate_only` headless API returns raw per-star photometry records that a stacker can pool across many subs for a joint fit — one shared mixing matrix calibrated across the full session, applied to every sub.

## 11. Technical details

*All processing on float32 in \[0, 1\]. SEP for star detection, SciPy NNLS for the matrix fit, Gaia XP for spectra. NaN-safe throughout — a calibration star whose aperture touches a warp border (uniformly zero across RGB) or a non-finite pixel is left out, and such pixels come out of the per-pixel inversion as no-data.*

### 11.1 The 3×2 mixing system

For a star of unknown spectral type observed through a dual-band filter, the three measured channel intensities should relate to the star's integrated flux in each emission-line window by a linear mixing:

```math
\mathbf{b}_{\mathrm{meas}} \;=\; A\,\mathbf{s} \;+\; \mathbf{n}
```

where `bmeas` is the measured `(R, G, B)` triplet, `s` is the `(S1, S2)` integrated-flux pair for the two filter windows, `A` is the 3×2 mixing matrix (the per-channel sensitivity to each line), and `n` is photometric noise. Three equations in two unknowns — overdetermined, well-conditioned when the filter actually *separates* the two lines, and solvable per-pixel by the Moore-Penrose pseudoinverse once `A` is known.

### 11.2 XP spectrum integration

For each calibration star, NBExtract loads its Gaia XP low-resolution spectrum (continuum flux density `f(λ)` sampled from \~336 nm to \~1020 nm) as calibrated flux, the star's brightness included just as it is in the measured R, G and B, and integrates over the two top-hat filter windows:

```math
S_i \;=\; \int_{\lambda_i - \mathrm{BW}_i/2}^{\lambda_i + \mathrm{BW}_i/2} f(\lambda)\,d\lambda\,,\quad i = 1, 2
```

The integration is a trapezoid rule over the spectrum's native sampling, with linear interpolation at the window boundaries if they don't fall on sample points. The star is skipped if either integrated flux comes back zero or negative (window outside the XP coverage, degenerate spectrum, etc.).

Both window fluxes of every star are then divided by one constant, the median calibration star's whole XP flux. That keeps the matrix on the numeric scale it always had and changes nothing else. (Until 2026-12-07 each spectrum was scaled to unit total flux. That took the brightness out of `S` but not out of the measured side, so the fit tried to explain brightness with colour and moved with the star count: on one squid nebula master, 300 and 500 stars put 34 % and 10 % of G's response on Ha, and the 300-star matrix left the Ha of the Bat nebula as dark shapes in the OIII.)

### 11.3 Iterative sigma-clipped NNLS fit

**The measured side.** Every calibration star is measured through one aperture radius, `r = clip(2.5 × median a, 3, 12)` px, from SEP's size `a` of the first (brightest) stars. The PSF is the same for a faint star as for a bright one, so every star then loses the same share of its light outside the aperture in each channel, and the matrix rows absorb it; a radius from each star's own SEP size (smaller for fainter stars) lost a share that changed with brightness and colour. The background is the median of an annulus around the star (SFCC's radii, `rin = clip(3r, 6, 40)`, `rout = clip(5r, rin+2, 60)`), taken off the aperture sum: it removes the sky and any nebulosity the star sits on. A star is left out as saturated when its core reaches 95 % of the brightest cores' level in any channel, or is flat-topped (4 or more aperture pixels within 0.3 % of the peak: a core clipped below the frame's top, as after dark subtraction and flat division).

Each of the three measurement channels is fitted independently by non-negative least squares against the per-star `(S1, S2)` design matrix, each star's equation divided by its own window flux so that a star counts by its colour, not its brightness. (Unweighted, the few brightest stars, the ones most likely saturated, set the matrix.)

```math
\min_{a_c, b_c \,\geq\, 0}\;\sum_{j=1}^{N} \left(\frac{y_{c,j} - a_c S_{1,j} - b_c S_{2,j}}{\tilde S_{1,j} + \tilde S_{2,j}}\right)^2
```

with `S̃` each window flux over its median across the stars.

Design matrix columns are median-normalised before the fit so NNLS isn't fighting scale differences between `S1` and `S2`; the coefficients are rescaled back after. The three per-channel coefficient pairs become the rows of the 3×2 matrix `A`:

```math
\hat{A} \;=\; \arg\min_{A \,\geq\, 0} \sum_{j} \|\mathbf{y}_j - A\,\mathbf{s}_j\|^{2}
```

After each fit, per-star mean fractional residuals are computed over the three channels:

```math
r_j \;=\; \frac{1}{3}\sum_{c \in \{R,G,B\}} \frac{|y_{c,j} - \hat y_{c,j}|}{\hat y_{c,j}}
```

and sigma-clipped at the 3σ MAD level:

```math
\mathrm{MAD} \;=\; 1.4826 \cdot \mathrm{median}\!\left(|r_j - \tilde r|\right)\,,\qquad \mathrm{keep}_j \;=\; r_j \;<\; \tilde r \;+\; 3 \cdot \mathrm{MAD}
```

The fit is repeated with the surviving stars for up to 3 iterations or until no star is clipped. The clip is held off if fewer than 6 stars would remain (NNLS becomes under-constrained below that count).

**Has it settled?** The fit is repeated on 60 bootstrap redraws of the same stars (a fixed seed, so a calibration repeats exactly). Each column of every redrawn matrix is divided by that line's main channel; the standard deviation of each remaining entry over the redraws is how well that leak is known, and the largest of them is the stability in the status line. Above 0.02 the next brightest stars are measured too, doubling the count, and the fit is made again, until it is 0.02 or less or every matched XP star is in. On the squid master the fit settled to ±0.011 with 300 stars; the Ha leak into G came out 0.143 (300 stars), 0.150 (500) and 0.156 (all 5,731) of R's, where the old fit gave 0.34, 0.14 and 0.

### 11.4 Condition number as a calibration quality metric

For the fitted 3×2 matrix, the condition number

```math
\kappa(A) \;=\; \frac{\sigma_1}{\sigma_2}
```

(ratio of the largest to smallest singular value) governs how much noise the inversion will amplify. A condition number of 10 means the inversion amplifies RGB measurement noise by up to \~100× in the extracted lines; a condition number of 100 means \~10 000×. The three severity bands in § 9 are chosen to match this scaling — κ &lt; 25 means noise amplification capped at &lt; 625×, which is usually swamped by nebular signal; κ ≥ 100 means noise would dominate real signal in the fainter line.

### 11.5 Auto-Q derivation

#### 11.5.1 Global baseline

The baseline Q value comes directly from the condition number with a logistic falloff:

```math
Q_{\mathrm{global}} \;=\; \mathrm{clip}\!\left(\frac{1}{1 + 0.1\,\kappa},\; 0.2,\; 0.9\right)
```

which gives Q = 0.91 clipped to 0.9 at κ = 1, Q = 0.5 at κ = 10, Q = 0.33 at κ = 20, and clipped to the floor 0.2 for κ > 40. The clip bounds are there so the user always has *some* NNLS correction and never gets locked into 100% raw-channel output.

#### 11.5.2 Per-channel SVD weighting

Line1 (the more cleanly resolved line in a typical dual-band system — Ha in red is well-separated from OIII in green/blue) takes `Q1 = Qglobal` directly. Line2 is penalised by the second singular value's ratio to the first:

```math
Q_2^{\mathrm{svd}} \;=\; Q_{\mathrm{global}} \,\cdot\, \frac{\sigma_2}{\sigma_1}
```

This captures that the second principal direction of the fitted matrix is less well-constrained; when `σ2 / σ1` is small, the inversion along the line2 direction is being extrapolated with little support.

#### 11.5.3 Row-similarity penalty

The strongest noise-amplification pathology for the second line is *not* captured by the condition number alone: it occurs when the two channels that are *not* dominant for line2 carry nearly identical line2 sensitivity. In that case the inversion can't tell whether a bright line2 signal came from one or the other, and ends up extrapolating noise instead of measuring signal.

NBExtract measures this directly by computing the row similarity in the non-dominant line2 column:

```math
\mathrm{sim} \;=\; 1 \;-\; \frac{|A_{i_1,2} - A_{i_2,2}|}{|A_{i_1,2}| + |A_{i_2,2}|}
```

where `i1` and `i2` are the two non-dominant rows for line2. Similarity 0 means the two rows carry nothing in common; similarity 1 means they are identical. The final Q⊂2⊂ applies a squared penalty that mirrors noise amplification physics (gain scales as κ²):

```math
Q_2 \;=\; \mathrm{clip}\!\left(Q_2^{\mathrm{svd}} \,\cdot\, (1 \;-\; 0.8\,\mathrm{sim}^2),\; 0.2,\; 0.9\right)
```

So sim = 0.7 cuts Q⊂2⊂ to 61% of its SVD-based value; sim = 0.9 cuts it to 35%; sim = 1.0 drives it to the 0.2 floor. This is the single most important part of the auto-Q logic for the common OIII-in-dual-band case where G and B channels often respond almost identically to the 500.7 nm window.

### 11.6 Per-pixel inversion

With `A` fitted and reduced to its Moore-Penrose pseudoinverse `A+`, each pixel's `(R, G, B)` triplet gets inverted to its line1 and line2 contribution in a single vectorised step:

```math
\mathbf{L}(x,y) \;=\; A^{+} \;\mathbf{p}(x,y)\,,\qquad A^{+} = (A^{\top}A)^{-1}A^{\top}
```

followed by non-negativity clipping to prevent negative-flux pixels from the noise-driven corners of the inversion:

```math
L_i \;=\; \max(0,\; L_i)
```

Pixels where any channel is non-finite come out NaN in both output lines (so downstream integrator NaN handling still works); finite-zero warp borders stay zero because `A+ @ [0, 0, 0]T = [0, 0]T`.

### 11.7 Q-blended regularisation

Dominant-channel priors are built from the fitted matrix itself rather than hardcoded:

```math
c_i \;=\; \arg\max_{c \in \{R,G,B\}} A_{c,i}
```

If the top two channels for a line are within 5 percentage points of each other in their fractional sensitivity, their raw channels are averaged for the prior rather than one being arbitrarily chosen — they are genuinely tied. Otherwise the single dominant channel is used.

The final extracted line is a linear blend between the NNLS inversion and the raw prior:

```math
\mathrm{line}_i \;=\; Q_i \,\cdot\, L_i^{\mathrm{NNLS}} \;+\; (1 - Q_i) \,\cdot\, \mathrm{prior}_i
```

with Q⊂i⊂ set to the auto-derived values from § 11.5 unless overridden in the Advanced panel. Both `LNNLS` and prior are median-matched to the corresponding source channel before the blend when “Match output median to source” is on, so Q operates on consistent intensity scales.

### 11.8 Noise amplification

The pseudoinverse maps measurement noise to output noise with gain bounded above by:

```math
\mathrm{noise\;gain} \;\sim\; \kappa^{\,2}
```

which is why the Q-blend matters so much as κ climbs: at κ = 30, pure NNLS extraction amplifies noise \~900× while the raw-channel prior amplifies it 1×. A Q value of 0.4 means the output is dominated by the prior (noise gain \~1 from prior + \~145 from scaled NNLS), vs \~900 for Q = 1. The auto-Q logic places Q near 0.33 at κ = 20 and keeps falling, which is why extraction remains stable through the Caution band.

### 11.9 Stellar-flux colour-mixing fallback

When the NNLS matrix fit fails outright (too few surviving stars, genuinely singular matrix from synthetic HOO data where G = B exactly), or the user accepts the Severe-band offer, NBExtract falls back to the stellar-flux colour-mixing approach shared with the white-balance tool: fit a 3×3 colour transform from the same star photometry, apply it to the image, then pick the dominant channel for each line by wavelength (&lt; 520 nm → B, > 600 nm → R, else G). The result is cruder than NNLS extraction but far more noise-robust under singular conditions and still produces two usable, correctly-named output documents.

### 11.10 Headless API and stacker integration

Three module-level entry points cover scripted use:

- `open_nbextract(doc_manager, data_path)` — the normal interactive dialog.
- `run_nbextract_via_preset(app, doc, preset)` — builds a hidden dialog, runs Fetch → Calibrate → Extract with no modals, returns the two output documents. Dispatched by the command registry.
- `calibrate_matrix_headless(doc_manager, data_path, doc=..., preset=...)` — just the Fetch → Calibrate half. Returns `(A, star_records, cond)`. The `star_records` list carries raw per-star photometry ready to be pooled across many subs for a joint fit.

The stacker use case is to call `calibrate_matrix_headless` on each sub, pool all star records, run a single joint fit, then apply the one matrix to every sub via a lightweight pure-numpy call to `extract_channels_regularized`. This gives one consistent calibration across the full session rather than per-sub drift.

Per sub, each line is the same Q blend as Extract, `q × unmixed + (1 − q) × raw channel`, with the dialog's auto Q and raw channel. The unmix uses the matrix with each column divided by the line's main channel, so a pixel of pure Ha comes out at the level it has in R: the scale of the raw channel it is blended with. Both act on the signal above each channel's sky background (the sub's median), and the raw channel's background is added back, so the line frames sit on the background the plain R/G split gives. Nothing is clipped at 0: clipping every sub would lift a faint line in the stack, because noise clipped at 0 averages above 0. The split is a fixed weighted sum of R, G and B, so stacking the split subs gives what splitting the stacked image would (rejection aside); the log line after the matrix lists the weights. (Until 2026-12-07 the unmix used the matrix as fitted, whose entries are in star-flux units, 27 to 900. Its term came out 1/30 to 1/900 of the raw channel's, so the advanced split was in effect the plain R/G split.)

The stacker measures its calibration stars on each sub's calibrated Bayer mosaic demosaiced bilinear, plate-solving each one, not on the registered frames. RCD and the other colour-guided demosaics pull an undersampled star's channels toward each other, which inflates exactly the cross-talk the split subtracts: on IMX571 dual-band subs at 7.4″/px, RCD gave OIII into R 0.17–0.29 and Ha into B 0.06–0.18 where bilinear gave 0. Nebulae are smooth, so the RCD frames the split runs on show their colours right. With no Bayer source (RGB lights) it falls back to the registered frames and says so in the log. Calibrate here on the master stacked from the same 47 subs gave yet another matrix (Ha into B 0.09, OIII B/G 1.98, against bilinear's 0 and 1.03–1.08): on undersampled one-shot-colour data, star colours read off a stack aren't clean either.

> **Credits.** **Gaia XP spectra** are from ESA's Gaia mission (DR3+); SASpro accesses them via a local bulk-library of pre-cached spectra. **SEP** (Source Extractor for Python, Barbary 2016) is used for star detection and aperture photometry. **SciPy** provides the NNLS solver (`scipy.optimize.nnls`). The **NBExtract algorithm itself** — the empirical 3×2 mixing matrix fit from Gaia XP stars, the sigma-clipped iterative NNLS with design-matrix normalisation, the condition-number-based auto-Q with its SVD and row-similarity weightings, the matrix-driven dominant-channel detection with 5-percentage-point tie-breaking, the Q-blended regularisation, the three-tier fallback with wavelength-driven channel assignment, and the stacker-integration `calibrate_only` API — is SASpro-exclusive, by Franklin Marek. It is the dual-band narrowband counterpart to SSSC and shares its spectrophotometric philosophy.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
