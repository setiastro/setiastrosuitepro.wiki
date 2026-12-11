Three healing tools, a halo remover and an eraser in one interactive dialog. The **Blemish Blaster** rebuilds anything you can circle (dust motes, bad pixels, satellite flashes, residual stars after StarNet, reflections, smudges) with a one-click heal from the image around it. **Linear Blaster** paints out straight or bent line defects (satellite trails, cosmic rays, airplane trails) with a draggable path. **Banding Blaster** suppresses horizontal or vertical row/column banding across the entire frame. **Eraser** paints black, the image median or a chosen color with the brush. **Halo Blaster** measures a star halo or reflection ghost inside an ellipse you mark and subtracts a fitted model of it.

## 1. Mode selector

Five radio buttons in the controls panel choose the active mode. Switching modes resets any in-progress linear path and hides the controls that don't apply, so the panel stays uncluttered. The preview on the right responds differently in each mode — hover-and-click in Blemish, click-and-drag path building in Linear, pan-only in Banding (because banding operates on the whole frame at once), press-and-drag painting in Eraser, drawing and shaping an ellipse in Halo. Switching tools never closes the dialog: the working image, the zoom and the undo ring are shared by every mode.

## 2. Shared controls

### Zoom

Three toolbuttons at the top of the left pane: Zoom Out, Zoom In, Fit to Preview. Mouse-wheel and trackpad gestures also zoom with the cursor as the anchor — small trackpad swipes give fine control, click-wheel detents give coarse, hold Ctrl to zoom faster in either case. Zoom range is 0.05× to 4×. The first time the dialog opens the preview is auto-fit to its viewport; after that your zoom and pan state is preserved across mode switches.

### Radius / Feather / Opacity

Radius, Feather and Opacity are shared by Blemish, Linear and Eraser modes (Banding uses its own set and hides them). Halo mode hides all three: it has its own controls. Each has a live numeric spinbox alongside the slider that stays in sync.

- **Radius** — 1–900 px. In Blemish and Eraser modes this is the brush radius (and the preview circle size). In Linear mode it has no effect; use Thickness instead.
- **Feather** — 0–100 %, default 50. A soft edge, as a share of the brush size. In **Blemish** mode it grows *outward*: everything inside the red circle is still rebuilt in full, and a band out to the dotted circle, at radius × (1 + feather), fades from the heal back to the original. Raise it when a glow or halo around the defect leaves a visible disc; 0 stops exactly at the circle. In **Eraser** and **Linear** modes it is the soft edge inside the brush or band: 0 is a hard edge, and 100 ramps the weight linearly from the center to zero at the edge.
- **Opacity** — 0–100 %. The final blend strength. 100 fully replaces the defect; lower values let some of the original leak through, useful when you want to soften a feature rather than erase it.

### Auto-stretch preview

Below the mode-specific controls. When on (default), a statistical stretch is applied *to the preview only* — the underlying image data is never modified by this control. Essential when working on linear data where a dust mote would otherwise be invisible.

- **Target median** — 0.01–0.60, default 0.25. Controls how aggressively the preview is stretched.
- **Linked color channels** — stretch all RGB channels together (default) rather than independently. Uncheck when the image has a strong colour cast you want to see through.

### Undo / Redo / Apply

The in-dialog undo/redo ring holds the last 20 operations. Each blemish heal snapshots only its affected patch, and each eraser stroke the 64×64 tiles it touched (one stroke, one entry), and each halo blast the rectangle its model reaches; linear and banding operations snapshot the whole image (since a line can span the frame and banding touches every pixel). <kbd>Ctrl</kbd>+<kbd>Z</kbd> and <kbd>Ctrl</kbd>+<kbd>Y</kbd> are intercepted inside the dialog so they don't trigger the main window's own undo — the dialog wins whenever it has focus.

**Apply to Document** commits the current working image back to the originating document as a single undoable edit named “Blemish Blaster” (whichever modes were used during the session), then closes the dialog. **Close** discards everything. The dialog's window geometry is saved per-user and restored on next open.

### Keyboard shortcuts

<kbd>\[</kbd> and <kbd>\]</kbd> decrease or increase the brush radius by 2 pixels at a time, and the preview circle updates immediately under the current cursor position. Standard for digital-brush tools; indispensable for working through a frame with mixed defect sizes without reaching for the slider.

## 3. Blemish Blaster mode

Default mode. The classical SetiAstro one-click heal.

### Interactions

