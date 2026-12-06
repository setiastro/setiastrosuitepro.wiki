Calibrated aperture photometry on linear astronomical data: catalog-anchored integrated magnitudes, surface brightness in mag/arcsec², robust background subtraction with placement verification, and direct AAVSO Extended-format export.

> **Published-science tool.** This is the photometry engine used in **Franklin Marek (2026),** *"Calibrated Emission-Line Surface Photometry of the High–Proper-Motion Planetary Nebula Sh 2-68 (PN G030.6+06.2),"* SetiAstro Technical Note, where it produced calibrated µ measurements across physically distinct regions of the nebula in Hα, \[O III\], and \[S II\] — reaching µ ≈ 23.8 mag/arcsec² in the deepest \[O III\] halo detection. The whitepaper is [available on setiastro.com](https://www.setiastro.com/s/Calibrated-Emission-Line-Surface-Photometry-of-the-High-Proper-Motion-Planetary-Nebula-SH2-68.pdf). If you use this tool for publication, cite the whitepaper and this release of SASpro.

At its core the tool solves one equation per channel from a field of catalog stars — the photometric **zero point** that relates measured instrumental magnitudes to a real stellar magnitude system — and then uses that zero point to turn an arbitrary user-defined region of the sky into a calibrated magnitude and surface brightness. It operates exclusively on linear data (no stretches, no clipping), carries full uncertainty propagation from the per-star ZP scatter and background noise all the way to the reported ±3σ, and verifies the result by re-measuring your target against four independently-placed background boxes.

> **The image must be linear.** This tool only produces meaningful numbers on linear-light data — the raw master, calibrated stack, or any linear transform of them (crop, mosaic, drizzle). A stretched image breaks the ZP relation: the instrumental magnitudes of the catalog stars no longer sit on a straight line and the fit becomes meaningless. If you've stretched the image for display, revert to the linear version before measuring.

## 1. One click: pick the target, then Measure

Pick what to measure, then click **Measure**:

> **1 — Pick the target.** Click **Star**, **Box**, **Ellipse** or **Freehand**. The picker opens on the active image: click a star (an aperture is fitted to it by curve of growth), or drag over the object. The gold box is the sky background, placed automatically. <br>**2 — Measure.** Click **Measure** in the picker (or in the main window). In one go the tool fetches reference stars with known photometry (§2), fits the zero point of each channel (§3) and measures the target (§5): the calibrated magnitude, surface brightness and uncertainty, shown beside the settings with a summary line, the full report and the zero-point fit of each channel.

The catalog stars and zero points are kept for the image and its plate solution, so a second target on the same image is measured without searching the catalogs or fitting again. They are made again on their own when the image changes (an edit, Undo, another view becomes active), when it is solved again, or when a setting that shapes the zero points changes (SEP detect σ, ZP sigma-clip, the mono band). After a run the button reads **Measured ✓** until something changes that would give a different answer.

The image must be plate-solved. If it isn't, Measure offers **Plate Solve and Retry** and carries on once it is solved. If the solution doesn't fit the pixels (the image was cropped or resized after it was solved), the stars in the image don't line up with the catalog; the tool says so and offers to solve the image again and retry (§3).

The zero-point fit under the results is your calibration's reality check (the Sh 2-68 paper's Figure 2 is this exact plot for three narrowband frames), and the report includes a Bortle-scale estimate of your sky quality. For experts the steps stay available under **Advanced** (**Fetch Catalog Stars**, **Compute Zero Points**, **Show ZP Graphs**, **Clear All**), with every setting that tunes the calibration. Those settings are remembered between sessions; **Reset** puts them back to their defaults.

## 2. Catalog stars

Measure first needs reference stars with known photometry in the frame. It reads the active document's WCS header, builds a field center and radius from the image corners, and queries catalogs in this order:

