> **Non-destructive layer compositing over any open view.** Stack other views on top of your base image as layers, each with its own blend mode (30 to pick from), opacity, mask, transform, and per-layer levels — the base view is never touched until you explicitly merge. A floating preview window with a draggable before/after split shows the composite in real time, rendered in two tiers: an instant downsampled fast preview on the GUI thread, then a full-resolution render on a background worker. Add an open view as a layer from the Add Layer menu, or drag its tab onto the list. Shift+drag a view onto a layer to use it as that layer's mask. When you're happy, merge the stack back to the view, into a new document, or just the selected layers into one baked raster.

## 1. The non-destructive promise

The Layers Dock is built around one rule: **the base view's pixels are never changed by the layer stack**. You can add a dozen layers, tweak their blend modes and opacities, add masks, scale and rotate them — and the view you're working on still contains the original image, untouched, with full undo intact. The composite you see lives entirely in the floating preview window. Only three operations ever write back:

- **Merge → Push to View** — flattens the composite and replaces the current view's image as an undoable edit step.
- **Merge → New Document** — flattens into a brand-new document in SASpro, leaving the source view untouched.
- **Merge Selected → Single Layer** — bakes the selected layers into one raster layer within the stack, keeping the layers above and below intact.

> **Nothing is committed until you click Merge.** Closing the preview, switching views, or quitting SASpro throws away the composite but keeps the layer stack recorded against the view, so you can come back to it. If you want to keep the result, merge it.

## 2. The dock layout

- **Top row** — the **View** picker (the image the layers sit on; every open view keeps its own stack) and the **👁 Preview** toggle, which opens the floating preview window where you'll see the composite.
- **Layer list** — one row per layer, top of the list = top of the stack. Each row shows an eye (click it to show or hide the layer), a thumbnail of the layer's source, a mask thumbnail when the layer has a mask, the layer's name, and a summary line: blend mode, opacity, and *Levels* / *Transformed* when those are on. The base image is the last row, with a lock.
- **Action bar** — **Add Layer**, then Duplicate, Move Up, Move Down, Merge Selected → Single Layer, Delete, and (after the divider) Clear All Layers. Hover a button for its name.
- **Layer card** — the settings of the selected layer: blend mode, opacity, mask, levels and transform (§4).
- **Bottom row** — **Merge → Push to View** and **Merge → New Document**.

Drag a row up or down to reorder the stack. **Del** deletes the selected layers. Right-click a row for the same actions plus **Go to Source View** (brings up the view the layer comes from), **Reset Transform** and **Remove Mask**.

## 3. Adding a layer

Click **Add Layer** and pick an open view, or drag a view's ⧉ tab onto the list. From the menu, the new layer goes just above the selected layer. Dragged, it goes where you drop it: a line shows the spot, and dropping on empty space puts it on top. The layer keeps that view as its live source — if you later run a tool on the source view that changes its pixels, the composite re-renders automatically to pick up the new data, and the thumbnail follows. The layer name shows the source view's title and updates when you rename the view.

You can add the same view more than once (one copy as a blend layer, another as a mask), including the view you're layering on (marked *this view* in the menu). **Duplicate** copies a layer with all its settings and puts the copy just above it.

## 4. The layer card

Click a row to edit that layer in the card under the list; the card's title is the layer's name. Changes show in the preview straight away.

### 4.1. Blend and opacity

- **Blend** — the blend mode, listed by family (darken, lighten, contrast, difference, average, luminance-aware) in the order of §6.
- **Opacity** — 0 to 100 %.
- **Sigmoid** — appears only for the Sigmoid mode: **Center** (0 to 1, default 0.5) and **Strength** (0.1 to 50, default 10). These shape the luma-dependent blend curve — see §6 under Sigmoid.

### 4.2. Mask

Pick any open view from the **Mask** list to use its brightness as this layer's mask: white shows the layer, black hides it. Pick **(none)** to remove it. **Invert** flips the mask. Or Shift+drag a view's ⧉ tab onto a layer row: the row is outlined while you hover, and that view becomes the mask of that layer. A masked layer shows the mask's thumbnail beside its own (drawn inverted when Invert is on).

> **Luminance masks follow the layer.** When you transform a layer (rotate it, scale it, nudge it), its mask gets the *exact same transform* applied so the two stay registered. A galaxy mask you painted at native orientation stays aligned to the galaxy after you rotate the whole layer 45°.

