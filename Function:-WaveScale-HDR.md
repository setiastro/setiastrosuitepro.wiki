SASpro-exclusive dynamic-range compressor for the bright half of the histogram. The classical problem it solves: inside a galaxy core, a planetary nebula shell, or a bright star's near-saturated inner profile, there *is* real structure — dust lanes, HII regions, concentric shells, a tiny companion — but it has been squeezed into such a narrow luminance range near unity that it reads to the eye as featureless white. WaveScale HDR decomposes the luminance into starlet wavelet planes, amplifies the fine-detail planes *only where the image is bright*, aligns midtones so the overall look doesn't shift, holds back the boost wherever it would push a patch past white, and finally applies a gentle dimming curve that pulls the result back down into display range. The lost detail reappears without destroying the dark background.

## 1. Workflow

1. Open the dialog with an RGB (or mono) image active. A side **HDR Mask** window pops up immediately showing where the effect will be applied at the current Mask Gamma.
2. Adjust **Mask Gamma** until the mask window shows white exactly on the regions you want to decompress (galaxy core, nebula centre, bright star cores) and black everywhere else. This drives *where*.
3. Adjust **Coarse Compression** for strength and **Number of Scales** for how large a structure the effect can reach. These drive *how much* and *how far*.
4. Press **Preview**. A worker thread runs the full pipeline and the result is shown in the main preview, mask-blended with the original so untouched regions stay untouched.
5. Use **Show Original** to A/B toggle; iterate on the sliders and press Preview again as needed.
6. Set **Amount** to taste — it blends the result back with the original, and the preview follows it without recomputing.
7. **Apply to Document** commits and closes the tool.

## 2. HDR controls

### Number of Scales

Slider, 2–10, default 5. How many wavelet detail layers the luminance is split into. Each additional scale reaches structures roughly twice as large in pixels, so 5 scales covers everything from single-pixel detail out to \~32-pixel features; 10 scales reaches kilopixel-scale structure.

- **Fewer** — effect focused on fine detail only. Good for sharpening dust lanes in a galaxy core, revealing fine filaments in a planetary nebula shell.
- **More** — effect reaches larger structures (broad spiral arms, big nebula gradients). Useful when there's compressed *brightness variation* on scales of hundreds of pixels inside a bright region.

Also drives the automatic dimming gamma applied at the end (§ 6.7), so more scales means more highlight-taming after the amplification.

### Coarse Compression

Slider, 0.10–5.00, default 1.50. The strength of the local-contrast boost per plane. Only takes effect where the luminance mask is non-zero.

