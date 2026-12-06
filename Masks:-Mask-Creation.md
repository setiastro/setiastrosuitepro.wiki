Builds a floating-point mask from a combination of hand-drawn shapes and automatic content-driven detectors (range selection, diffuse structure, lightness, chrominance, star mask, hue-channel colour masks). The hand-drawn shapes define a region of interest; the chosen detector runs inside that region to produce the final mask. The result is pushed into SASpro as a new document and, optionally, attached as a mask layer on the source document for subsequent masked tools.

> **Workflow**<br> **Open Mask Creation** on a SASpro document. **Pick a shape mode** (freehand / ellipse / select-all) and draw to define the region of interest; **Undo Shape** (Ctrl+Z) and **Clear Shapes** are available. **Pick a mask type** — Binary uses the shapes directly; Range Selection, Diffuse Structure, Lightness, Chrominance, Star Mask, and the Color masks all run *inside* the shapes. **Toggle Display Stretch** on the canvas if the underlying data is linear and hard to see. **Tune the detector parameters** and watch the floating live preview update. **Edge Blur** softens the final mask edges. **Preview Mask** opens a full-resolution preview with push-as-document; **OK** generates the final mask, pushes it as a new document, and attaches it as a mask layer on the source doc.

> The core idea: **shapes define where, detectors define what**. The final mask is the pixel-wise product of a binary shape mask and a content-driven floating-point mask:
>
> ```math
> M_{\mathrm{final}}(x,y) = M_{\mathrm{shape}}(x,y) \cdot M_{\mathrm{content}}(x,y)
> ```
>
> If no shapes are drawn, the whole frame is used: the shape mask is one everywhere, so a content-driven mask (Range, Star, Colour, etc.) covers the whole image without drawing anything. **Select Entire Image** does the same thing with a visible full-frame shape. Edge Blur is applied once, after the product, as a final Gaussian smoothing stage.

