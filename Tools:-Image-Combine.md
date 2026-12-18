A quick two-image blender — pick **A** and **B** from your open views, choose a blend mode, drag the opacity, and the result overwrites A. A compact alternative to the full Layers editor for the common case of “just combine these two images.”

> **SASpro-exclusive tool.** Image Combine is an original **SetiAstro Suite Pro** implementation by **Franklin Marek**. The views-based dispatcher, mask-aware application, live downsampled preview with red mask-overlay visualization, luminance-only mode routed through SASpro's chroma-preserving recombiner, and the per-dialog session persistence are all built for SASpro's document model. The individual blend operators themselves are the classical compositing operators credited at the bottom.

> **Workflow**<br> Pick **Source A** and **Source B** → choose a **Mode** → drag **Opacity** → (optionally) tick **Combine luminance only** → **Apply** — the result replaces A in place.

## 1. Loading images

Both **Source A** and **Source B** dropdowns list every open document with an image. The dropdowns repopulate every time the dialog is shown, so loading a new view and reopening Image Combine always picks it up. The first time you open the dialog it auto-selects the currently active document as A and the next available document as B. You can also drag an image's ⧉ tab onto Source A or Source B to choose it.

A and B **must have the same width and height**. If they don't match, the preview area says so and Apply refuses with a warning. Channel count may differ: a mono B blended into an RGB A uses the same mono value in all three channels of A. The other way round, a mono A blended with an RGB B uses A's value in each of B's channels, so the result is colour and **A becomes an RGB image** (Undo restores the mono original).

## 2. Blend mode & opacity

Ten blend modes are available in the **Mode** dropdown. The **Opacity** slider (0–100%) controls how strongly the mode's result replaces A. The exact mapping differs by mode:

| Mode | What it does | Opacity meaning |
|---|---|---|
| **Average** | Equal-weight mix of A and B. | *Ignored.* Always 50/50. |
| **Blend** | Straight alpha mix between A and B. | 0 = A only; 100 = B only. |
| **Add** | A + B, clipped to \[0, 1\]. | Fades the sum back toward A. |
| **Subtract** | A − B, clipped to \[0, 1\]. | Fades the difference back toward A. |
| **Multiply** | A × B — always darkens. | Fades toward A. |
| **Divide** | A ÷ (B + ε), clipped — often used for flat-fielding style corrections. | Fades toward A. |
| **Screen** | Standard screen compositing — always brightens. | Fades toward A. |
| **Star Screen** | Screen with B (the stars) first brightened or dimmed by the **Star brightness** slider, which appears when this mode is picked. It works like the midtones slider reversed: 0.5 is plain Screen, right brightens the stars, left dims them. Black stays black and white stays white, so A's background is not lifted and clipped cores stay white. | Fades toward A. |
| **Overlay** | Combines multiply (shadows) and screen (highlights) at A's midpoint — classical contrast-enhancing blend. | Fades toward A. |
| **Difference** | Absolute difference `|A − B|` — useful for change-detection or aligning subs. | Fades toward A. |

In short, **Blend** and **Average** interpolate *between* A and B; every other mode computes a blend result and then fades *from A toward that result* as Opacity rises. See §7.1 for the exact mix formula.

## 3. Combine luminance only

