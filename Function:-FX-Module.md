A gallery of classical photographic effects wrapped in a shared live-preview dialog. Six effects at launch — **Orton Glow**, **Soft Focus**, **Bloom / Star Glow**, **Vignette**, **Film Grain**, **Split Tone** — each with its own parameter set and real-time preview. The dialog hot-swaps the controls panel when you pick a different effect from the dropdown. Downsampled preview buffer for fast interactive editing, full-resolution worker-thread apply, document mask integration, before/after toggle, and preset grip for every effect.

## 1. Workflow

1. Open the dialog on an active image. The **Effect** dropdown at the top of the controls column defaults to Orton Glow.
2. Pick an effect. The controls panel rebuilds for that effect's parameters, the description line below the dropdown updates, and a preview with the effect's defaults appears immediately.
3. Adjust the parameters. The preview updates with a 150 ms debounce on a background QThread so dragging a slider doesn't stall the UI.
4. Use the **⇆ Toggle Before / After** button for instant A/B comparison — cached pixmaps on both sides, no re-computation.
5. **Apply** runs the full-resolution computation on another worker thread (the dialog disables its controls during Apply), commits as an undoable edit, records the preset for Replay Last Action, and closes.

## 2. The six effects

### 2.1 Orton Glow

Michael Orton's 1980s darkroom technique, digitised: sandwich a sharp exposure with a soft-focus brighter one and blend them together. The result is a dreamy, hazy luminous look that works especially well on nebular imagery where you want to emphasise glowing structure without flattening the fine detail.

Parameters:

- **Blur radius** — 1.0 to 100.0 px, default 15. The Gaussian σ of the soft layer. Larger values produce a broader halo; smaller values a tighter, more localised glow.
- **Glow brightness** — 0.5× to 3.0×, default 1.4. Multiplies the blurred layer before blending. Mirrors the film-era trick of overexposing the soft exposure. Values below 1.0 actually produce a smoky dark-glow variant.
- **Opacity** — 0.0 to 1.0, default 0.5. Overall strength of the final blend.
- **Blend mode** — Screen / Soft Light / Lighten. Screen is the classical choice (brightest, haziest); Soft Light is gentler and protects shadows; Lighten gives the least colour shift.
- **Highlight protection** — 0.0 to 1.0, default 0.5. Fades the glow effect as pixels approach pure white, so a bright solar disc or saturated star core doesn't blow out further. Scales from luminance 0.7 to 1.0.
- **Luma recovery** — 0.0 to 1.0, default 0.7. See § 3.3 below — Screen-blending two similar images runs away in brightness; this slider rescales the result back toward the two source layers' average brightness.

### 2.2 Soft Focus

The simplest of the six: Gaussian blur a copy, blend back at partial opacity. No brightening, no mode selection — just diffusion. Classic portrait / glamour softening, useful on astronomical imagery for taming overly crunchy sharpening results or giving a wide-field a dreamier atmosphere.

Parameters:

- **Blur radius** — 1.0 to 100.0 px, default 10. Softness scale.
- **Opacity** — 0.0 to 1.0, default 0.4. Strength of the diffusion blend.

### 2.3 Bloom / Star Glow

Isolates just the bright highlights above a threshold, blurs only those, and screens them back onto the image. The result is a soft halo around every bright feature — stars, galaxy cores, planetary limbs, the bright edge of a lunar terminator — without touching the rest of the image. Essentially the engine HDR renderers use for their bloom pass.

Parameters:

- **Highlight threshold** — 0.0 to 1.0, default 0.7. Luminance above which pixels are treated as highlights. Lower it to include more of the image in the bloom; raise it to target only the very brightest features (stars).
- **Blur radius** — 1.0 to 100.0 px, default 20. Halo size. Large radii produce wide dreamy glows on stars; small radii give a tighter “sharp bloom” look.
- **Highlight brightness** — 0.5× to 4.0×, default 1.5. Boost applied to the isolated highlights before the Screen blend. Higher values produce more intense glows.
- **Opacity** — 0.0 to 1.0, default 0.6.
- **Luma recovery** — 0.0 to 1.0, default 0.7. Same Screen-overshoot correction as Orton Glow uses.

### 2.4 Vignette

Radial darkening from the frame centre outward — the classical post-processing framing cue, drawing the eye toward the subject. Not just for portraits: works beautifully on widefield astroimages to concentrate attention on the central nebula or cluster.

Parameters:

- **Amount** — 0.0 to 1.0, default 0.5. How much darkening at the frame edges (1.0 = pure black corners).
- **Radius** — 0.1 to 2.0, default 1.0. Where the falloff begins, measured in normalised-distance units from the centre. 1.0 reaches the long-axis midpoint of the frame edge, values below 1.0 pull the darkening inward, values above push it past the corners.
- **Softness** — 0.01 to 1.5, default 0.4. Width of the transition band around Radius. Low values give a hard disc of brightness surrounded by dark edges; high values give a smooth continuous falloff.