- **Hover** — a red dashed circle at the current brush radius follows the cursor so you can judge coverage before clicking. With Feather above 0, a fainter dotted circle shows where the feather band ends; nothing past it changes.
- **Left-click** — heals under the circle. The dialog disables briefly while the worker thread runs, then re-enables with the result in place.
- **Right-click / drag** — no effect in Blemish mode.

### Workflow

Everything inside the red circle is treated as bad and rebuilt, and none of it is read. Draw the circle around the whole defect. The heal matches the image's level at the edge, but not its slope: a glow or halo that runs on past the circle keeps falling outside while the healed inside stays flat, and the eye sees that bend as a faint disc. Feather (default 50 %) fades the heal out across a band beyond the circle, which hides it. Click once; if a disc still shows, undo and click again with more Feather or a larger circle. The algorithm is described in § 8.1.

> **Tip:** in busy nebulosity, keep Feather low and the circle tight: the feather band is partly rebuilt too, so a wide one smooths away real detail around the defect. In smooth sky a wide feather costs nothing. To soften a feature rather than remove it, lower Opacity to 50–70%.

## 4. Linear Blaster mode

Draws a path that gets stroked at the current Thickness with rounded caps, and healed by sampling parallel offsets on either side. The path can be straight or bent as a quadratic Bézier, and can optionally extend all the way to the image borders.

### Building the path

- **Left-click** places an endpoint. First click places point A; a second click places point B and the full path becomes visible with handles on both ends and a green mid handle.
- **Right-click** pops the last placed endpoint. Click again to clear the path entirely.
- **Drag any blue handle** moves that endpoint. The red outline (the exact blast region, see below) updates live.
- **Drag the green mid handle** bends the path into a quadratic Bézier that passes through the handle. Great for curved satellite trails or cosmic rays that aren't quite straight.
- **Double-click the green mid handle** straightens the path again by moving the mid handle back onto the chord midpoint.
- **Right-click once more** after the path is placed will pop an endpoint — use it to re-aim without starting over.

### Thickness and extent

- **Thickness** — 1–100 px slider. The width of the healed band. Set to a bit wider than the defect itself so the feathered edges have somewhere to blend into.
- **Blast extent** — *Segment* heals only between the two endpoints (with rounded caps). *Full line across image* extends the path along the endpoint tangents to the image border on each side, so a satellite trail that leaves the frame is still fully healed without you having to click outside the preview.

### Overlays

- The **cyan dashed centerline** is the path itself.
- The **red dashed outline** is the exact region that will be blasted when you press the button — it accounts for thickness, caps and bend. Nothing outside the red is touched.
- Blue filled dots are the two endpoint handles; the green dot is the bend handle.

### Blast Line button

The **⚡ Blast Line** button is enabled once both endpoints are placed. Pressing it dispatches the linear worker (algorithm in § 8.2) and clears the path once the heal completes. The undo ring records the entire pre-blast image so a full undo always works.

## 5. Banding Blaster mode

Row- or column-banding reducer for Canon DSLRs (horizontal) and some CMOS sensors with column banding (vertical). This mode does not use the preview-click interface — the correction runs on the entire frame at once with a single button press. The preview switches to scroll-hand drag so you can pan to inspect the result, but clicking does nothing until you switch back to Blemish or Linear.

> Banding Blaster is also its own tool: **Functions › Repair & Retouch › Banding Blaster**, next to this one on the toolbar. It gives the same result and adds a before/after preview, a preset grip, Replay, Function Bundles, scripting and the command line.

### Direction

Horizontal (default) or Vertical. Horizontal targets rows — the common Canon DSLR pattern. Vertical targets columns — some CMOS astro cameras exhibit column banding especially on long exposures. Internally, vertical is implemented as a transpose + horizontal + un-transpose, so the algorithm is bit-identical in either direction.

### Amount

0.00–4.00 spinbox, default 1.00. The strength of the correction, as a multiplier on the per-row median offset.

- **1.00** — fully equalises each row's median to the global median. Georg Viehoever's own default (see credits).
- **&lt; 1.00** — partial correction. Useful when the bands have real signal mixed in and you don't want to flatten everything.
- **> 1.00** — over-correction. Rarely useful; usually amplifies noise or introduces inverse banding.

### Protect highlights / Sigma

**Protect highlights** (checkbox, default on) excludes bright pixels from the per-row median so stars and DSO cores don't bias the correction. Essential for astronomical images and the only reason this tool works at all on a Milky Way frame or a nebula field. When off, the sigma control is disabled.

