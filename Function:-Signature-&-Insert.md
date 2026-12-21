A compositor for adding one or more overlays — images, text, auto-populated technical cards, callouts with connector lines — on top of the active document, transforming them interactively, and baking the result back into the image.

The dialog is non-modal and designed around a scene / preview model: your overlays live as free-floating objects on a canvas on top of the base image, you drag, rotate, scale, and snap them until you like what you see, then **Affix Inserts** flattens everything into the document. Nothing is destructive until you affix.

## 1. Dialog layout

Two columns separated by a draggable splitter whose position is remembered across sessions:

- **Left** — a scrollable panel of *collapsible sections* (click the arrow / title to collapse or expand): Load / Add, Text, Technical Card, Transform, Bounding Box Style, Inset Callout, Position / Align, Zoom, Apply / Clear.
- **Right** — the preview view (QGraphicsView) showing the base image and your overlays. Left-drag pans; `Ctrl + wheel` zooms with the cursor as the anchor. Right-click on an overlay pops a 9-position snap menu (plus Align when two or more overlays are selected).

Most sections start collapsed; the ones expanded by default are the ones you reach for first (Load, Transform, Inset Callout, Apply).

## 2. Loading inserts

Three ways to add a pixmap overlay, in the Load / Add section:

- **Load Insert from File…** — file-open dialog accepting PNG, JPG, TIFF. PNG alpha is preserved. This is the right choice for transparent logos / signatures.
- **Load Insert from View…** — pick any other open document from a list; its image becomes an overlay. Loaded as RGB only (no alpha). You can also drag an image's ⧉ tab onto this button to add it.
- **Create Insert from Current…** — crop a region of the current base image, upscale by 3×, add it as a new insert. Workflow: click the button, a dialog asks whether to also create callout connector lines back to the source region; then drag a rectangle on the preview to define the source. See § 8 for the callout layer this produces.

**Transparency hint.** The yellow hint at the top of the Load section says it plainly: use Load from File if you want to keep PNG alpha. Loading from an open View captures RGB only.

## 3. Transforming overlays interactively

Every overlay — pixmap, text, or technical card — is a free-floating scene item with the same interaction model.

### 3.1 The blue handle

A small blue dot sits on the top-right of each item's bounding box. It stays the same size on screen at any zoom, so it is as easy to grab on a large image fitted to the window as at 100%. Click and drag it to **scale and rotate** simultaneously, both anchored at the item's centre:

- Drag away from the centre — the item scales up; its minimum scale is 5% so you can't make something vanish by accident.
- Drag circularly around the centre — the item rotates to follow the pointer.
- Combine both — the item scales and rotates together, which is usually what you want for signature placement.

Letting go leaves the item at its new scale and rotation. See § 11.1 for the exact math.

### 3.2 Click, drag, and select

- **Click** an item to select it. The selection updates the Text / Transform / Callout controls to show that item's current values.
- **Drag** an item from anywhere inside its box (not its handle) to reposition it. That includes the see-through parts of a signature image and the middle of a text item.
- **Double-click** a text item to type in it. **Esc** or a click elsewhere ends typing; until then, dragging inside the text selects letters.
- **Ctrl+click** (**Cmd+click** on a Mac) adds an item to the selection or takes it out. The Transform sliders apply to all currently-selected items, and Align lines them up (§ 9).
- **Right-click** an item to open the 9-position snap menu (same positions as the Send to Position buttons). Right-clicking one of two or more selected items moves the whole selection and adds an **Align** submenu.

### 3.3 Transform group

The Transform section gives three controls that act on whichever items are selected:

- **Rotate +90°** button — adds 90° to the item's rotation.
- **Scale (%)** slider — 10% to 400%. Sets the item's scale absolutely rather than multiplicatively, so moving the slider is the fastest way to size an insert precisely.
- **Opacity (%)** slider — 0% to 100%.

## 4. Text inserts

The Text section (collapsed by default) adds freely-styled text overlays with optional outlines.