### 2.5 Film Grain

Adds organic monochrome or colour Gaussian noise. The random seed is fixed at 42 so the grain pattern stays stable while you drag sliders — you're sculpting one specific grain field, not watching it re-randomise on every tick. (If you want a different pattern, Reset and reopen.)

Parameters:

- **Intensity** — 0.0 to 1.0, default 0.3. Grain amplitude; scaled internally by 0.15 so even at maximum the effect stays in the visually sensible range.
- **Grain size** — 0.0 to 5.0, default 1.0. Blur σ applied to the raw noise field to create grain clumps. 0 is single-pixel noise (classic digital grain); higher values produce chunkier texture that reads more like 35mm film.
- **Colour** — Yes / No, default No. Yes = independent noise per channel (coloured grain, authentic to early colour film stocks); No = monochrome grain (the same noise applied to all three channels, so the grain is colourless). Presets saved before this option was renamed keep the grain they had.

### 2.6 Split Tone

Tints shadows one hue and highlights another. The classical example is cyan shadows / orange highlights (teal-and-orange, much maligned but genuinely useful on astronomical imagery for giving nebular glow a warm/cool contrast). Preserves luminance structure; only colour shifts.

Parameters:

- **Shadow hue** — 0 to 360°, default 220 (blue). Hue applied to the shadow regions. HSV with full saturation and value — the tint strength controls how much hits the image.
- **Highlight hue** — 0 to 360°, default 40 (warm amber).
- **Balance** — −1.0 to +1.0, default 0. Shifts the shadow/highlight split point. Positive values push more of the image into “highlight” territory (more of the warm tint); negative values push into “shadow” (more of the cool tint).
- **Strength** — 0.0 to 1.0, default 0.3. Overall tint intensity. 0.2–0.4 is the subtle, cinematic range; above 0.6 gets stylised.

## 3. Shared machinery

### 3.1 Before / after toggle

The **⇆ Toggle Before / After** button is checkable; checked shows the original cached preview pixmap, unchecked shows the latest processed result. Both are cached, so switching is instant with no recomputation. Any slider or combo change automatically pops the button out of its “showing-before” state so you don't have to toggle back yourself.

### 3.2 Preview panel

Right side of the dialog. Supports:

- **Zoom buttons** — − / + / Fit step by 1.25× or fit to viewport.
- **Ctrl + mouse wheel** zooms with cursor-anchored behaviour — the pixel under the mouse stays stationary through the zoom change.
- **Left-click drag** pans the preview with a closed-hand cursor.

Preview computation runs on a background QThread with cancellation: changing a slider mid-render cancels the in-flight preview and starts a new one after the 150 ms debounce fires, so no backlog of stale computations builds up during a slider drag.

### 3.3 Downsampled preview buffer