### 4.3. Per-layer levels

Each layer has its own levels adjustment that applies *before* the blend mode runs. Tick **Levels** and set black point, midtones, and white point (0 to 1 for all three). Uses the same PixInsight-style midtones transfer function as SASpro's main Levels tool, so adjustments translate predictably if you later bake the layer. Midtones = 0.5 is neutral; lower brightens, higher darkens.

Select the base row (the last one) to set levels on the base image itself; they apply before any layers are composited on top. Useful for setting a stretch on the base that you don't want to commit until you merge. Blend, opacity, mask and transform don't apply to the base.

### 4.4. Transform

**Transform…** puts handles on the layer in the preview window to move, scale and rotate it (§7). Beside it the card shows what is applied (shift, rotation, scale). Right-click the row and choose **Reset Transform** to put the layer back.

## 5. The preview window

Click **👁 Preview** to open the floating preview window. It's non-modal, so you can keep it visible while you tweak the dock. Three controls at the top:

- **⧉ Split Before/After** — toggles the vertical split line. When on, the raw base image shows on the left half and the composite on the right. Drag the yellow split line left/right to adjust the split position. When off, you see the composite full-width.
- **Fit** — resets zoom and pan to fit the whole image in the window (double-clicking the canvas does the same).
- **⟳ Refresh** — forces a recomposite from the current source views. Normally not needed because the preview auto-refreshes whenever a source view's pixels change, but useful if an external process modified a document.

> **Canvas navigation.** Scroll wheel to zoom in/out (centered on the mouse cursor). Click and drag to pan. Double-click empty space to reset to fit. Hover near the split line and the cursor changes to a split-horizontal cursor — click and drag to reposition.

## 6. Blend modes

30 modes in six categories. All operate in float32 \[0,1\] space with 3-channel inputs; monochrome layers are promoted to RGB first.

### Darken family

| Mode | Formula (base `a`, source `s`) | Use for |
|---|---|---|
| Multiply | `a·s` | Darkening overlays, star-mask integration |
| Darken | `min(a, s)` | Per-channel darker of the two |
| Darker Color | `s if Y_s ≤ Y_a else a` | Pick the darker whole pixel by luminance |
| Color Burn | `1 - (1-a)/s` | Deepen dark areas, enhance shadow contrast |

### Lighten family

| Mode | Formula | Use for |
|---|---|---|
| Screen | `1 - (1-a)(1-s)` | Classic stacking of light layers, nebula overlays |
| Lighten | `max(a, s)` | Per-channel brighter of the two |
| Lighter Color | `s if Y_s ≥ Y_a else a` | Pick the brighter whole pixel by luminance |
| Color Dodge | `a/(1-s)` | Boost highlights, HDR-ish bloom |
| Add | `clip(a + s)` | Linear stacking (handle with care; clips) |
| Relativistic Addition | `(a+s)/(1+a·s)` | Non-clipping addition — bounded in \[0,1\] by construction |

> **Relativistic Addition** is Frank's workhorse non-clipping alternative to Add. It's the same formula as the velocity addition rule in special relativity: two speeds under *c* compose to another speed under *c*. Here, two intensities under 1 compose to another intensity under 1. You can stack a dozen Add-mode layers at full opacity and the brightest regions still don't blow out — they asymptotically approach 1 instead of clipping to it. Perfect for integrating HII fluorescence into an SHO stack without posterizing the brightest cores.

### Contrast family

| Mode | Formula | Use for |
|---|---|---|
| Overlay | Multiply where `a ≤ 0.5`, Screen above | Classic contrast boost based on base luminance |
| Soft Light | `(1-2s)·a² + 2sa` (W3C) | Gentler contrast; good for texture layers |
| Hard Light | Multiply/Screen conditional on `s` | Overlay's cousin, conditioned on source instead |
| Pin Light | `max(a, 2s-1)` if `s>0.5`, else `min(a, 2s)` | Selective shadow/highlight replacement |

### Difference family (ideal for gradient modeling)

