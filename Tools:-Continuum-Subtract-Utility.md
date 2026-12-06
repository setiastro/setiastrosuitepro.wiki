Removes broadband continuum signal (stars, galaxy light and reflection light) from narrowband frames, so that only line emission remains. By default SASpro measures the continuum scale **spectrophotometrically**: every star is measured in both frames, and when the image is plate-solved each star's own **Gaia XP spectrum** predicts its narrowband/broadband ratio through your sensor and filters, which tells continuum apart from line emission. `Q = 1` is then the measured continuum rather than a starting guess, and the Q Preview lets you tune it per filter before the full-resolution result is committed. The earlier star-based white balance remains available as the classic method.

> **Workflow**<br> Load NB + matching continuum → **Execute** → calibration runs per filter in parallel → **Q Preview** dialog opens → tune Q per filter against live preview → **Accept** → final subtraction + optional denoise + optional stretch → results open as new documents.

## 1. Using the tool

### Loading images

Each slot has a **starry** row (used for the WB fit) and a **+starless** row directly beneath it (optional — receives the same calibration recipe but without star detection). Two load buttons per row:

- **View** — pick an already-open document from a dropdown.
- **File** — browse to a FITS/XISF/TIFF/PNG on disk.

You can also drag an image's ⧉ tab onto a row to load it there, as **View** would.

**Filled for you.** When the tool opens, and whenever you click **Fill from Open Images**, open images go into the empty slots their metadata points at:

- **The filter keyword** (FILTER, FILTER1 and the INDI/ESO forms, from the FITS header or the XISF properties) says Ha, SII, OIII, R, G or B. It is read with the same parser the Stacking Suite's dual-band split and NBExtract use. A colour image goes to **OSC**, or to **HaO3** / **S2O3** when its filter is a dual-band one (L-eXtreme, ALP-T and the like).
- **Starless rows** take images whose stars were removed in SASpro. StarNet, Dark Star, SyQon (Starless and Studio) and RC-Astro StarXTerminator all mark the image when they remove its stars (see *How starless images are recognised*, below).
- **The file name** is read only when the metadata has no filter keyword at all; the status line marks those slots *(by name)*. A keyword that names something else (L, UV/IR) is an answer too: that image is not placed by its name.
- Only one image per slot and one image size: two Ha images, or frames of different sizes, are left for you to load. Slots you filled yourself are never replaced.

### How starless images are recognised

