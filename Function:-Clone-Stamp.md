Classic clone brush. Pick a *source* point in a clean part of the image, then paint that source into a *target* area with a feathered brush. The source follows the cursor at a locked offset for the duration of each stroke, so you can repair along curved paths (galaxy arms, nebula filaments) while sampling a parallel stretch of similar structure. Useful for anything the one-click Blemish Blaster can't handle on its own: large irregular defects, star field continuations, satellite trail patches on textured background, and any time you want manual control over which pixels get used as the heal source. An **Eraser** mode paints black, the image median or a chosen color with the same brush.

## 1. Workflow in a nutshell

1. Hold <kbd>Ctrl</kbd> and **left-click** on a clean part of the image. A green X marks the source.
2. Release Ctrl. Move the cursor to the area you want to repair — a green circle at the current brush size follows.
3. **Left-click and drag**. The offset between target and source locks on the first click of the stroke; from then on, a green X tracks the live source position with a dotted line linking source and brush.
4. Release. Zoom and inspect. Undo with <kbd>Ctrl</kbd>+<kbd>Z</kbd> if the stroke isn't right.
5. Repeat with new strokes (same or different source) until the repair looks seamless, then **Apply to Document**.

## 2. Setting the source

<kbd>Ctrl</kbd>+**left-click** anywhere in the image sets the source point. A solid green X is drawn at that location so you can see what you've picked. The source persists until you Ctrl+click somewhere else or press **Clear Source**; it survives between strokes, mode changes, zoom and pan.

Each stroke captures the source–target offset at its *first* click — so the X marker you see while painting isn't the original Ctrl+click point, it's the live source position offset from your current cursor by that captured amount. This is the classical Photoshop clone-stamp behaviour: start the stroke where you want the fix to begin, and the source tracks along at the same relative offset.

## 3. Painting

Once a source is set, a plain **left-click** (no Ctrl) starts a stroke. Dragging continues it. Releasing ends it. A dotted green line links the brush to its live source position while the stroke is active, so you can always see where the next dab is being sampled from.

Dabs are placed at regular intervals along the drag path to keep the stroke smooth; the spacing is ¼ of the brush radius, so large brushes dab less often (fewer but bigger) and small brushes dab tightly along the path. Each dab's source position is computed from the stroke-wide offset — so if the source approaches the image edge mid-stroke, the dabs quietly skip over the out-of-bounds part rather than filling it with black.

## 4. Eraser mode

Switch **Mode** to **Eraser** to paint a flat fill with the brush instead of cloning — for things that should simply be gone, such as nebula remnants and other artifacts left in a stars-only image after star removal. No source is needed: just left-click and drag. In Eraser mode Ctrl+click doesn't set a source, and the source you set in Clone mode is kept for when you switch back.

Radius, Feather and Opacity work exactly as for cloning: each dab blends `(1 − α)·image + α·fill` with `α` = mask × opacity, and one stroke is one undo entry.

### Fill

- **Black** — 0.0 in every channel. Where the brush is at full strength (inside the feather ring, opacity 100 %) the result is exactly 0.0.
- **Image median** — each channel's own median (R, G and B separately; one value on a mono image), measured when you choose it and shown under the choices. Paints the background level back in.
- **Color** — click the swatch to pick any color. Its values (0–1 per channel) go straight into the image, so on linear data even a dark gray is far brighter than the sky, and with Auto-stretch preview on the paint shows brighter than the swatch. On a mono image the color's gray level (the mean of R, G and B) is painted, since that is what Apply keeps.

The fill choice and the color are remembered, and shared with Blemish Blaster's Eraser.

> **Tip:** the fill is flat — it carries no noise. On a noisy background an erased patch reads as smooth; where the texture has to continue, heal or clone instead.

## 5. Visual overlays

- **Green solid circle** — the brush at the current radius, following the cursor. Shows exactly where the next click will dab.
- **Green X** — the source. Static while not painting (shows the Ctrl-click point). While painting, tracks the live source position offset from the cursor.
- **Green dotted line** — link from brush to live source, only during an active stroke. Lets you see at a glance whether the source is still over a safe area as you move around.