| Mode | Formula | Use for |
|---|---|---|
| Difference | `|a - s|` | Alignment check, gradient reveal |
| Difference (Squared) | `(a - s)²` | Weighted difference emphasizing larger offsets |
| Exclusion | `a + s - 2as` | Softer Difference, less contrasty midtones |
| Negation | `1 - |1 - a - s|` | "Bright difference" — equal pixels go white |
| Subtract | `clip(a - s)` | Gradient / pedestal / synthetic-flat removal |
| Divide | `a/s` | Flat-fielding, illumination correction |
| Grain Extract | `a - s + 0.5` | Pull a gradient out as a mid-gray map for inspection |
| Grain Merge | `a + s - 0.5` | Re-add an extracted gradient layer |

> **The gradient-modeling workflow.** Drop your image onto itself as a layer, run a strong blur on the top copy (Convolution tool), set the top layer to **Grain Extract**. The preview now shows your gradient alone, centered at mid-gray — bright where the original was brighter than the blurred version, dark where darker. Save that as a document and you have a quantitative gradient model. Combine with **Divide** (as a classical flat-field pass) or **Subtract** (for additive gradients) depending on whether your contamination is multiplicative or additive. All non-destructive; the original stays clean.

### Average family

| Mode | Formula | Use for |
|---|---|---|
| Average | `(a + s)/2` | Simple 2-image mean (fixed opacity) |
| Geometric Mean | `√(a·s)` | Sits between Multiply and Average; preserves zeros |

### Luminance-aware modes

| Mode | Behavior | Use for |
|---|---|---|
| Luminosity | Keep base's color, use source's luminance | LRGB combination: swap in a sharper L |
| Color | Keep base's luminance, use source's color | Chromatic overlays: paint color onto a mono master |
| Sigmoid | Luma-weighted blend; `w = 1/(1+exp(-k(Y-c)))` | Blend only where base is bright (bright-area overlays) |

The **Luminosity** mode uses the full `luminancerecombine` pipeline (same as SASpro's Luminance Recombine tool) so highlight soft-knee and other refinements are available. The **Color** mode is its inverse: it rescales the source channels by the ratio of base luma to source luma, preserving the base's brightness distribution while replacing its hue and saturation.

**Sigmoid** is unique: the blend weight is a logistic function of the *base's* luminance, with user-controlled center and strength. At center = 0.5, strength = 10 (defaults), dark base pixels keep mostly the base, bright base pixels transition smoothly to the source. Great for pasting bright stars from a short-exposure frame onto a long-exposure stack — the sharp stars replace the bloated ones only where the base is bright.

## 7. Transforms

Select a layer and click **Transform…** in the layer card (or right-click the row → Transform…). The preview window opens with a box around the layer, handles on its corners and edges, and a round handle above its top edge. The composite updates as you drag.

- **Move** — drag inside the box. Hold Shift to move straight across or straight down. The arrow keys nudge it 1 px (Shift: 10 px, Ctrl: 0.1 px).
- **Scale** — drag a corner handle: the layer keeps its proportions and the opposite corner stays put. Shift scales width and height freely; Alt scales from the centre. Edge handles stretch one direction only.
- **Rotate** — drag the round handle, or drag from just outside a corner (the pointer turns into a curved arrow). The layer turns about its centre; Shift turns it in 15° steps.
- **Pan and zoom** — the mouse wheel zooms; Space+drag or the middle button pans; **Fit** shows the whole image and the whole layer box.

The bar above the preview shows the numbers while you drag, and you can type them too: **X** / **Y** (pixels; negative moves left/up), **Rotate** (degrees, clockwise), and **Scale** for width and height (%), kept together while the link button is on.

**Difference view** draws the layer in Difference mode while you transform it, at full strength and without its mask. Wherever it matches the image below it turns black, which makes lining up stars or a galaxy much easier. It only changes the preview; the layer keeps its own blend mode.

**Done** (or Enter) keeps the transform; clicking another layer, the card's **Finish** button, or closing the preview keeps it too. **Cancel** (or Esc) puts back what the layer had when you clicked Transform…. **Reset** removes the transform altogether.

While you drag, the preview renders at reduced size, about 30 times a second; it sharpens when you pause and renders at full resolution when you let go. Layers are resampled bilinearly, so shifts of a fraction of a pixel count and rotated stars stay round.

The transform applies to both the layer pixels *and* the layer's mask (if any), so a rotated galaxy stays masked correctly. The identity transform (no translation, no rotation, scale = 1,1) is detected automatically and skipped entirely — no warp pass runs when the transform is a no-op, which is the common case for most layers and keeps composites fast.

## 8. Fast preview vs full-resolution composite

WIMI composites run in two tiers (both debounced to coalesce rapid changes):

- **Fast preview** — 80 ms after your last change, SASpro runs a *downsampled* composite on the GUI thread at the current preview-window pixel size (plus some padding, minimum 512 px on the longest side). This appears almost instantly even for 64-megapixel inputs. The preview label shows "Fast composite ready — rendering full resolution…".
- **Full-resolution composite** — 350 ms after your last change, SASpro kicks off the same composite at native resolution on a background worker thread. When it finishes, the full-res result replaces the fast preview seamlessly. The label shows "Composite ready — N px".

Both tiers coalesce: dragging an opacity slider across its full range in half a second produces exactly one fast render per 80-ms window and one full-res render per 350-ms window — not one per slider tick. A generation counter on the worker queue silently discards any stale full-res result that lands after you've moved on.

While you drag transform parameters or adjust levels, you're interacting with the fast preview. When your mouse stops, the full-res catches up. If you push a long-running tool on a source view (say a 30-second deconvolution), the preview auto-refreshes once the tool completes — the dock listens to each source document's `changed` signal.

## 9. Merging

### Merge → Push to View

Flattens the full-resolution composite and replaces the current view's image as a standard SASpro undoable edit (step name: "Layers Merge"). The layer stack is cleared from the view. If you don't like the result, Ctrl+Z gets your original back.

### Merge → New Document

Flattens the composite into a brand-new document. The source view is left completely untouched and its layer stack remains active. The new document's title appends "\_merged" to the source view's title. Useful when you want to keep iterating on the layers while also saving a snapshot of the current state.

### Merge Selected → Single Layer

Select two or more layer rows (Ctrl+click or Shift+click), then click the Merge Selected button in the action bar (or right-click → Merge Selected → Single Layer). SASpro composites just those layers against whatever's below them, bakes the result as a new raster `ImageLayer` (no source document, just pixels), and replaces the selected range with that one baked layer. Layers above and below the selection are preserved exactly. Useful for consolidating a sub-stack you've finished tweaking so later changes to other layers don't trigger expensive recomposites of the frozen sub-group.

## 10. Clear All Layers

Removes every layer from the current view's stack (it asks first when there's more than one). The base view returns to its untouched pixels. Doesn't delete any source documents — you can drop them back in to rebuild.

