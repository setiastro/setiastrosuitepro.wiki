Calibrated aperture photometry on linear astronomical data: catalog-anchored integrated magnitudes, surface brightness in mag/arcsec², robust background subtraction with placement verification, and direct AAVSO Extended-format export.

> **Published-science tool.** This is the photometry engine used in **Franklin Marek (2026),** *"Calibrated Emission-Line Surface Photometry of the High–Proper-Motion Planetary Nebula Sh 2-68 (PN G030.6+06.2),"* SetiAstro Technical Note, where it produced calibrated µ measurements across physically distinct regions of the nebula in Hα, \[O III\], and \[S II\] — reaching µ ≈ 23.8 mag/arcsec² in the deepest \[O III\] halo detection. The whitepaper is [available on setiastro.com](https://www.setiastro.com/s/Calibrated-Emission-Line-Surface-Photometry-of-the-High-Proper-Motion-Planetary-Nebula-SH2-68.pdf). If you use this tool for publication, cite the whitepaper and this release of SASpro.

At its core the tool solves one equation per channel from a field of catalog stars — the photometric **zero point** that relates measured instrumental magnitudes to a real stellar magnitude system — and then uses that zero point to turn an arbitrary user-defined region of the sky into a calibrated magnitude and surface brightness. It operates exclusively on linear data (no stretches, no clipping), carries full uncertainty propagation from the per-star ZP scatter and background noise all the way to the reported ±3σ, and verifies the result by re-measuring your target against four independently-placed background boxes.

> **The image must be linear.** This tool only produces meaningful numbers on linear-light data — the raw master, calibrated stack, or any linear transform of them (crop, mosaic, drizzle). A stretched image breaks the ZP relation: the instrumental magnitudes of the catalog stars no longer sit on a straight line and the fit becomes meaningless. If you've stretched the image for display, revert to the linear version before measuring.

## 1. The four-step workflow at a glance

Measurement always runs in the same order:

> **Step 1 — Fetch catalog stars.** Pull reference stars with known photometry from the local Gaia XP library (primary), SIMBAD (augment), and APASS (last-resort fallback). Needs a plate-solved WCS header. <br>**Step 2 — Compute zero points.** Detect stars in the actual image with SEP, cross-match to the catalog, run per-star aperture photometry, and fit ZP per channel with sigma-clipped linear regression. <br>**Step 3 — Pick target region.** Define what you want to measure — a box, ellipse, freehand lasso, or a single star auto-fit by curve-of-growth — on the linear image. <br>**Step 4 — Measure.** Integrate the region's flux, subtract the automatically-chosen or manually-placed sky background, and report the calibrated magnitude, surface brightness, and uncertainty.

Each step produces output you can inspect before continuing. Step 2 opens a scatter plot of catalog mag vs instrumental mag with the fit line and clipped points marked — the plot *is* your calibration's reality check (the Sh 2-68 paper's Figure 2 is this exact plot for three narrowband frames). Step 4 opens a non-blocking results dialog with every number you need, including a Bortle-scale estimate of your sky quality.

## 2. Step 1 — Fetching catalog stars

Click **Step 1: Fetch Catalog Stars**. The tool reads the active document's WCS header, builds a field center and radius from the image corners, and queries catalogs in this order:

1. **Local Gaia XP library** (primary) — Gaia DR3 sources with stored BP/RP spectra, matched by position in a radius sweep across your field. Each matched spectrum is integrated through Johnson B / V / R passbands to synthesize per-star photometry, then anchored to each star's real Gaia G magnitude (see §10.5) to put the result on a true magnitude scale. This source is fully offline and typically delivers hundreds to thousands of stars across a modest field.
2. **SIMBAD** (augment) — a cone query to SIMBAD at CDS Strasbourg, failing over to the Harvard and IDIA mirrors when it is down (with a VizieR SIMBAD-mirror fallback on separate CDS infrastructure after that). SIMBAD contributes bright saturated stars Gaia XP cannot cover, and lifts identifiers / spectral types / Pickles-match template labels onto the XP matches (2″ cross-match tolerance).
3. **APASS DR9** via VizieR (last-resort) — only triggered if the Gaia XP + SIMBAD union has fewer than 20 stars. Common on small FOVs with no local Gaia library installed, or during a widespread CDS outage.

