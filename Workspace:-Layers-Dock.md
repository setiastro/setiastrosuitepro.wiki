> **Non-destructive layer compositing over any open view.** Stack other views on top of your base image as layers, each with its own blend mode (31 to pick from), opacity, mask, transform, and per-layer levels — the base view is never touched until you explicitly merge. A floating preview window with a draggable before/after split shows the composite in real time, rendered in two tiers: an instant downsampled fast preview on the GUI thread, then a full-resolution render on a background worker. Add an open view as a layer from the Add Layer menu, or drag its tab onto the list. Shift+drag a view onto a layer to use it as that layer's mask. When you're happy, merge the stack back to the view, into a new document, or just the selected layers into one baked raster.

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

31 modes: Normal, then six families. Hover a mode in the **Blend** list for its equation, or click **ƒx** beside the list to open this page at the mode that is selected.

In every equation, **a** is the image below this layer (the base with every visible layer under this one already applied) and **s** is this layer, after its levels and transform. Both are taken per channel, in float32 from 0 to 1; a mono layer is copied into R, G and B first. *Y* is Rec. 709 luminance (§13.3), so *Y*<sub>a</sub> and *Y*<sub>s</sub> are the luminances of a and s, ε = 10<sup>−6</sup>, and clip clamps to \[0, 1\]. The equation gives the blended pixel *B*(a, s); opacity and the mask then mix it with a:

```math
\mathrm{out} = (1-\alpha)\,a + \alpha\,B(a,\ s),\quad \alpha = \mathrm{opacity}\cdot M
```

where M is the mask (1 where there is none; 1 − M when **Invert** is on). §13.4 lists which modes clip and why the others never leave \[0, 1\].

### Normal

| Mode | Equation | What it does |
|---|---|---|
| Normal | $`s`$ | The layer covers what is below. Opacity and the mask set how much of it shows. |

### Darken family

| Mode | Equation | What it does |
|---|---|---|
| Multiply | $`a\,s`$ | Darkens. White in the layer changes nothing; black makes black. For darkening layers and applying a star mask. |
| Darken | $`\min(a,\ s)`$ | Keeps the darker of the two, channel by channel. |
| Darker Color | $`s`$ where $`Y_s \leq Y_a`$, otherwise $`a`$ | Keeps the whole pixel (all three channels) with the lower luminance, so colors are never mixed. |
| Color Burn | $`\mathrm{clip}\left(1 - \dfrac{1-a}{\max(s,\ \varepsilon)}\right)`$ | Darkens and adds contrast: the darker the layer, the harder it burns the image below. Deepens shadows; clips to black quickly. |
| Linear Burn | $`\mathrm{clip}(a + s - 1)`$ | Darkens more than Multiply: adds the two and subtracts 1. White in the layer changes nothing; anything below 0 clips to black. |

### Lighten family

| Mode | Equation | What it does |
|---|---|---|
| Screen | $`1 - (1-a)(1-s)`$ | Brightens. Black in the layer changes nothing; white makes white. Never clips. The usual way to put a stars-only layer back on a starless image. |
| Star Screen | $`1 - (1-a)(1-M(s))`$<br>$`M(x) = \dfrac{(m-1)\,x}{(2m-1)\,x - m},\quad m = 1 - b`$ | Screen for putting stars back, with a **Star brightness** slider (b) in place of opacity. It works like the midtones slider reversed: 0.5 is plain Screen, right brightens the stars (as moving midtones left does), left dims them. Black in the layer stays black and white stays white, so the background is not lifted and clipped cores stay white, which lowering the opacity can't do. The slider shows under Blend when this mode is picked. |
| Lighten | $`\max(a,\ s)`$ | Keeps the brighter of the two, channel by channel. |
| Lighter Color | $`s`$ where $`Y_s \geq Y_a`$, otherwise $`a`$ | Keeps the whole pixel (all three channels) with the higher luminance, so colors are never mixed. |
| Color Dodge | $`\mathrm{clip}\left(\dfrac{a}{\max(1-s,\ \varepsilon)}\right)`$ | Brightens strongly: the brighter the layer, the more it lifts the image below. Clips to white quickly; for boosting highlights. |
| Add | $`\mathrm{clip}(a + s)`$ | Adds the two. Anything over 1 clips to white; Relativistic Addition avoids that. |
| Relativistic Addition | $`\dfrac{a+s}{1+a\,s}`$ | Adds the two without clipping: the sum approaches 1 but never goes past it. For adding Hα or other signal on top without blowing out the cores. |