## 11. Workflow recipes

> **LRGB combine with sharper L.** Load L and RGB images as separate views. In Layers Dock, select the RGB view. Drag the L view in as a layer. Set its blend mode to **Luminosity** and opacity to 1.0. The preview shows the RGB color on L's structure. Push to View to commit, or Merge → New Document to keep both.

> **Starless + star layer compositing.** Load a starless version and the original. Drag starless onto the original as a layer. Set mode to **Screen** at 100% to re-add stars from the original (or **Pin Light** for selective replacement). Push to View.

> **HII overlay without blowouts.** Load your SHO mix. Drag an Hα-only layer on top. Set mode to **Relativistic Addition** at full opacity. The brightest Hα cores never clip; they asymptote to pure white. Add a luminance mask from Hα to restrict the overlay to actual signal. Transform the Hα slightly if registration is off (the mask will follow automatically).

> **Extract and remove a gradient.** Drop your light-pollution–contaminated image onto itself. On the top copy, run Convolution with a large Gaussian (σ ≈ 200 px). Set the top layer to **Grain Extract**. The preview now shows the gradient alone as a mid-gray map. Merge → New Document to save the gradient model. Switch back to the original, drop that gradient model in as a layer, set it to **Subtract**, and push.

> **Multi-session stacks that don't blow highlights.** One view per night. Pick the deepest as the base. Drop each other session on top as a Relativistic Addition layer at 1/N opacity (N = total sessions). The composite looks like a mean-stacked frame but preserves hard-earned dynamic range in nebula cores. Merge → New Document for the final.

> **Localized tweak without touching the main image.** Drop your working image onto itself as a layer. Set the top layer's levels to brighten (midtones down to 0.4). Drop a mask view (a painted region) onto the layer. Only the masked region brightens; the rest of the base shines through. Transform the whole layer if the mask needs rotating; both move together.