1. **Local Gaia XP library** (primary) — every Gaia source in the library (DR4, G 4–17; DR3 in a library installed earlier) that falls inside your frame (earlier versions matched only the stars near a grid of sample points, which found 3–51% of them depending on plate scale). Each matched spectrum is integrated through Johnson B / V and Cousins R passbands to synthesize per-star photometry, calibrated against Landolt standard stars to about 0.01 mag (see §9.5). This source is fully offline and typically delivers hundreds to thousands of stars across a modest field.
2. **SIMBAD** (augment) — a cone query to SIMBAD at CDS Strasbourg, failing over to the Harvard and IDIA mirrors when it is down (with a VizieR SIMBAD-mirror fallback on separate CDS infrastructure after that). SIMBAD contributes bright saturated stars Gaia XP cannot cover, and lifts identifiers / spectral types / Pickles-match template labels onto the XP matches (2″ cross-match tolerance).
3. **APASS DR9** via VizieR (last-resort) — only triggered if the Gaia XP + SIMBAD union has fewer than 20 stars. Common on small FOVs with no local Gaia library installed, or during a widespread CDS outage.

The result is a single merged star list cached into the document's metadata under `SFCC_star_list` (the Variable Stars & Exoplanets tool reads it too). Later runs on the same document skip the catalog query and use the cache as long as it still fits the image's plate solution: the cached stars, projected through the current solution, must land on the pixels they were stored with. After a re-solve, crop or resize the stars are fetched again. **Clear All** (under Advanced) forgets the cache. The cache is not an edit: keeping or clearing it adds no Undo step and leaves the image unmodified.

> **Catalog-source resilience.** SIMBAD and VizieR have had serious outages this year — the SIMBAD TAP endpoint can fail silently for hours. The local Gaia XP library insulates you from all of that: it was promoted to primary catalog source precisely so your workflow stays productive during CDS downtime. If you plan to do serious photometry regularly, install the Gaia XP library through the Gaia Database tool once; the primary catalog becomes read-only disk access from then on.

## 3. Zero points

With the catalog stars in hand, Measure:

1. Runs **SEP** source detection on the gray-mean of the image (or the mono plane for mono images) using the configured **SEP detect σ** threshold.
2. Estimates the scene FWHM from the median of the detected sources' second-moment semi-axes, and uses that to drive per-star aperture sizing.
3. **Cross-matches** catalog stars to detections with mutual nearest-neighbour at a tolerance that starts at 3 px and grows (6, 12, 24 px) until at least 16 matches are secured — this is forgiving of small WCS offsets.
4. Runs **per-star aperture photometry** with sized apertures and local annulus background subtraction (§10.2).
5. Fits a **sigma-clipped zero point** per channel: computes one ZP candidate per matched star, iteratively rejects outliers at the configured **ZP sigma-clip** threshold (default 2.5σ), and reports the median of the survivors (§10.3).

Three settings govern this stage, all under **Advanced**:

- **SEP detect σ** (2-50, default 5) — detection threshold for source extraction, in multiples of the background noise. Lower picks up fainter stars (more matches, more noise); raise to 8-10 on crowded or noisy fields. Does not affect your target measurement, only the ZP ensemble.
- **ZP sigma-clip** (1.0-10.0, default 2.5) — sigma-clipping threshold for rejecting outlier stars from the ZP fit, iterated three times. Lower is more aggressive; the default is a safe choice for most fields. Drop to 2.0 in dense fields where blended neighbours contaminate the per-star photometry.
- **Mono/L band** — for mono images, controls which catalog magnitude the fit uses. **L→V**, **R→R**, **G→V**, **B→B**. For RGB images this is forced: R→Rmag, G→Vmag, B→Bmag. The line above Advanced says which band the active image is calibrated on.