- **Add Text…** — opens a multi-line input dialog; the text drops near the centre of the base image.
- **Edit Selected…** — re-opens the input dialog for the currently selected text item (double-click also lets you edit the text inline on the canvas).
- **Font** — any installed system font.
- **Size** — 4 to 512 pt.
- **Bold** / **Italic** toggles.
- **Fill Color…** — the text's main colour.
- **Outline Color…** — outline colour; takes effect only when Outline width is > 0.
- **Outline (px)** — outline thickness in pixels. Zero means no outline (fast path, draws as plain text); any positive value switches to a vector-path renderer that keeps the stroke crisp at any scale. Useful for making light-coloured text readable against a bright nebula, or dark text against a dark sky.
- **Line spacing** (30–300 %, default 100 %) — distance between lines, as a percentage of the font's own line spacing. Some fonts build in very tall line spacing, so two lines look double-spaced even with no empty line between them: Sans Serif Collection (whose letters look like Segoe UI), Javanese Text and Gabriola are the common ones. Lower this to bring their lines together, or switch back to Segoe UI.

Changing any of these controls applies instantly to the current selection. Font, size, bold, italic, fill colour, outline colour, outline width and line spacing all persist to QSettings and come back the way you left them next session.

## 5. Technical Card

The Technical Card is a special overlay that auto-populates with FITS header / document metadata. It's the right tool for the little “OBJECT / DATE / EXPOSURE / FILTER” corner block you see on finished astrophotos.

### 5.1 Enabling the card

Toggle **Enable Tech Card** to create (or remove) the card. Enabling drops the card at the top-left corner, populated with your default field set. You can drag, scale, rotate, snap, and style it just like any other overlay.

### 5.2 Field catalogue

The **Fields** combo lists every available field: the actual FITS header keys from the current document (OBJECT, DATE-OBS, EXPTIME, FILTER, INSTRUME, TELESCOP, FOCALLEN, XPIXSZ, GAIN, OFFSET, BAYERPAT, … all of them, straight from the header SASpro loaded with the image), plus four computed convenience fields:

- **File** — the file's basename (not the full path).
- **Size** — `W×H`, from NAXIS1/NAXIS2 if present, otherwise computed from the image shape.
- **Bit Depth** — from `doc.metadata["bit_depth"]` if set.
- **Mono** — “Yes” / “No”, inferred from image shape when not stored explicitly.

### 5.3 Building the card

The default set is OBJECT, DATE-OBS, EXPTIME, FILTER, GAIN, OFFSET, INSTRUME, TELESCOP, FOCALLEN, XPIXSZ, BAYERPAT, Size, Bit Depth, Mono — whatever subset of those actually exists in the current document's header. Customise with:

- **Add Field** — pick a key from Fields and add it to the card's bottom.
- **Order** combo + **Up** / **Down** buttons — pick a field already on the card, move it earlier or later in the list.
- **Remove Field** — drop the currently-ordered field.
- **Hide empty fields** — when on, keys with no value in the header are omitted from the rendered card. When off, the key shows with an empty value (useful if you plan to fill it in later with a text overlay).

**Build / Update** re-renders the card with the current field list and style; most style changes also re-render live. **Reset** restores the whole configuration to defaults.

### 5.4 Card style

- **Padding** (0–200 px) — space between the text and the card's border.
- **BG Opacity** (0–100%) — translucency of the card's background fill.
- **BG Color…** — background colour (default black).
- **Border Color…** — border colour (default white).
- **Border** toggle, **Width** (0–30 px), **Style** (Solid / Dash / Dot / DashDot / DashDotDot).

Text inside the card uses the same Font / Fill / Outline / Outline width controls as regular text inserts (§ 4). Every setting here persists to QSettings, including the ordered field list.

## 6. Bounding Box Style

Pixmap inserts get a little rectangle drawn around them on screen so you can see where they are. The Bounding Box Style section controls this overlay guide (which is *not* baked into the image unless Draw Bounding Box is on at affix time):

- **Draw Bounding Box** toggle.
- **Color…**, **Thickness** (1–10 px), **Style** (Solid / Dash / Dot / DashDot / DashDotDot).

Turn Draw off when you're ready to affix if you want the final image without any outline around the insert.

## 7. Inset Callout