**Sigma** (0.01–5.00, default 1.00) is the rejection threshold above the global median, in robust-sigma units (§ 8.3). Lower is more aggressive. 1.0 keeps roughly 80% of a smooth background in the row-median estimate; drop to 0.3–0.5 on very star-dense fields.

### Blast Banding button

The **⚡ Blast Banding** button runs the correction and pushes the result into the preview and the dialog's undo stack as a whole-image patch. Undoable like any other operation.

## 6. Eraser mode

Paints a flat fill with the brush instead of healing — for things that should simply be gone, such as nebula remnants and other artifacts left in a stars-only image after star removal.

### Interactions

- **Hover** — the same red dashed brush circle as Blemish mode.
- **Left-click and drag** — paints. Dabs are placed every ¼ radius along the drag and painted on the spot (no worker thread), so the preview follows as you drag. Each dab blends `(1 − α)·image + α·fill` with `α` = mask × opacity, using the shared Radius, Feather and Opacity. One stroke is one undo entry.
- **Space + drag** — pans, as in the other modes.

### Fill

- **Black** — 0.0 in every channel. Where the brush is at full strength (inside the feather ring, opacity 100 %) the result is exactly 0.0.
- **Image median** — each channel's own median (R, G and B separately; one value on a mono image), measured when you choose it and shown under the choices. Paints the background level back in.
- **Color** — click the swatch to pick any color. Its values (0–1 per channel) go straight into the image, so on linear data even a dark gray is far brighter than the sky, and with Auto-stretch preview on the paint shows brighter than the swatch. On a mono image the color's gray level (the mean of R, G and B) is painted, since that is what Apply keeps.

The fill choice and the color are remembered, and shared with Clone Stamp's Eraser.

> **Tip:** the fill is flat — it carries no noise. On a noisy background an erased patch reads as smooth; where the texture has to continue, heal or clone instead.

## 7. Halo Blaster mode

Measured removal of star halos and reflection ghosts. Mark an ellipse around a halo: the halo is **measured** in rings around that marking, a smooth model is fitted to the measurement, and that model is subtracted from the image, with a live preview before anything is changed. The star keeps its flux, nebulosity inside the halo keeps its brightness, and the sky beyond the model is not touched.

> **In short:** drag a rough ellipse over the halo → **Auto fit** → tick **Live preview** → adjust **Strength** / **Tail** if needed → **⚡ Blast Halo**. The marking is cleared for the next halo and the settings are kept. When you are done, **Apply to Document** writes every change back.

> Works best on **linear** (unstretched) images, where a halo is simply light added on top of the sky. Stretched images work too, but the stretch bends the halo's profile, so the subtraction is less exact. The live preview is stretched with exactly the same parameters as the rest of the preview (the **Auto-stretch preview** settings), so the corrected patch and the image around it compare directly.

Halo mode shows its own panel below the shared controls. The panel is tall, so the settings column scrolls when the window is short; Undo, Redo and Apply to Document stay below it.

### Marking a halo

| Action | Effect |
|---|---|
| Drag on the preview (no halo marked) | Draws a new ellipse from the corner you started at. With **Circle** ticked (the default) it is a circle; untick it for an elongated halo. |
| Drag a green square handle | Moves that end of the axis; the opposite end stays put and the ellipse **rotates** to follow the pointer. Hold <kbd>Shift</kbd> to change the length only and keep the angle. |
| Drag inside the ellipse | Moves the whole ellipse. |
| Drag the amber marker | Moves the **star marker**. Halos from reflections are usually *not* centred on their star; the marker says where the star is. |
| Wheel | Zoom around the pointer. |
| <kbd>Space</kbd> + drag | Pan. |
| **Clear marking** | Removes the ellipse so a new one can be drawn. |

The **Left / Right / Top / Bottom** fields are the ellipse's bounding box in image pixels (they may extend outside the frame: a halo cut by the edge is clipped, not squashed), **Angle** its rotation in degrees, clockwise on screen.

The marking stays while you work in the other modes (it is hidden there). Whatever they change under it — a heal, a line, a banding pass, an eraser stroke, an Undo — is measured again when you come back to Halo mode.

#### Auto fit