> **Relativistic Addition** is the non-clipping alternative to Add. It is the velocity-addition rule of special relativity: two speeds under *c* compose to another speed under *c*, and here two intensities under 1 compose to another intensity under 1. Where either input is small it behaves like Add (a + s); as both grow the denominator holds the sum back, so you can stack several Relativistic Addition layers at full opacity and the brightest regions approach 1 instead of clipping to it. Good for working Hα into an SHO image without posterizing the brightest cores.

### Contrast family

| Mode | Equation | What it does |
|---|---|---|
| Overlay | $`2as`$ where $`a \leq 0.5`$, otherwise $`1 - 2(1-a)(1-s)`$ | Adds contrast, steered by the image below: its dark half is multiplied and its bright half screened. A mid-gray layer changes nothing. |
| Soft Light | $`(1-2s)\,a^2 + 2s\,a`$ | A gentler Overlay: layer values above 0.5 brighten, below 0.5 darken, and 0.5 changes nothing. For texture and contrast layers. |
| Hard Light | $`2as`$ where $`s \leq 0.5`$, otherwise $`1 - 2(1-a)(1-s)`$ | Overlay steered by the layer instead of the image below: the layer's dark half multiplies, its bright half screens. A mid-gray layer changes nothing. |
| Vivid Light | $`\mathrm{clip}\left(1 - \dfrac{1-a}{\max(2s,\ \varepsilon)}\right)`$ where $`s \leq 0.5`$, otherwise $`\mathrm{clip}\left(\dfrac{a}{\max(2(1-s),\ \varepsilon)}\right)`$ | Color Burn for the layer's dark half, Color Dodge for its bright half: a strong contrast boost. A mid-gray layer changes nothing; clips quickly at both ends. |
| Linear Light | $`\mathrm{clip}(a + 2s - 1)`$ | Adds twice the layer's distance from mid-gray: layer values above 0.5 brighten, below 0.5 darken, and 0.5 changes nothing. Strong; clips at both ends. |
| Pin Light | $`\min(a,\ 2s)`$ where $`s \leq 0.5`$, otherwise $`\max(a,\ 2s-1)`$ | Dark parts of the layer replace brighter pixels below, bright parts replace darker ones, and mid-gray changes nothing. For selective shadow or highlight replacement. |

### Difference family (ideal for gradient modeling)

| Mode | Equation | What it does |
|---|---|---|
| Difference | $`\vert a - s \vert`$ | How far apart the two are; where they match it is black. For checking alignment and revealing gradients. |
| Difference (Squared) | $`(a - s)^2`$ | Like Difference, but small differences sink toward black and large ones stand out. |
| Exclusion | $`a + s - 2as`$ | A softer, lower-contrast Difference. A black layer changes nothing; a white layer inverts the image below. |
| Negation | $`1 - \vert 1 - a - s \vert`$ | White where the two add up to 1, darker the further their sum is from 1. A black layer changes nothing. |
| Subtract | $`\mathrm{clip}(a - s)`$ | Subtracts the layer from the image below; anything below 0 clips to black. For removing an additive gradient or pedestal. |
| Divide | $`\mathrm{clip}\left(\dfrac{a}{\max(s,\ \varepsilon)}\right)`$ | Divides by the layer; anything over 1 clips to white. For flat-fielding and correcting uneven illumination. |
| Grain Extract | $`\mathrm{clip}(a - s + 0.5)`$ | The difference, centered on mid-gray: shows what the layer takes away. For pulling a gradient out as a map to inspect. |
| Grain Merge | $`\mathrm{clip}(a + s - 0.5)`$ | Adds the layer around mid-gray, which undoes Grain Extract. For putting an extracted layer back. |