- **1.00** — a gentle uniform lift (see § 6.4 for why this isn't a no-op). Baseline.
- **Below 1.00** — suppresses detail in bright areas rather than enhancing it. Useful for softening an over-sharpened core.
- **1.5–2.0** — the sweet spot for most galaxy cores and bright nebulae. Reveals compressed detail without obvious artefacts.
- **> 2.0** — strong compression. Can produce halos around bright edges and a “crunchy” look if pushed; use with care and consider dropping Number of Scales to keep the effect localised.

### Mask Gamma

Slider, 0.10–10.00, default 5.00. Shapes the luminance mask that decides *where* the effect is applied. The mask is the image's own normalised luminance raised to this gamma, so higher values pull the mask threshold up toward unity.

- **High (5–10)** — effect concentrated on only the brightest regions, e.g. a galaxy core. The background and midtones stay completely untouched.
- **Medium (2–5)** — effect reaches into brighter midtones; useful for diffuse bright nebulosity that doesn't peak at near-white.
- **Low (&lt; 2)** — effect spreads into fainter areas, which also lifts background noise. Rarely what you want for astronomical data; useful on daylight HDR imagery where the whole image is “bright”.

The side **HDR Mask** window shows exactly what this slider produces, updated live (debounced to 250 ms) so you can watch the white region shrink as you push gamma higher. If the current document has an active mask, the window title changes to *“HDR Mask (L × Active Mask)”* and the two masks are multiplied together before display and application.

> **Tip:** for a galaxy core, start with Mask Gamma around 5–7, Coarse Compression around 1.5, and 5 scales. Watch the HDR Mask window as you adjust gamma until only the inner core is white — everything outside that will be left alone, which is exactly what you want for the background sky and the fainter outer arms.

### Amount

Slider, 0–100%, default 100%. How much of the finished result to keep: the result is blended with the original image, `(1 − a)·original + a·result`. 100% is the full effect (exactly what the tool produced before Amount existed); 0% leaves the image unchanged; 50% is halfway between.

Amount does not change what the tool computes, only how much of it lands, so moving it after a Preview re-blends the preview at once without re-running the wavelet pipeline. It is the easy way to dial back a result that is right in character but too strong, without re-tuning Coarse Compression and the mask.

## 3. The HDR Mask window

A small 400×400 side window that appears when the dialog opens. It shows the current effective mask — the luminance mask built from the image's L\* channel at the current gamma, multiplied by the document's active mask if one exists. White means “full effect here”, black means “leave alone”, greys are proportional blends.

The window updates automatically as you drag the Mask Gamma slider (with a 250 ms debounce to avoid lag on large images), and after each Preview completes, so you can always see what mask the next Apply will use. It's purely display — nothing you do in this window changes the result.

## 4. Preview / Show Original / Apply

### Preview

Runs the full pipeline on a background QThread and streams progress updates to the small progress bar at the bottom-right (“Converting to Lab color space”, “Decomposing luminance with starlet”, “Finalizing”). When it completes, the main view updates to show the mask-blended result and the Apply button is enabled.

### Show Original

A toggle button next to Preview. When pressed, flips the main view to the untouched original so you can compare before and after; the button label switches to “Show Preview” so a second press flips back. The side mask window is unaffected.

### Apply to Document

Commits the current preview to the document as an undoable edit named “WaveScale HDR”, at the current Amount, with the four slider values (Amount included) stored as its preset, and then closes the tool. To run the same settings on another image, drag the preset grip onto it (§ 5) or use Replay Last Action. **Reset** returns all sliders to their defaults and clears the preview; **Close** discards everything.

## 5. Preset grip

The handle at the bottom-left carries the current four slider values (Amount included) and can be dragged onto the canvas to make a shortcut tile, or dropped onto an image to apply those settings headlessly. Double-clicking the tile reopens this dialog with the settings pre-filled; the tile's preset editor has the same four settings, Amount as a percentage.

In scripts and on the command line the preset keys are `n_scales`, `compression_factor`, `mask_gamma` and `amount` (0–1, e.g. `{'amount': 0.6}` for 60%; `--amount 0.6` on the command line). A shortcut or preset saved before Amount existed has no `amount` and runs at full strength, exactly as it did before.

## 6. Technical details

*All processing on float32. Luminance channel is CIE L\* in \[0, 100\]; RGB channels are in \[0, 1\]. The pipeline is non-destructive right up to the final mask-blended composite.*

### 6.1 Pipeline overview

End-to-end, Preview runs:

```text
RGB  →  Lab  →  L*  →  à trous decomposition  →  per-scale amplification
                                  ↓                                        ↓
                             mask (L^γ)  ─────────────────────────────────┘
                                  ↓
                              reconstruct L′  →  midtone align  →  put back into Lab
                                  ↓
                              Lab → RGB  →  headroom limit  →  dimming curve  →  mask-blend with original  →  Amount blend  →  preview
```

### 6.2 Luminance mask

The image's L\* channel (0–100) is normalised and raised to the user's gamma to produce a value in \[0, 1\] per pixel:

```math
m \;=\; \mathrm{clip}\!\left(\frac{L^{*}}{100},\;0,\;1\right)^{\!\gamma}
```

With `γ = 1` the mask is just the normalised luminance itself; higher gamma pulls the mask response toward only the brightest pixels. If the document has an active mask `mdoc`, the effective mask used downstream is their product:

```math
m_{\mathrm{eff}} \;=\; m_{\mathrm{HDR}} \,\cdot\, m_{\mathrm{doc}}
```

which lets you spatially restrict the HDR effect to any arbitrary shape drawn in a mask layer, on top of the automatic luminance-driven selection.

### 6.3 Starlet (à trous) decomposition

SASpro uses the classical B3-spline starlet wavelet for luminance decomposition. The analysis kernel is the normalised B3 spline:

```math
h \;=\; \frac{1}{16}[1,\;4,\;6,\;4,\;1]
```

applied separably with reflection boundaries. The decomposition produces `n` detail planes `wi` and one coarse residual `cn`, reconstructing the original L\* exactly:

```math
L^{*} \;=\; \sum_{i=0}^{n-1} w_i \;+\; c_{n}
```

Each successive scale is produced by convolving with a *spaced* version of the base kernel — zeros inserted between its coefficients so that scale `i` captures features of roughly `2i` pixels in extent:

```math
w_i \;=\; c_{i-1} - c_i\,,\qquad c_i \;=\; c_{i-1} \ast h^{(2^{i})}
```

with `c0 = L*`. The à trous scheme leaves plane dimensions unchanged (no decimation), which is what makes a plane-by-plane multiplicative amplification possible without resampling artefacts.

### 6.4 Per-scale amplification with decay

Each detail plane is multiplied by a per-pixel scale factor built from the compression `C`, the mask `meff`, and a geometric decay with rate `ρ = 0.5` across scales:

```math
s_i \;=\; (1 + (C - 1)\,m\,\rho^{i})\,\cdot\,2\,,\qquad w'_i \;=\; s_i \,\cdot\, w_i
```

Two things worth unpacking:

- **Decay across scales**: with `ρ = 0.5`, plane 0 (the finest detail) gets the full compression effect `(C−1)·m`, plane 1 gets half of that, plane 2 a quarter, and so on. This concentrates the amplification on fine detail (where the real recoverable structure in a glare-washed region tends to live) and leaves coarse structure comparatively alone.
- **The baseline factor of 2**: even at `C = 1` or `m = 0`, every plane is doubled. This isn't an accident — it's a deliberate per-plane contrast lift that WaveScale HDR applies *in addition* to the compression:
  ```math
  s_0 \;=\; 2 + 2(C-1)\,m\,,\quad \mathrm{so}\;s_0 \to 2\;\mathrm{as}\;m \to 0\;\mathrm{or}\;C \to 1
  ```
  which means that even outside the mask, the detail planes are strengthened relative to the coarse residual. This is why `C = 1` isn't a no-op — it's a uniform detail lift. The mask-and-compression term rides on top of that baseline to push extra amplification into bright regions.

### 6.5 Reconstruction and midtone alignment

After amplification, the modified planes and the untouched coarse residual are summed back to a new L\*:

```math
L' \;=\; \sum_{i=0}^{n-1} w'_i \;+\; c_{n}
```

Because every plane was multiplied by at least 2, the raw `L'` can land well above the original L\* in bright regions. To keep the overall tonal character consistent, SASpro rescales `L'` so its median matches the original:

```math
L'' \;=\; L' \,\cdot\, \frac{\mathrm{median}(L^{*})}{\mathrm{median}(L')}
```

The median is used because it's robust against the small handful of pixels that got pushed well past 100 — a mean would be dragged upward by them, defeating the alignment. Those pixels are not left clipped at 100: § 6.6 brings them back into range.

### 6.6 Headroom limiter

Because every plane is at least doubled, a bright patch can be pushed past what it can display: `L''` above 100, or, in a strongly coloured patch, one RGB channel above 1 before `L''` even reaches 100. Clipped there, the patch would come out as a flat, featureless blob (often shifted toward yellow or cyan) in the middle of structure the tool has just opened up, and the dimming curve (§ 6.7) cannot rescue it, because `1g = 1`.

So before the dimming curve, SASpro finds, for each pixel that would overshoot, the highest L\* its own colour can display (its ceiling `Lmax`, at the pixel's own a\* and b\*), and scales the *added* detail back toward the original just far enough:

```math
L''' \;=\; L^{*} \;+\; g\,(L'' - L^{*}),\qquad g \;\leq\; \frac{L_{\max} - L^{*}}{L'' - L^{*}}
```

The gain `g` is a smooth map, not a per-pixel factor. It takes the strictest requirement in each 4×4 block, spreads it about 8–12 pixels and feathers it, so the whole neighbourhood of an overshoot is scaled down together and keeps its internal contrast. A per-pixel limit would land every overshooting pixel on the ceiling: the same flat blob, one notch darker. Two details:

- The base is the original L\*, not the median-aligned one. The alignment ratio alone can lift the near-white rim of a bright star to white, which is what made bright stars bloat into flat disks.
- Pixels already at their ceiling in the original (saturated star cores) are simply held there and do not steer `g`, so one burnt-out core does not dim its surroundings.

Everywhere else `g = 1` and the result is exactly what it was without the limiter. On typical images it changes well under 10% of the pixels, around bright stars and the brightest knots.

### 6.7 Automatic dimming curve

Highlights that got boosted hard in the detail planes still sit high after midtone alignment. To pull them back down, SASpro applies a global gamma to the whole RGB output after converting back from Lab:

```math
g \;=\; 1 \;+\; 0.2\,n
```

```math
\mathrm{RGB}_{\mathrm{out}} \;=\; \mathrm{clip}(\mathrm{RGB},\,0,\,1)^{\,g}
```

The dimming exponent scales with the number of wavelet scales precisely because more scales means more overall amplification across the pipeline — so with 5 scales `g = 2.0`, with 10 scales `g = 3.0`. Larger `g` pulls highlights down harder on aggressive settings. A gamma cannot lower a pixel that is already at 1 (`1g = 1`); keeping pixels off 1 in the first place is the limiter's job (§ 6.6).

### 6.8 Mask-blended composite

The gamma-dimmed output of the pipeline (call it `RGBtransformed`) is blended with the original input through the same mask that drove the amplification:

```math
\mathrm{out} \;=\; (1 - m_{\mathrm{eff}})\,\mathrm{original} \;+\; m_{\mathrm{eff}}\,\mathrm{transformed}
```

So dark regions — where `meff ≈ 0` — come through from the original untouched, while bright regions — where `meff ≈ 1` — get the full transformed version. The transitions follow the mask shape, which the user controls via gamma, so you can confine the effect to arbitrarily narrow ranges of luminance.

### 6.9 Amount

The mask-blended composite is then blended once more with the original, by the Amount slider `a` ∈ \[0, 1\]:

```math
\mathrm{final} \;=\; (1 - a)\,\mathrm{original} \;+\; a\,\mathrm{out}
```

Substituting § 6.8, this is the mask blend with its weight scaled by `a`: `final = original + a·meff·(transformed − original)`. At `a = 1` the composite is returned untouched, so a full-strength run is identical to the tool before Amount existed. `final` is the preview you see in the main view and what gets written to the document on Apply.

### 6.10 Mono inputs

Grayscale and single-channel inputs are promoted to three identical channels for processing (the Lab conversion then produces a nonzero L\* and zero a\*/b\*, which the pipeline handles correctly), and on Apply the result is collapsed back to the original shape — 2-D for 2-D inputs, (H, W, 1) for 1-channel 3-D inputs. The effect on mono data is identical to processing the luminance of an equivalent neutral-grey RGB.

> **Credits.** The **B3-spline starlet (à trous) wavelet transform** is the classical isotropic undecimated wavelet of Starck & Murtagh, long established in astronomical image analysis (see e.g. *Astronomical Image and Data Analysis*, Starck & Murtagh). SASpro uses it as its luminance decomposition primitive via the shared `wavelet_utils` module. Lab colour-space conversion follows CIE 1976. The whole **WaveScale HDR algorithm** — the per-scale amplification with geometric decay across scales, the luminance-raised-to-gamma mask, the baseline-factor-of-2 detail lift, the median-based midtone realignment, the scales-dependent automatic dimming gamma, the integration with the document's active mask, and the final mask-blended composite — is SASpro-exclusive, designed and implemented by SetiAstro to solve the glare-decompression problem in bright astronomical regions.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