Every star removal SASpro runs on a whole image (StarNet, Dark Star, SyQon, SyQon Studio's star model, RC-Astro StarXTerminator) records it on the image:

- in its metadata, with the tool that did it;
- as a `STARLESS = T` card and a `HISTORY` line in the header that is saved, so a reopened file is recognised too.

The mark belongs to that edit. Undo the star removal and the mark goes with it; later edits keep it. Removing stars from a preview region does not mark the whole image.

Three groups of inputs:

### Narrowband Filters

| Slot | What to load | Paired continuum |
|---|---|---|
| **Ha** | Hα narrowband (mono) | Red (or OSC's R channel) |
| **SII** | SII narrowband (mono) | Red (or OSC's R channel) |
| **OIII** | OIII narrowband (mono) | Green (or OSC's G channel) |
| **HaO3** | Dual-band composite, 3-channel (R=Hα, G=OIII) | auto-decomposed, see §2.6 |
| **S2O3** | Dual-band composite, 3-channel (R=SII, G=OIII) | auto-decomposed, see §2.6 |

### Continuum Sources

| Slot | What to load |
|---|---|
| **Red** | Red broadband (mono) — used as the continuum for Hα and SII. |
| **Green** | Green broadband (mono) — used as the continuum for OIII. |
| **Blue** | Blue broadband (mono), optional. With the spectrophotometric method the OIII continuum becomes a fitted blend of Green and Blue (§3.4): \[OIII\] 500.7 nm sits on the boundary between the two filters. |
| **OSC** | One-shot colour broadband (3-channel). Replaces Red, Green and Blue together: R-channel becomes the Hα/SII continuum, G-channel the OIII continuum, and with the spectrophotometric method the B-channel joins G in the OIII blend. Loading an OSC after a mono Red/Green/Blue keeps the mono choice; the selection logic prefers the explicit mono slot when present. |

> You need at least one NB slot plus its matching continuum (or an OSC) for Execute to do anything. Load as many filters as you have — each one is calibrated and shown in the Q preview separately.

### Calibration

- **Method** — **Spectrophotometric (Gaia XP)**, the default, or **Star white balance (classic)**. Spectrophotometric aligns the continuum frame to the narrowband frame to a fraction of a pixel, matches their sharpness, measures every isolated star in both with aperture photometry and a local background annulus, and takes the continuum scale `k` from the stars (§3). When the image is plate-solved and the Gaia XP library is installed, each star's Gaia spectrum is used as well. Without a plate solution or the library, `k` still comes from the photometry, and Diagnostics says Gaia was not used and why. Execute asks before such a run: **Plate Solve and Retry** solves the NB image (one loaded from a file opens in SASpro first) and then runs, **Open the Gaia Library** takes you to where the XP spectra are installed, and **Continue Without Gaia** runs on the photometry alone and is not asked again for the same images. If too few stars can be measured, that filter falls back to the classic white balance and the status line says so.
- **Q = 1 matches** — what `Q = 1` removes from the diffuse light. **Field stars**: the continuum of an average star in the field. **Galaxy**: the continuum of galaxy light, from galaxy spectra run through the same Gaia-calibrated fit (needs Gaia XP; §3.7). Galaxy light is a few percent redder than typical field stars, so for Hα against R its `k` is about 3–4% higher, and for OIII against B+G about 3% lower. Whatever a galaxy still shows past that point is line emission, not continuum.
- **Cancel each star at its own colour** — red and blue stars differ by up to 40% in narrowband/broadband ratio, so no single Q removes them all. With this on, each measurable star is removed at its own measured ratio, unless that ratio is higher than its continuum allows: above its own Gaia prediction, or (for stars without an XP spectrum) above the reddest real stellar continuum. That excess is line emission and is kept (§3.6).
- **Filters…** — the broadband filter curves the Gaia prediction runs through, plus your narrowband filter widths. The filter curves are **shared with SFCC**, so if SFCC is set up for your rig there is nothing to do here. **No sensor curve is used** (§3.5): manufacturer QE curves are not trustworthy, and the fit measures your system's own response instead. Without a filter curve a typical passband is assumed. The continuum scale itself depends on neither curves nor the narrowband width; only the line-in-broadband correction and the surface-brightness figure do. A curve that does not match your filter shows up as a large **colour term** in Diagnostics, and the fit absorbs it either way.

> **Gradient removal and big galaxies.** Subtract the continuum from frames whose large-scale light is intact. To a gradient tool, a big galaxy's continuum in a narrowband frame is faint, smooth light that fills the frame, which is exactly what it removes. The same light is bright in the broadband and survives. No continuum scale can then match the galaxy, and it comes out dark. On an M33 OIII master processed this way, the disk's OIII/G ratio was 0.82× the stars' at 0.5–2′ scales and 0.45× at 2–5′, while B, G and R agreed with the stars at every scale.

### Processing Options

- **Output linear only** — skips the non-linear finishing (§2.7). The result is the raw subtracted linear data, clipped to \[0,1\]. Useful when you plan to stretch yourself afterwards.
- **Denoise with Cosmic Clarity** — runs Cosmic Clarity denoise on the *linear* subtracted result, before any stretch. The strength button (0.00–1.00, default 0.90) sets both luma and chroma denoise strength; **Use GPU** turns off GPU acceleration if your card can't fit the chunks. Denoising linear data preserves nebular structure far better than denoising after stretch.
- **Auto-stretch** — applies the standard colour stretch to `target_median = 0.25`. When off, the output is linear regardless of the “Output linear only” checkbox. When on, three sub-options:
  - **Median background subtract** — subtracts `0.7×median` after stretch for a cleaner background. Default on; uncheck to preserve faint signal.
  - **Curves boost** — gentle S-curve applied after stretch. Default off.
  - **No black clip** — use the image minimum as the black point instead of `median − σ`. Default on, preserves faint background signal.
- **WB star target** (classic method only) — how many stars the white-balance fit aims to work from (default 500). Detection σ is automatic. SEP is run down the ladder σ = 200 → 100 → 50 → 20 → 10 → 5 → 3, strictest first, and the first rung that finds at least the target number of stars (default 500) is the one the white-balance fit uses. If no rung reaches the target, the most sensitive one is used. Click the number to change it: raise it for a tighter fit on rich fields, lower it if a sparse field is driving detection down into the noise. The resolved σ is reported in the status line and again in WB Diagnostics.

### Execute, then the Q Preview dialog

Clicking **Execute** kicks off one calibration thread per loaded filter (background neutralization, red/green matching, star-based WB fit, downsampled preview). When all filters have calibrated, the **Interactive Q Preview** dialog opens — and **WB Diagnostics opens beside it**, so the numbers describing the fit are in front of you while you choose Q rather than afterwards. Neither window blocks the other or the rest of SASpro. The first time, the two are tiled side by side; after that each opens where you last closed it, at the size you left it (maximized included).

- **Filter dropdown** — switch between loaded filters.
- **Q slider** (0.10–2.00) — moves the subtraction constant for the active filter. It opens at **Q = 1.00**. With the spectrophotometric method that is the measured continuum: the status line gives `k`, how many stars and Gaia XP stars it came from, and the Q at which galaxy light cancels. Raising Q past that point removes line emission, not continuum. With the classic method Q = 1 is the value after the star-based white balance (§2.5); the slope and scatter in WB Diagnostics tell you whether it landed.
- **Autostretch** — applies a mono stretch to the preview so you can see faint residuals clearly. Does not affect the final output; purely a display aid.
- **Zoom controls** — zoom-out / zoom-in / 1:1 / fit-to-view (Ctrl+wheel zooms too). **1:1** is one pixel of your image per screen pixel, not of the preview. Zooming goes up to 8 screen pixels per image pixel. The window opens fitted; slider updates leave your zoom alone.
- **Full resolution when zoomed in** — once you zoom past the preview's own resolution, the part of the image on screen is redrawn from the full-resolution frame at screen resolution, on a background thread, and laid over the preview a moment later. The status line says which you are looking at: *downsampled preview* or *shown at full resolution*. The cost depends on the window size, not the image size, so a 96 MP drizzle zooms as freely as a small frame.
- **Accept — Run Final** — commits per-filter Q values and launches the final-subtract threads at full resolution. **Cancel** aborts without computing finals.

> **Tuning Q:** stars should become invisible when Q is right. If stars go *dark* (black pinholes) you've over-subtracted — reduce Q. If stars remain *bright* you've under-subtracted — increase Q. Nebular structure should sit around 0 in empty sky and above 0 where there's real emission. The preview is downsampled to a long axis of 2048 px so the slider stays responsive; zoom in to judge star cores at full resolution. The final subtraction always runs at full resolution.

### Results

When the final subtracts finish, each filter becomes a new document in SASpro titled `<filter>_ContSub` (and `<filter> (starless)_ContSub` if a starless partner was supplied). The original FITS header travels with the result; bit depth is 32-bit float.

### Diagnostics (spectrophotometric)

With the spectrophotometric method the **Diagnostics…** button opens **Calibration Diagnostics**, with one tab per filter. Like the classic panel it opens beside the Q Preview and is modeless.

- **Star ratios** (left) — one point per star: its narrowband/continuum ratio divided by `k`. With Gaia XP the x-axis is each star's Gaia colour. Orange crosses are each star's own continuum ratio predicted from its spectrum, the dark line is `Q = 1`, and the green dashed line is where galaxy light cancels. Blue points are in the fit, grey rings were clipped, and red points carry line emission. Without Gaia the x-axis is the star's brightness.
- **Scale** — `k`, what it is matched to, how many stars it came from, their star-to-star scatter, and for OIII the Green/Blue blend.
- **Gaia XP** — how many XP stars were used and how well their spectra predict the measured ratios (**prediction residual**). It also lists the **colour term** left over (near zero when your filter curves are right), the stars with **line emission**, the Q at which **galaxy continuum** cancels, how much of the line the continuum frame itself carries, a **surface-brightness** scale in Rayleigh, and the **filter curves** used (or *typical passband*). If Gaia was not used, it says why.
- **Stars** — detected, saturated, cancelled at their own ratio, and kept as line emission.
- **Matching** — each frame's PSF half-light radius, the blur applied to match them, and the alignment correction.

### WB Diagnostics (classic)

Opens automatically alongside the Q Preview dialog, and from the **WB Diagnostics…** button at any time once a calibration has run — the cards are built when each filter calibrates, not after the subtraction, so they are available at the point the Q decision is made. Opens a resizable, **modeless** window — the rest of SASpro stays usable while it is open, so you can hold it alongside the result it describes. One tab per filter, each showing two images side by side on a draggable split; both scale with the window, so give it room and the scatter is actually readable. Filters that finish after you open it add their own tabs as they land.

**Starry frames only.** A starless frame is handed its starry partner's recipe and never fits stars of its own, and a starless-only run never fits stars at all — neither has a white balance to diagnose, so neither gets a tab.

- **Star flux fit** (left) — measured NB flux against broadband flux for every detected WB star, *before* white balance. The red line is the fit; the pale wedge either side of it is the ±σ boundary the fit converged on; hollow grey rings are the stars that fell outside it, or that were clipped high or sat at the noise floor. Click it to open the detail viewer.
- **Fit quality** (right) — the numbers, in three blocks.

**After white balance.** These describe the *balanced* star samples, and they are the ones that matter:

- **Slope** — 1.0000 means the white balance landed exactly, and stars then cancel at `Q = 1` by construction. How far it sits from 1.0 is how far the white balance missed.
- **Star residual at Q = 1** — what an average star keeps of itself after subtraction at Q = 1: positive means stars are left bright, negative means they are dug dark. The *sign* is the useful part while you work the slider — it tells you which way the stars will err before you can see it. **Read it as a consequence, not as an instruction to move Q.** Q scales the continuum across the *whole image*, so buying a cleaner star by raising it costs the same fraction of continuum everywhere else, line emission included. A residual here means the white balance did not fully land, and that is where to look.
- **Offset** — should be \~0. A real offset means the two backgrounds did not neutralise to the same level.
- **Scatter** — robust (MAD) spread of the balanced stars about the line, as a fraction of flux. Even a perfectly placed line leaves this much residual on an average star, because no single Q removes a spread. The verdict grades on *both* this and the residual above: a few percent of either is ordinary on a real frame.
- **R²** — on the surviving stars. Reads high on any tight line; use it to catch a fit that has gone loose, not as proof that one is right.

**As measured (before WB).** The same fit on the raw samples — this is the line drawn on the plot. Its slope is your field's NB/BB star flux ratio, i.e. how much dimmer the narrowband frame is than the continuum for an ordinary star. **It is not expected to be 1**; 0.2–0.5 is perfectly ordinary. **Flux span** is the broadband flux range the surviving stars cover: a fit anchored over a decade of flux is worth far more than one anchored over the faintest few percent.

**Star sample.** How many stars SEP found and what became of them: how many were **saturated** (≥ 0.95 in either axis, no colour information left), how many sat **at the noise floor**, and how many were **σ-clipped outliers** — stars with usable photometry that still fell outside the wedge. That last number is the interesting one: non-linear bright stars, blends, or genuine emission-line objects.

The noise floor is **measured on your frame**, not fixed: a star has to clear its own background by an aperture SNR of 5 to contribute. A constant threshold cannot work for both linear and stretched data — the fixed 0.005 this replaced threw away 3944 of 4452 detected stars on a real linear Hα frame, not because their photometry was unusable but because linear narrowband data lives near zero. Hover the row to see the two floors actually applied.

**Regions covered** and **Busiest region** answer a question the other numbers cannot: *where in the frame* the fit came from. A line drawn entirely from one crowded corner, or from the one region with nebulosity in it, can be perfectly tight and still not describe the rest of the image. The frame is divided into a 4×4 grid; even coverage would put about 6% of the fitted stars in each cell. Before fitting, over-represented cells are **thinned** to twice the typical cell's count — and within a cell the survivors are spread across the flux range rather than taken brightest-first, since keeping only the brightest would hand the fit exactly the non-linear tail the σ clip exists to remove. An evenly spread field is left alone.

> **There used to be a second image panel here** showing the detected stars ringed on the frame. It existed to troubleshoot star detection back when that was the weak link. With automatic σ selection and a clipped fit it no longer told you anything the numbers above do not — and it was expensive: building it was more than half the cost of every white-balance call (measured at 2.2 s against 1.0 s on an 1100×1100 frame with \~900 stars), plus a full-resolution image held in memory per filter for as long as the panel stayed open.

Click either image to open the **Detail View** dialog — zoomable, with Autostretch and **Push to New Document** buttons so you can hand the diagnostic image onwards for inspection.

### Clear Images

Dumps every loaded slot and resets labels. The processing options stay as you set them.

> **Your settings are remembered.** Every option in this panel — the checkboxes, denoise strength, the star target and the window size — is written when you change it and restored the next time you open the tool. Only the loaded images start empty. Q is not among them: it belongs to the Q Preview dialog, per filter, and starts at 1.00 every run.

## 2. Technical details

*The subtraction pipeline, per filter, in order. §2.2–2.5 describe the classic star white balance; §2.6–2.8 apply to both methods. The spectrophotometric calibration is §3.*

### 2.1 Pipeline overview

Each filter is processed as its own three-channel RGB stack with `R = NB`, `G = continuum`, `B = continuum` (B is a copy of G so the standard colour tools work unchanged). The pipeline runs in two phases separated by the Q Preview dialog:

> **Phase A — calibration** (one QThread per filter):<br>   background neutralization → MAD-matched R↔G rescale → star-based WB fit → downsampled preview + recipe stored<br> **Phase B — final subtract** (one QThread per filter, after Accept):<br>   apply recipe at full-res → linear subtract with the chosen Q → optional denoise → optional stretch → emit result

Starless partners (optional per filter) are run through the *same* recipe their starry partner produced — no independent WB fit — so the two images stay perfectly in sync and the stars cancel to the same residual in both.

### 2.2 Background neutralization

Finds the darkest reasonable patch in the frame and lifts each colour channel so that patch becomes neutral grey. 200 random 25×25 boxes are placed and iteratively migrated toward darker neighbours over 25 iterations (nine-cell gradient descent, picking the darkest neighbour each step). The darkest surviving box becomes the background reference; per-channel pedestals are

```math
p_c = \max\!\left(0,\;\mathrm{median}(I_c) - \mathrm{bg}_c\right)
```

A second pass compensates for red-stronger-than-green/blue imbalance (sky-glow bias) by lifting G and B toward the red reference:

```math
p_c \to p_c + \max(0,\;\mathrm{bg}_R - \mathrm{bg}_c)
```

*applied to the green and blue channels only (`c ∈ {G, B}`); the red reference stays unchanged.*

The image is then `clip(I + p, 0, 1)`.

### 2.3 MAD-matched red/green rescale

Before white balance, the NB (red) channel is linearly rescaled so its central tendency and spread match the continuum (green) channel. This gives the subsequent WB fit a scale-free problem to work with. Using mean absolute deviation

```math
\mathrm{MAD}_{\mu}(x) = \mathrm{mean}(|x - \mathrm{mean}(x)|)
```

the red channel is transformed to

```math
R' = \frac{\mathrm{MAD}_{\mu}(G)}{\mathrm{MAD}_{\mu}(R)}\,R + \left(\mathrm{median}(G) - \frac{\mathrm{MAD}_{\mu}(G)}{\mathrm{MAD}_{\mu}(R)}\,\mathrm{median}(R)\right)
```

so `median(R') = median(G)` and `MAD(R') = MAD(G)`. Note that this is the *mean* absolute deviation, not the robust median-based MAD — the mean version is cheaper and the subsequent WB fit is robust enough to absorb any residual mismatch.

### 2.4 Star-based white balance

The classical move for NB continuum subtraction: stars have smooth continuum spectra, so after true white balance a star should have equal NB and broadband flux (ignoring narrowband-leak lines like \[NII\] in the Hα filter). Measuring the actual NB vs broadband flux across many detected stars gives a per-channel linear transform

```math
c' = a_c\,c + b_c
```

*fitted independently for each channel `c ∈ {R, G, B}`.*

fitted by least squares against the pre- and post-WB sample pairs for each channel:

```math
(a_c,b_c) = \arg\min_{a,b}\sum_i \left(a\,x_{c,i} + b - y_{c,i}\right)^2
```

The line on that plot is fitted in three stages. First a hard clip: any star saturated (> 0.95) or below the frame's measured noise floor in *either* axis has lost its photometry and is dropped outright. Second, spatial thinning, so no region of the frame can decide the line on its own. Then an iterative MAD-σ clip in **slope space** — fit, measure the robust scatter of residual/flux about the line, drop whatever lies outside `y = (m ± 2.5σ)x`, refit, and repeat until nothing more is dropped. The second stage is what removes the bright tail that bends the line: those stars are *inside* the hard clip, so the first stage never sees them, and a single unweighted least-squares pass simply follows them upward. The clip is proportional rather than a fixed-width band because star scatter about this line is proportional — a fixed band spends good faint stars to hold the same line. Below the median flux of the survivors the criterion reverts to a constant band, since a fractional residual is meaningless near zero flux.

Star detection is a SEP-based detector run as a σ waterfall: `sep.extract` is called at each rung of σ = 200, 100, 50, 20, 10, 5, 3 in turn and the first result with at least the target star count is kept, so a dense Milky Way field and a sparse high-latitude one both end up with a workable number of anchors instead of one setting serving neither. Each filter resolves its own σ against its own data — the shared detection cache in `starbasedwhitebalance` is keyed on image shape, which would otherwise hand Ha, SII and OIII (all the same shape, and calibrated in parallel) whichever filter happened to detect first. The resolved σ, the fit coefficients and the detected-star overlay are all stored in the `recipe` dict and surfaced in WB Diagnostics (§1 — WB Diagnostics).

### 2.5 Linear subtraction

Once calibration is done and you've chosen Q, the per-pixel subtraction is:

```math
\mathrm{NB}_{\mathrm{pure}} = \mathrm{NB} - Q\,(C - \mathrm{median}(C))
```

or in the internal RGB representation,

```math
R' = R - Q\,(G - \mathrm{median}(G))
```

then clipped to \[0,1\]. Subtracting `G − median(G)` (rather than `G` directly) means a perfectly dark continuum pixel contributes nothing, and only the pixels where continuum is *above* its own background are subtracted away. After star-based WB has set the per-pixel scale correctly, `Q = 1` is the mathematically pure value — stars cancel exactly, line-emission survives untouched. Lower Q leaves some star residual (useful if the WB fit was marginal); higher Q over-subtracts (produces dark halos around stars).

The same recipe is then re-applied to the starless partner (if loaded) with the same Q, so NB-pure and NB-pure-starless share one calibration.

### 2.6 Composite OSC decomposition (HaO3, S2O3)

When a 3-channel composite is loaded into HaO3 or S2O3, SASpro splits it in-place:

For an **HaO3** composite with channels `(R, G, B)`:

```math
\mathrm{Ha} \leftarrow R,\;\;\;\mathrm{OIII} \leftarrow G
```

For an **S2O3** composite:

```math
\mathrm{SII} \leftarrow R,\;\;\;\mathrm{OIII} \leftarrow G
```

The split channels populate the Ha / SII / OIII slots as if they'd been loaded there directly. When both HaO3 *and* S2O3 are loaded, their two OIII channels are averaged into the OIII slot:

```math
\mathrm{OIII}_{\mathrm{avg}} = \frac{1}{N}\sum_{k=1}^{N} G_k
```

and the slot label updates to `OIII from HaO3+S2O3` so you can see what's actually going into the subtraction. A manually loaded OIII overrides this; the composite-average logic only touches the slot while it's being auto-filled from composites. Starless composites decompose into starless slots the same way, keeping the two paths separate.

### 2.7 Non-linear finalization

When Auto-stretch is on and “Output linear only” is off, the linear subtracted result is finished with:

1. **Color stretch** to `target_median = 0.25` (shared stretch core with the rest of SASpro; see Statistical Stretch doc for the stretch function itself).
2. **Median background subtract** (optional):
   ```math
   S' = S - 0.7\,\mathrm{median}(S)
   ```
   then clip to \[0,1\]. The 0.7 coefficient is empirically chosen to pull background down without crushing faint signal.
3. **Curves boost** (optional) — a gentle S-curve applied through the shared `apply_curves_adjustment` helper (same curve engine as the Curves tool, run with `curves_boost = 0.5`).

“No black clip” is honoured throughout — the stretch uses the image minimum as the black point rather than `median − σ`, which protects very faint diffuse structure that would otherwise be clipped away.

### 2.8 Cosmic Clarity denoise

When enabled, denoising runs on the **linear** subtracted image, after §2.5 and before §2.7. SASpro calls Cosmic Clarity headless with:

```text
mode            = denoise
denoise_luma    = strength     (slider value, 0.0–1.0)
denoise_color   = strength
denoise_mode    = full
chunk_size      = 256
overlap         = 64
gpu             = (checkbox)
```

Denoising the linear data is important for continuum subtraction: after subtraction, the sky background should sit near zero, and any residual noise there turns into visible mottling after stretch. Doing the denoise before the stretch (while noise statistics are still well-behaved and Gaussian-like) gives a much cleaner final result than denoising afterwards.

## 3. Spectrophotometric calibration (default method)

*How `k` is measured, what Gaia XP adds, and what was measured on real data.*

### 3.1 The model

A narrowband frame records line emission `L` plus the continuum under its filter. A broadband frame records the same continuum, broader, plus some of the same line. With `C` the continuum model (the broadband frame aligned and PSF-matched to the narrowband one) and `k` the continuum's narrowband/broadband ratio, the line image is

```math
\mathrm{line} = \frac{\mathrm{NB}' - Q\,k\,(C - \bar C)}{1 - Q\,\varepsilon}
```

where `NB′` is the narrowband frame (blurred if it is the sharper one), `C̄` the continuum background, and `ε` the fraction of the line the broadband frame itself carries (§3.8). Each star is subtracted at its own ratio (§3.6). The output keeps the narrowband frame's structure but puts the floor of the line image (its emptiest sky) 5σ above zero, so none of the background noise is clipped.

### 3.2 Matching the frames

**Alignment.** Stars are detected in the continuum frame, and windowed centroids are measured in both frames. A RANSAC affine is fitted from continuum to narrowband positions. It is applied when it moves any part of the frame by more than 0.03 px and stays a near-identity; anything larger is a registration problem and is left alone. On the NGC 4151 test pair it corrected a 0.28 px drift; residual offsets of that size leave a bright/dark dipole on every star.

**Sharpness.** Each frame's median half-light radius `r₅₀` is measured on bright isolated stars, and the sharper frame is blurred with a Gaussian of

```math
\sigma = \sqrt{r_{50,\mathrm{target}}^2 - r_{50}^2}\,/\,1.1774
```

Half-light radii, not SEP's second moments: on NGC 4151 the moments reported 7.05 against 5.94 px, while the true half-light radii were 5.57 against 5.44.

### 3.3 Measuring k

Every detected star is measured in both matched frames with a circular aperture of 2.5×FWHM and a background annulus from 4 to 6.5×FWHM. A star counts if it is isolated, unsaturated in every frame and above 20σ in each. `k` is the median of the stars' ratios after iterative 2.5σ MAD clipping in log space. This replaces the RGB white balance: on the NGC 4151 Hα/R pair, the white balance put Q = 1 at `k = 0.329` while the stars' measured ratio was `0.291`, so every star was over-subtracted by about 14%.

### 3.4 OIII: a blend of Green and Blue

\[OIII\] 500.7 nm sits on the boundary between typical B and G filters, so neither alone describes the continuum under it. When a Blue frame is loaded (or an OSC supplies one), the continuum model becomes `C = wG·G + wB·B`. The weights are non-negative and fitted on the stars by minimising relative residuals. On 212 M33 stars the star-to-star spread fell from 4.1% (G alone) and 4.5% (B alone) to 1.6% for the blend, with B and G carrying about half each. Weights are kept non-negative on purpose: a negative weight on a band that carries emission lines would add that emission to the result.

### 3.5 Gaia XP prediction

When the frames are plate-solved, each measured star is matched (within 2″) to the local Gaia XP library (Gaia DR4, G 4–17; DR3 in libraries installed earlier), and its spectrum is run through the filter curves chosen under Filters…, photon-counting:

```math
s_X = \int f_\lambda(\lambda)\,\lambda\,T_X(\lambda)\,d\lambda
```

**No sensor curve.** Like SSSC, this does not trust a manufacturer QE curve. Across one filter's passband the sensor's response changes by a few percent at most, and whatever tilt it has is measured by the fit's colour term (below) on this image's own stars. Measured both ways, with the IMX492 curve and without any, on NGC 4151 (Hα/R) and M33 (Hα/R, OIII/B+G): `k` is identical, the galaxy factor moves by 0.1% or less, and the line-in-broadband fraction by 0.15 points or less. The filter curves do matter, for the broadband's effective width (§3.8), which stars alone cannot measure because width and gain trade one for the other.

Two corrections make the narrowband prediction honest:

- **Continuum only.** The spectrum is bridged across the line with a straight fit to the two windows beside it. A source whose own spectrum carries the line (an AGN nucleus, a Be star, a planetary nebula) would otherwise be predicted to carry it as “continuum”. The NGC 4151 nucleus is a Gaia XP source whose spectrum shows its broad Hα at 7× the continuum.
- **Stellar absorption.** XP's resolution is about 8.5 nm at Hα and 13–15 nm near OIII (Montegriffo et al. 2023), wider than most narrowband filters, so it cannot see a star's own Balmer absorption. The correction is the ratio of a resolved stellar template's flux in your filter to the same template smoothed to XP resolution and bridged the same way, fitted as a function of colour across the Pickles library.

The measured ratios are then fitted as `ln(measured / predicted) = a + b·colour`, robustly. `b` is the **colour term**. With the right curves it is near zero: with the Antlia V-Pro R curve and IMX492 QE, R photometry matched XP to 0.3% with no colour trend, and the absorption correction took the Hα/R colour term from +2.9 to +0.3%/mag. The **prediction residual** on NGC 4151 is 1.4% over 60 stars, against a 3.8% spread in the stars' raw ratios.

### 3.6 Per-star cancellation, refereed

Each measurable star is removed at its own measured ratio: its model, the empirical PSF profile of the continuum frame scaled to its flux, is subtracted at `(ki − k)` on top of the diffuse `k`. Measured, not predicted, because a well-measured star is its own best estimate. On NGC 4151 XP over-predicted the two reddest stars by 1–3%, and one bright star read about 10% low, plausibly a variable star, since the Hα and R frames were a week apart. The prediction decides only whether the excess is emission:

- a star with an XP spectrum whose measured ratio exceeds its predicted continuum by more than 3× the combined fit and photometric error carries line emission: it is subtracted at its prediction, and the excess stays in the result;
- a star without an XP spectrum is judged against the continuum range real stars can have through your filters (every stellar template through the same fit). Above the reddest, it is treated as emission. In M33 this keeps compact HII regions that star detection picks up as stars.

Saturated stars are left at `k`: their clipped cores cannot cancel at any ratio.

### 3.7 Galaxy continuum

The SWIRE galaxy templates from elliptical to Sdm (Polletta et al. 2007) are run through the same fit, and their median gives the galaxy `k`. For Hα against R the galaxies need 1.00–1.06× the field stars' `k`, because the filters sit close together in wavelength. NGC 4151 and NGC 4145 measure 1.15–1.38×, with no position dependence in the stars, so that excess is diffuse Hα+\[NII\] emission. Raising Q until such a galaxy “looks clean” deletes it. For OIII against B+G, galaxy light needs about 0.97×: a star-matched `k` slightly over-subtracts galaxies.

### 3.8 The line inside the broadband frame

The broadband filter passes the line too, so subtracting it removes part of the line. From the Gaia-calibrated gains `g` of each frame,

```math
\varepsilon = k\,\frac{\sum_c w_c\,g_c\,T_c(\lambda_0)}{g_{\mathrm{NB}}\,T_{\mathrm{NB}}(\lambda_0)}
```

about 6% for a 4.5 nm Hα filter against an R filter, and the result is divided by `1 − Qε` to put it back (Spector, Finkelman & Brosch 2012, Eq. 12). The same gains give the surface-brightness scale in Diagnostics, assuming your filter width is set correctly.

> **Credits.** Modern narrowband continuum subtraction for amateur astroimaging was pioneered by **Vincent Peris**, **Edoardo Radice**, **Charles Hagen**, **Franklin Marek** (SetiAstro) and others — through tooling, workshops and published methods that established the star-based white-balance approach as the standard way to recover line-emission from narrowband frames contaminated by broadband sources. This tool is SASpro's take on that lineage.
>
> - **Star-based white balance for continuum calibration** — the core idea that stars are the correct colour anchors for an NB-vs-broadband fit, developed in the body of work above.
> - **Background neutralization via iterative dark-box search** — SASpro's 200-box, 25-iteration implementation with nine-cell gradient descent and red-reference lift is original.
> - **MAD-matched red/green rescale** — a pre-WB conditioning step original to this implementation.
> - **Interactive per-filter Q preview** with downsampled live preview, parallel calibration threads and parallel final-subtract threads — SASpro's implementation.
> - **Composite HaO3 / S2O3 decomposition** with auto-averaged OIII — SASpro's implementation.
> - **Cosmic Clarity denoise** — third-party denoiser invoked here on the linear result.
> - **Shared stretch and curves cores** — SASpro's Statistical Stretch and Curves engines (Franklin Marek).
> - **Spectrophotometric calibration** — Gaia-refereed per-star cancellation, the absorption-corrected and line-bridged XP prediction, the galaxy prediction and the frame matching are SASpro's implementation (Franklin Marek).
> - **Gaia DR4 XP spectra** (DR3 in libraries installed earlier) — ESA Gaia mission, Gaia Collaboration; DR4 spectra sampled with GaiaXPy 3.0.0 (doi:10.5281/zenodo.24749625); XP resolution and narrow-band synthetic photometry from Montegriffo et al. 2023 (A&A 674, A3 and A33).
> - **Colour-dependent continuum scaling and the line-in-broadband correction** — Spector, Finkelman & Brosch 2012 (MNRAS 419, 2156). Multi-band continuum interpolation — PHANGS-HST (Chandar et al. 2025, AJ 169, 150) and J-PLUS (Vilella-Rojo et al. 2015, A&A 580, A47).
> - **Templates** — Pickles 1998 stellar library; SWIRE galaxy templates (Polletta et al. 2007).

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