For images larger than 1200 px on the long side, the preview pipeline operates on a downsampled copy (OpenCV's INTER\_AREA area averaging). Interactive preview on a 24 MP frame therefore runs just as fast as on a 2 MP crop — the slider-drag response is driven by the preview buffer size, not the full resolution. The final **Apply** always runs on the full resolution for the committed result, which is why that stage disables the controls and shows a “processing full-resolution image…” status line while it works.

### 3.4 Document mask integration

If the active document has a mask layer, the processed result is blended with the untouched original through the mask so only masked regions receive the effect. The mask is resampled with nearest-neighbour (OpenCV INTER\_NEAREST) if its dimensions don't match. Both the live preview and the final Apply respect the mask identically.

### 3.5 Active-document tracking

The dialog listens for the main window's `currentDocumentChanged` signal and switches its preview target when you focus a different open image, so you can auditioning the same effect across several frames without reopening the dialog. The current effect selection and parameter state carry across the document change.

### 3.6 Preset grip

The handle at the bottom-left of the controls column carries the full state: the selected effect *and* that effect's current parameters. Drag it onto the canvas to make a preset tile that runs that specific effect with those settings headlessly, or drop it directly on an image for immediate apply. Double-clicking a shortcut tile reopens this dialog pre-seeded with the saved effect and parameters.

## 4. Technical details

*All processing on float32 in \[0, 1\]. OpenCV provides the Gaussian blurs; everything else is numpy. Blend formulas follow the W3C Compositing Spec where they overlap with Photoshop.*

### 4.1 Blend mode primitives

Three blend modes are available (Orton Glow); the others use Screen directly.

**Screen** — symmetric commutative blend, inverse of Multiply, always lightens:

```math
S(a, b) \;=\; 1 - (1-a)(1-b) \;=\; a + b - ab
```

**Lighten** — per-pixel maximum, preserves whichever channel is brighter:

```math
L(a, b) \;=\; \max(a, b)
```

**Soft Light** — the W3C Compositing Spec formulation that matches Photoshop's Soft Light. For base `a` and blend `b`, the formula is piecewise on `b`. When `b ≤ 0.5`:

```math
d_{\mathrm{lo}} \;=\; a - (1 - 2b)\,a(1-a)\,,\qquad b \leq 0.5
```

and when `b > 0.5` an auxiliary function `g(a)` is used that itself is piecewise on `a`:

```text
g(a) = ((16a - 12)a + 4)a      if a ≤ 0.25
       √a                       if a > 0.25
```

```math
d_{\mathrm{hi}} \;=\; a + (2b - 1)(g(a) - a)\,,\qquad b > 0.5
```

This gives a dodging/burning response symmetric around `b = 0.5` that gently steepens contrast without the hard breakpoints of Overlay or Hard Light.

### 4.2 Luma recovery

Screen-blending two similar images runs away in brightness: for identical layers, `S(x, x) = 2x − x²`, which is always brighter than `x` for `0 < x < 1` (maximum excess of 0.25 at `x = 0.5`). This matters a lot for Orton Glow and Bloom, where the blend layer is a brightened near-copy of the base. Luma recovery pulls the result back toward the average brightness of the two source layers.

For Rec. 709 luminance `L = 0.2126R + 0.7152G + 0.0722B`, the recovery target is the average of the two layers' luminance:

```math
L_{\mathrm{target}} \;=\; \frac{L_a + L_b}{2}
```

and the blend is rescaled per-pixel by the ratio:

```math
\mathrm{ratio} \;=\; \frac{L_{\mathrm{target}}}{L_{\mathrm{blended}} + \varepsilon}
```

with the final output being a dry/wet mix of the raw blend and the ratio-corrected version controlled by the Luma recovery slider. The scale is multiplicative on all channels so chroma is preserved exactly — only overall brightness is tamed.

### 4.3 Orton Glow composition

End-to-end, with blur radius σ, glow brightness `β`, blend mode `⊗`, luma recovery `ρ`, highlight protect `h`, and opacity `α`:

```text
boosted  = clip(β · G_σ(img), 0, 1)
blended  = clip(img ⊗ boosted, 0, 1)
blended' = LumaRecover(img, boosted, blended, ρ)
```

Highlight protection fades the effect in regions already near white:

```math
\mathrm{protect} \;=\; 1 - h \cdot \mathrm{clip}\!\left(\frac{L - 0.7}{0.3},\;0,\;1\right)
```

which starts at 1.0 everywhere, begins falling at `L = 0.7`, and reaches `1 − h` at `L = 1`. The final effective opacity is:

```math
\alpha_{\mathrm{eff}} \;=\; \alpha \,\cdot\, \mathrm{protect}
```

and the composite:

```math
\mathrm{out} \;=\; (1 - \alpha_{\mathrm{eff}})\,\mathrm{img} \;+\; \alpha_{\mathrm{eff}}\,\mathrm{blended}'
```

### 4.4 Bloom highlight mask

The threshold slider produces a soft highlight mask by linear ramping from zero at the threshold to one at pure white:

```math
m(x) \;=\; \mathrm{clip}\!\left(\frac{L(x) - t}{1 - t},\;0,\;1\right)
```

The highlight-only image `img · m` is blurred, boosted by the brightness slider, and Screen-blended back with the same luma-recovery pass as Orton Glow. Because the mask smoothly ramps rather than hard-cutting at the threshold, the bloom halos fade naturally into non-highlight regions instead of showing a visible brightness-level contour where the mask edge would be.

### 4.5 Vignette geometry

The vignette uses a normalised radial distance in unit-centred coordinates where the frame edge midpoints sit at distance 1.0:

```math
d(x, y) \;=\; \sqrt{\left(\frac{x - c_x}{c_x}\right)^2 \;+\; \left(\frac{y - c_y}{c_y}\right)^2}
```

Mapping that distance through the radius/softness interval `[R − S, R + S]` gives a smooth transition weight:

```math
\tau(x, y) \;=\; \mathrm{clip}\!\left(\frac{d - (r - s)}{2s},\;0,\;1\right)
```

which is zero inside the bright disc, linearly rises through the transition band, and clips at 1 outside. The multiplicative darkening factor is then:

```math
\mathrm{vig}(x, y) \;=\; 1 - A \,\cdot\, \tau(x, y)
```

reducing to 1 (no change) inside the clean centre and to `1 − A` at the fully-vignetted edges. Applied by direct multiplication, broadcast to all three channels of RGB input.

### 4.6 Film grain

A unit-variance Gaussian noise field `N(0, 1)` of the same shape as the image (or per-channel for colour grain mode) is generated with a fixed RandomState seed of 42, so the pattern stays stable while you adjust sliders. If grain size `σ > 0.01`, it's Gaussian-blurred and renormalised to unit variance so the brightness-amplitude interpretation of Intensity stays consistent:

```math
\eta \;=\; \frac{G_{\sigma} \ast N(0, 1)}{\mathrm{std}(G_{\sigma} \ast N(0, 1))}
```

Final composite is additive with Intensity (slider value `I`) and a global 0.15 amplitude multiplier so even at Intensity = 1 the effect stays in the visually sensible range:

```math
\mathrm{out} \;=\; \mathrm{img} \;+\; 0.15 \,\cdot\, I \,\cdot\, \eta
```

Mono mode (default) shares the same noise field across all three channels so the grain is colourless — the pattern of brightness variation is identical in R, G, and B. Colour mode uses independent noise per channel, which produces visibly chromatic grain reminiscent of early colour film stocks.

### 4.7 Split tone

Hues are turned into pure HSV (h, 1, 1) RGB vectors:

```math
\mathbf{c}_{\mathrm{shadow}}, \mathbf{c}_{\mathrm{highlight}} \;=\; \mathrm{hsv2rgb}(h/360,\;1,\;1)
```

The shadow/highlight split is weighted by luminance, with the Balance slider sliding the midpoint:

```math
w_{\mathrm{hi}} \;=\; \mathrm{clip}(L + 0.5\,B,\;0,\;1)\,,\qquad w_{\mathrm{lo}} \;=\; 1 - w_{\mathrm{hi}}
```

so Balance = 0 puts the crossover at `L = 0.5`, positive Balance shifts it darker (more of the image reads as highlight → more warm tint), negative shifts it brighter (more cool-tint shadow). The per-pixel tint is a weighted mix of the two hue vectors:

```math
\mathrm{tint}(x) \;=\; w_{\mathrm{lo}} \,\mathbf{c}_{\mathrm{shadow}} \;+\; w_{\mathrm{hi}} \,\mathbf{c}_{\mathrm{highlight}}
```

and the final result is a Strength-controlled mix between the untouched image and the tinted version (where the tint multiplies the image by `2·tint` to approximately preserve luminance when the tint averages roughly 0.5):

```math
\mathrm{out} \;=\; (1 - S)\,\mathrm{img} \;+\; S \,\cdot\, \mathrm{clip}(2\,\mathrm{img} \,\cdot\, \mathrm{tint},\;0,\;1)
```

### 4.8 Threading model

Two different workers handle computation:

- **Preview worker** (`FXWorker`, a QThread) runs the effect on the downsampled preview buffer. Supports cancellation — a new slider change cancels the in-flight preview and launches a new one as soon as you stop moving.
- **Apply worker** (`_FXApplyWorker`, a QObject moved onto a QThread) runs the effect at full resolution with no cancellation; the main thread does the document write once it emits `finished`. Controls are disabled during this run so the committed result always corresponds to the exact slider values at the moment of pressing Apply.

### 4.9 Headless API

Three module-level entry points:

- `fx_headless(doc, effect="orton_glow", **params)` — convenience wrapper for scripted use with keyword-style params and sensible defaults for anything missing.
- `apply_fx_headless(doc, preset, main_window=None)` — the preset-driven dispatcher used by shortcut tiles and the drag-to-canvas system. The preset dict carries the `effect` key plus any of that effect's own parameters; missing values fall back to defaults.
- `replay_fx(main_window, target_sw=None)` — replays the last FX operation on the current base document, used by Replay Last Action.

> **Credits.** The **Orton effect** is Michael Orton's 1980s film darkroom technique (sandwiched transparencies, one sharp and one soft-focus overexposed) translated into digital compositing. The **Screen**, **Soft Light**, and **Lighten** blend formulas follow the **W3C Compositing and Blending Level 1** specification, which Photoshop also follows. **Rec. 709 luminance coefficients** are from ITU-R Recommendation BT.709. **Bloom** is a longstanding technique in HDR rendering and cinematography (the modern HDR bloom pass in game engines; the earlier Harris Shutter and defocus-highlight film techniques). The Gaussian blur, resize, and bilateral kernels come from **OpenCV**. HSV ↔ RGB conversion uses Python's standard `colorsys`. The **FX dialog's composition** — the hot-swapping parameter panel driven by the ParamSpec registry, the downsampled preview buffer with full-resolution threaded Apply, the per-effect luma recovery pass for Screen-overshoot compensation, the highlight-protect roll-off, the smooth bloom mask ramp, the active-document tracking, and the preset grip system — is SASpro-exclusive.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