The result is a single merged star list cached into the document's metadata under `SFCC_star_list` (shared with the Spectral Flux Color Calibration tool). Subsequent runs on the same document skip the catalog query entirely and use the cache. Use **Clear All** to invalidate it.

> **Catalog-source resilience.** SIMBAD and VizieR have had serious outages this year — the SIMBAD TAP endpoint can fail silently for hours. The local Gaia XP library insulates you from all of that: it was promoted to primary catalog source precisely so your workflow stays productive during CDS downtime. If you plan to do serious photometry regularly, install the Gaia XP library through the Gaia Database tool once; the primary catalog becomes read-only disk access from then on.

## 3. Step 2 — Computing zero points

Click **Step 2: Compute Zero Points**. The tool:

1. Runs **SEP** source detection on the gray-mean of the image (or the mono plane for mono images) using the configured **SEP detect σ** threshold.
2. Estimates the scene FWHM from the median of the detected sources' second-moment semi-axes, and uses that to drive per-star aperture sizing.
3. **Cross-matches** catalog stars to detections with mutual nearest-neighbour at a tolerance that starts at 3 px and grows (6, 12, 24 px) until at least 16 matches are secured — this is forgiving of small WCS offsets.
4. Runs **per-star aperture photometry** with sized apertures and local annulus background subtraction (§10.2).
5. Fits a **sigma-clipped zero point** per channel: computes one ZP candidate per matched star, iteratively rejects outliers at the configured **ZP sigma-clip** threshold (default 2.5σ), and reports the median of the survivors (§10.3).

Three settings govern this stage:

- **SEP detect σ** (2-50, default 5) — detection threshold for source extraction, in multiples of the background noise. Lower picks up fainter stars (more matches, more noise); raise to 8-10 on crowded or noisy fields. Does not affect your target measurement, only the ZP ensemble.
- **ZP sigma-clip** (1.0-10.0, default 2.5) — sigma-clipping threshold for rejecting outlier stars from the ZP fit, iterated three times. Lower is more aggressive; the default is a safe choice for most fields. Drop to 2.0 in dense fields where blended neighbours contaminate the per-star photometry.
- **Mono/L band** — for mono images, controls which SIMBAD catalog magnitude the fit uses. **L→V**, **R→R**, **G→V**, **B→B**. For RGB images this is forced: R→Rmag, G→Vmag, B→Bmag.