## 6. Brush controls

### Radius / Feather / Opacity

- **Radius** — 1–900 px. Brush size in image pixels (not screen pixels). Also drives the preview circle and the dab spacing.
- **Feather** — 0–100 %. The soft falloff ring at the edge of the brush as a fraction of the radius. **0** is a hard disk; **100** is a linear ramp from centre to edge. 50–70 is usual for gradient repairs (nebula backgrounds); 20–30 for crisp edges (star cores).
- **Opacity** — 0–100 %. The maximum blend strength the brush can apply with a single dab. 100 % replaces fully; lower values build up gradually, so you can overlay multiple dabs to soften a transition.

### Brush preview chip

The 90×90 preview to the right of the sliders shows the current mask at the live radius/feather/opacity values. Watching this while adjusting feather is the quickest way to understand what the brush will do before you click — the chip renders the exact mask that will be multiplied into the image.

### Clear Source

Dismisses the current source point so Ctrl+click is needed again before the next stroke. Doesn't affect the painted result — only the source marker.

## 7. Auto-stretch preview

Off by default. When on, a statistical stretch is applied to the preview buffer only; the underlying image data (and the undo/redo state) is never modified by this control. Essential for working on linear data where a defect would otherwise be invisible against the background.

- **Target median** — 0.01–0.60, default 0.25. Controls how aggressive the stretch is.
- **Linked color channels** — stretch all RGB together (default) or independently per channel.

Both stretched and non-stretched display buffers are kept in sync during painting so toggling the checkbox is instant — no need to wait for a re-stretch of the whole image.

## 8. Zoom and pan

Toolbuttons for Zoom Out, Zoom In, Fit to Preview. Mouse wheel and trackpad zoom with the cursor as the anchor — small trackpad swipes fine, click-wheel detents coarse, hold Ctrl to zoom faster in either case. Range 0.05× to 4×. The preview auto-fits on first open; after that your zoom and pan state is preserved across all operations in the session.

## 9. Undo / Redo / Apply

Each complete stroke (down–drag–up) is one undo entry, regardless of how many dabs it contained. The ring holds up to 20 strokes. <kbd>Ctrl</kbd>+<kbd>Z</kbd> and <kbd>Ctrl</kbd>+<kbd>Y</kbd> undo/redo as usual (bound as actions on the dialog itself so they take priority when the dialog has focus).

**Apply to Document** commits the current working image back to the originating document as a single edit named “Clone Stamp” and closes the dialog. Mono originals are automatically collapsed back to a single plane; RGB sources stay RGB. **Close** discards everything. The dialog's window geometry is persisted per-user and restored on next open.

## 10. Keyboard shortcuts

- <kbd>\[</kbd> and <kbd>\]</kbd> — decrease / increase brush radius by 2 px. The preview circle updates live at the current cursor position so you can judge coverage without a round trip to the slider.
- <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> — undo / redo the last stroke.

## 11. Technical details

*All processing on float32 \[0, 1\]. The dialog displays a 3-channel copy of the working image regardless of source depth; on Apply, mono originals are collapsed back to a single plane.*

### 11.1 Brush mask

The brush is a circular disk with a feathered falloff ring at the edge. With radius `r` and feather fraction `f ∈ [0, 1]`, the inner hard-disk radius is:

```math
r_{\mathrm{inner}} \;=\; r\,(1 - f)
```

Everything inside `rinner` has weight 1; between `rinner` and `r` the weight falls off linearly to zero at the edge:

```math
w(d) \;=\; \mathrm{clip}\!\left(\frac{r - d}{r\,f},\;0,\;1\right)\;\;\mathrm{for}\;\;d \leq r
```

where `d` is the Euclidean distance from the brush centre. At `f = 0` the formula collapses to a hard disk (the `r·f` denominator special-cases to a step at `d = r`); at `f = 1` it ramps linearly from the brush centre to the edge. The resulting mask is cached by its `(r, f)` key as a NumPy array, so subsequent dabs with the same parameters reuse the same buffer without rebuilding it.