The Inset Callout section attaches a *source region* to a pixmap insert, drawing a rectangle around that region on the main image and connecting it to the insert with two straight lines. Common use: drop a 3× crop of the galaxy's core in the corner and show visually where it came from.

### 7.1 Setting a source region

1. Select a pixmap insert on the canvas.
2. Click **Set Source Region**. The cursor becomes a crosshair; the status label at the bottom of the section prompts you to drag.
3. Drag a rectangle on the main image to define the source. A dashed cyan preview follows the pointer.
4. Release — the dashed preview is replaced by the callout: a solid rectangle in the chosen callout colour around the source, and two connector lines to the insert's bounding box.
5. Right-click during the drag to cancel.

**Clear Source Region** drops the callout from the selected insert without removing the insert itself.

### 7.2 Connector modes

The **Connector mode** combo picks which corners the two lines connect:

- **Auto** (default) — the dialog picks a sensible pair based on where the insert sits relative to the source: insert to the right → connect right-side of source to left-side of insert, insert above → connect top-side to bottom-side, etc. For most layouts this is what you want.
- **Left → Right** — source's two right corners connect to insert's two left corners. Pick this when Auto chose wrong, or when you specifically want the lines coming out of a particular side.
- **Right → Left**, **Top → Bottom**, **Bottom → Top** — the other three fixed directions.

### 7.3 Callout style

- **Enable source callout** — master toggle for every callout.
- **Show source box**, **Show connector lines** — independent visibility. Turn off the lines if you only want the source rectangle, or vice versa.
- **Line width** (1–20 px) and **Line / Box Color…** apply to all callouts.

Connector lines *auto-track*: moving, scaling, or rotating the insert redraws the lines so they always start at the source and end at the insert's current corners. A 16-ms refresh timer keeps this live.

## 8. Create Insert from Current

A fast way to make a zoomed inset of a feature in your own image. Click **Create Insert from Current…** — a dialog asks:

- **Yes, make callout** — the drawn region becomes both the new insert's source material and its callout source rectangle, with connector lines using the current Inset Callout settings. One action, one draw, callout wired up for you.
- **No, just create insert** — the region becomes a new insert but no callout is attached. You can attach one later with Set Source Region if you want.
- **Cancel** — back out.

After the choice, drag on the preview to define the source rectangle. The region is cropped from the base pixmap, upscaled 3× with smooth interpolation, and added as a new insert at the centre of the scene — drag it, snap it, scale it, position it just like any other insert. Right-click during the drag cancels the operation.

## 9. Position / Align

### 9.1 Send to Position

Snap the selected items to any of nine standard anchor positions, relative to the base image, with configurable margins. The position is measured on each item's box as drawn, after its scale and rotation, so a scaled-down signature sent to Bottom Right sits exactly Margin X / Margin Y in from the corner. With several items selected they move together as one group and keep their layout: line them up with Align first, then send the pair to a corner.

- **Margin X / Margin Y** — pixel distance from the base image's edges. Doesn't affect centre positions.
- **Top-Left / Top-Center / Top-Right** — snap to the top row.
- **Middle-Left / Center / Middle-Right** — snap to the middle row.
- **Bottom-Left / Bottom-Center / Bottom-Right** — snap to the bottom row.

These same nine positions are reachable by right-clicking any overlay on the canvas. The nine-position + margin model also drives the headless replay, so a signature placed in the top-right once with margins (30, 30) can be re-applied to any other image via the Replay system with the same arguments.

### 9.2 Align

Lines the selected items up with each other. The buttons are active when two or more items are selected (Ctrl+click to add an item to the selection). Items are aligned by the boxes drawn around them when selected, after scale and rotation:

- **Align Left / Align Right** — to the leftmost left edge or the rightmost right edge of the selection.
- **Align Center** — centres them horizontally on the middle of the selection.
- **Align Top / Align Bottom** — to the highest top edge or the lowest bottom edge.
- **Align Middle** — centres them vertically on the middle of the selection.

A text item's box includes a few pixels of padding around the letters, so text aligned to an image edge sits slightly in from it.

## 10. Zoom and preview