> **Contents**<br> [1. Shape tools](#1-shape-tools)<br> [2. Display stretch and canvas zoom](#2-display-stretch-and-canvas-zoom)<br> [3. Live preview overlay](#3-live-preview-overlay)<br> [4. Binary mask](#4-binary-mask)<br> [5. Range selection](#5-range-selection)<br> [6. Diffuse structure](#6-diffuse-structure)<br> [7. Lightness and chrominance](#7-lightness-and-chrominance)<br> [8. Star mask](#8-star-mask)<br> [9. Color masks](#9-color-masks)<br> [10. Edge blur](#10-edge-blur)<br> [11. Preview and apply](#11-preview-and-apply)<br> [12. Technical details](#12-technical-details)

## 1. Shape tools

The shape toolbar at the top offers three modes:

- **Freehand** — click-drag to trace a polygon. The polygon is finalised on mouse release with a green fill and a 2-pixel green cosmetic pen (the pen stays 2 px wide at every zoom level, so the shape outlines never thin out when you zoom in). Any number of polygons can be drawn and they union together into the shape mask.
- **Ellipse** — click-drag to rubber-band an ellipse, then release to finalise. The finished ellipse becomes an **interactive handle item** with four cardinal resize handles (top, bottom, left, right) and a rotate handle 20 px above the top edge. Drag any resize handle to reshape; drag the rotate handle to spin the ellipse around its centre. Handles are drawn at a fixed screen size (they ignore the view transform) so they stay comfortable to grab at any zoom.
- **Select Entire Image** — drops a polygon shape covering the full frame. Use this when you want a content-driven mask (Range, Star, Colour, etc.) applied to the whole image with no spatial restriction.

Shapes can be moved after they're drawn: click an unselected shape to select it, drag to reposition. The ellipse rotation handle is on top so it stays grabbable even when the ellipse is resized small.

> **Shortcuts**<br> `Ctrl+Z` — Undo the most recently added shape (removes it from the scene and invalidates the shape-mask cache).<br> `+` / `=` — Zoom in on the live-preview panel (when it has focus).<br> `-` — Zoom out on the live-preview panel.<br> `F` — Fit live-preview to window.<br> `Wheel` — Zoom the drawing canvas at the cursor (`Ctrl+Wheel` zooms in bigger steps).<br> `Middle-drag` or `Space`+drag — Pan the drawing canvas. While `Space` is held, the left button pans instead of drawing or moving shapes.<br> `Middle/Right-drag` — Pan the live-preview panel.

**Undo Shape** and **Clear Shapes** both exist as explicit buttons. Undo removes just the last shape and refreshes the live preview; Clear removes every shape and refreshes.

Shapes can be drawn, moved, resized and rotated at any time: the mask always follows them, including after a preview (the shape mask is rebuilt whenever a shape changes).

## 2. Display stretch and canvas zoom

Linear astronomical data is almost black on screen — nebula structure sits in the bottom few percent of the range, and drawing a shape around an invisible target is unpleasant. The **Toggle Display Stretch** button swaps the canvas background to a stretched copy of the image so you can see what you're drawing on.

> **Display stretch does not change mask math.** The stretched image is only used for the on-screen pixmap. The mask generators (Range Selection, Diffuse Structure, Star Mask, Lightness, Chrominance, Colour masks) all run against the *original* floating-point data. A mask built against the stretched view is identical bit-for-bit to one built against the linear view with the same control settings.

The display stretch uses SASpro's `stretch_color_image` with a target median of 0.25 and unlinked channels when the input is RGB; for mono input, it uses a simple scale-to-target-median followed by a square-root curve. The stretch is applied once when the toggle flips on, and the view transform (zoom / centre) is preserved so toggling doesn't make the view jump.

Canvas zoom works three ways: the **Zoom In**, **Zoom Out**, and **Fit to Preview** buttons at the top of the dialog; the mouse wheel over the canvas; and the `+` / `−` / `F` shortcuts in the live-preview panel. To pan the zoomed canvas, drag with the middle mouse button, or hold `Space` and drag with the left button (nothing is drawn while `Space` is held). The canvas uses a cosmetic pen for shape outlines, so lines stay 2 px wide on screen at every zoom level — you don't get hair-thin lines at 800% zoom.

## 3. Live preview overlay

With **Show mask on image** ticked (next to the display-stretch button; on by default, remembered), the drawing canvas itself is tinted red where the current mask selects the image, and the tint updates as you change settings or shapes. Untick it to get the floating **Live Mask Preview** window instead, which shows the same red overlay on a copy of the image.

Every mask type has a live preview: Binary (once shapes are drawn), Range Selection, Diffuse Structure, Lightness, Chrominance, the Color masks, and Star Mask once stars have been detected (**Trial Detect**; changing the threshold clears it until the next detection).

The preview updates on a 120 ms debounce: moving a slider schedules a re-render for 120 ms after the last change, so dragging a slider doesn't fire a hundred renders per second. The preview runs on a downsampled copy of the image (max dimension 1000 px) for speed; the final **Preview Mask** button renders at full resolution.

> The preview deliberately uses the current *display-stretched* image for its background, so what you see in the overlay matches what you see on the canvas. The red overlay itself is composited at 55% alpha against the base, so bright regions of the image still show through enough to tell you where the mask is landing.

The floating window is zoomable and pannable with the same controls as the drawing canvas. With the canvas overlay off it opens when you pick a mask type, and closes for a Star Mask that has no detection yet.

### Invert, typed values

**Invert** (next to Edge Blur) inverts the mask of every type that has no Invert of its own (Range Selection and Diffuse Structure keep theirs). With shapes drawn it inverts inside them; for Binary it selects everything outside them. An inverted Star Mask protects the stars from a tool that should work on everything else.

Edge Blur and the Range Selection sliders have value boxes beside them: type a value, or use the arrows, and the slider follows.

## 4. Binary mask

The simplest mode. The final mask is just the rasterised shape mask — 1.0 inside any drawn polygon or ellipse, 0.0 outside (with no shapes drawn, 1.0 over the whole frame). Edge Blur is still applied if non-zero, giving a feathered binary selection.

Use Binary when you want a clean geometric region (e.g. a rectangle around a galaxy for star removal, a ring around a comet nucleus) with no content-dependent fine-tuning.

## 5. Range selection

Selects pixels by lightness value. Four sliders control the shape of the response curve:

- **Lower** and **Upper** — the lightness band to include. Pixels with lightness between Lower and Upper get a mask value of 1.0.
- **Transition** — the width of the ramp outside the band. Pixels slightly below Lower or slightly above Upper get a mask value that ramps linearly from 0 to 1 over the Transition width. The combined response is a trapezoid: zero below Lower−Transition, rising linearly through Lower, flat at 1 through Upper, falling linearly through Upper+Transition, zero above.
- **Blur** — Gaussian smoothing applied to the trapezoid result (sigma in pixels, 1–200).

Three checkboxes modify the behaviour:

- **Link limits** — locks Upper to track Lower, so you drag one slider and both move. Useful for building a narrow-band selection by sweeping the band position.
- **Screening** — multiplies the mask by the lightness value, so bright pixels get stronger mask values than dim ones even inside the band. The result is a mask that follows the signal: it's weaker where there's less to work with.
- **Lightness** — always on in this build (the component used is always Rec. 601 lightness regardless of this checkbox).
- **Invert** — replace the final mask `m` with `1 − m`, so you select pixels *outside* the chosen band instead of inside.

The sigma slider shows “σ = N px” in real pixels; the preview path scales this down by the preview downsample factor so the smoothing visually matches what the full-resolution mask will look like.

## 6. Diffuse structure

Finds coherent large-scale structure — galaxy halos, nebula emission, dust lanes — using SASpro's `diffuse_structure_mask` detector. Five parameters:

- **Profile** — *Extended structure* protects the detected object uniformly; *Brightness weighted* protects bright cores more strongly than halos, so nearby inter-arm regions can still be processed.
- **Sensitivity** — higher values catch fainter connected structure (0.50–20.0). The default of 1.00 is tuned for typical galaxy and nebula fields; raise for faint extended emission, lower for crisp isolated targets.
- **Feather** — soft-edge sigma as a percentage of the shorter image dimension (0–10 %, step 0.25 %). This controls how smoothly the mask transitions from protected to unprotected.
- **Minimum object area** — drops disconnected components smaller than this percentage of the image (0.01–5 %). This is a discrete keep-or-reject filter, not a gradient, so bumping it one notch may cause small objects to disappear entirely.
- **Envelope fill** — dilates the detected mask into nearby dark structure and fills inward holes, up to this fraction of the image (0–25 %). High values may bridge nearby but separate objects.

Two toggles:

- **Suppress compact stars** — filters out PSF-scale peaks during detection so stars don't inflate the mask. Leave this off if you want stars kept inside the protection, or if the image is already starless.
- **Invert** — protect the background instead of the detected structure (useful for “everything but the galaxy” selections).

The **Quality** dropdown controls the internal processing resolution:

- **Low** — 700 px shortest side (fastest).
- **Medium** — 1400 px shortest side (balanced; default).
- **Ultra** — native resolution (slow, highest fidelity along the mask edge).

The live preview is at most 1000 px wide, so with Ultra selected it is computed at Medium's processing size (2 s instead of a minute per change on a 96 MP frame, and the same picture at that size); Preview Mask and OK use real Ultra.

The **Auto** button runs `suggest_diffuse_structure_settings` on the current image — it analyses the frame and chooses initial values for the five parameters that are usually a reasonable starting point for this image. The returned settings are mapped back onto the slider positions so you can still edit them.

## 7. Lightness and chrominance

Two component-extraction modes. Both use the shape mask as a binary gate and project a component channel through it: pixels outside shapes are 0; pixels inside shapes get the component's value at that pixel.

- **Lightness** — the Rec. 601 weighted sum of RGB (0.2989 R + 0.5870 G + 0.1140 B); on mono input it's just the image itself. Use this when you want a mask that's stronger on bright signal and dimmer on faint signal, with no explicit range gate.
- **Chrominance** — the colour-saturation distance in YCrCb space, normalised to \[0, 1\]: 1 at the 99.99th percentile, so the most strongly coloured 0.01 % of pixels share full strength instead of one hot or saturated pixel setting the scale for the whole mask. Grey / neutral pixels get a mask value near 0. Useful for selecting coloured features (star cores, nebula emission) without caring about their brightness.

Chrominance requires RGB input; it falls back to zero on mono. Both modes apply Edge Blur if non-zero.

## 8. Star mask

Detects stars with SEP and paints a disc for each detection into the mask. One slider plus optional Gaia augmentation:

- **Detection Threshold (σ)** — SEP's extraction threshold in units of background RMS, 0.5–50.0, default 3.0. Lower values find more and fainter stars but risk false positives in noisy fields; higher values find only the obvious ones.

The **Trial Detect** button detects stars at the current threshold, reports the count and shows the mask on the image. A progress window stays up meanwhile and can cancel. Preview Mask and OK reuse that detection until the threshold changes (if you skip Trial Detect, the first of them runs it). Detection runs SEP on overlapping 1024 px tiles, on several processes for big frames: on a stretched 7000×3937 frame one SEP call took 90 s with the application frozen, the tiles about 8 s with the window still responsive. The result is colour-coded:

- **Green** — under 20k stars (reasonable).
- **Amber** — 20k–100k (quite high, consider raising threshold).
- **Orange** — over 100k (threshold almost certainly too low).
- **Red** — SEP's pixel-buffer overflowed (`pixstack` error); raise the threshold significantly.

Each detected star gets a disc of radius `1.5 · max(a, b)`, where `a` and `b` are the semi-major and semi-minor axes of SEP's elliptical fit. Detections larger than 10 px are a mix: the big bright stars, but also galaxy cores, small galaxies and bright nebula knots, which SEP finds just the same. With **Include large stars** ticked (default), each of them is judged on its own light profile and only the ones that look like stars are masked; unticked, none larger than 10 px is masked (the behaviour before this option existed, which left the brightest stars of a frame out of the mask).

A large detection counts as a star when it is bright (its core at least 90 % of the brightest core among the large detections), stands clear of its surroundings, has a round core, and falls off steeply for the size of its flat (saturated) core. A saturated star's plateau and its fall-off grow together, while a galaxy's light trails off far beyond its small core; nebula knots fail the roundness and contrast tests. Trial Detect reports how many large detections were kept and how many were left out. A star fused with something larger (a planetary nebula's central star, a star sunk in nebulosity) gets a disc of three half-maximum radii rather than SEP's footprint of the whole object.

> Tested on ten stretched frames: no large detection kept on starless M31, M78 and Triangulum (4,800 galaxy, nebula and HII-knot detections), and on seven starry frames (NGC 4151, Horsehead, Flaming Star, the NGC 1267 galaxy chain, NGC 1514, M94, M31) 1,050 kept, all stars, with the galaxy cores and ellipticals left out. Two touching saturated stars (an elongated core) and some unsaturated compact stars are still left out.

### Gaia Local DB augment

The checkbox **Augment with Gaia Local DB** fills in the stars SEP missed — typically bright saturated stars (where SEP's background estimate breaks down and no detection fires) and faint catalogued stars that didn't pass the detection threshold. Requires:

- A plate-solved image (the dialog needs the WCS to project catalogue positions to pixels). Opening Mask Creation on an unsolved doc greys the checkbox out with an explanatory tooltip.
- At least one installed Gaia Local DB astrometric band (configured under Settings → Gaia Local Library → Astrometry).

The **Max G** spinner (6.0–20.0, default 17.0) controls how deep the catalogue query goes. 17 is a good default for most data; raise to 18–19 for very deep or narrowband imaging where the extra faint stars are worth masking.

The size of the Gaia-added discs is **calibrated to this image's own PSF**. SASpro takes the SEP detections already made, ranks their radii, ranks the Gaia G magnitudes in-frame, and fits a linear `radius = α · G + β` model by matching percentiles: the 95th-percentile SEP radius maps to the 5th-percentile (brightest) in-frame Gaia G, and the 5th-percentile SEP radius maps to the 95th-percentile (faintest) G. The fitted radius function is then clamped to \[1, 15\] pixels and used for every Gaia star added to the mask. If there are fewer than 15 SEP detections to fit against, a static fallback curve is used (10 px at G = 6, 2 px at G = 15, linear between).

> The augment is **additive**, not a replacement: SEP runs first, then Gaia fills in. If a Gaia star's centre pixel is already covered by a SEP mask disc (a 1-pixel check), the Gaia star is skipped — SEP's radius was based on a real measurement of that star, so no reason to paint over it with a modelled one.

## 9. Color masks

Seven hue-based masks (Red, Orange, Yellow, Green, Cyan, Blue, Magenta). Each selects pixels whose HLS hue falls in a specific angular range on the colour wheel:

| Mask | Hue range (degrees) |
|---|---|
| Red | 0°–10° **and** 350°–360° (wraps across hue = 0) |
| Orange | 10°–40° |
| Yellow | 40°–70° |
| Green | 70°–170° |
| Cyan | 170°–200° |
| Blue | 200°–270° |
| Magenta | 270°–350° |

By default the output is a hard 0/1 mask — a pixel is either in the hue range or it isn't. A grey pixel has no real hue, so background noise lands in the range at random and a hard mask picks up speckle across the sky.

### Soft (proportional)

Tick **Soft (proportional)** in the Color Mask group to weight the mask instead, the same way Selective Color's soft mask does. The edges of the hue range fade over 10° instead of snapping, and grey pixels drop out. The **by** dropdown picks what the weight follows:

- **Chromaticity** — the more vivid a pixel's colour, the higher its mask value. Pixels with chroma below 0.05 get 0, and only chroma of 0.40 and above gets the full value.
- **Lightness** — the brighter the pixel, the higher its mask value (its HSV value, max(R, G, B)). Pixels with chroma below 0.05 are left out.

The soft masks are computed from the floating-point data, with no 8-bit step. Shortcuts and Function Bundles carry the setting; presets saved before it existed replay as the hard mask.

Requires RGB input; falls back to zero on mono. The hard mask uses OpenCV's `COLOR_RGB2HLS` on the image converted to 8 bits, and the resulting hue (0–180 in OpenCV's 8-bit encoding) is remapped to 0–360° before range testing.

## 10. Edge blur

A single slider (0–300 px) applies a final Gaussian blur to the mask after everything else. The kernel size is `2 · blur + 1` (always odd) and the sigma is OpenCV's auto-chosen value. Edge Blur is applied once, after both the shape mask and the content-driven mask have been combined and multiplied together.

Use small values (3–10 px) to soften hard polygon or ellipse boundaries; use larger values (30+) when the mask will drive a tool that benefits from a broad feather (noise reduction edge handling, blended star removal).

## 11. Preview and apply

**Preview Mask** renders the full-resolution mask (not the preview-sized one) and opens a dedicated **Mask Preview** window. The mask is kept, so OK right after it (same settings and shapes) does not build it again. The preview supports zoom (buttons, mouse wheel, keyboard), pan (middle- or right-drag), and a **Push as New Document** button that opens the mask as a new SASpro view directly from the preview without closing the dialog.

**OK** generates the final mask (progress status shown at the bottom of the dialog), pushes it as a new document named “Mask” (or whatever name you give at the prompt), and — when launched via `create_mask_and_attach()` — also attaches it as a mask layer on the source document with name “Mask”, no inversion, full opacity, affect-mode, visible. The attached layer becomes the document's active mask, so the next tool that respects masks picks it up automatically.

**Cancel** closes the dialog without generating anything.

### Shortcuts, View Bundles and Function Bundles

Drag the grip (bottom left) to the canvas to save the current settings as a shortcut. Dropping that shortcut on an image (or on a View Bundle, or running it as a Function Bundle step) builds the mask from that image straight away, with no window, and opens it as a new document named after the mask type (*ColorMaskRed*, *StarMask*, …). Drawn shapes are not part of a shortcut: a dropped mask covers the whole image. In the shortcut's preset editor (right-click → Edit Preset), **On apply** can also attach the new mask to the image it was dropped on, which works in View Bundles too. Double-clicking the shortcut opens Mask Creation with its settings instead.

## 12. Technical details

*Equations and algorithms, numbered continuing from the usage sections above.*

### 13. Shape rasterisation and scale

Polygons and ellipses are rasterised with OpenCV. The dialog maintains two caches: one at the full image resolution and one at the preview resolution (max 1000 px shortest side). Both are rasterised from the same scene-coordinate shape data, scaled by:

```math
s_{x} = \frac{W_{\mathrm{out}}}{W_{\mathrm{full}}},\quad s_{y} = \frac{H_{\mathrm{out}}}{H_{\mathrm{full}}}
```

Polygon vertices are rounded to integer pixel coordinates and passed to `cv2.fillPoly` with value 1. Ellipses are drawn with `cv2.ellipse` using the shape's scene-coordinate centre, half-width and half-height each scaled independently (so non-uniform preview scaling is handled correctly), and the shape's rotation angle in degrees. Multiple shapes union together via consecutive fills into the same buffer. The caches invalidate when any shape is added, moved, resized, rotated, undone, or cleared.

### 14. Range-selection trapezoid

The response curve is built from two independent linear ramps multiplied together. Rising edge:

```math
r_{1}(x) = \mathrm{clip}\!\left(\frac{x - (L - f)}{f},\ 0,\ 1\right)
```

Falling edge:

```math
r_{2}(x) = \mathrm{clip}\!\left(\frac{(U + f) - x}{f},\ 0,\ 1\right)
```

Combined response (trapezoid: zero below `L−f`, rising linearly through `L`, flat at 1 through `U`, falling linearly through `U+f`, zero above):

```math
m(x) = \mathrm{clip}\!\left(r_{1}(x) \cdot r_{2}(x),\ 0,\ 1\right)
```

With screening enabled, the output is multiplied by the lightness value itself:

```math
m_{\mathrm{screen}}(x) = m(x) \cdot x
```

With invert enabled, the final mask is complemented:

```math
m_{\mathrm{inv}}(x) = 1 - m(x)
```

The Gaussian blur is applied in-place via `cv2.GaussianBlur(m, (0, 0), sigma)` with the user's sigma; a zero kernel-size tells OpenCV to size the kernel automatically from sigma. In the preview path, the sigma is scaled by the preview-downsample factor so the softening *looks* the same as it will at full resolution.

### 15. Lightness (Rec. 601)

The lightness component used by Range Selection and the Lightness mask type is the standard Rec. 601 weighted sum:

```math
L = 0.2989\,R + 0.5870\,G + 0.1140\,B
```

For mono input, `L` is simply the input image. These coefficients are the standard-definition luma weights from ITU-R BT.601 and are chosen to match human perceptual response (green is weighted highest because the eye is most sensitive to it).

### 16. Chrominance (YCrCb)

The chrominance mask converts the image to the YCrCb colour space (via OpenCV's `COLOR_RGB2YCrCb`), extracts the Cr and Cb channels, and computes the distance of each pixel from the frame's mean (Cr, Cb) point:

```math
C(x,y) = \sqrt{\left(C_b - \overline{C_b}\right)^{2} + \left(C_r - \overline{C_r}\right)^{2}}
```

Then normalise linearly to \[0, 1\], with the 99.99th percentile `P99.99` of `C` as full strength (read from a strided \~4 MP sample, so the preview-size mask scales the same way), clipping above:

```math
C_{n} = \mathrm{clip}\!\left(\frac{C - \min(C)}{P_{99.99}(C) - \min(C)},\ 0,\ 1\right)
```

The conversion works on the floating-point data. The result is a mask that's near zero on grey pixels and near one on strongly coloured pixels, independent of brightness — a dim red star and a bright red star get similar mask values. (Before December 2026 the largest value was 1, so a single hot pixel compressed everything else.)

### 17. Color masks (HLS hue slicing)

The seven colour masks (Red, Orange, Yellow, Green, Cyan, Blue, Magenta) use OpenCV's HLS conversion (`COLOR_RGB2HLS`). OpenCV packs hue into the range 0–180 for 8-bit images; it's remapped back to 0–360° before range testing. Each colour has one or two angular intervals; a pixel is in the mask if its hue falls in any interval:

```math
H \in [h_{\mathrm{lo}},\, h_{\mathrm{hi}}) \ \mathrm{or}\ H \in [350,\, 360) \cup [0,\, 10)
```

The wraparound case (shown on the right) only applies to Red, whose hue range straddles the `0° = 360°` seam. All other colours have a single contiguous range and don't need the OR.

**Soft mode** converts the float RGB to HSV (`COLOR_RGB2HSV`) and uses Selective Color's mask at its default settings. With chroma `C = S·V = max(R,G,B) − min(R,G,B)`, the hue band `b(H)` (1 inside the range, falling linearly to 0 over 10° outside it) and the smoothstep `t(x; e0, e1)`:

```math
m_{\mathrm{chroma}} = b(H)\cdot t(C;\ 0.05,\ 0.40) \qquad m_{\mathrm{lightness}} = b(H)\cdot t(C;\ 0.035,\ 0.05)\cdot V
```

### 18. SEP star detection

Star detection uses SEP (the Python port of SExtractor's core routines). The image is converted to mono via a channel-mean if needed, a background map is estimated with `sep.Background`, the background is subtracted, and `sep.extract` runs with the user's threshold expressed as a multiple of the global background RMS:

```math
I_{\mathrm{sub}} = I - B,\quad \mathrm{detect\ where}\ I_{\mathrm{sub}} > \sigma \cdot \mathrm{rms}(B)
```

The extraction runs on overlapping 1024 px tiles of the background-subtracted image (`sep_tiled.extract_tiles`), in parallel worker processes when the frame is over 4 MP. Each object is kept by the tile whose core holds its centroid; a tile whose kept object touches its cut edge is redone with twice the overlap, up to 256 px, so stars are measured whole. One SEP call's cost grows much faster than the frame on stretched data (90 s for one call against 8 s for the tiles on a 7000×3937 frame, 17 minutes for one call at 14000×7874), and the tiles keep each call short. Each extracted object has `a` and `b` fields for the semi-major and semi-minor Gaussian-fit axes; the mask radius is:

```math
r = \lfloor 1.5 \cdot \max(a,\,b) \rfloor
```

Objects with `r ≤ 10` are drawn as they are. Larger ones are judged on the 3×3-median channel mean around the centroid, lengths in units of the frame's star FWHM (from the mid-bright small detections): peak `P`, the median `B` of the 2r–3r ring, the radii where the ring-median profile falls to 80, 50 and 20 % of `P − B` above `B` (drop = r<sub>20</sub> − r<sub>80</sub>), the flat-core radius (profile ≥ 0.97 P) and the roundness `h = 1 − √(λmin/λmax)` of the half-maximum core connected to the centre. A star needs `P ≥ 0.9 Pmax`, `(P − B)/P ≥ 0.5`, `h ≤ 0.25` (0.08 when `(P − B)/P < 0.9`), drop ≤ 6 and ≤ 3 × max(flat, 0.3), and a flat core of 0.4 FWHM unless `P ≥ 0.95 Pmax`. Its disc radius is `min(r, 3 r50)`. The **Trial Detect** button runs the same chain and reports the counts.

### 19. Gaia augment: radius-vs-G model

When the Gaia Local DB augment is enabled, the first step is to decide how big to draw each catalogued star's mask disc. SASpro doesn't know each Gaia star's SEP radius (because SEP didn't detect it), so it fits a linear `radius = α · G + β` model from the SEP detections already made, by rank-matching percentiles. Let `rSEP` be the array of radii from this frame's SEP detections and `G` be the array of in-frame Gaia G magnitudes:

```math
\alpha = \frac{r_{\mathrm{lo}} - r_{\mathrm{hi}}}{G_{\mathrm{hi}} - G_{\mathrm{lo}}}
```

where `rhi = P95(rSEP)`, `rlo = P5(rSEP)`, `Glo = P5(G)` (bright end), and `Ghi = P95(G)` (faint end). The intercept pins the fit to the bright anchor:

```math
\beta = r_{\mathrm{hi}} - \alpha \cdot G_{\mathrm{lo}}
```

The final per-star radius is clamped to \[1, 15\] pixels:

```math
r(G) = \mathrm{clip}\!\left(\alpha \cdot G + \beta,\ 1,\ 15\right)
```

If there are fewer than 15 SEP detections, or the percentile ranges collapse (G span under 0.5 mag, or r<sub>hi</sub> ≤ r<sub>lo</sub>), a static fallback curve is used:

```math
r_{\mathrm{fb}}(G) = 10 - (G - 6) \cdot \frac{8}{9},\quad 6 \leq G \leq 15
```

with `r = 10` for G ≤ 6 and `r = 2` for G ≥ 15. The rank-matching approach is a pseudo-fit, not a true radius-magnitude relation — SEP's actual magnitudes aren't computed — but it gets the slope and anchor approximately right for the current image's PSF, which is what matters for visual match with the SEP-drawn discs.

### 20. Gaia augment: frame extent and duplicate guard

The Gaia query needs the frame's RA/Dec extent. SASpro projects the four image corners through the WCS to get sky coordinates and takes the min/max of each. For declination this is straightforward; for RA, the min/max can wrap across the `0° = 360°` seam if the field straddles it. SASpro detects this with the test `ra_max − ra_min > 180°` and, when true, passes the limits in reverse order (`ra_hi = ra_max`, `ra_lo = ra_min`) because the Local DB's `find_stars_in_box` expects that convention for wraparound queries.

All catalogued stars in the box are projected to pixel coordinates with `world_to_pixel_values`, and anything outside the `[0, W) × [0, H)` rectangle is dropped. For each remaining star, the centre pixel of the proposed Gaia disc is checked against the existing SEP mask; if that pixel is already masked (value > 0), the Gaia star is skipped. This 1-pixel duplicate guard is deliberately simple: SEP has an actual measurement for that star, so there's nothing to add by painting over it with the modelled radius.

### 21. Interactive ellipse rotation handle

The rotation handle sits 20 px above the top of the ellipse's bounding box. On mouse press, it captures three pieces of state: the ellipse centre in scene coordinates, the starting angle from centre to mouse, and the ellipse's current rotation. The starting angle is computed with `atan2`:

```math
\varphi = \mathrm{atan2}\!\left(y - c_{y},\ x - c_{x}\right)
```

On mouse move, the current angle is recomputed from the current mouse position and the ellipse's rotation is set to:

```math
\theta_{\mathrm{new}} = \theta_{0} + \left(\varphi_{\mathrm{curr}} - \varphi_{0}\right)
```

The key design choice: this is an **absolute** rotation computed from the stored starting state, not a delta accumulated frame-by-frame. Frame-by-frame accumulation would drift because rounding errors would compound; capturing the start angle and start rotation once on press means the ellipse always matches the mouse angle exactly, regardless of how long or jerky the drag was. On release the state is cleared and the cursor returns to the open-hand icon.

### 22. Display stretch

The display stretch is applied only to the on-screen pixmap. When the toggle flips on, the dialog calls `stretch_color_image(a, 0.25, linked=False, normalize=False)` on RGB input — this is SASpro's standard preview stretch, targeted at a median of 0.25 with per-channel unlinked histograms. On mono input (or when the colour stretch isn't available), a simple fallback is used: compute the scale that would put the current median at 0.25, apply it, clip to \[0, 1\], and take the square root:

```math
s = \frac{0.25}{\max\!\left(\mathrm{med}(I),\ \varepsilon\right)}
```

```math
I_{\mathrm{disp}} = \sqrt{\mathrm{clip}(s \cdot I,\ 0,\ 1)}
```

When the toggle flips, the canvas records its current view transform (scale and centre), swaps the pixmap, and restores the transform — so turning display stretch on or off doesn't make the view jump or re-fit.

### 23. Preview downsample and dual-cache strategy

The preview image is a downsampled copy, created once at dialog open:

```math
s_{\mathrm{prev}} = \frac{D_{\max}}{\max(H,\,W)}
```

with `Dmax = 1000`. If `max(H, W) ≤ 1000`, the preview is the full image at scale 1.0. Resampling uses `cv2.INTER_AREA` for downscaling (correct for shrinking, avoids moiré patterns on textured data).

Two separate shape-mask caches exist: one at full resolution for the final mask, one at preview resolution for the live overlay. Each is rasterised from the same scene-coordinate shape data but with its own `(Wout, Hout)`. Both caches invalidate when any shape is added, moved, resized, rotated, undone, or cleared; parameter changes (sliders, checkboxes, mask-type dropdown) do *not* invalidate them, so moving a slider refreshes only the content-driven mask portion.

The live-preview re-render runs on a 120 ms single-shot timer: a slider change restarts the timer, so dragging a slider at any speed produces at most one render per 120 ms. Star Mask previews draw the full-resolution mask from the cached detection and shrink it (area average) to the preview size; a preview never starts a detection. The last full-resolution mask is kept with the settings and shape revision it was built from, so OK after Preview Mask reuses it. On the preview, Edge Blur uses the full-resolution kernel's sigma scaled by `sprev`, so the overlay is as soft as the mask OK produces.

### 24. Edge blur kernel

Edge Blur applies a single Gaussian smoothing to the final mask after all other processing. The kernel size is always odd:

```math
k = 2 \cdot \lfloor \mathrm{blur} \rfloor + 1
```

with the sigma left for OpenCV to derive automatically from the kernel size via its internal `sigma = 0.3 · ((k − 1) · 0.5 − 1) + 0.8` formula. The blur is applied to the clipped-to-\[0, 1\] mask output, so there's no range inflation on the edges. At full resolution it runs in row blocks on several threads, each block reading `k / 2` extra rows above and below, so the result is identical to one whole-image blur.

## Credits

> **Mask Creation** is original work by **Franklin Marek** for SetiAstro Suite Pro. The dialog, canvas, interactive ellipse rotation handle, shape×content mask compositor, display-stretch toggle, dual-resolution shape caching, debounced live preview, Gaia-SEP radius calibration, Gaia duplicate guard, wraparound-aware frame-extent query, trial-detect UX, and the final-mask attach-and-push integration are new work for this suite. <br><br> **External libraries and references:**
>
> - **SEP (Source Extraction and Photometry)** — Barbary, K. (2016). “SEP: Source Extraction and Photometry.” *Journal of Open Source Software*, 1(6), 58. DOI: 10.21105/joss.00058. SEP is a Python port of core routines from SExtractor (Bertin & Arnouts 1996, “SExtractor: Software for source extraction,” *A&AS* 117, 393–404); SASpro uses it for star detection in the Star Mask path.
> - **OpenCV** — Bradski, G. (2000). “The OpenCV Library.” *Dr. Dobb's Journal of Software Tools*. Used for polygon and ellipse rasterisation (`fillPoly`, `ellipse`), Gaussian blurring, colour-space conversions (`COLOR_RGB2HLS`, `COLOR_RGB2YCrCb`), and image resampling.
> - **Gaia Data Release 4** — Gaia Collaboration (2026). “Gaia Data Release 4: Summary of the contents and survey properties.” *A&A*, Gaia DR4 special issue. Libraries installed before DR4 are **Gaia Data Release 3** — Gaia Collaboration (2023). “Gaia Data Release 3: Summary of the content and survey properties.” *A&A* 674, A1. DOI: 10.1051/0004-6361/202243940. The Gaia augment uses catalogue positions and G-band photometry from your local Gaia library, DR4 or DR3.
> - **ITU-R Recommendation BT.601** — “Studio encoding parameters of digital television for standard 4:3 and wide-screen 16:9 aspect ratios.” The luminance coefficients (0.2989, 0.5870, 0.1140) used by the Lightness component come from this standard.
> - **HSL/HSV colour space** — Smith, A. R. (1978). “Color gamut transform pairs.” *SIGGRAPH Computer Graphics*, 12(3), 12–19. OpenCV's `COLOR_RGB2HLS` implements the standard HLS transformation; the hue-angle slicing used by the colour masks is a direct consequence of this geometry.
> - **Diffuse structure detector** — `diffuse_structure_mask` and `suggest_diffuse_structure_settings` live in SASpro's `imageops` module; see Credits in that module for its own references.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