> **Transform-only workflow for registration.** Drop a reference frame as a layer, select it and click Transform…. Turn on **Difference view**, then drag, rotate and nudge (arrow keys, Ctrl+arrow for 0.1 px) until the stars go black. Click Done, then set the layer's real blend mode. Use the mask of your main galaxy to see only its registration, not the field.

> **Freeze a sub-stack to speed up iteration.** You've got 8 layers, the bottom 5 are done. Select the bottom 5, click Merge Selected → Single Layer. Now there are 4 layers total (the top 3 originals plus the one baked raster), and composite recomputes are much faster. Later edits on the top 3 don't re-blend the 5 baked ones each pass.

## 12. Credits

> Written by Franklin Marek as part of [SetiAstro Suite](https://setiastro.com).<br><br> **Blend modes.** Standard formulas follow the W3C Compositing & Blending Level 1 specification and the PhotoShop blend-mode conventions as documented across the color-math literature. The Soft Light formula uses the W3C simple form. Relativistic Addition is adapted from the velocity-composition rule in special relativity. Luminosity mode delegates to the SASpro Luminance Recombine pipeline (Rec. 709 luma with highlight soft-knee support).<br><br> **Midtones transfer function.** PixInsight-equivalent MTF: `M(x; m) = ((m-1)x) / ((2m-1)x - m)` with the boundary cases `M(0) = 0`, `M(m) = 0.5`, `M(1) = 1`.<br><br> **Compositing engine.** Pure NumPy with optional **OpenCV** fast paths for resize (`cv2.resize` INTER\_NEAREST) and affine warping (`cv2.warpAffine`). Falls back to NumPy mgrid/indexing when OpenCV isn't available. Transform math built from standard 3×3 affine composition.<br><br> **UI.** PyQt6 — QDockWidget host, QListWidget with a painted row per layer (eye, thumbnails, name, summary) and one settings card for the selected layer, QDialog preview window with custom QPainter canvas for the split view and zoom/pan. Background composite worker is a plain QObject on a QThread with a generation counter to discard stale results. The transform is drawn and dragged on the preview canvas (QPainter), with a throttled preview-size composite while dragging.<br><br> **Drag & drop.** MIME types `MIME_VIEWSTATE` (adds a layer from a view) and `MIME_MASK` (assigns a view as a mask on the hovered layer) are defined in `setiastro.saspro.dnd_mime` and shared with the SASpro view manager so any subwindow drag source works.

## Technical details

### 13.1. The midtones transfer function

SASpro uses the PixInsight MTF for all levels adjustments (base and per-layer):

```math
M(x; m) = \frac{(m - 1) \cdot x}{(2m - 1) \cdot x - m}
```

with boundary conditions enforced explicitly: `M(0) = 0`, `M(m) = 0.5`, `M(1) = 1`. Valid for midtone m in (0, 1); SASpro clamps to \[1e-6, 1 - 1e-6\] to avoid the singularity at m = 0.5 where the denominator would vanish for x = m. Vectorized across all channels in one pass.

### 13.2. The full levels pipeline

Per channel, in float32 \[0, 1\]:

```math
t = \mathrm{clip}((x - b_p) / (w_p - b_p),\; 0,\; 1)
```

```math
\mathrm{Levels}(x) = M(t;\, m),\quad t = \frac{x - b_p}{w_p - b_p}
```

Black point is subtracted first, white point normalizes the result to \[0, 1\] with clipping, then the midtones curve applies. If the user sets wp ≤ bp (an impossibility that would blow up the normalization), SASpro silently widens wp to bp + 1e-8 so the pipeline never crashes.

### 13.3. Luminance (Rec. 709)

All luminance-aware operations (Lighter Color, Darker Color, Sigmoid, Luminosity, Color, mask luminance extraction) use Rec. 709 primaries:

```math
Y = 0.2126\,R + 0.7152\,G + 0.0722\,B
```

Clamped to \[0, 1\] after weighting. Chosen because it matches the sRGB gamut primaries most users' calibrated monitors are displaying, so the perceived luma matches what you see on screen.

### 13.4. The 30 blend-mode formulas

Each mode operates per-channel on base `a` and source `s`, both in \[0, 1\]. The exact implementations:

```math
\mathrm{Multiply}: a \cdot s
```

```math
\mathrm{Screen}: 1 - (1 - a)(1 - s)
```

```math
\mathrm{Overlay}: a \leq 0.5 \Rightarrow 2as,\quad a > 0.5 \Rightarrow 1 - 2(1-a)(1-s)
```

```math
\mathrm{Soft\ Light}: (1 - 2s) \cdot a^2 + 2 \cdot s \cdot a
```

```math
\mathrm{Hard\ Light}: s \leq 0.5 \Rightarrow 2as,\quad s > 0.5 \Rightarrow 1 - 2(1-a)(1-s)
```

```math
\mathrm{Color\ Dodge}: \mathrm{clip}(a / (1 - s),\; 0,\; 1)
```

```math
\mathrm{Color\ Burn}: 1 - (1 - a) / s
```

```math
\mathrm{Pin\ Light}: s > 0.5 \Rightarrow \max(a,\, 2s - 1),\quad s \leq 0.5 \Rightarrow \min(a,\, 2s)
```

```math
\mathrm{Relativistic}: (a + s) / (1 + a \cdot s)
```

```math
\mathrm{Grain\ Extract}: a - s + 0.5
```

```math
\mathrm{Grain\ Merge}: a + s - 0.5
```

```math
\mathrm{Negation}: 1 - |1 - a - s|
```

```math
\mathrm{Difference}: |a - s|
```

```math
\mathrm{Exclusion}: a + s - 2as
```

```math
\mathrm{Geometric\ Mean}: \sqrt{a \cdot s}
```

```math
\mathrm{Divide}: a / \max(s,\, \varepsilon)
```

```math
\mathrm{Subtract}: \mathrm{clip}(a - s,\; 0,\; 1)
```

```math
\mathrm{Lighter\ Color}: Y_s \geq Y_a \Rightarrow s,\; \mathrm{else}\; a
```

All division operations use `ε = 1e-6` in the denominator to guard against division by zero. All results are clipped to \[0, 1\] where the formula could otherwise overshoot (Color Dodge/Burn, Add, Linear Burn, Linear Light, Vivid Light, Divide). Difference and Subtract naturally stay in range; Multiply, Screen, Soft Light, and Relativistic Addition are provably bounded in \[0, 1\] for inputs in \[0, 1\] and don't need explicit clipping.

### 13.5. Sigmoid blend

Unique among the modes because the blend weight depends on the *base's* luminance:

```math
w(Y) = 1 / (1 + \exp(-k \cdot (Y - c)))
```

```math
\mathrm{Sigmoid}: (1 - w) \cdot a + w \cdot s
```

Y is the Rec. 709 luminance of the base, c is the center (default 0.5), k is the strength (default 10). At the default, dark base pixels (Y &lt; 0.3) stay essentially 100% base; bright base pixels (Y > 0.7) transition to essentially 100% source. The strength parameter controls how sharp the transition band is — small k gives a wide ramp, large k gives a nearly-binary mask.

### 13.6. Luminosity and Color (chrominance swap)

Luminosity delegates to the full SASpro `luminancerecombine` pipeline (compute Y\_src with Rec. 709, then `recombine_luminance_linear_scale` keeps the base's chrominance). Color is the mirror operation implemented inline:

```math
\mathrm{Color}: s \cdot (Y_a / Y_s)
```

This rescales every source channel by the ratio of base luma to source luma, which preserves the base's brightness distribution while replacing its hue and saturation with the source's.

### 13.7. Alpha composition with mask

After the blend mode produces a candidate pixel, SASpro combines it with the base using layer opacity (and mask if present):

```math
\alpha_{\mathrm{map}} = \mathrm{clip}(\mathrm{opacity} \cdot M,\; 0,\; 1)
```

```math
\mathrm{out} = (1 - \alpha_{\mathrm{map}}) \cdot \mathrm{base} + \alpha_{\mathrm{map}} \cdot \mathrm{blended}
```

With no mask, M = 1 everywhere and alpha\_map degenerates to the scalar opacity. When Invert is on, M becomes 1 − M before the opacity multiplication.

### 13.8. Affine transform math

The 3×3 affine matrix is built from the user's parameters as a composition of translate, pivot-translate, rotate, scale, and inverse-pivot-translate:

```math
M = T_t \cdot T_p \cdot R \cdot S \cdot T_{-p}
```

where T\_t is translation by (t\_x, t\_y), T\_p is translation by the pivot (default = image center), R is a 2D rotation by θ, S is diagonal scale with s\_x and s\_y, and T\_{-p} is translation by the negative pivot. The composition reads right-to-left: translate to origin, scale, rotate, translate back to the pivot, then apply the user's translation.

For sampling, we invert and apply dest → source:

```math
(x_s, y_s)^T = M^{-1} \cdot (x_d, y_d, 1)^T
```

Bilinear interpolation fills the destination grid (OpenCV's `cv2.warpAffine` with `INTER_LINEAR`); bilinear can't overshoot, so results stay in \[0, 1\]. Without OpenCV, SASpro falls back to a vectorized NumPy nearest-neighbour implementation with explicit valid-region masking. Singular matrices (e.g. s\_x = 0) are caught and return the fill color.

### 13.9. The two-tier preview architecture

Two debounced timers drive the preview:

- **Fast preview timer** (80 ms) — fires on the GUI thread, runs `composite_stack` with `max_dim` set to the preview canvas longest side (minimum 512 px). The whole composite runs at preview resolution.
- **Full-res composite timer** (350 ms) — spins up a `QThread` + `_CompositeWorker` that runs the composite at native base resolution. On completion, the worker emits a `done(generation, result)` signal.

A **generation counter** on `LayersDock` increments every time the composite is scheduled. When a worker emits its result, SASpro compares the emitted generation to the current one — if it's older, the result is silently discarded. This cleanly handles the case where you drag an opacity slider rapidly: workers for intermediate values still finish (they can't be interrupted mid-render) but their results don't flicker on-screen because they're stale by the time they arrive.

### 13.10. Preview downscale and transform scaling

The preview downscale is a straightforward ratio against the longest edge:

```math
s = \mathrm{max\_dim} / \max(H,\, W)
```

Transform parameters that are specified in *pixels* (translate, pivot) are scaled by this factor so geometry stays correct:

```math
(t_x',\, t_y') = s \cdot (t_x,\, t_y)
```

Rotation and scale factors don't need adjustment — they're angles and ratios. The transform is applied to the already-resized layer canvas, not the full-res one, so a translate-200-rotate-15 transform at full-res becomes translate-50-rotate-15 at 4× downscale, producing a geometrically identical preview at ¼ the cost.

### 13.11. Identity-transform skip

Most layers have no transform active most of the time. The composite engine checks each layer's transform against a small tolerance (1e-6 on each parameter) and if everything is identity, skips the warp step entirely. This is a significant optimization: a 10-layer stack with no transforms runs \~10× faster than one with transforms on every layer, because warps on full-res 4K+ images dominate composite time.

### 13.12. Base image cache

Converting the raw base image (which can be mono, uint8, uint16, float, 1-channel, 3-channel) to the composite engine's canonical form (float32, 3-channel, \[0, 1\]) is non-trivial. The dock caches this conversion keyed by `id(base_doc.image)` — Python's object identity — and only rebuilds when the base document actually produces a different array object (which happens when the base is edited through SASpro's normal pipeline). Base levels adjustments apply *on top of* the cached conversion, so moving the base black-point slider doesn't re-convert the whole image.

### 13.13. Event-driven auto-refresh

While the preview window is open, the dock listens to two signals on the current view:

- `document.changed` — fires when the base document's pixels change (someone pushed an edit).
- `layer_sources_changed` — fires when any source document assigned to a layer (or its mask) changes.

Either signal triggers `_force_refresh_preview`, which drops the cached before-image identity (so the cached conversion rebuilds) and schedules a new composite via the standard debounced timers. This means: run Curves on a view you're using as a layer, and the composite in the preview updates on its own. Switch to a different base view and the dock rewires its watchers automatically.

### 13.14. Memory discipline during preview

Three design choices keep the layer stack cheap at preview time:

- The preview downscale happens on the *raw* array before float/3-channel conversion, so an 8K mono uint16 base becomes a 1K mono uint16 before ballooning to float32×3.
- Each layer is similarly downscaled from its raw array first, then promoted. No layer ever allocates a full-res float32×3 copy during fast preview.
- Transformed layers are warped at preview resolution; the warp destination is only as big as the preview canvas, not the native image. Masks follow the same path.

Full-resolution composites, triggered by the 350 ms timer, do run at native resolution — but on a worker thread, in the background, where even a multi-second render doesn't block the UI.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