The Zoom section has **–**, **+**, and **Fit** buttons; the preview also responds to `Ctrl + wheel` for cursor-anchored zoom (0.10× to 10×) and left-click-drag anywhere empty for pan.

## 11. Apply / Clear

The Apply / Clear section has three actions:

- **Affix Inserts** — the main one. Flattens every overlay (pixmaps, text, tech card, visible callout rectangles and lines, and bounding boxes if those are enabled) into the base image via `QGraphicsScene.render()`. The result replaces the active document's image as an undoable edit named “Signature / Insert”.
- **Clear Selected** — remove whichever overlays are currently selected, along with their handles, bounding boxes, and any callouts attached to them.
- **Clear All** — remove every overlay, resetting the canvas to just the base image.

**Non-destructive until you affix.** Loading, moving, styling, deleting individual overlays, closing and reopening the dialog — none of that changes the document. Only Affix Inserts commits.

**Overlays can extend past the base image.** If an insert hangs off the edge of your base image, the affixed output *grows to include it*. The output rectangle is the union of every committed item's bounding box in scene coordinates, so a signature placed at (−20, H+30) will push the final image a few pixels outside the original edges. If you don't want that, keep overlays inside the base image bounds, or use Send to Position with positive margins.

## 12. Persistence

Nearly every control value is persisted to QSettings under the `signature_insert/` namespace and comes back next session:

- Font family, size, bold, italic, outline width, line spacing, last-picked fill and outline colours.
- Transform defaults: scale slider, opacity slider.
- Bounding box: enabled, thickness, style, colour.
- Snap margins (X and Y).
- Tech card: everything — enabled, hide-empty, padding, BG opacity, border toggle, width, style, all four colours, and the ordered + enabled field lists.
- Splitter position and window geometry.

Changing any of these also triggers a save, so you never need to remember to confirm.

## 13. Technical details

*Signature / Insert is built on `QGraphicsScene` / `QGraphicsView`. The base image is the scene's bottom item (z = 0) and every overlay is a free-floating scene item above it (z = 1). Interaction model, item types, and the bake step are described below.*

### 13.1 TransformHandle: scale + rotate from one drag