> **The gradient-modeling workflow.** Drop your image onto itself as a layer, run a strong blur on the top copy (Convolution tool), set the top layer to **Grain Extract**. The preview now shows your gradient alone, centered at mid-gray — bright where the original was brighter than the blurred version, dark where darker. Save that as a document and you have a quantitative gradient model. Combine with **Divide** (as a classical flat-field pass) or **Subtract** (for additive gradients) depending on whether your contamination is multiplicative or additive. All non-destructive; the original stays clean.

### Average family

| Mode | Equation | What it does |
|---|---|---|
| Average | $`\dfrac{a+s}{2}`$ | The mean of the two. At 100 % opacity it is the same as Normal at 50 %. |
| Geometric Mean | $`\sqrt{a\,s}`$ | The square root of the product: between Multiply and Average, and black wherever either is black. |

### Luminance-aware modes

| Mode | Equation | What it does |
|---|---|---|
| Luminosity | $`\mathrm{clip}\left(\dfrac{(a+p)(Y_s+p)}{Y_a+p} - p\right),\ \ p = 0.05`$ | Keeps the color below and takes this layer's luminance: every channel of a, lifted by p, is scaled by the same factor, so the pixel's luminance becomes the layer's. For LRGB: put a sharper L on a color image. |
| Color | $`\mathrm{clip}\left(s\,\dfrac{Y_a}{\max(Y_s,\ \varepsilon)}\right)`$ | Keeps the luminance below and takes this layer's color: the layer is scaled to the luminance of the image below. For coloring a mono image. |
| Sigmoid | $`(1-w)\,a + w\,s,\ \ w = \dfrac{1}{1+e^{-k\,(Y_a-c)}}`$ | Blends by the brightness below: dark parts keep the image below, bright parts take the layer, with a smooth S-shaped switch at Center (c); Strength (k) sets how sharp the switch is. For putting short-exposure star cores over bloated ones. |

**Luminosity** is SASpro's Luminance Recombine (the same code as the Luminance Recombine tool, Rec. 709 weights): both images are lifted by a 5 % pedestal before the ratio is taken and the lift is removed after, which keeps the hue of near-black pixels from swinging (§13.6). **Color** is its mirror: it scales the layer's channels by the ratio of the luminance below to the layer's own, so the brightness below stays and its hue and saturation are replaced.

**Sigmoid** is the only mode whose weight comes from the image below rather than from the layer. At the defaults (Center 0.5, Strength 10) the layer's share is 5 % where the image below has luminance 0.2, 50 % at 0.5 and 95 % at 0.8 (§13.5). Great for pasting bright stars from a short-exposure frame onto a long-exposure stack: the sharp stars replace the bloated ones only where the image below is bright.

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

Layer composites run in two tiers (both debounced to coalesce rapid changes):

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

> **Starless + star layer compositing.** Load the starless image and the stars-only image from star removal. Select the starless view and drag the stars-only view in as a layer. Set its mode to **Star Screen** at 100% to put the stars back (**Add** if they were extracted in additive mode) and use **Star brightness** to make them brighter or dimmer; lowering the opacity instead fades the cores grey. Push to View.

> **HII overlay without blowouts.** Load your SHO mix. Drag an Hα-only layer on top. Set mode to **Relativistic Addition** at full opacity. The brightest Hα cores never clip; they asymptote to pure white. Add a luminance mask from Hα to restrict the overlay to actual signal. Transform the Hα slightly if registration is off (the mask will follow automatically).