Measures the halo under a rough marking and sets everything else: the ellipse (centre, axes and angle, from where the halo's rim is found in 16 directions), the star position and radius, the feathering, the strength and the midtones balance. Nearby stars and nebulosity are rejected rather than fitted. Off the optical axis the star is chosen where a reflection's geometry puts it, not only by brightness. When the fitted halo turns out to be centred on its star and has no real edge, Auto fit checks whether that light is in fact the star's own glow: the glow is measured in rings about the star and taken out, and the halo is looked for again, off the star's centre — it is kept only if that picture explains the light better. If the marking is smaller than the halo the search region is widened automatically. Anything that cannot be measured confidently is left alone, and each decision is explained in the **Messages** panel.

### Radial profile

The plot shows the halo's measured excess over the background, ring by ring, from the centre (left) out to the measured reach (right). The light vertical line is the ellipse's rim (ρ = 1), the others mark every half ellipse.

- **White** — what was measured (normalised to its peak).
- **Green** — what will be subtracted (Subtract model), or the mask (midtones). Dim green curves are the per-direction curves when **Follow rim** is on.

The caption under the plot reports the halo's peak in noise units, what happened to the star, how the fit went, and gives a **Warning / Fix** pair whenever the measurement looks suspicious (the star's wings being measured as halo, a halo tail still above the noise at the reach, a rim too sharp for the model…). Read it: it usually says exactly which control to move.

| Control | What it does |
|---|---|
| **Measure to (× ellipse)** `1.5 – 4`, default 2 | How far out the halo is measured — and how far the correction can reach. The background is taken from the outer band, so raise it when a corrected halo keeps a faint outer ring: that ring is halo tail being counted as background. |
| **Fit model** (on) | Fits a smooth, non-negative curve to the rings instead of subtracting them point by point. It cannot leave an edge, it repairs a halo marked too tightly for its own tail, and it passes under a star spike rather than following it. |
| **Sharp rim** (off) | Lets the fitted curve follow a hard outer edge. Tick it when a corrected halo keeps a thin *dark* ring at its boundary with a faint *bright* rim just inside — the pair no Strength setting removes. It only acts when the edge is measurably sharper than the curve can already draw (about an eighth of the marked radius); the caption says whether it did anything. Needs Fit model. |
| **Follow rim (azimuthal)** (off) | Lets the correction vary around the halo as well as outward (32 directions, each with its own amplitude and radial scale). Use it when a corrected ring comes out uneven — brighter arcs on one side, or a polygonal outline from the optics. On an even halo it only adds noise. |

### Mask

| Control | What it does |
|---|---|
| **Feathering (sigma)** `0 – 250 px`, default 8 | Midtones mode only: how softly the ellipse mask fades, in pixels. A halo has no hard edge, so neither should the mask — a few percent of the halo radius usually disappears into the background. |
| **Show mask** | Blocks the preview where the mask (or the model) is solid and fades it back in through its edge, so the falloff can be judged against the halo underneath. |
| **Profile mask** | Midtones mode only: shapes the mask from the measured profile instead of the ellipse, so an annular or wavy halo is blended the way it really falls off. The midtones balance then sets headroom rather than strength: raise it until the green curve stops flattening against the top of the plot. |

### Star protection

| Control | What it does |
|---|---|
| **Model the star** (on) | Fits a Moffat profile (elliptical off-axis, with an aureole when there is one) to the star at the marker and takes it out of the measurement, so the star's own light is not mistaken for halo. Its brightest core is not measured at all. When the star sits off the halo's centre, the star's extended glow is also measured in rings around the star; outside the star **Radius** that glow is removed together with the halo, rolled off smoothly so the star keeps its shape. |
| **Protect the star** (off) | Leaves a hole in the correction at the star marker: nothing is subtracted (or darkened) inside it. If the star can be neither modelled nor excluded, this hole is opened automatically. |
| **Radius** `0 – 2000 px`, default 16 | How much of the star to keep — the amber circle. It is also the smallest radius the fitted star model reaches. Auto fit sets it from the star's footprint. |
| **Feathering** `0 – 100 px`, default 2 | How softly the protected circle fades in. 0 gives a hard circle. The hole is grown by 2.5 σ so the feathering does not eat into the star. |
| **Star X / Star Y**, **Center** | Star position along the ellipse's own axes, as a fraction of the semi-axis (0 = centre, 1 = rim); it rotates with the ellipse. **Center** puts the star back at the centre. |

### Correction