### 11.2 Dab placement along a stroke

During a drag from `p0` to `p1`, dabs are placed at a fixed spacing proportional to the brush radius:

```math
\Delta_{\mathrm{dab}} \;=\; \max(1,\;0.25\,r)
```

```math
n \;=\; \max\!\left(1,\;\left\lfloor\frac{\|\mathbf{p}_1 - \mathbf{p}_0\|}{\Delta_{\mathrm{dab}}}\right\rfloor\right)
```

then `n` dabs are linearly interpolated along the segment. The ¼-radius spacing is the standard Photoshop default — dense enough that the overlapping dab masks sum to a flat stroke, sparse enough that huge brushes don't thrash the CPU.

### 11.3 Source-follow offset

When a stroke starts at target position `(tx(0), ty(0))` with source at `(sx, sy)`, the offset is captured and locked for the whole stroke:

```math
(o_x,\,o_y) \;=\; (s_x - t_x^{(0)},\;s_y - t_y^{(0)})
```

Each subsequent dab at target position `i` samples from:

```math
(s_x^{(i)},\,s_y^{(i)}) \;=\; (t_x^{(i)} + o_x,\;t_y^{(i)} + o_y)
```

which is the signature behaviour of a classical clone brush: as you drag the cursor, the sampled source traces a parallel path. Starting a new stroke captures a *new* offset based on wherever the stroke begins, so moving to a new target area doesn't drag the source along with you until you click to begin painting.

### 11.4 Blend formula

Per dab, the final per-pixel alpha combines mask weight and opacity, and the result is a straight linear blend:

```math
\alpha \;=\; w \,\cdot\, \mathrm{opacity}\,,\qquad \mathrm{out} \;=\; (1 - \alpha)\,\mathrm{target} \;+\; \alpha\,\mathrm{source}
```

applied in place on all three display channels. Source and target rectangles are clipped against the image bounds *jointly*: if either falls off the edge, the visible intersection is painted and the invisible part is skipped, so a brush that straddles the border still paints its in-bounds half without pulling in bogus zeros from off-image.

### 11.5 Tile-based stroke undo

Snapshotting the entire image on every stroke is expensive and wasteful — most strokes touch a tiny fraction of the frame. The dialog partitions the image into 64×64 tiles and tracks which tiles each stroke has modified:

- At the start of a stroke, an empty dirty set is created.
- Each dab computes which tiles its brush bounding box overlaps. For tiles not yet in the dirty set, the pre-stroke contents of the whole tile are copied into a per-stroke patch list, and the tile key is added to the set.
- Tiles already in the dirty set are skipped — their original pre-stroke state was already saved on the first dab that touched them.
- On stroke end, the whole patch list becomes one entry in the undo ring. Undo walks the list restoring each tile; redo mirrors it.

The result: a 20-pixel dab in a 6000×4000 frame costs one 64×64 patch to undo (16 KB), not the entire frame (288 MB). A long freehand stroke that traverses several tiles pays only for those tiles once each, regardless of how many dabs crossed them.

### 11.6 Display buffers and throttled refresh

The preview shows either the working image itself (`_image`, auto-stretch off) or a stretched copy of it (`_display_stretched`, auto-stretch on). Each dab is applied in place once to the working image and once to the stretched copy, so toggling the auto-stretch checkbox swaps between them with no latency.

An eraser dab paints the fill's own value into the working image and the value it shows as into the stretched copy. The stretch is a non-decreasing function of each pixel value with `f(0) = 0` and `f(1) = 1`, so that value is read off the image's own (value, stretched value) pairs — about 250 000 sampled pixels, pooled across channels when the stretch is linked — by linear interpolation between the nearest samples below and above the fill, once per stroke.

During a drag, repainting the whole scene on every mouse-move event would starve the paint loop, so refresh is throttled to \~30 fps via a 33 ms single-shot timer: the first dab schedules a refresh, subsequent dabs within the window are coalesced into that pending refresh, and the preview catches up smoothly without flooding Qt's event queue.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