> **Extract and remove a gradient.** Drop your light-pollution–contaminated image onto itself. On the top copy, run Convolution with a large Gaussian (σ ≈ 200 px). Set the top layer to **Grain Extract**. The preview now shows the gradient alone as a mid-gray map. Merge → New Document to save the gradient model. Switch back to the original, drop that gradient model in as a layer, set it to **Subtract**, and push.

> **Multi-session stacks that don't blow highlights.** One view per night. Pick the deepest as the base. Drop each other session on top as a Relativistic Addition layer at 1/N opacity (N = total sessions). The composite looks like a mean-stacked frame but preserves hard-earned dynamic range in nebula cores. Merge → New Document for the final.

> **Localized tweak without touching the main image.** Drop your working image onto itself as a layer. Set the top layer's levels to brighten (midtones down to 0.4). Drop a mask view (a painted region) onto the layer. Only the masked region brightens; the rest of the base shines through. Transform the whole layer if the mask needs rotating; both move together.

> **Transform-only workflow for registration.** Drop a reference frame as a layer, select it and click Transform…. Turn on **Difference view**, then drag, rotate and nudge (arrow keys, Ctrl+arrow for 0.1 px) until the stars go black. Click Done, then set the layer's real blend mode. Use the mask of your main galaxy to see only its registration, not the field.

> **Freeze a sub-stack to speed up iteration.** You've got 8 layers, the bottom 5 are done. Select the bottom 5, click Merge Selected → Single Layer. Now there are 4 layers total (the top 3 originals plus the one baked raster), and composite recomputes are much faster. Later edits on the top 3 don't re-blend the 5 baked ones each pass.

## 12. Credits