The results show a per-channel scatter plot of catalog magnitude vs instrumental magnitude (**Show ZP Graphs** under Advanced opens it larger, one tab per channel). The fit line is drawn as y = x + ZP, kept points are blue, clipped points are red. For a healthy calibration this looks like a tight straight line across six to eight magnitudes of dynamic range (as in the whitepaper's Figure 2 for all three narrowband frames). A visibly nonlinear plot — sagging at the bright end, hooking at the faint end — means saturation or detection noise is biasing the fit, and the measurement should be redone with revised SEP settings.

> **When the plate solution doesn't fit the pixels.** With the local Gaia library installed, the stars detected in the image are checked against Gaia through the image's WCS (the same check SPCC and SSSC run). A solution that lines up no better than chance gets a prompt with **Plate Solve and Retry** (**Re-solve and Retry** with the Gaia blind solver once a Blind Solve Index is built), and the run starts over on the new solution. Without the library the match rate decides: if fewer than \~15% of the catalog stars (or fewer than 12) match, the same offer appears, with the match statistics under **Show details** and **Continue Anyway** if you know better. Either way this is almost always a crop or resize after the image was solved.

> **Crowded-field warning.** If 25% or more of your matched stars have a neighbour inside their background annulus, the summary line above the results carries a *Dense field* note. The annulus background subtraction is contaminated by neighbour light in that regime, which pulls the faint end of the ZP relation and inflates its scatter. In practice this hits globular cluster cores and some rich galactic disk fields; nebular and galaxy fields are rarely affected.

## 4. Picking a target

Click **Star**, **Box**, **Ellipse** or **Freehand** to open the region picker in that mode (Measure with no target opens it too). The picker shows the active image (optionally autostretched for visibility — the stretch is display-only, your measurement uses the linear pixels) and follows it: click another image's window and the picker shows that one. The four selection modes can also be switched from the dropdown at the top:

- **Box** — click-drag a rectangle. Finalizes in red on release.
- **Ellipse** — click-drag an ellipse. Same interaction.
- **Freehand** — click-drag a lasso of any shape. Closes automatically when you release the mouse.
- **Star (auto)** — click near a star's core and the tool runs SEP on a 128×128 window around the click, picks the closest detection, measures its curve of growth, and fits an ellipse enclosing a user-specified fraction of its flux. This is how you do single-star photometry (variable stars for AAVSO, standard stars) without hand-sizing the aperture.

> **Picker controls.** <br>**Left-click drag** — draw a selection (Box/Ellipse/Freehand modes). <br>**Left-click** — identify a star to aperture-fit (Star auto mode). <br>**Mouse wheel** — zoom under the cursor. <br>**Zoom In / Out / Fit / 1:1** toolbar — explicit zoom controls. <br>**Enable/Disable Auto-Stretch** — toggle a display-only stretch to see dim regions. <br>**Find Background** — manually trigger (or re-trigger) the automatic background box placement. <br>**Measure** — use the current selection, close the picker and measure it. <br>**Use Target** — use the current selection without measuring (to save it as a region, for example).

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

## 5. The measurement

Measure combines the target mask with the background box (placed automatically by `auto_rect_box`; **Find Background** in the picker places it again), computes net flux via scaled background subtraction, propagates uncertainty from the background noise and the ZP SEM, applies the systematic floor, and shows the report in the results panel.

For a **mono** image the report gives:

- Net flux and its 1σ uncertainty (both in linear image units).
- Object area and background area in pixels.
- The systematic floor value folded in.
- **Integrated magnitude** on the chosen band's scale, ± total 3σ.
- **Background surface brightness** µ<sub>bg</sub> in mag/arcsec² (if pixscale is known from the WCS).
- **Estimated Bortle class** from the background µ (unless a narrowband filter is detected in the header, in which case this is reported as N/A — a 4.5 nm Hα filter is a sky-brightness measurement of a different physical quantity entirely).
- **Surface brightness** µ of the target region in mag/arcsec² ± total 3σ.

For an **RGB** image the same quantities are reported per channel: m\_R, m\_G, m\_B and µ\_R, µ\_G, µ\_B, each with its own ±3σ. The Bortle estimate comes from the green channel.

The summary line above the report repeats the headline numbers and how many catalog stars set the zero points. Use **Copy to Clipboard** to paste the full report into an observation log or paper, or **Open in Window** to keep a report on screen while you measure the next target and compare.

### 5.1 The systematic floor

The **Systematic floor** setting (under Advanced; mag, 0-1.0, default 0.100) is a catch-all for calibration uncertainties not captured by photon and background statistics: ZP colour term, narrowband-to-broadband mapping, flat-field residuals, and the sensitivity of the result to background placement. The reported ± is *3× the combined uncertainty*:

```math
\sigma_{\mathrm{tot}} = \sqrt{\sigma_{\mathrm{stat}}^2 + \sigma_{\mathrm{sys}}^2}
```

```math
\Delta m = 3\,\sigma_{\mathrm{tot}}
```

A value of 0.100 mag is defensible for calibrated narrowband surface photometry — this is the value used in the Sh 2-68 paper. Raise it (0.15-0.20) if your calibration is less certain (e.g. small ZP ensemble, visible non-linearity in the ZP plot); lower it only with explicit justification.

### 5.2 Four-quadrant background robustness check

Check **Verify against 4-quadrant backgrounds** (under Advanced) before measuring and the report gains an extra section: the target is re-measured against the primary background box *plus* an independent 50×50 (or your sized) box automatically placed in each of the four image quadrants. The four quadrant boxes are chosen as the darkest source-free region in each quadrant that does not overlap with the primary background box's keep-out zone, so the quadrant placements can never duplicate your primary.

The section reports µ measured against each background, their spread (max − min), and a verdict: **ROBUST** if the maximum deviation from the primary measurement sits within the 3σ error envelope, **SENSITIVE** if it exceeds it. "SENSITIVE" is not necessarily wrong — it tells you the measurement depends on where you drew the background box, which may itself be a physical reality (an uneven gradient, a nebula filling most of the frame). "ROBUST" is a strong defence of the quoted value: the Sh 2-68 whitepaper's two-background Hα coma check (0.004 mag agreement, far inside the 3σ envelope) is exactly this check surfaced as a published number.

The **Full Image View** button opens an annotated full-frame overview showing the target as a red mask overlay with an adjustable opacity, the primary background box in gold, and (toggleable) the four qualifying quadrant backgrounds in cyan. This is the figure you want in a whitepaper's aperture-placement section: it unambiguously documents where every number came from. Save as PNG/TIFF or copy straight to the clipboard.

## 6. AAVSO submission

The AAVSO panel under the results wraps the AAVSO Extended-format upload workflow around the measurement engine. The sequence is:

1. **Measure** a star (click **Star**, click the star in the picker, then **Measure**).
2. **Identify Target** — queries SIMBAD at the target's centroid RA/Dec and resolves the result to a VSX / AAVSO designation when one exists.
3. **Add Measurement → AAVSO Batch** — formats one Extended-format row per channel (TR/TG/TB for RGB, or your mono filter) and appends to the batch. The tool prompts for the STARID (prefilled from Identify Target), the check-star name and magnitude (suggested from the brightest in-field catalog star of similar brightness to the target, preferring stars the zero-point step measured; a name longer than AAVSO's 20-character limit becomes the star's position, J*hhmmss.s±ddmmss*), and airmass if the FITS header doesn't yield one. Rows are ENSEMBLE rows, so KMAG is the check star *measured* in this image through the same zero point, as AAVSO defines it for ensembles; the catalog value you confirm is used only when the check star wasn't among the measured stars. NOTES records how the zero point was set, from which catalogs, and what KMAG is, and when Gaia XP comparison magnitudes were used it says what they are.
4. **AAVSO Batch** — opens the batch window. Review, delete bad rows, and export a valid Extended-format file; the tool offers to open the AAVSO WebObs upload page afterward.

The exported file carries 1σ statistical errors (per AAVSO convention), not the 3σ totals the report shows. Your observer code is remembered between sessions. The filter mapping prefers the FITS `FILTER` card when it maps confidently (standard Johnson/Cousins or Sloan letters, Astrodon-labeled filters, "g'" and similar); when it's ambiguous you're prompted with a dropdown pre-selected to the best guess.

## 7. The ROI preview and full-image view

The **Target** box shows a live crop around your current target region, with the mask drawn as a red translucent overlay. Two controls under Advanced govern it: **Overlay opacity** (0-1.0, default 0.25) and its **padding** (0-200 px around the mask bbox, default 20). The crop stretches for display — it never affects the measurement. This is the fastest way to confirm you're measuring the correct region before clicking Measure.

The **Full Image View** button opens the whole frame with the same overlays plus the primary and (toggleable) qualifying backgrounds drawn in. This is the publication-ready figure.

## 8. Clear All

**Clear All** (under Advanced) wipes everything: cached stars, computed zero points, the target, and the star list cached on the active document. Measure already fetches the stars again when the plate solution changes (re-solve, crop, resample); use Clear All to force a fresh catalog search anyway.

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

For stars matched out of the local Gaia XP library, the catalog magnitudes used in the ZP fit are not pre-tabulated — they are synthesized from the star's stored BP/RP spectrum. The library's sampled spectra (Gaia DR4, or DR3 in a library installed earlier; 336–1020 nm) are absolutely calibrated, in W m<sup>−2</sup> nm<sup>−1</sup>. Given the flux density *f<sub>λ</sub>*(λ) and the transmission *T<sub>X</sub>*(λ) of the bundled Johnson B, Johnson V and Cousins-type R curves, each band is a photon count:

```math
S_X = \int f_\lambda(\lambda)\,\lambda\,T_X(\lambda)\,d\lambda
```

Vega-system zero points *Z<sub>X</sub>* come from the Pickles A0V template (B−V = V−R = 0 for an A0V star) and a V = 0 flux density of 3.631×10<sup>−11</sup> W m<sup>−2</sup> nm<sup>−1</sup> (Bessell 1998):

```math
X_{\mathrm{raw}} = -2.5 \log_{10} S_X + Z_X
```

A linear colour term per band finishes the calibration, with c = B<sub>raw</sub> − V<sub>raw</sub>. DR4's spectra are calibrated a little differently from DR3's, so each release has its own terms, and every star uses the terms of the release its spectrum came from. For DR4 they were fitted to 15,519 Landolt and Clem & Landolt standard stars brighter than G 17:

```math
B = B_{\mathrm{raw}} + 0.0259 + 0.0822\,c \qquad V = V_{\mathrm{raw}} + 0.0083 + 0.0106\,c \qquad R = R_{\mathrm{raw}} + 0.0008 + 0.0308\,c
```

For DR3, to 3,736 standards brighter than G 15:

```math
B = B_{\mathrm{raw}} + 0.0266 + 0.0743\,c \qquad V = V_{\mathrm{raw}} + 0.0183 - 0.0055\,c \qquad R = R_{\mathrm{raw}} + 0.0042 + 0.0342\,c
```

Against those standards the DR4 result scatters by 0.016 mag in B, 0.011 in V and 0.011 in R (0.020, 0.013 and 0.013 for the faintest stars, G 16–17), and the DR3 result by 0.015, 0.011 and 0.010. Neither shows a trend in brightness down to its library's limit, and a half-and-half test (fit on one half, check on the other) gives the same scatter. APASS DR9 agrees to about 0.04 mag. The Variable Stars & Exoplanets tool's AAVSO export uses the same magnitudes when APASS and UCAC4 can't be reached.

**Stars brighter than G 4.** Gaia's detectors saturate on them, and their XP spectra come out too blue: against Hipparcos, B−V is 0.05–0.06 mag too blue at G 3.5–4, 0.13–0.18 at G 3–3.5 and 0.35–0.74 brighter than G 3, in DR3 and DR4 alike. The DR4 library leaves them out, so their catalog magnitudes come from SIMBAD (§9.6) when it has them. SASpro carries their DR4 spectra itself for display in the Neighborhood Explorer and WIMI, but no photometry tool reads them. A DR3 library still holds them, from G 2.2.

**Earlier versions** integrated Gaussian stand-ins for the passbands and anchored each star to its Gaia G through a Gaussian G band. That left B, V and R about 0.6, 1.3 and 1.4 mag too faint, so magnitudes measured against the local Gaia XP catalog came out too faint by the same amounts. Measure again any result you kept; a catalog cached on a document by an earlier version is recognised and fetched again.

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

> **Credits.** Magnitude / Surface Brightness Tool — the overall architecture, the local-Gaia-XP synthetic-photometry pipeline with per-star Gaia-G anchoring, the WCS-locked region library, the four-quadrant background robustness check, and the Sh 2-68 whitepaper deployment — is original work by **Franklin Marek** for SetiAstro Suite Pro. The following components are standard and credited to their communities: source extraction via **SEP** (Barbary 2016, Python port of Bertin & Arnouts' SExtractor); catalog data from **Gaia DR4** (DR3 in libraries installed earlier; ESA/Gaia Collaboration; DR4 XP spectra sampled with GaiaXPy 3.0.0, doi:10.5281/zenodo.24749625), **SIMBAD** and the **VizieR** SIMBAD mirror (CDS Strasbourg), and **APASS DR9** (AAVSO); object naming via **VSX** and submission format per **AAVSO Extended** specifications; stellar-type templates via the **Pickles** stellar flux library (Pickles 1998); the **Bortle scale** correspondence (Bortle 2001); robust σ from MAD (standard Rousseeuw & Croux convention); separable aperture photometry on background-subtracted stamps (standard SExtractor practice). The published science demonstrating the tool is **Marek (2026)**, *"Calibrated Emission-Line Surface Photometry of the High–Proper-Motion Planetary Nebula Sh 2-68 (PN G030.6+06.2)"*, SetiAstro Technical Note.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