| Control | What it does |
|---|---|
| **Subtract model** (on) | Takes the halo's own brightness away instead of darkening through a mask. Nebulosity inside keeps its brightness, the star keeps its flux, the sky beyond the model is untouched, so it cannot leave a ring. Unticked, the midtones blend is used. |
| **Strength** `0 – 1.2`, default 0.8 | Fraction of the measured halo to subtract; 1.0 removes all of it. If 1.0 looks wrong the measurement is wrong, and the plot will show it. Lower it when the model overestimates the halo; push a little past 1 when a faint outer ring is left. Auto fit lowers it below 1 when one side of the halo is thinner than the median model. |
| **Tail** `0 – 1`, default 1 | How much of the halo's faint outer tail to remove. Lower values leave the soft glow the halo sits in — outside the ellipse and, at the same level, under it — while the halo's body still comes off. Lower it when the correction darkens a wide circle around the halo, or leaves a dark band just outside it (0 to 0.3 is usual). |
| **Reduce texture** (off), **Texture** `0 – 1` | After the subtraction, smooths the mottled structure left inside the halo (the ghost's own rim and blotches, which a smooth model cannot remove) down to the texture of the background annulus. Details of 4 to 32 px are reduced; the pixel-scale noise and every star are left as they are. Real nebulosity of that size inside the halo is reduced with it — leave it off where the halo sits on structure you want to keep. 1 matches the annulus's texture; it never goes below it. |
| **Midtones** `0 – 1`, default 0.5 | Midtones mode only: how hard the halo is darkened through the mask. 0.5 changes nothing, higher darkens. |

### Buttons and settings

- **Live preview** — shows the correction on the preview (only the halo's neighbourhood is recomputed). **Hide ellipse** hides the marking to see the result unobstructed.
- **⚡ Blast Halo** — subtracts the halo from the working image as one step, then clears the marking for the next halo; the settings are kept. It runs in the background and the dialog waits until it is done.
- **Undo / Redo** — the dialog's shared ring: a blast is taken back like a heal or a line.
- **Reset** — every mode's settings back to their factory values, the halo's included (Subtract model, Strength 0.8, Tail 1, Fit model and Model the star on, Measure to 2…). The marking stays.
- **Remembered settings** — the halo settings (not the marking) are kept between sessions.
- **Messages** — Auto fit decisions, warnings before a blast (e.g. the model's core is the star itself, or pixels clamped at zero) and what each blast did.

### Tips

- **Halos are rarely centred on their star.** Mark the halo, not the star, then drag the amber marker onto the star (or let Auto fit do both).
- **Several passes.** A stubborn rim left by the first pass can be removed by a second, tighter marking on the result. Increase the star feathering on later passes for smoother transitions, and enlarge the star radius to protect what is already done.
- **Thin dark ring + faint bright rim at the edge** → tick **Sharp rim**.
- **Faint outer ring left** → raise **Measure to**, or Strength slightly above 1.
- **Dark band around the halo** → lower **Tail**.
- **Uneven, polygonal or one-sided halo** → **Follow rim**.
- **Micro-lens reflections and other shapes** the radial model cannot describe: use the midtones mode with **Profile mask**, or combine with **Protect the star**.
- **Small leftovers** after a blast (a star spike crossing the rim, a blotch): switch to **Blemish Blaster** and heal them in the same session.
- The main window's mask, if any, is not used: the halo model is its own mask.

## 8. Technical details

*All processing on float32 \[0, 1\]. The dialog displays a 3-channel copy of the working image regardless of source depth; on Apply, mono originals are collapsed back to a single plane.*

### 8.1 Blemish healing algorithm

Every pixel inside the circle is rewritten, and none of them is ever read: whatever is in there (a star, a streak, a smudge, a reflection, a gradient line) is treated as bad. Let `Ω` be the disk of radius `r` at the click, `T` the image, and `S` the image shifted by a source offset, i.e. one disk copied from elsewhere. The heal is

```math
\mathrm{out} \;=\; S \;+\; M\,,\qquad \nabla^{2} M \;=\; 0\;\;\mathrm{in}\;\Omega\,,\qquad M \;=\; T - S\;\;\mathrm{on}\;\partial\Omega
```

The membrane `M` is the smoothest surface that bends the copied disk's edge onto the image's own edge values. The result therefore equals the image exactly at the circle's edge, with no seam, no ring and no level step. Inside, the copy keeps its own texture and grain, and the healed disk is not smoother than its surroundings. This is gradient-domain (“healing brush”) cloning, after Pérez, Gangnet & Blake (2003). `M` is solved by multigrid (red-black Gauss–Seidel V-cycles) to 10<sup>−6</sup> of the edge values' range, about 0.05 s for a 142 px circle.

#### Choosing the source

112 candidate sources sit on four rings at 2.3, 3, 4 and 5.5 times the radius from the click. Neither a copied disk nor its edge band can overlap the circle, and candidates that would leave the image are skipped. Before scoring, the circle in the scoring image is pre-filled with the membrane of its own edge values, so no filter can drag the defect out of the circle. Each candidate is then scored from pixels outside the circle only, on a grid reduced so the circle is about 20 px in radius:

- **Edge band** — the ring just outside the edge, smoothed, target against source, after removing a plane (the membrane absorbs a level and a tilt for free): how far the membrane would have to bend.
- **Structure** — mid-scale structure inside the source disk against the structure the surroundings predict at each spot, which is the edge band's local structure energy interpolated into the circle. A quiet spot must not receive a blob, a filament or a star.
- **Grain** — fine-scale noise inside the source disk against the edge band, at full resolution, for the best six.

Colour images use one source for all three channels, scored on their mean. If no candidate fits in the image (a circle that is a large part of the frame), the circle is filled with the membrane of its own edge values alone: smooth, without grain.

#### Feather and opacity

The membrane matches the edge's level but not its slope. When the defect's glow runs on past the circle, the image outside keeps falling while the healed inside stays flat, and that bend in the profile reads as a disc. Feather `f` therefore grows outward: the disk of radius `R` is healed as above (source search included), and the heal's weight `w` is the opacity `o` inside the circle, falling smoothly to zero at `R`:

```math
R \;=\; r\,(1 + f)\,,\qquad w(d) \;=\; o\;\mathrm{smoothstep}\left(\frac{R - d}{R - r}\right)
```

A feather inside the circle would blend the defect back in, which was the old heal's main source of rings. A plain cross-fade of two independent noise fields also lowers the grain, by up to 1/√2 at `w = 0.5`, which shows as a smooth ring. So only the smooth part (a 1.5 px Gaussian blur, marked with a bar) is cross-faded, and the fine part (the rest, marked with a tilde) is mixed with weights normalised to keep its variance:

```math
\mathrm{out} \;=\; \bar{T} + w\,(\bar{H} - \bar{T}) \;+\; \frac{(1 - w)\,\tilde{T} + w\,\tilde{H}}{\sqrt{(1 - w)^{2} + w^{2}}}
```

where `H` is the heal. Where the heal is used in full, `T` is replaced by `H` before blurring, so even the blur never reads the circle's contents. Opacity uses the same blend. On a real SII master, a star whose halo ran to about twice the circle left a visible disc at Feather 0 and none at 50–100 %. With synthetic junk that spills past the circle, the smooth-scale error fell from 4.3 σ (Feather 0) to 2.9 (50 %) and 2.2 (100 %); with junk contained inside the circle it rose from 0.9 to 1.7 and 2.0, because good pixels in the band are partly rebuilt. The grain in the band stays at 0.99 of the surroundings.

A circle that runs off the image is healed with the image border treated as a free (zero-slope) edge. Each heal touches only the bounding box of the disk out to `R`, which is also what undo stores, and runs on a background thread.

Patch-based synthesis (PatchMatch, as in Photoshop's Content-Aware Fill) was tested on real data and lost. Noise dominates its patch distances, so it prefers the quietest, darkest patches and fills with flat discs.

### 8.2 Linear healing algorithm

The user's path (two endpoints and an optional bend handle) is converted into a sequence of straight sub-segments. When bent, the path is a quadratic Bézier through endpoints `A`, `B` and a control point computed so the curve passes through the user's handle `m` at `t = 0.5`:

```math
\mathbf{M} \;=\; 2\,\mathbf{m} \;-\; \frac{1}{2}(\mathbf{A} + \mathbf{B})
```

```math
\mathbf{B}(t) \;=\; (1-t)^{2}\mathbf{A} \;+\; 2(1-t)t\,\mathbf{M} \;+\; t^{2}\mathbf{B}
```

The curve is discretised into `n = clip(arclen/24, 4, 64)` vertices; each pair of consecutive vertices becomes a straight sub-segment with its own local tangent. Full-line mode adds two more sub-segments: a ray from `A` along `−`end-tangent to the image border, and a ray from `B` along the far end-tangent to the border.

Each sub-segment is healed in its own local frame of orthonormal coordinates `(ŵ, ń)` along and perpendicular to the segment:

```math
t = (\mathbf{q} - \mathbf{p}_0)\cdot\hat{\mathbf{u}}\,,\qquad s = (\mathbf{q} - \mathbf{p}_0)\cdot\hat{\mathbf{n}}
```

```math
\mathrm{band} \;=\; \{\mathbf{q} \;:\; |s(\mathbf{q})| \leq T/2\}
```

Caps are rounded at true endpoints (first/last sub-segment under Segment mode); joints between internal sub-segments are flat and overlap each other by half the thickness so the stroke doesn't seam visibly along a bent path.

Within each sub-segment, SASpro samples the target band and six offset slabs at `±T`, `±2T`, `±3T` perpendicular to the segment (via `cv2.remap` with reflect border). For each column `t`, the three offset slabs whose medians most closely match the target column's median are selected and used as the heal source — the same two-level median idea as the blemish mode, but applied column-wise along the segment so a curved path can heal differently at each t.

```math
\mathrm{offsets} \;=\; \{\pm T,\;\pm 2T,\;\pm 3T\}
```

The heal is blended in with a weight that is the opacity `o` in the middle of the band and ramps linearly to zero at its edges over the feather share `f` of the half-width:

```math
\alpha \;=\; o\;\mathrm{clip}\left(\frac{T/2 - |s|}{f\,T/2},\;0,\;1\right)\,,\qquad \mathrm{out} \;=\; \mathrm{orig} \;+\; \alpha\,(\mathrm{heal} - \mathrm{orig})
```

When sub-segments overlap at joints, a “keep-strongest” rule writes to the output only where the current sub-segment's α exceeds whatever a previous sub-segment already wrote — so the heal doesn't double-blend along the join line.

### 8.3 Banding reduction algorithm

Vertical banding is handled by transposing the array, running the horizontal algorithm, then transposing back. The horizontal algorithm operates per channel and per row.

Let `g` be the channel's global median and `I` the full channel. The robust background sigma uses mean (not median) of absolutes to match Georg's original script bit-for-bit:

```math
\sigma_{\mathrm{rob}} \;=\; 1.4826\,\cdot\,\mathrm{mean}\!\left(|I - g|\right)
```

With Protect highlights on, the per-row median is computed over only those pixels at or below a threshold:

```math
m_r \;=\; \mathrm{median}\!\left\{ I_{r,c} \;:\; I_{r,c} \leq g + \sigma\,\sigma_{\mathrm{rob}} \right\}
```

Rows with no pixels at or below the threshold fall back to `g` (which makes `fixr = 0` for those rows). The correction and application are:

```math
\mathrm{fix}_r \;=\; (g - m_r)\,\cdot\,\mathrm{amount}\,,\qquad I'_{r,c} \;=\; \mathrm{clip}\!\left(I_{r,c} + \mathrm{fix}_r,\;0,\;1\right)
```

Which is to say: each row is additively shifted so its surviving (dim) pixels sit at the global median, scaled by the amount slider. Rows whose medians already match the global sit still; rows that are anomalously dim or bright get pulled back by the same amount end-to-end, which is exactly the right fix for a readout-induced constant offset per row.

#### Sort-based masked median speedup

The naive implementation of `median(row where row ≤ threshold)` is `np.nanmedian` on a masked copy. SASpro ports Georg's JS code to a vectorised numpy formulation that is 4–7× faster on typical astro-image sizes while producing bit-identical results: for each row count the survivors `nr = |{c : Ir,c ≤ threshold}|`, sort every row ascending (so survivors occupy positions `[0, nr)`), and index out the median positionally with an odd/even case split.

### 8.4 Auto-stretch preview

Purely display-side. On every image refresh, if the checkbox is on, the stretch parameters are measured on the working image (`display_stretch_params`, with the Target Median and Linked settings) and applied (`apply_display_stretch`) — the same statistical stretch as `stretch_mono_image` / `stretch_color_image`, bit for bit. The result goes into a separate display buffer; the working image used by the healers is never touched. Halo mode's live preview patch is stretched with the same measured parameters, so it matches the pixels around it.

### 8.5 Undo/redo patch system

Each operation records a tuple `(y0, x0, prev)` where `prev` is a copy of the pre-op image bytes in the affected rectangle. For blemish heals this is just the brush bounding box plus the 1.5r sampling padding; for linear and banding it's the whole image. Undo swaps the current pixels in that rectangle with the saved copy and pushes the forward-direction patch into the redo ring; redo is the mirror operation. The ring is bounded at 20 entries to cap peak memory.

An eraser stroke records a list of such patches instead: one per 64×64 tile the stroke touched, copied before its first dab there (the tiles never overlap). Undo and redo walk the list.

### 8.6 Halo model

#### Measurement

Pixels around the ellipse are mapped to the ellipse's normalised radius ρ (1 on the marking) and direction θ. A tilted plane is fitted robustly (2.5 σ clipping) to the outer band `1.45/2 · reach ≤ ρ ≤ reach`; its MAD gives the noise. The excess over that plane is binned into 72 rings (scaled with the reach) and 32 directions, with a median per cell. On a mono image the measurement and the correction run on one plane, which fills all three display channels.

#### Star model

The star at the marker is re-centred (centroid, then the centroid of its half-maximum contour) and fitted with a Moffat core `A (1 + r²/α²)−β` plus a pedestal on its own median profile, its saturated (flat-topped) core left out. The fit region grows until it covers twice the star's visible span.

- **Elongated stars.** Off the optical axis the star may be stretched by the optics: its axis ratio is searched from 0.35 to 1 along the direction from the frame centre, each candidate scored on the residuals in ring × sector cells.
- **Joint core + aureole.** When the plain core fit runs into the edge of its α/β range, core, aureole and pedestal are fitted together.
- **Aureole.** Once the halo has been measured, the star is fitted again on what is left after taking the background plane *and* the measured halo away; a second, wider Moffat component (the aureole) is kept when it lowers the residual by at least 25 % and stays physically plausible. The halo is then measured again with it.
- **Acceptance.** A fit is declined (and the caption says why) when the star is at the frame edge, will not settle on one position, is too faint, its width hits the search range, its profile is shallower than a star can be, it tries to claim the halo's own core, or it does not match the light.
- The fitted star is subtracted from the samples, and the region where it is brighter than 30 σ (or saturated) is not measured at all. If the star cannot be fitted but is clearly there, its samples are simply dropped within a safe radius instead.
- **Recentred frame.** When the star sits just off the ellipse's centre (less than two rings), the inner rings are re-centred on the star and blend back to the ellipse's centre further out, both for the measurement and for the subtracted model.
- **Star glow.** When the star sits well off the halo's centre, its remaining glow is measured in rings around the star (dimmest direction) and, outside the star Radius, removed together with the halo.

#### Fitted model

The ring medians are fitted with a sum of Gaussian bumps spaced 0.05 in ρ plus two broad tail bumps and a free background offset (which recovers the halo light the background annulus contained). The solve is non-negative (active set), regularised for smoothness and for a clean fall to zero past the rim, and robust (six Tukey-biweight passes, so a spike or a nearby star does not pull the curve). **Sharp rim** adds narrower bumps across a detected edge only. Per-channel amplitudes are fitted on colour images, so a coloured halo comes off with its own colour.

#### Correction

```text
subtract:  out = max(0, x − strength · gain_c · model(ρ, θ) − texture)
midtones:  out = x + (mtf(x, m) − x) · mask
           mtf(x, m) = (m − 1) x / ((2m − 1) x − m)
```

The **Tail** control replaces the model beyond its knee by a level held at the knee value, and removes only `tail ×` that level. **Reduce texture** works on the 4–32 px à trous wavelet layers of the subtracted result, with stars masked and filled, attenuating each layer where its local RMS exceeds the background annulus's. A blast writes only the rectangle the model reaches, and that rectangle is what Undo keeps.

> **Credits.** The **Banding Blaster** algorithm is a port of **CanonBandingReduction.js v0.9.1** by **Georg Viehoever** (PixInsight JavaScript, GPLv3, 2009–2013). All credit for the row-median-subtraction method with robust-sigma highlight rejection goes to Georg; SASpro's port is a straight translation to Python/NumPy with a sort-based masked-median speedup and vertical-direction support added. The port is also GPLv3. The **Linear Blaster** (perpendicular-offset band heal with Bézier bending, full-line extension, and column-wise match selection via `cv2.remap`) is SetiAstro's own design and implementation, originally for SetiAstro Suite v2 and extended for SASpro. The **Blemish Blaster** heal is SASpro's own implementation of gradient-domain cloning (Pérez, Gangnet & Blake 2003), with its own source scoring and multigrid solver. It replaced the SetiAstro Suite v2 hex-neighbour median heal. The **Halo Blaster** was contributed by **Jérémie Klein** (grm, GitHub pull request #155) as a stand-alone tool and folded into this dialog as a mode. It is SASpro's own Python implementation; its behaviour and controls follow the approach of the *HaloHalo* script for PixInsight by apeia.eu: an elliptical marking, a halo measured in rings and a fitted radial model subtracted with a live preview.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