> Written by Franklin Marek as part of [SetiAstro Suite](https://setiastro.com).<br><br> **Blend modes.** Standard formulas follow the W3C Compositing & Blending Level 1 specification and the Photoshop blend-mode conventions as documented across the color-math literature. Soft Light uses Pegtop's formula, which equals the W3C and Photoshop Soft Light for s ≤ 0.5 and stays smooth above it without their square root. Relativistic Addition is adapted from the velocity-composition rule in special relativity. Luminosity delegates to SASpro's Luminance Recombine (Rec. 709 luminance with a 5 % pedestal).<br><br> **Midtones transfer function.** PixInsight-equivalent MTF: `M(x; m) = ((m-1)x) / ((2m-1)x - m)` with the boundary cases `M(0) = 0`, `M(m) = 0.5`, `M(1) = 1`.<br><br> **Compositing engine.** Pure NumPy with optional **OpenCV** fast paths for resize (`cv2.resize` INTER\_NEAREST) and affine warping (`cv2.warpAffine`). Falls back to NumPy mgrid/indexing when OpenCV isn't available. Transform math built from standard 3×3 affine composition.<br><br> **UI.** PyQt6 — QDockWidget host, QListWidget with a painted row per layer (eye, thumbnails, name, summary) and one settings card for the selected layer, QDialog preview window with custom QPainter canvas for the split view and zoom/pan. Background composite worker is a plain QObject on a QThread with a generation counter to discard stale results. The transform is drawn and dragged on the preview canvas (QPainter), with a throttled preview-size composite while dragging.<br><br> **Drag & drop.** MIME types `MIME_VIEWSTATE` (adds a layer from a view) and `MIME_MASK` (assigns a view as a mask on the hovered layer) are defined in `setiastro.saspro.dnd_mime` and shared with the SASpro view manager so any subwindow drag source works.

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

### 13.4. Range, clipping and division guards

§6 gives the equation of every mode exactly as the code computes it. Every input is clamped to \[0, 1\] on the way in (integer images are divided by their maximum), so a and s are always in \[0, 1\], and these notes follow from that:

- **Clipped** — Color Burn, Linear Burn, Color Dodge, Add, Vivid Light, Linear Light, Subtract, Divide, Grain Extract, Grain Merge, Luminosity and Color can leave \[0, 1\], so their result is clamped.
- **In range by construction** — Normal, Multiply, Screen, Star Screen, Overlay, Hard Light, Pin Light, Lighten, Darken, Lighter Color, Darker Color, Difference, Difference (Squared), Exclusion, Negation, Average, Geometric Mean, Relativistic Addition and Sigmoid (a weighted mean of a and s) cannot leave \[0, 1\]. Soft Light can't either:

```math
(1-2s)\,a^2 + 2s\,a = a^2 + 2s\,(a - a^2) \in [\,a^2,\ 2a - a^2\,] \subseteq [0,\ 1]
```

- **Division guards** — Color Dodge, Color Burn, Vivid Light, Divide and Color put ε = 10<sup>−6</sup> under their divisions, as written in §6. A white layer pixel in Color Dodge or Vivid Light, or a black one in Color Burn, Vivid Light or Divide, therefore drives the result to the clip instead of to infinity: white for Dodge, Divide and Vivid Light's bright end, black for Burn and Vivid Light's dark end. The exception is where a is already at the other end (0 for white results, 1 for black ones), which stays put. Relativistic Addition's denominator is never below 1, so it needs no guard.
- **Precision** — the whole composite is computed in float32.

### 13.5. Sigmoid blend

The blend weight depends on the luminance of the image *below*, not on the layer:

```math
w = \dfrac{1}{1 + e^{-k\,(Y_a - c)}}
```

```math
B(a,\ s) = (1 - w)\,a + w\,s
```

*Y*<sub>a</sub> is the Rec. 709 luminance of the image below, c is **Center** (default 0.5) and k is **Strength** (default 10). The same w applies to all three channels. At the defaults w is 0.05 at *Y*<sub>a</sub> = 0.2, 0.5 at *Y*<sub>a</sub> = 0.5 and 0.95 at *Y*<sub>a</sub> = 0.8. Strength sets the width of the switch: w goes from 0.12 to 0.88 over a luminance span of 4/k, so k = 2 gives a gentle ramp across the whole range and k = 50 a near-binary switch at c.

### 13.6. Luminosity and Color (chrominance swap)

Luminosity is Luminance Recombine (`recombine_luminance_linear_scale`, Rec. 709 weights, highlight soft-knee off). Both images are lifted by a pedestal p = 0.05 and rescaled, x → (x + p)/(1 + p), the lifted image below is scaled per pixel by the ratio of the lifted luminances, and the lift is removed. Written out, with the guard in the denominator:

```math
B_c = \mathrm{clip}\left(\dfrac{(a_c + p)(Y_s + p)}{Y_a + p + (1 + p)\,\varepsilon} - p\right),\quad c \in \{R, G, B\}
```

Apart from ε, the luminance of the result before the clip is exactly *Y*<sub>s</sub> (the Rec. 709 weights sum to 1). Without the pedestal a nearly black pixel would be scaled by a huge ratio, and its noise (whichever channel happens to be a little higher) would become a strongly saturated color; with it, the ratio is taken against at least p, so near-black pixels stay close to neutral. Color is the mirror operation, without a pedestal:

```math
B = \mathrm{clip}\left(s\,\dfrac{Y_a}{\max(Y_s,\ \varepsilon)}\right)
```

This scales every channel of the layer by the ratio of the luminance below to its own, which keeps the brightness of the image below and replaces its hue and saturation with the layer's.

### 13.7. Alpha composition with mask

Layers are applied from the bottom of the list up, so for each layer a is the result of everything under it. After the blend mode produces its pixel B(a, s), SASpro mixes it with a using the layer's opacity (and mask if present):

```math
\alpha_{\mathrm{map}} = \mathrm{clip}(\mathrm{opacity} \cdot M,\; 0,\; 1)
```

```math
\mathrm{out} = (1 - \alpha_{\mathrm{map}}) \cdot a + \alpha_{\mathrm{map}} \cdot B(a,\ s)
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