Each movable overlay carries a child `TransformHandle` object (small blue circle, 14 screen pixels: it ignores the view's zoom) parked on the item's top-right corner by a 16-ms sync timer. On mouse press the handle records the vector from the item's centre to its own position:

```math
d \;=\; \sqrt{(x_h - x_c)^2 \,+\, (y_h - y_c)^2}
```

```math
\theta \;=\; \mathrm{atan2}(y_h - y_c,\;x_h - x_c)
```

On mouse move, both are recomputed from the new handle position, and the item's scale and rotation are updated to:

```math
\mathrm{scale}_{\mathrm{new}} \;=\; \mathrm{scale}_{\mathrm{start}} \,\cdot\, \frac{d_{\mathrm{new}}}{d_{\mathrm{start}}}
```

```math
\Delta\theta \;=\; \theta_{\mathrm{new}} \;-\; \theta_{\mathrm{start}}
```

Scale is floored at 0.05 so the item never collapses to zero size. Each item's transform origin is set to its own centre, so both scale and rotation apply around the centre (the natural pivot for signature placement).

### 13.2 OutlinedTextItem: dual-pass painting

Text overlays extend `QGraphicsTextItem` with an outline pass. When outline width is zero, painting uses the fast `QGraphicsTextItem` code path (plain text rendering). When outline width is > 0, painting switches to a vector approach: build a `QPainterPath` from the text's glyph outlines line by line, stroke it with the outline colour and width, fill with the fill colour. The stroke uses `RoundCap` + `RoundJoin` so sharp inner corners don't produce visible spikes. This path is rebuilt on every paint, which is cheap for the character counts typically on screen; the pay-off is a crisp outline at any scale and rotation.

### 13.3 TechCardItem: composite container

The tech card is a composite `QGraphicsItem` that owns three children: a background rectangle, a border rectangle, and the `OutlinedTextItem` for the field block. The card's padding determines the offset between the text and the two rectangles; its bounding rect is the union of all three. Rebuilding (changing padding, text, or style) calls `prepareGeometryChange()`, repositions the text at `(padding, padding)`, resizes bg and border to the new content extent, and refreshes the transform origin to the new centre. The item itself paints nothing — its children do.

### 13.4 Position anchoring with margins

The 9 snap positions compute the item's new top-left in base-image local coordinates:

```math
x_{\mathrm{left}} \;=\; m_x
```

```math
x_{\mathrm{right}} \;=\; W_{\mathrm{base}} \;-\; W_{\mathrm{item}} \;-\; m_x
```

```math
x_{\mathrm{centre}} \;=\; \frac{W_{\mathrm{base}} \;-\; W_{\mathrm{item}}}{2}
```

and the same three rules on the y axis, giving nine (x, y) combinations. The result is mapped to scene coordinates through the base item's transform, so the snap stays correct even if the view is zoomed or the base is positioned somewhere other than (0, 0).

### 13.5 Callout connector geometry

Callouts connect two corners of the source rectangle to two corners of the insert's bounding rectangle. The direction mode selects which corners:

- **LR**: source TR → insert TL, and source BR → insert BL.
- **RL**: source TL → insert TR, and source BL → insert BR.
- **TB**: source BL → insert TL, and source BR → insert TR.
- **BT**: source TL → insert BL, and source TR → insert BR.
- **Auto**: let Δx and Δy between the two centres pick the dominant direction, then apply the matching mode above. `|Δx| ≥ |Δy|` picks LR or RL depending on the sign of Δx; otherwise TB or BT depending on the sign of Δy.

All callout items use *cosmetic pens* so their stroke width is in pixels, not scene units — zooming the preview doesn't change how thick the lines look on screen.

### 13.6 Baking (Affix Inserts)

Flattening the scene to the output image works in these steps:

1. Deselect every item so no selection highlights paint through. Collapse every text item's internal selection (the character-range highlight that persists after editing) and set text-interaction to None, so the final image has no editor UI leaking into it.
2. Enumerate the items to render: base image, pixmap inserts, text overlays, tech card, visible callout rectangles and lines, and bounding boxes *only if those are enabled*.
3. Compute the union of their scene-space bounding rectangles. This is the output rectangle, which can be larger than the base image (see § 11's warning).
4. Create an ARGB32 `QImage` sized to the union, fill with transparency, and call `scene.render(painter, target, source)`. Any item not in the render list is temporarily hidden during the render.
5. Restore visibility, selection, text-interaction, and focus to every item.
6. Drop the alpha channel, clip to \[0, 1\], hand the resulting RGB float32 image back to the document via `set_image()` with step name “Signature / Insert”.

### 13.7 Headless replay

For scripted / replay use, `apply_signature_preset_to_doc(doc, preset)` performs a single-image overlay with the preset keys:

- `file_path` — path to the overlay image, PNG recommended for alpha preservation.
- `position` — one of the nine snap keys.
- `margin_x`, `margin_y` — pixels from the edge.
- `scale` — percent, default 100.
- `rotation` — degrees, default 0.
- `opacity` — percent, default 100.

The headless path recomputes the overlay's visual bounding box after scale and rotation (because a rotated rectangle's axis-aligned bbox is larger than the original), snaps that visual bbox to the chosen anchor with the margins applied, draws through a QImage canvas with full alpha handling, and returns an RGB float32 image in \[0, 1\]. This is the one replayable through SASpro's last-command / preset system; the full interactive composition (multiple inserts, callouts, text, tech card) is not auto-replayable — use it for a quick signature stamp.

> **Credits.** Signature / Insert is entirely SASpro's own design. The interaction model (single-handle simultaneous scale + rotate, drag-to-define regions, right-click 9-position snap, cosmetic pens so stroke widths stay constant across zoom) is built on **Qt's QGraphics framework** (QGraphicsScene / View / Item). The outlined text renderer uses **QPainterPath** stroke-and-fill. The tech card header-dict builder accepts astropy-style `Header` objects via duck typing (no astropy import), as well as plain Python dicts and lists of (key, value) pairs, so it works with whatever header representation **DocManager** is holding for the current document.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