Afterward, click **Show ZP Graphs** to open a per-channel scatter plot of catalog magnitude vs instrumental magnitude. The fit line is drawn as y = x + ZP, kept points are blue, clipped points are red. For a healthy calibration this looks like a tight straight line across six to eight magnitudes of dynamic range (as in the whitepaper's Figure 2 for all three narrowband frames). A visibly nonlinear plot — sagging at the bright end, hooking at the faint end — means saturation or detection noise is biasing the fit, and the measurement should be redone with revised SEP settings.

> **Low match-rate warning.** If Step 2 matches fewer than \~15% of catalog stars (or fewer than 12 total), the tool warns you with a dialog. This is almost always a WCS problem: the plate solution doesn't match the current pixel grid (because the image was cropped, resized, or the catalog cache is stale from a different crop). The fix is to re-solve *this exact image* and re-run Steps 1 and 2.

> **Crowded-field warning.** If 25% or more of your matched stars have a neighbour inside their background annulus, Step 2 appends a *Dense field* note to the status line. The annulus background subtraction is contaminated by neighbour light in that regime, which pulls the faint end of the ZP relation and inflates its scatter. In practice this hits globular cluster cores and some rich galactic disk fields; nebular and galaxy fields are rarely affected.

## 4. Step 3 — Picking a target region

Click **Step 3: Pick Target Region** to open the region picker. The picker shows your image (optionally autostretched for visibility — the stretch is display-only, your measurement uses the linear pixels) and offers four selection modes selected from the dropdown at the top:

- **Box** — click-drag a rectangle. Finalizes in red on release.
- **Ellipse** — click-drag an ellipse. Same interaction.
- **Freehand** — click-drag a lasso of any shape. Closes automatically when you release the mouse.
- **Star (auto)** — click near a star's core and the tool runs SEP on a 128×128 window around the click, picks the closest detection, measures its curve of growth, and fits an ellipse enclosing a user-specified fraction of its flux. This is how you do single-star photometry (variable stars for AAVSO, standard stars) without hand-sizing the aperture.

> **Picker controls.** <br>**Left-click drag** — draw a selection (Box/Ellipse/Freehand modes). <br>**Left-click** — identify a star to aperture-fit (Star auto mode). <br>**Mouse wheel** — zoom under the cursor. <br>**Zoom In / Out / Fit / 1:1** toolbar — explicit zoom controls. <br>**Enable/Disable Auto-Stretch** — toggle a display-only stretch to see dim regions. <br>**Find Background** — manually trigger (or re-trigger) the automatic background box placement. <br>**Use Target** — commit the current selection and return to the main dialog.

### 4.1 Star (auto) mode: curve-of-growth aperture

Switch to **Star (auto)** and the picker exposes two extra controls:

- **Capture** (90.0-99.9 %, default 99.0 %) — the fraction of total stellar flux the aperture should enclose. The half-flux radius (HFR) alone captures only 50% — far too little for an absolute magnitude. 99% is the right default for AAVSO submissions; 95% is slightly tighter and gives a better SNR for photometry of a very faint star against a bright background.
- **Circular** — ignore the measured ellipticity and force a circular aperture. Useful for intercomparison with other photometry packages that use circular apertures by convention.

The algorithm: SEP runs on a cutout around your click with a decreasing detection threshold until a source is found; the nearest source to the click wins. The second-moment axes *a*, *b*, and position angle *θ* give the aperture's shape. The *half-flux radius* is measured directly from the curve of growth; the *capture-fraction radius* is read from the same curve at your chosen flux percentile. The ellipse is scaled area-preservingly to that radius and drawn on the image for inspection. Re-click to try a different source, or adjust Capture% and re-click to re-fit.

### 4.2 Finding a star by name

Instead of clicking in the picker, you can type a name into the **Find a star by name** field on the main dialog and press Enter. SIMBAD resolves the name, the tool projects RA/Dec to pixels through the WCS, confirms the star falls on the frame, opens the picker in Star (auto) mode, and auto-fits it on the first attempt. For AAVSO variable-star submission this is faster than clicking, especially on dense fields.

### 4.3 Saving and loading WCS-locked regions

**Save Region** stores the current target as a **sky polygon** (RA/Dec coordinates), tagged with the OBJECT header value as its default name. **Load Region** reprojects a saved region through the current image's WCS and rasterizes it onto this frame.

Because the storage format is in sky coordinates, the same physical patch of the nebula is measured identically across different stacks of the same object — different nights, different filters, different subs, re-registered or re-cropped. In the Sh 2-68 whitepaper this is how the Hα coma was re-measured against two independent background placements with aperture-level agreement to 0.004 mag (Table 2 of the paper). Regions densify to \~64 vertices on save, so distortion-corrected (SIP) WCS solutions re-project faithfully: a straight edge in pixel space on image A becomes a slightly curved edge on image B's pixel grid, exactly as the physics demands.

## 5. Step 4 — Measuring the region

Click **Step 4: Measure Object Region**. The tool combines the target mask with the background mask (automatically placed by `auto_rect_box` if you haven't drawn one), computes net flux via scaled background subtraction, propagates uncertainty from the background noise and the ZP SEM, applies the systematic floor, and opens a non-blocking results dialog.

For a **mono** image the results dialog reports:

- Net flux and its 1σ uncertainty (both in linear image units).
- Object area and background area in pixels.
- The systematic floor value folded in.
- **Integrated magnitude** on the chosen band's scale, ± total 3σ.
- **Background surface brightness** µ<sub>bg</sub> in mag/arcsec² (if pixscale is known from the WCS).
- **Estimated Bortle class** from the background µ (unless a narrowband filter is detected in the header, in which case this is reported as N/A — a 4.5 nm Hα filter is a sky-brightness measurement of a different physical quantity entirely).
- **Surface brightness** µ of the target region in mag/arcsec² ± total 3σ.

For an **RGB** image the same quantities are reported per channel: m\_R, m\_G, m\_B and µ\_R, µ\_G, µ\_B, each with its own ±3σ. The Bortle estimate comes from the green channel.

The dialog is non-modal — you can leave it open while you tweak the region or roll the systematic floor and remeasure. Use **Copy to Clipboard** to paste the full report into an observation log or paper.

### 5.1 The systematic floor

The **Systematic floor** setting (mag, 0-1.0, default 0.100) is a catch-all for calibration uncertainties not captured by photon and background statistics: ZP colour term, narrowband-to-broadband mapping, flat-field residuals, and the sensitivity of the result to background placement. The reported ± is *3× the combined uncertainty*:

```math
\sigma_{\mathrm{tot}} = \sqrt{\sigma_{\mathrm{stat}}^2 + \sigma_{\mathrm{sys}}^2}
```

```math
\Delta m = 3\,\sigma_{\mathrm{tot}}
```

A value of 0.100 mag is defensible for calibrated narrowband surface photometry — this is the value used in the Sh 2-68 paper. Raise it (0.15-0.20) if your calibration is less certain (e.g. small ZP ensemble, visible non-linearity in the ZP plot); lower it only with explicit justification.

### 5.2 Four-quadrant background robustness check

Check **Verify against 4-quadrant backgrounds** before measuring and the results dialog gains an extra section: the target is re-measured against the primary background box *plus* an independent 50×50 (or your sized) box automatically placed in each of the four image quadrants. The four quadrant boxes are chosen as the darkest source-free region in each quadrant that does not overlap with the primary background box's keep-out zone, so the quadrant placements can never duplicate your primary.

The section reports µ measured against each background, their spread (max − min), and a verdict: **ROBUST** if the maximum deviation from the primary measurement sits within the 3σ error envelope, **SENSITIVE** if it exceeds it. "SENSITIVE" is not necessarily wrong — it tells you the measurement depends on where you drew the background box, which may itself be a physical reality (an uneven gradient, a nebula filling most of the frame). "ROBUST" is a strong defence of the quoted value: the Sh 2-68 whitepaper's two-background Hα coma check (0.004 mag agreement, far inside the 3σ envelope) is exactly this check surfaced as a published number.

The **Full Image View** button opens an annotated full-frame overview showing the target as a red mask overlay with an adjustable opacity, the primary background box in gold, and (toggleable) the four qualifying quadrant backgrounds in cyan. This is the figure you want in a whitepaper's aperture-placement section: it unambiguously documents where every number came from. Save as PNG/TIFF or copy straight to the clipboard.

## 6. AAVSO submission

The right-column AAVSO panel wraps the AAVSO Extended-format upload workflow around the measurement engine. The sequence is:

1. **Measure** a star (Step 4 after picking it in Star-auto mode).
2. **Identify Target** — queries SIMBAD at the target's centroid RA/Dec and resolves the result to a VSX / AAVSO designation when one exists.
3. **Add Measurement → AAVSO Batch** — formats one Extended-format row per channel (TR/TG/TB for RGB, or your mono filter) and appends to the batch. The tool prompts for the STARID (prefilled from Identify Target), the check-star name and magnitude (suggested from the brightest in-field catalog star of similar brightness to the target), and airmass if the FITS header doesn't yield one.
4. **AAVSO Batch** — opens the batch window. Review, delete bad rows, and export a valid Extended-format file; the tool offers to open the AAVSO WebObs upload page afterward.

The exported file carries 1σ statistical errors (per AAVSO convention), not the 3σ totals the results dialog shows. Your observer code is remembered between sessions. The filter mapping prefers the FITS `FILTER` card when it maps confidently (standard Johnson/Cousins or Sloan letters, Astrodon-labeled filters, "g'" and similar); when it's ambiguous you're prompted with a dropdown pre-selected to the best guess.

## 7. The ROI preview and full-image view

The main dialog's right column shows a live crop around your current target region, with the mask drawn as a red translucent overlay. Two controls govern it: **Overlay opacity** (0-1.0, default 0.25) and **ROI padding** (0-200 px around the mask bbox, default 20). The crop stretches for display — it never affects the measurement. This is the fastest way to confirm you're measuring the correct region before clicking Measure.

The **Full Image View** button opens the whole frame with the same overlays plus the primary and (toggleable) qualifying backgrounds drawn in. This is the publication-ready figure.

## 8. Clear All

**Clear All** wipes everything: cached stars, computed zero points, drawn regions, and the metadata-cached SIMBAD star list on the active document. Use when the WCS has changed (re-solve, crop, resample) and you need the catalog cross-match done fresh.

## 9. Technical details

*The math behind every number the tool reports.*

### 9.1 Aperture photometry and background subtraction

Target measurement is a straightforward integration over the mask Ω<sub>obj</sub> with a scaled-area background subtraction from a disjoint mask Ω<sub>bg</sub>:

```math
F_{\mathrm{net}} = \sum_{p \in \Omega_{\mathrm{obj}}} I_p - \frac{N_{\mathrm{obj}}}{N_{\mathrm{bg}}}\sum_{p \in \Omega_{\mathrm{bg}}} I_p
```

where *N*<sub>obj</sub> and *N*<sub>bg</sub> are pixel counts. The ratio *N*<sub>obj</sub> / *N*<sub>bg</sub> scales the background sum to the object's area regardless of their relative sizes — one of them can be a 500-pixel freehand lasso and the other a 50×50 box without any correction gymnastics.

The background noise is measured **robustly** on the background mask via the Median Absolute Deviation:

```math
\hat{\sigma}_{\mathrm{bg}} = 1.4826 \cdot \mathrm{median}\!\left(\left|I - \mathrm{median}(I)\right|\right)
```

The 1.4826 factor converts MAD to a standard-deviation equivalent under Gaussian noise assumptions. MAD is used instead of a plain standard deviation because any real stars that leak into the background box inflate std but barely move MAD, which is exactly what we want: the σ we quote should reflect the *sky*, not whatever happens to be sitting in the box.

The flux-level uncertainty assumes photon-dominated Poisson statistics on each pixel, which sum in quadrature over the object area:

```math
\sigma_F = \hat{\sigma}_{\mathrm{bg}} \sqrt{N_{\mathrm{obj}}}
```

### 9.2 Per-star aperture sizing

For each matched catalog star the aperture radii are set from the SEP second-moment axes *a* and *b*, with the FWHM computed from their geometric mean to handle elliptical PSFs:

```math
\mathrm{FWHM}_i = 2.35 \cdot 2\sqrt{a_i\,b_i}
```

```math
r_{\mathrm{ap},i} = 1.5\,\mathrm{FWHM}_i
```

```math
r_{\mathrm{in},i} = 3.0\,\mathrm{FWHM}_i
```

```math
r_{\mathrm{out},i} = 4.5\,\mathrm{FWHM}_i
```

r<sub>ap</sub> is clamped to \[2.0, 15.0\] px, and *r<sub>in</sub>, r<sub>out</sub>* are guaranteed to grow strictly outward from r<sub>ap</sub>. Per-star sizing matters: a bright well-focused star and a dim near-saturation one carry very different FWHM, and a one-size-fits-all aperture systematically under-reads one or over-reads the other.

Local background is estimated as the mean flux per pixel in the annulus r<sub>in</sub>-r<sub>out</sub>:

```math
b_{\mathrm{ann},i} = \frac{F_{\mathrm{ann},i}}{\pi\!\left(r_{\mathrm{out},i}^2 - r_{\mathrm{in},i}^2\right)}
```

and the star's net flux is the aperture sum minus the annulus-level background scaled to the aperture area:

```math
F_{i,\mathrm{net}} = F_{\mathrm{ap},i} - \pi r_{\mathrm{ap},i}^2 \cdot b_{\mathrm{ann},i}
```

SEP's `sum_circle` and `sum_circann` handle fractional-pixel aperture coverage at 5× subpixel sampling, which keeps aperture correction below the 0.01 mag level for well-sampled PSFs.

### 9.3 Zero-point ensemble fit

For each star with net flux *F<sub>i</sub>* > 0 and a catalog magnitude *m*<sub>cat,i</sub> in the chosen band, one ZP candidate is formed:

```math
\mathrm{ZP}_i = m_{\mathrm{cat},i} + 2.5 \log_{10}(F_i)
```

This is the ZP such that *m*<sub>cat,i</sub> = m<sub>inst,i</sub> + ZP, where *m*<sub>inst</sub> = −2.5 log<sub>10</sub>(*F*). A sigma-clipping iteration (up to 3 rounds, threshold set by the **ZP sigma-clip** parameter, default 2.5σ) refines the surviving set:

```math
\mathcal{K} = \left\{i : \left|\mathrm{ZP}_i - \mathrm{median}\right| \leq k\sigma\right\}
```

```math
\mathrm{ZP} = \mathrm{median}\{\mathrm{ZP}_i : i \in \mathcal{K}\}
```

The uncertainty on the median is reported as the standard error of the mean:

```math
\sigma_{\mathrm{ZP}} = \frac{\mathrm{std}(\mathrm{ZP}_i)}{\sqrt{|\mathcal{K}|}}
```

Why the median rather than a weighted mean? With sigma-clipping already in play the surviving set is close to Gaussian around the true ZP, so median and mean converge, but the median remains robust against pathological ZP outliers from blended neighbours or badly-matched sources that happen to sneak through the sigma clip. Reported standard error is more conservative than any weighted mean would give.

Per-target error propagation combines the ZP standard error and the flux SNR in the standard way (δ(log<sub>10</sub>x)/δx = 1/(x ln 10)):

```math
\sigma_m = \sqrt{\sigma_{\mathrm{ZP}}^2 + \left(\frac{2.5}{\ln 10}\cdot\frac{\sigma_F}{F}\right)^2}
```

### 9.4 From magnitude to surface brightness

The integrated target magnitude is:

```math
m = -2.5 \log_{10}(F_{\mathrm{net}}) + \mathrm{ZP}
```

and the surface brightness in mag/arcsec² is obtained by normalizing the flux to the region's angular area:

```math
\mu = -2.5 \log_{10}\!\left(\frac{F_{\mathrm{net}}}{A}\right) + \mathrm{ZP}
```

equivalent to:

```math
\mu = m + 2.5 \log_{10}\!\left(\frac{A}{1\ \mathrm{arcsec}^2}\right)
```

where the angular area is computed from the pixel count and the WCS pixel scale *p* (arcsec/px):

```math
A = N_{\mathrm{obj}} \cdot p^2
```

Pixel scale is read from the WCS celestial pixel-scale matrix as the length of its first column, in arcseconds. This is correct for a plate solution without significant distortion; for highly distorted fields (very wide-field, SIP-heavy) the per-pixel area varies slightly across the frame, and strictly the sum over Ω<sub>obj</sub> of per-pixel areas should be used — a sub-percent correction in practice that this tool does not currently apply.

### 9.5 Local Gaia XP synthetic photometry

For stars matched out of the local Gaia XP library, the catalog magnitudes used in the ZP fit are not pre-tabulated — they are synthesized from the star's stored BP/RP spectrum by integration through Johnson passbands. Given the flux density *f<sub>λ</sub>*(λ) on the Gaia wavelength grid and the Johnson transmission *T<sub>X</sub>*(λ) for X ∈ {B, V, R}:

```math
S_X = \int f_\lambda(\lambda)\,T_X(\lambda)\,d\lambda
```

The raw integrals are on an arbitrary instrumental scale (XP flux units) and are useless as absolute catalog magnitudes directly. To put them on a real magnitude system, each star is anchored to its own real Gaia G magnitude by first synthesizing a Gaia-G instrumental magnitude the same way:

```math
g_{\mathrm{synth}} = -2.5 \log_{10}\!\int f_\lambda(\lambda)\,T_G(\lambda)\,d\lambda
```

and then computing a per-star offset to the real Gaia G from the Gaia DR3 catalog:

```math
C = G_{\mathrm{Gaia}} - g_{\mathrm{synth}}
```

The same offset is applied to all three Johnson synthetic magnitudes:

```math
B,V,R = -2.5 \log_{10}(S_{B,V,R}) + C
```

Because the same multiplicative instrumental scale factor appears in all four integrals, dividing it out via *C* places B, V, R on a real magnitude system star-by-star. Any colour-dependent error in the synthetic Gaia-G passband enters as a systematic that is strongly correlated across all three channels — so it moves the whole ZP up or down together, which the ZP fit absorbs identically to a flat throughput factor. This is why the whitepaper's Figure 2 shows such tight linearity: the per-star anchoring handles the hardest part of making XP spectra behave as catalog photometry.

### 9.6 Catalog cross-match and union

Gaia XP and SIMBAD results are merged by spatial cross-match at 2″:

```math
\theta_{ij} = \arccos(\sin\delta_i\sin\delta_j + \cos\delta_i\cos\delta_j\cos(\alpha_i-\alpha_j))
```

computed via astropy's `match_to_catalog_sky`. Gaia XP is authoritative on position and photometry (uniform calibration across the ensemble matters more for a clean ZP than picking up individual measured mags from a different pipeline). SIMBAD contributes two things: entries with no XP counterpart within 2″ (bright saturated stars Gaia didn't register, well-catalogued objects, etc.), and non-photometric fields — main identifier, object type, spectral type, Pickles-match template — lifted onto XP matches that lacked them. If both tiers fail or the merged list is still too thin (fewer than 20 stars), APASS DR9 is queried as a last-resort fallback and merged the same way.

### 9.7 Star-auto curve-of-growth aperture

In Star (auto) picker mode, the aperture radius is set from the **cumulative flux** as a function of aperture radius centered on the star:

```math
F(r) = \int_0^r 2\pi r'\,I(r')\,dr'
```

Two radii are extracted from the measured curve: the **half-flux radius** (HFR, used to set the search range and as a fallback) is *F(r<sub>HFR</sub>) = ½ F(∞)*, and the aperture radius is the solution of:

```math
F(r_{\mathrm{cap}}) = f \cdot F(\infty), \quad f \in [0.90,\,0.999]
```

where *f* is the user-chosen Capture %. SEP's `flux_radius` solves this numerically on the background-subtracted cutout; if the measurement fails (wings cut off, very faint star), the tool falls back to a Gaussian-equivalent scaling from the HFR using the inverse-CDF relation between *r<sub>HFR</sub>* and *r<sub>cap</sub>*. The ellipse is then scaled area-preservingly to *r<sub>cap</sub>* along the measured *b/a* ratio.

### 9.8 WCS-locked region storage

When you Save Region, the current pixel-space polygon is densified to \~64 vertices per edge, each vertex is projected through the active image's WCS to RA/Dec, and the resulting sky polygon is stored in a JSON region library at the user's config directory. On Load, the sky polygon is projected through the *current* image's WCS back to pixel space and rasterized to a mask via matplotlib's `Path.contains_points` at pixel centres (origin 0 to match astropy's convention).

Densification is the critical step: a straight edge in pixel space on image A is *not* a straight edge on image B's pixel grid if the two frames differ in rotation, scale, or SIP distortion coefficients. Sampling 64 points along each original edge preserves the shape of the sky polygon through the round-trip to within fractional-pixel accuracy, so a region measured on one frame of a time series lands on the same physical patch of sky on every other frame.

### 9.9 Bortle estimation from sky brightness

If a pixel scale is available and the FITS `FILTER` card does not match a narrowband token (Hα, OIII, SII, Hβ, "NB", "NARROWBAND", "DUOBAND", common duo-/tri-/quad-band products), the tool maps the measured background surface brightness to a **Bortle class** using the standard SQM→Bortle correspondence:

| Bortle | Label | Sky µ (mag/arcsec²) |
|---|---|---|
| 1 | Excellent | ≥ 21.99 |
| 2 | Typical dark | 21.89-21.99 |
| 3 | Rural | 21.69-21.89 |
| 4 | Rural/suburban | 20.49-21.69 |
| 5 | Suburban | 19.50-20.49 |
| 6 | Bright suburban | 18.94-19.50 |
| 7 | Suburban/urban | 18.38-18.94 |
| 8 | City | 17.80-18.38 |
| 9 | Inner city | &lt; 17.80 |

The Bortle estimate is explicitly suppressed for narrowband frames because a 4.5 nm filter is not measuring the same quantity as an unfiltered sky-quality meter — a dark NB-filtered background can mask a mediocre visual site. The whitepaper quotes the *site's* visual Bortle rating separately from the *frame's* per-filter sky background measurement, exactly for this reason.

### 9.10 Narrowband-to-broadband mapping

SIMBAD and APASS provide B, V, and R catalog magnitudes directly. Narrowband filters do not match any catalog band perfectly, so SASpro maps them to the closest broadband filter: Hα → R, \[S II\] → R, \[O III\] → V, Hβ → B. This is the convention used in the Sh 2-68 paper and is standard practice in narrowband surface photometry.

The approximation enters the error budget as a per-filter colour term: the catalog's B / V / R passbands are much wider than the narrowband filter, so stars of different spectral types have slightly different throughput ratios, and the ZP shifts by a star-colour-dependent amount. For an ensemble ZP fit over a diverse stellar population this averages out to within the systematic floor (the 0.100 mag default), but strictly it means intra-species comparisons (two \[O III\] measurements of the same object) are more rigorous than inter-species comparisons (an \[O III\] vs an \[S II\] measurement). The whitepaper is explicit about this limitation.

> **Credits.** Magnitude / Surface Brightness Tool — the overall architecture, the local-Gaia-XP synthetic-photometry pipeline with per-star Gaia-G anchoring, the WCS-locked region library, the four-quadrant background robustness check, and the Sh 2-68 whitepaper deployment — is original work by **Franklin Marek** for SetiAstro Suite Pro. The following components are standard and credited to their communities: source extraction via **SEP** (Barbary 2016, Python port of Bertin & Arnouts' SExtractor); catalog data from **Gaia DR3** (ESA/Gaia Collaboration), **SIMBAD** and the **VizieR** SIMBAD mirror (CDS Strasbourg), and **APASS DR9** (AAVSO); object naming via **VSX** and submission format per **AAVSO Extended** specifications; stellar-type templates via the **Pickles** stellar flux library (Pickles 1998); the **Bortle scale** correspondence (Bortle 2001); robust σ from MAD (standard Rousseeuw & Croux convention); separable aperture photometry on background-subtracted stamps (standard SExtractor practice). The published science demonstrating the tool is **Marek (2026)**, *"Calibrated Emission-Line Surface Photometry of the High–Proper-Motion Planetary Nebula Sh 2-68 (PN G030.6+06.2)"*, SetiAstro Technical Note.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
