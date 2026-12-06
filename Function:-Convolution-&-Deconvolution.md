Four tools in one dialog. The **Convolution** tab blurs with a user-shaped PSF (useful for softening synthetic stars, generating calibration kernels, or deliberately matching another image's seeing). **Deconvolution** runs four classical sharpeners — Richardson–Lucy, Wiener, Larson–Sekanina (comet feature enhancer), and Van Cittert. **PSF Estimator** extracts a real stellar PSF from the frame with SEP and feeds it back to RL/Wiener. **Classical Denoise** hosts six denoisers (TV, NLM, Bilateral, Gaussian, Median, Wavelet) running on a background thread with a Cancel button.

## 1. Shared controls (always visible)

### Preview panel

The right-hand view shows the active image (or current preview result). Scroll-wheel and trackpad gestures zoom with cursor as the anchor — small trackpad swipes give fine control, click-wheel detents coarse, hold Ctrl for faster zoom in either case. Click-and-drag pans (scroll-hand). The zoom row above the view holds explicit buttons for Zoom In, Zoom Out, and Fit-to-Preview.

### Before / after comparison

The left end of the zoom row compares the current preview with the original image. It works on every tab and lights up once a Preview exists:

- **After** — the preview result (the default).
- **Before** — the untouched image.
- **Split** — one frame, original on the left of the divider and the result on the right. Drag the divider in the view, or use the **Divider** slider. The **Vertical / Horizontal** button turns the wipe to top/bottom.
- **Side by side** — original on the left, result on the right. The view refits when you switch in or out.
- **Hold to compare** — press and hold (or hold **Space**) to flip to the original for as long as you hold it.

The mode and divider position are remembered between sessions. Shift+click for the Larson–Sekanina centre still works in every mode, as long as you click on the result side.

### Auto-stretch display

The checkbox above the view applies a statistical stretch *to the preview only* — the underlying pixel data is never modified by this control. It exists so you can judge denoise/deconv results on linear data without having to Push and then Undo a dedicated stretch. **Target median** picks the stretch strength (0.01–0.60, default 0.25). **Linked** keeps the three RGB channels tied together; uncheck to stretch each channel independently (useful when the image has a strong colour cast you want to see through). Both controls are disabled until the checkbox is on.

The stretch is measured once, on the original image, and the same curve is applied to both the original and the preview. A denoise lowers the noise, which would move a freshly measured black point. Sharing one stretch means any brightness difference you see in a comparison is in the data, not in the display.

### PSF preview chip

The 64×64 chip below the tabs always shows the PSF that will actually be used by Preview on the current tab. For the Convolution tab, that's the elliptical super-Gaussian built from the four sliders. For RL/Wiener on the Deconvolution tab, it's either those sliders' Gaussian or the custom stellar PSF when one is active. For other tabs the chip is empty. Change any slider and the chip updates live.

### Strength

Global blend between the processed result and the original, applied at the end of every Preview on every tab:

```math
\mathrm{out} \;=\; s\cdot\mathrm{processed} \;+\; (1-s)\cdot\mathrm{src}
```

Lets you “dial back” an aggressive deconv or denoise rather than having to re-run with weaker parameters. The slider accepts values from 0.00 (no change) to 1.00 (full effect).

### Preview / Undo / Reset / Push

- **Preview** — runs the current tab's operation and shows the result in the view. The result lives in the dialog only; the document isn't modified yet. On the Classical Denoise tab, the Preview runs on a background thread, lights the status line, and shows a Cancel button next to it — the other controls stay responsive while it works.
- **Undo** — swap the view back to the original image. Does not touch the document; the Preview is just dropped.
- **Reset** — returns the *current tab's* settings and Strength to their defaults. The other tabs keep their settings, and a preview on screen stays until you Undo or Preview again. On the Deconvolution tab Reset also turns off an active stellar PSF, because the default PSF is the one built from the sliders. Reset is disabled while a Classical Denoise preview is running.
- **Push** — commits the current preview to the active document as an undoable edit, step-named “Convo/Deconvo”. The dialog then rebases on the pushed result so you can iterate (Push, tweak sliders, Preview, Push again).

### Masks

If the destination document carries an active mask, the processed result is blended through it against the pre-processed image when Preview runs, so only masked regions are affected. The mask is nearest-neighbour resampled to match the image shape and broadcast to the right channel count. See § 6.6 for the formula.

### Preset grip

The handle at the bottom-left of the controls captures the *current tab's* state as a preset — drag it onto the canvas to make a shortcut tile, or drop it onto an image to apply those settings headlessly. Each tab has its own preset schema: Convolution carries the four PSF sliders + strength; Deconvolution carries every slider on every algorithm's panel (plus the Larson–Sekanina centre if one has been clicked) so that Replay Last Action and the shortcut re-create the *exact* run; Classical Denoise carries the method + its parameters. When Richardson–Lucy or Wiener runs on a stellar PSF from the PSF Estimator tab, the preset also carries that PSF itself, so Replay Last Action, History Explorer and the shortcut deconvolve with the same measured PSF rather than the sliders. Opening such a shortcut makes its stellar PSF the active one, and its preset editor has a checkbox to fall back to the sliders.

## 2. Convolution tab

Blurs the image with a parametric elliptical super-Gaussian. All four sliders feed the live PSF chip; see § 6.1 for the formula.

- **Radius** (0.1–200 px) — the Gaussian's σ along its major axis. Kernel grid size is auto-sized to `⌈6σ⌉` and forced odd.
- **Kurtosis (σ)** (0.1–10.0, default 2.0) — the exponent β applied to the squared radius sum before the exp(). β = 1 is a classic Gaussian; β > 1 gives a flatter top and sharper falloff (closer to a top-hat disk); β &lt; 1 gives a pointier core with wider wings (closer to a Moffat profile). The slider's “σ” label refers to how the control feels, not Gaussian sigma.
- **Aspect ratio** (0.1–10.0, default 1.0) — ratio of major to minor axis. 1.0 is circular; higher values stretch the PSF along the rotation axis.
- **Rotation** (0–360°) — orientation of the major axis. Only matters when aspect ≠ 1.

Preview convolves each channel independently with reflect padding, so borders don't darken (see § 6.2).

## 3. Deconvolution tab

### Algorithm selector

Dropdown at the top of the tab chooses which algorithm Preview runs. The parameter panel below updates to show only that algorithm's controls. The PSF slider group is visible only for Richardson–Lucy and Wiener; the other two define their own kernels internally.

### Custom PSF bar

When a stellar PSF has been loaded from the PSF Estimator tab, a blue “Using Stellar PSF” bar appears above the parameter stack with a **Disable Stellar PSF** button. While the bar is lit, RL and Wiener use the measured PSF instead of the slider-built Gaussian, and the preview chip shows the stellar kernel. Clicking Disable, or changing any of the four PSF sliders, drops the custom PSF and reverts to the Gaussian.

### Richardson–Lucy

Iterative multiplicative deconvolution. The classical choice for restoring stars and small-scale detail on photon-limited data.

- **Iterations** (1–100, default 30) — more iterations sharpen more but also amplify noise and can produce ringing around bright edges. 20–40 is typical.
- **Regularization** — adds a stabilising prior each iteration:
  - *None (Plain R–L)* — the textbook algorithm. Fastest, but prone to noise amplification.
  - *Tikhonov (L2)* — subtracts a small multiple of the Laplacian after each RL step, suppressing high-frequency noise. Preserves large structures.
  - *Total Variation (TV)* — applies a tiny TV–Chambolle smoothing after each RL step. Edge-preserving; good when you have strong contrast features (stars on dark sky) that Tikhonov would soften too much.
- **Enable de-ring** (on by default) — after the final iteration, run one pass of bilateral filtering to suppress Gibbs-style ringing around bright features. Very cheap compared to the RL loop itself.
- **Deconvolve L\* Only** (on by default) — for colour images, convert to CIE Lab, deconvolve the L\* channel only, then convert back. Chroma stays untouched, which is almost always what you want: deconvolving each RGB channel independently amplifies colour noise in dim regions. Uncheck only for narrowband-mapped palettes where you specifically want the sharpening to see each emission line.

### Wiener

Single-pass frequency-domain deconvolution. Much faster than RL and less prone to ringing, but less adaptive to local statistics.

- **Noise/Signal (λ)** (0–1, step 0.001, default 0.01) — the stabilising constant. Larger values are more conservative (less sharpening, less noise); very small values approach a pure inverse filter and will amplify noise savagely. 0.005–0.05 covers most use.
- **Regularization** — either *classical Wiener* (K = λ) or *Tikhonov L2* (K = λ²). Since λ is below 1, λ² is smaller, so Tikhonov sharpens harder (and lets more noise through) at the same slider value; **raise** λ when switching to it (the square root of the Wiener value gives the same K, e.g. 0.01 → 0.1).
- **Deconvolve L\* Only** — same role as the RL checkbox.
- **Enable de-ring** — same role as the RL checkbox; one bilateral pass after the FFT.

### Larson–Sekanina

Comet feature enhancer. Rotates a copy of the image by a small angle around a chosen centre, optionally shifts it radially, then divides or subtracts the rotated copy from the original. The result enhances anisotropic features (jets, tails, shells) by cancelling the roughly circular comet coma, and is then blended back into the original with either SoftLight or Screen.

- **Choosing the centre is a required step** — hold **Shift** and left-click on the preview to place a crosshair at the comet nucleus. Preview will refuse to run until a centre has been set; the message dialog reminds you how.
- **Radial step (px)** (0–50, default 0) — how far *outward* the rotated copy is pushed before being combined with the original. Zero gives pure rotational differencing; non-zero adds a radial shear that enhances jets pointing along the shift direction.
- **Angular step (°)** (0.1–360, default 1) — rotation of the comparison copy. Small angles (0.5–3°) bring out fine jets near the nucleus; larger angles reveal broader features but blur spatial detail.
- **LS operator** — *Divide* normalises by the median and multiplies the result (preserves faint low-SNR features); *Subtract* clips the signed difference to positive and stretches it (sharper but noisier). The blend mode dropdown auto-switches to the recommended partner when you change this: SoftLight with Divide, Screen with Subtract.
- **Blend mode** — how the enhanced image is combined with the original. SoftLight keeps the original's dynamic range and overlays contrast; Screen brightens where the enhanced result is bright.

> **Tip:** for a first look at a comet, place the centre, set radial step 0 and angular step 1° with Divide + SoftLight, Preview, then push the angular step up in 0.5° steps watching the jets lengthen and the coma vanish. Add a radial step of 2–5 px once you see what direction the jets want.

### Van Cittert

The oldest practical deconvolution scheme — additive, non-blind, non-regularised. Fast, intuitive, and prone to runaway amplification with too many iterations. Useful when you want a mild sharpening pass without the full RL machinery, and the PSF is a smooth Gaussian.

- **Iterations** (1–1000, default 10).
- **Relaxation** (0–1, default 0.2) — the step size. 0 means no change; 0.1–0.3 is a safe exploratory range. Larger values converge faster but can overshoot and ring.

Van Cittert uses an internally-fixed σ = 3 Gaussian PSF and is applied to each channel independently; the four PSF sliders at the top of the Deconvolution tab are ignored.

## 4. PSF Estimator tab

Measures the real point-spread function of the image the same way the PSF Viewer does: the same star detection, and the same median of real-pixel stamps around the detected stars. The result can be sent straight into RL or Wiener as a custom PSF, or saved for use later.

- **Auto (waterfall → \~1000 stars)** (default on) — the PSF Viewer's detector. SEP measures the background once, then extracts at σ = 100, 50, 25, 12, 6, 3 and stops as soon as \~1000 well-formed stars are in hand. Fast on rich fields; a sparse field descends further and keeps what it finds.
- **Detection σ** (1.0–50.0, default 15) — used only with Auto unchecked: one extraction at exactly this threshold, in units of background RMS. Low values on a large, rich frame find tens of thousands of objects and can take minutes.
- **Min area (px²)** (1–100, default 5) — minimum connected-pixel count for a detection. Keeps hot pixels and single cosmic-ray hits out.
- **Saturation cutoff (ADU)** (1000–100000, default 50000) — stars whose brightest core pixel (any channel) reaches this are left out, so clipped cores don't flatten the PSF. The value is 16-bit ADU: on a normalised (0–1) image, 65535 is full scale, so the default leaves out stars above \~76 %. Set it to 100000 to keep every star.
- **Max stars** (1–500, default 500) — how many stars are median-stacked, spread evenly through the detections (the PSF Viewer uses 500). More stars = a cleaner PSF; 500 stamps take well under a second.
- **Half-width (px)** (5–50, default 15) — the postage stamp around each star is `(2w+1)×(2w+1)`. The stamp has to comfortably contain the whole stellar profile including a quiet annulus around it; too small clips the wings, too large wastes memory on sky.

**Run SEP Extraction** runs detection and stacks the stamps in the background (the window stays usable), then updates the small PSF preview and the status line under it: how many stars were found at which σ, how many went into the PSF and how many were left out as saturated, the median FWHM and the kernel size. **Use as Current PSF** loads that kernel into RL/Wiener, switches the algorithm to Richardson–Lucy, lights the Custom PSF bar on the Deconvolution tab, and refuses to reset until you click Disable or move a PSF slider. **Save PSF…** writes the kernel to FITS (float32, no header) or TIFF (float32) for reuse in other tools or later sessions.

## 5. Classical Denoise tab

Six classical denoisers under one roof, selected from a dropdown. Preview runs on a background thread with a Cancel button next to the status line — the dialog stays responsive and you can abort a too-slow run without force-killing SASpro. The strength and mask blends from § 1 apply on the GUI thread once the worker finishes.

### Operate on L\* only (shared)

Default on. For colour images, converts to Lab, denoises only the L\* channel, converts back. Preserves chroma, which is nearly always what you want — running the per-channel path on RGB tends to desaturate and introduce colour mottling in low-SNR regions. Uncheck to run on each channel independently.

### Methods

- **TV Chambolle** — total-variation denoising. Preserves edges, flattens textured noise. *TV weight* controls strength (0.05–0.20 typical); *Max iterations* caps the solver.
- **Non-Local Means** — patch-matching denoiser. Excellent for smooth gradients and faint nebulosity. *h* is the cut-off distance (0.01–0.05 for stretched astro); *Patch size* and *Search dist* control quality vs speed. The noise σ is estimated per-channel from the data.
- **Bilateral** — edge-preserving smoothing via OpenCV's `bilateralFilter`. Works on 8-bit internally so very fast but with limited dynamic range. *Diameter* is the neighbourhood size; *Sigma colour* and *Sigma space* tune how aggressively similar values are mixed.
- **Gaussian** — straight-up blur. Useful as a baseline and for deliberate soft-focus; too destructive for most real denoising.
- **Median** — non-linear filter that replaces each pixel with the local median. Devastatingly effective on cosmic-ray speckle and hot-pixel residue; kernel size 3 is the usual pick, 5 if the speckles are bigger than one pixel.
- **Wavelet** — BayesShrink thresholding on a wavelet decomposition. *Noise σ* = 0 auto-estimates; *Wavelet* picks the family (db2–4 for general use, sym4/sym8 for smooth nebulosity); *Threshold mode* is soft (smoother) or hard (sharper edges, may ring).

## 6. Technical details

*All algorithms operate on float32 \[0,1\]. Mask and strength blends apply uniformly at the end of every Preview path.*

### 6.1 Elliptical super-Gaussian PSF

Both the Convolution tab and the slider path for RL/Wiener build their kernel from the same four parameters: radius `r`, kurtosis exponent `β`, aspect ratio `a`, and rotation `θ`. With `σx = r`, `σy = r/a`, and the rotated grid:

```math
x_r=\cos\theta\,x+\sin\theta\,y\,,\quad y_r=-\sin\theta\,x+\cos\theta\,y
```

```math
h(x,y) \;=\; \exp\!\left(-\left(\left(\frac{x_r}{\sigma_x}\right)^{2} + \left(\frac{y_r}{\sigma_y}\right)^{2}\right)^{\!\beta}\right)
```

normalised to unit sum so convolution preserves image mean. The exponent `β` is the “kurtosis” slider: at β = 1 the formula reduces to the standard elliptical Gaussian; β > 1 produces a flat-topped, sharply falling kernel (approaching a top-hat as β grows); β &lt; 1 produces a peaked, long-wing kernel (approaching a Moffat profile for small β). The kernel grid size is `⌈6σx⌉`, forced odd. Results are LRU-cached by (r, β, a, θ) so the live PSF preview and repeated previews with the same kernel don't rebuild.

### 6.2 Convolution with reflect padding

Each channel is reflect-padded by half the kernel size on each edge, convolved via `scipy.signal.fftconvolve` in "same" mode, then cropped back. Reflect padding (as opposed to zero padding) is what keeps the image border from darkening when a large soft kernel reaches past the frame — the reflected pixels present the kernel with sensible data instead of zeros.

### 6.3 Richardson–Lucy

The classical multiplicative update:

```math
f_{k+1} \;=\; f_k \;\cdot\; \left(\frac{y}{f_k \ast h} \;\ast\; h^{*}\right)
```

where `y` is the observed image, `h` is the PSF, `h*` is `h` flipped in both axes, and `∗` denotes convolution. The multiplicative form guarantees non-negativity automatically. SASpro initialises `f0` from `y` clipped to `≥ 10-8`, then runs the stated number of iterations.

#### Regularised variants

After each RL step, when a regulariser is selected:

```math
\mathrm{Tikhonov\;(L2):}\quad f_{k+1} \;\leftarrow\; f_{k+1} \;-\; \alpha_{L_2}\,\nabla^{2} f_{k+1}
```

```math
\mathrm{Total\;Variation:}\quad f_{k+1} \;\leftarrow\; \mathrm{TV}_{\alpha_{\mathrm{TV}}}(f_{k+1})
```

with `αL2 = 0.01` and `αTV = 0.01` hard-coded, chosen to be gentle enough that the regulariser nudges rather than overrides the data term. The Laplacian in the L2 term uses `scipy.ndimage.laplace`; the TV step calls `skimage.restoration.denoise_tv_chambolle` on the current estimate. Each iteration ends with a clip to \[0, 1\] before the next step.

#### De-ring

When the checkbox is on, a single pass of `skimage.restoration.denoise_bilateral` (`sigma_color = 0.08`, `sigma_spatial = 1`) runs after the last iteration. This is applied per-tile just before blending (see below), so ring artefacts around bright edges are suppressed without a big post-pass over the whole image.

#### Tiled parallel execution

Full-frame RL on a large image is slow and FFT-dominated, so SASpro splits the frame into horizontal tiles, one per CPU core, deconvolves them in parallel with a `ThreadPoolExecutor`, and seamlessly blends them back together. Each tile is extended by `overlap = max(psf_h, psf_w)/2 + 15` rows on each side before the RL loop, so neighbouring tiles overlap and the central rows are far from any padding-induced artefacts. The overlapping rows are blended with a vertical ramp:

```math
w_i \;=\; \min\!\left(1,\;\frac{i+1}{\mathrm{overlap}},\;\frac{L-i}{\mathrm{overlap}}\right)
```

that goes smoothly from 0 at the tile's extreme edge to 1 in its core. Overlapping contributions are accumulated weighted by this ramp and divided by the summed weights:

```math
\tilde f(y,x) \;=\; \frac{\sum_t w_t(y)\,\tilde f_t(y,x)}{\sum_t w_t(y)}
```

which gives a smooth hand-off across tile seams. For colour images, each RGB channel (or the L\* channel in L\*-only mode) runs through this pipeline independently; the status label at the bottom-left of the dialog shows which channel and iteration count is active.

### 6.4 Wiener

The PSF is embedded in a zero-padded, image-sized array, FFT'd, and the standard Wiener filter is applied in the frequency domain:

```math
W(u,v) \;=\; \frac{H^{*}(u,v)}{|H(u,v)|^{2} + K}
```

with `K = λ` for classical Wiener and `K = λ²` for Tikhonov L2, where λ is the Noise/Signal slider. The result is `IFFT(W · FFT(y))`, clipped to \[0, 1\]. When de-ring is on, a single bilateral pass with the same parameters as the RL de-ring runs on the output. Colour handling (L\*-only vs per-channel) is identical to RL.

### 6.5 Larson–Sekanina

For each pixel at image position (x, y) with respect to the chosen centre (x<sub>0</sub>, y<sub>0</sub>), compute polar coordinates `(r, θ)` and sample the image at the shifted polar position:

```math
J(r,\theta) \;=\; I\!\left(r + \Delta r,\;\theta + \Delta\theta\right)
```

using bilinear interpolation (SASpro's own `_bilinear_interpolate_gray` on the vectorised polar grid, not `scipy.ndimage.map_coordinates`, so the memory footprint scales with image size only). Out-of-bounds samples return 0. The resulting `J` is then combined with the original `I` by the chosen operator:

```math
\mathrm{Divide:}\quad B \;=\; I \cdot \frac{\mathrm{median}(J)}{J + \varepsilon}
```

```math
\mathrm{Subtract:}\quad B \;=\; \max(0,\;I - J)\,/\,\max_{x,y}(I-J)
```

The subtract variant is renormalised to \[0, 1\] so the final blend has a predictable range. For colour inputs the image is reduced to its luma before the LS step and then broadcast back to three channels for blending. The final composite with the original uses one of:

```math
\mathrm{Screen:}\quad C \;=\; A + B - A\cdot B
```

```math
\mathrm{SoftLight:}\quad C \;=\; (1 - 2B)\cdot A^{2} + 2B\cdot A
```

chosen to match the operator (Divide → SoftLight, Subtract → Screen); the dropdown lets you override.

### 6.6 Van Cittert

Simple additive update toward the observed image:

```math
f_{k+1} \;=\; f_k \;+\; \beta\,(y - f_k \ast h)
```

with `β` the relaxation parameter and `h` a fixed `σ = 3` separable Gaussian built from a 1-D outer product. No stabilisation; stays well-behaved only for small β and modest iteration counts. Each channel runs independently.

### 6.7 SEP stellar PSF estimator

Detection is the PSF Viewer's waterfall (`psf_utils.detect_stars_waterfall`): SEP keeps detections with flag 0, at least *Min area* pixels and a well-formed ellipse. Stars whose brightest pixel in the 3×3 core reaches the saturation cutoff are dropped, and up to *Max stars* of the rest, spread evenly through the catalogue, give the PSF. For each star `i` a `(2w+1)×(2w+1)` stamp is cut around its integer-rounded centre, the median `bi` of the stamp's one-pixel border is subtracted, and the stamp is divided by its peak `pi`. The stamps are median-combined (`psf_utils.median_star_stamp`, the PSF Viewer's “true pixels” star):

```math
\mathrm{M}(x,y) \;=\; \mathrm{median}_{i}\;\frac{\mathrm{stamp}_i(x,y) - b_i}{p_i}
```

The median throws out neighbouring stars and cosmic rays that land in a few stamps, and peak normalisation keeps bright stars from dominating. What is left around the star is noise about zero: values within 3 σ of that noise (measured on the stamp's outer two-pixel ring) are set to zero, so they don't add a flat pedestal, and the kernel is sum-normalised so convolution preserves the image mean. If no stars are found, every one is saturated, or every stamp runs off the edge, the estimator reports why and no PSF is produced.

### 6.8 Classical denoisers

Each method dispatches through `_denoise_single_channel`, so L\*-only vs per-channel is decided once at the top level. The underlying implementations are:

- **TV Chambolle** — `skimage.restoration.denoise_tv_chambolle` with `channel_axis = None` (2-D per-channel call).
- **NLM** — `skimage.restoration.denoise_nl_means` in fast mode, with `sigma` from `skimage.restoration.estimate_sigma` on the input channel. Patch and search sizes are forced odd.
- **Bilateral** — `cv2.bilateralFilter` on an 8-bit copy, converted back to float32 \[0,1\].
- **Gaussian** — `scipy.ndimage.gaussian_filter`.
- **Median** — `scipy.ndimage.median_filter` with the kernel size forced odd.
- **Wavelet** — `skimage.restoration.denoise_wavelet` with `method = BayesShrink` and `sigma = None` when the slider is at 0.

Every result is clipped to \[0, 1\] before returning to the GUI thread.

### 6.9 Strength and mask blend

After every Preview on every tab, the strength slider blends the processed result with the original:

```math
\mathrm{processed} \;\leftarrow\; s\cdot\mathrm{processed} \;+\; (1-s)\cdot\mathrm{src}
```

and, if the active document carries a mask `m ∈ [0, 1]`:

```math
\mathrm{out} \;=\; \mathrm{processed}\cdot m \;+\; \mathrm{original}\cdot(1-m)
```

in that order. The mask is read from the destination document, resized with nearest-neighbour sampling (OpenCV when available, NumPy index fallback otherwise), and broadcast to the right channel count.

> **Credits.** Richardson–Lucy, Wiener, Van Cittert, Larson–Sekanina, TV Chambolle, non-local means, and wavelet thresholding are all classical published algorithms; the implementations here call into **SciPy**, **scikit-image**, and **OpenCV** for the mathematical primitives (FFT convolution, Laplacian, TV solver, NLM, bilateral filter, wavelet transform). Stellar PSF detection uses **SEP** (Barbary et al.). The tiled multithreaded RL executor, the overlapping vertical-ramp blend, the elliptical super-Gaussian with its kurtosis exponent, the custom bilinear LS polar sampler, the Divide/Subtract LS operator pair with its auto-matched blend modes, the strength blend, and the stamp-stacking PSF normalisation on top of SEP's detections are SASpro's own work.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