Tick **Combine luminance only (keep A's color)** to apply the chosen blend mode to the *luminance* of A and B while preserving A's colour balance. A must be RGB (the mode is refused on mono A with a message in the preview area). The pipeline is:

1. Extract Rec. 709 luma from A and B.
2. Combine the two luma channels via the chosen mode and opacity.
3. Recombine the mixed luma with A's original chroma using SASpro's linear-scale luminance recombiner, so A's hue and saturation are preserved exactly.

This is the right mode for things like **synthetic luminance** (screen a mono Hα or luma-stacked frame into an RGB without colour-shifting), **sharpening via a sharper luma layer**, or **denoised-luma overlay**.

## 4. Masking

If **Source A** has an active mask, Image Combine respects it automatically — the blend result is let through where the mask is 1 and A is held intact where the mask is 0, following SASpro's standard mask convention. No per-tool mask picker is needed; whatever mask is active on A is the mask you get. Tick **Invert mask** to flip that behaviour.

### Mask overlay (visualization)

Tick **Show mask overlay** to render a translucent red wash over the preview wherever A is *protected* (mask value near 0). The **Overlay opacity** slider (5–95%) controls how strong the wash is. This is a preview-only aid — the overlay is *not* baked into the Apply output. Use it to confirm your mask is doing what you expect before committing.

If no mask is active on A, the overlay checkbox is a no-op; the preview and the Apply result both come straight from the blend.

## 5. Preview area & zoom

The preview updates live as you change any control. A short debounce keeps slider interaction smooth.

> **Zoom & pan:**<br> 🖱️ **Drag** — pan the preview around.<br> **Zoom-out** / **Fit** / **Zoom-in** toolbar buttons — 1.25× steps for in/out; Fit scales the preview to fit the viewport (capped at 1:1 so a tiny image doesn't blow up pixelated).<br> Zoom range is 5% to 1600%.

## 6. Applying

**Apply** computes the full-resolution blend with the current settings (the preview is drawn at display size) and commits it to **Source A** in place via `A.set_image(result, step_name="Image Combine: <mode>")`. The operation is recorded in A's undo history under that name, so you can roll it back from History and the step shows up in Replay. **B is never modified.**

**Close** dismisses the dialog without applying. The dialog is non-modal, so you can leave it open and keep working in SASpro; it will pick up new views on next show.

> **Tip.** Image Combine remembers everything about its last session: window geometry, which views you had selected (by name — so it still works after reopening the same project), mode, opacity, luma flag, mask overlay settings and zoom level. Reopen it and your last setup is right there.

## 7. Technical details

*The compositor, in order of application.*

### 7.1 Opacity mix formula

Modes other than Average and Blend compute a blend result `f(A, B)` and then interpolate between A and that result by Opacity:

```math
R = A\,(1-\alpha) + f(A,\,B)\cdot \alpha
```

with `α` in `[0, 1]` from the Opacity slider. At `α = 0` the output is A unchanged; at `α = 1` the output is the full mode's result. **Average** ignores α entirely:

```math
R = \frac{1}{2}(A + B)
```

and **Blend** uses α as the direct interpolation parameter between A and B themselves:

```math
R = A\,(1-\alpha) + B\,\alpha
```

### 7.2 The eight arithmetic modes

Each produces the `f(A, B)` used in the mix formula above. All operate per-channel in float32 with inputs clipped to `[0, 1]`. When one image is mono and the other RGB, the mono image's single value enters the formula for each of the three channels, so the output has three channels.

**Add** and **Subtract** — linear combination, clipped:

```math
f(A,B) = \mathrm{clip}(A + B,\;0,\;1)
```

```math
f(A,B) = \mathrm{clip}(A - B,\;0,\;1)
```

**Multiply** — darkening operator (no clip needed since inputs are already in `[0, 1]`):

```math
f(A,B) = A \cdot B
```

**Divide** — brightening/correcting operator with a small `ε = 10-6` guard against division by zero:

```math
f(A,B) = \mathrm{clip}\!\left(\frac{A}{B + \varepsilon},\;0,\;1\right)
```

**Screen** — classical screen compositing (complement of multiplicative darkening):

```math
f(A,B) = 1 - (1 - A)(1 - B)
```

**Star Screen** — Screen with B through a midtones transfer set by Star brightness `b` (0.5 = plain Screen):

```math
f(A,B) = 1 - (1 - A)(1 - M(B)),\qquad M(x) = \dfrac{(m-1)\,x}{(2m-1)\,x - m},\quad m = 1 - b
```

**Difference** — absolute per-pixel residual:

```math
f(A,B) = |A - B|
```

**Overlay** is piecewise — multiply in the shadows of A, screen in the highlights, hinged at A's midpoint. For `A ≤ 0.5`:

```math
f(A,B) = 2\,A\,B
```

and for `A > 0.5`:

```math
f(A,B) = 1 - 2\,(1 - A)(1 - B)
```

The hinge at 0.5 means Overlay preserves the midtone of A while compressing shadows (into multiply) and expanding highlights (into screen), producing the familiar contrast-boosting look.

### 7.3 Luminance-only pipeline

With **Combine luminance only** ticked, A must be RGB. Both images are reduced to Rec. 709 luminance:

```math
Y = 0.2126\,R + 0.7152\,G + 0.0722\,B
```

The chosen mode is then applied to the two luma channels at the chosen opacity:

```math
Y_{\mathrm{mix}} = f(Y_A,\,Y_B,\,\alpha)
```

and the result is re-combined with A's original colour using SASpro's linear-scale luminance recombiner (shared with LRGB combination, EZ Soft Stretch and the colour-preserving stretch tools):

```math
R_{\mathrm{out}} = \mathrm{Recombine}(I_A,\,Y_{\mathrm{mix}})
```

The recombiner scales A's RGB vector at each pixel so its new luminance equals `Ymix` while preserving its chromaticity — so hue and saturation stay exactly as they were in A, and only the brightness distribution reflects B.

### 7.4 Mask application

If A has an active mask `m` (values in `[0, 1]`, resized to the image via nearest-neighbour and expanded to the right channel count), the final blend is further gated by:

```math
R = r\,m + A\,(1 - m)
```

where `r` is the mode's blended result (post-opacity) and A is the unmodified source. By convention, `m = 1` means “full effect” and `m = 0` means “protected”; **Invert mask** swaps that. The mask is pulled from the destination document (A) first; if A has no per-document mask, SASpro falls back to the globally applied mask on the Image Manager if one is set.

In luma-only mode the mask gates `Ymix` against `YA` before the recombine, so protected pixels end up with A's original luminance and chroma untouched.

### 7.5 Red overlay visualization

The optional red overlay shows A's *protected* region (where the blend will *not* take effect):

```math
v = 1 - m
```

```math
R = I_{\mathrm{blend}}(1 - v\,\omega) + \mathbf{r}\,(v\,\omega)
```

with `ω` the Overlay opacity (5–95%) and `r` = pure red (R=1, G=B=0). Mono previews are first promoted to RGB so the wash is visible. The overlay is applied *after* the mask-gated blend, so what you see as a red wash is “here the output is A unchanged” — useful for spotting unexpected mask leakage before committing.

### 7.6 Resampling, preview and persistence

Masks whose resolution doesn't match the image are resampled with nearest-neighbour interpolation (`cv2.resize` with `INTER_NEAREST` when OpenCV is available, otherwise a NumPy index-map fallback) — Apply uses this at full resolution. The preview is blended off the GUI thread, 120 ms after the last change, from display-size copies of A, B and the mask. Subtract, Divide and Difference are blended at full size and then reduced, so their preview matches Apply. Session state (geometry, selections by document name, mode, opacity, flags, overlay settings and zoom) is persisted via `QSettings` under the `image_combine/` key, written on slider-release and on close.

> **Credits.** Image Combine — the dialog, dispatch, mask-aware application, red-overlay visualization, luma-only routing, and preview/persistence engineering — is original work by **Franklin Marek** for SetiAstro Suite Pro. The individual blend operators are classical compositing operators credited to community: the Screen operator is standard digital compositing (Porter & Duff 1984, “Compositing Digital Images”); Overlay (hinged multiply/screen at 0.5) is a standard imaging convention; arithmetic operators (Add, Subtract, Multiply, Divide, Difference, Average) are textbook pixel arithmetic. Rec. 709 luma weights (0.2126, 0.7152, 0.0722) follow ITU-R BT.709. The chroma-preserving luminance recombination is SASpro's own **linear-scale recombiner** (shared with LRGB and the colour-preserving stretch tools). **OpenCV** is credited as an optional backend used only for nearest-neighbour mask resampling — the compositor runs identically without it. **NumPy** provides the array engine, and **PyQt6** the UI framework.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
