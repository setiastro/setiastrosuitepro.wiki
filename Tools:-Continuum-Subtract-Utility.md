Removes broadband continuum signal (stars and reflection light) from narrowband frames, so that only true line-emission from the nebula remains. SASpro's implementation calibrates each filter against its matching continuum (or against an OSC channel) with background neutralization, MAD-matched red/green rescaling, and star-based white balance, then lets you tune the subtraction strength `Q` interactively per filter before committing the full-resolution result.

> **Workflow**<br> Load NB + matching continuum → **Execute** → calibration runs per filter in parallel → **Q Preview** dialog opens → tune Q per filter against live preview → **Accept** → final subtraction + optional denoise + optional stretch → results open as new documents.

## 1. Using the tool

### Loading images

Each slot has a **starry** row (used for the WB fit) and a **+starless** row directly beneath it (optional — receives the same calibration recipe but without star detection). Two load buttons per row:

- **View** — pick an already-open document from a dropdown.
- **File** — browse to a FITS/XISF/TIFF/PNG on disk.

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
| **OSC** | One-shot colour broadband (3-channel). Replaces Red and Green together: R-channel becomes the Hα/SII continuum, G-channel becomes the OIII continuum. Loading an OSC after a mono Red/Green keeps the mono choice; the selection logic prefers the explicit mono slot when present. |

> You need at least one NB slot plus its matching continuum (or an OSC) for Execute to do anything. Load as many filters as you have — each one is calibrated and shown in the Q preview separately.

### Processing Options

- **Output linear only** — skips the non-linear finishing (§2.7). The result is the raw subtracted linear data, clipped to \[0,1\]. Useful when you plan to stretch yourself afterwards.
- **Denoise with Cosmic Clarity** — runs Cosmic Clarity denoise on the *linear* subtracted result, before any stretch. The strength button (0.00–1.00, default 0.90) sets both luma and chroma denoise strength; **Use GPU** turns off GPU acceleration if your card can't fit the chunks. Denoising linear data preserves nebular structure far better than denoising after stretch.
- **Auto-stretch** — applies the standard colour stretch to `target_median = 0.25`. When off, the output is linear regardless of the “Output linear only” checkbox. When on, three sub-options:
  - **Median background subtract** — subtracts `0.7×median` after stretch for a cleaner background. Default on; uncheck to preserve faint signal.
  - **Curves boost** — gentle S-curve applied after stretch. Default off.
  - **No black clip** — use the image minimum as the black point instead of `median − σ`. Default on, preserves faint background signal.
- **WB star target** — how many stars the white-balance fit aims to work from (default 500). Detection σ is automatic. SEP is run down the ladder σ = 200 → 100 → 50 → 20 → 10 → 5 → 3, strictest first, and the first rung that finds at least the target number of stars (default 500) is the one the white-balance fit uses. If no rung reaches the target, the most sensitive one is used. Click the number to change it: raise it for a tighter fit on rich fields, lower it if a sparse field is driving detection down into the noise. The resolved σ is reported in the status line and again in WB Diagnostics.

### Execute, then the Q Preview dialog

Clicking **Execute** kicks off one calibration thread per loaded filter (background neutralization, red/green matching, star-based WB fit, downsampled preview). When all filters have calibrated, the **Interactive Q Preview** dialog opens — and **WB Diagnostics opens beside it**, tiled, so the numbers describing the fit are in front of you while you choose Q rather than afterwards. Neither window blocks the other or the rest of SASpro.

- **Filter dropdown** — switch between loaded filters.
- **Q slider** (0.10–2.00) — moves the subtraction constant for the active filter. It opens at **Q = 1.00**, which after a correct star-based white balance is the mathematically pure value (see §2.5): stars cancel exactly and line emission survives untouched. Tune away from it when the WB fit was marginal — the slope and scatter in WB Diagnostics tell you whether it was.
- **Autostretch** — applies a mono stretch to the preview so you can see faint residuals clearly. Does not affect the final output; purely a display aid.
- **Zoom controls** — zoom-out / zoom-in / 1:1 / fit-to-view, driven by the standard SASpro ZoomableGraphicsView. First render fits; subsequent slider updates leave your zoom alone.
- **Accept — Run Final** — commits per-filter Q values and launches the final-subtract threads at full resolution. **Cancel** aborts without computing finals.

> **Tuning Q:** stars should become invisible when Q is right. If stars go *dark* (black pinholes) you've over-subtracted — reduce Q. If stars remain *bright* you've under-subtracted — increase Q. Nebular structure should sit around 0 in empty sky and above 0 where there's real emission. The preview downsamples to a max long axis of 1024 px for responsiveness; the final subtraction runs at full resolution.

### Results

When the final subtracts finish, each filter becomes a new document in SASpro titled `<filter>_ContSub` (and `<filter> (starless)_ContSub` if a starless partner was supplied). The original FITS header travels with the result; bit depth is 32-bit float.

### WB Diagnostics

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

*The subtraction pipeline, per filter, in order.*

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

> **Credits.** Modern narrowband continuum subtraction for amateur astroimaging was pioneered by **Vincent Peris**, **Edoardo Radice**, **Charles Hagen**, **Franklin Marek** (SetiAstro) and others — through tooling, workshops and published methods that established the star-based white-balance approach as the standard way to recover line-emission from narrowband frames contaminated by broadband sources. This tool is SASpro's take on that lineage.
>
> - **Star-based white balance for continuum calibration** — the core idea that stars are the correct colour anchors for an NB-vs-broadband fit, developed in the body of work above.
> - **Background neutralization via iterative dark-box search** — SASpro's 200-box, 25-iteration implementation with nine-cell gradient descent and red-reference lift is original.
> - **MAD-matched red/green rescale** — a pre-WB conditioning step original to this implementation.
> - **Interactive per-filter Q preview** with downsampled live preview, parallel calibration threads and parallel final-subtract threads — SASpro's implementation.
> - **Composite HaO3 / S2O3 decomposition** with auto-averaged OIII — SASpro's implementation.
> - **Cosmic Clarity denoise** — third-party denoiser invoked here on the linear result.
> - **Shared stretch and curves cores** — SASpro's Statistical Stretch and Curves engines (Franklin Marek).

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
