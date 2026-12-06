SASpro's lucky-imaging stacker, in one window: open a planetary video or image sequence, mark what to track, score every frame for sharpness, keep the best, align them with a whole-frame shift plus a local warp measured at many alignment points, optionally correct field rotation, atmospheric dispersion and the planet's own rotation, and stack with quality weights or drizzle. The **Batch Planetary Stacker** runs the same engine over many files with these settings.

> **SASpro-exclusive tool.** The Planetary Stacker is an original **SetiAstro Suite Pro** implementation by **Franklin Marek**. The quality metric (variance of in-mask Laplacian plus feature-richness, log-compressed and half-pedestal corrected), the three-phase bootstrap-to-Welford-style transition between coarse and fine alignment, the SSD-prepared-reference hill-climb refinement with slice-overlap SSD evaluation (no warp per candidate), the reference-locked coarse surface tracking with keyframe-boundary parallel chunking that prevents frame-to-frame drift, the MAD-based AP outlier rejection with dense inverse-distance displacement fields, the two-pass hysteresis-gated field rotation search, the per-channel chromatic dispersion correction, the planet derotation that measures the spin axis and direction from the clip itself, the Export-Aligned-SER workflow for fast re-stacking, the interactive quality graph, the in-view alignment-point editing and Blink frame review, the FFT-based Bayer detection for videos and the trim-to-SER export are all built from the ground up for SASpro's planetary pipeline.

> **Workflow**<br> **Open Clip…** → **(1) Align** — pick a Tracking mode; put the ROI around the planet (**Fit to Planet**), or mark a surface anchor for the Moon or Sun. → **(2) Analyze** (optional) — score every frame, build the reference, place alignment points, measure each frame's shift. → **(3) Select frames** (optional) — set Keep %, look at the quality graph, edit the points, reject bad frames in **Blink**. → **(4) Stack** — the kept frames, weighted by quality, with optional drizzle and planet rotation.<br> **Stack** runs whatever is missing first: Analyze when there is no analysis or a setting it uses has changed, a re-align when the points changed. For a quick stack, open a clip, click **Fit to Planet**, then **Stack**.

> The quality metric that drives frame ranking, computed per frame on a downsampled mono preview:
>
> ```math
> Q = 0.70 \cdot \log\!\left(1 + 10^4\,\sigma_{\mathrm{lap}}^2\right) + 0.30 \cdot \frac{\overline{\|\nabla I\|}_M}{\max_M \|\nabla I\|}
> ```
>
> — variance of the in-mask Laplacian (log-compressed) for sharpness, plus the mean-over-max of the in-mask gradient magnitude for feature richness. §14.1 derives it. Scores are then half-pedestal-corrected and used both for ranking (which frames to keep) and as weights at stack time.

> **Contents**<br> [1. The window](#1-the-window)<br> [2. Opening a clip](#2-opening-a-clip)<br> [3. The view](#3-the-view)<br> [4. Frames mode](#4-frames-mode)<br> [5. Step 1: Align](#5-step-1-align)<br> [6. Step 2: Analyze](#6-step-2-analyze)<br> [7. Alignment Points mode](#7-alignment-points-mode)<br> [8. Step 3: Select frames (quality graph, Blink)](#8-step-3-select-frames)<br> [9. Step 4: Stack (drizzle, planet rotation)](#9-step-4-stack)<br> [10. Export Aligned SER](#10-export-aligned-ser)<br> [11. Result and output](#11-result-and-output)<br> [12. Trim, Calibration, Display](#12-trim-calibration-display)<br> [13. Batch Stack, Reset and closing](#13-batch-stack-reset-and-closing)<br> [14. Technical details](#14-technical-details)<br> [14.1 Quality metric](#141-quality-metric)<br> [14.2 Reference frame](#142-reference-frame)<br> [14.3 Alignment points](#143-alignment-points-autoplace)<br> [14.4 Planetary centroid tracker](#144-planetary-centroid-tracker)<br> [14.5 Surface coarse tracking (anchor, whole-frame search)](#145-surface-coarse-tracking-anchor-template-whole-frame-search)<br> [14.6 AP phase correlation](#146-ap-phase-correlation)<br> [14.7 SSD gradient refinement](#147-ssd-gradient-refinement)<br> [14.8 Multi-scale AP combination](#148-multi-scale-ap-combination)<br> [14.9 MAD outlier rejection](#149-mad-outlier-rejection)<br> [14.10 Dense displacement field](#1410-dense-displacement-field-inverse-distance-interpolation)<br> [14.11 Field rotation search](#1411-field-rotation-search)<br> [14.12 Chromatic dispersion](#1412-chromatic-dispersion-correction)<br> [14.13 Planet derotation](#1413-planet-derotation)<br> [14.14 Drizzle](#1414-drizzle)<br> [14.15 Quality-weighted stacking](#1415-quality-weighted-stacking)<br> [14.16 Flat-field calibration](#1416-flat-field-calibration)<br> [14.17 Sources and Bayer detection](#1417-sources-and-bayer-detection)<br> [14.18 Even ROI and coordinates](#1418-even-roi-and-coordinates)<br> [14.19 Display tone](#1419-display-tone)

## 1. The window

One window with three columns:

- **Left, the clip:** **Open Clip…**, a description of the clip, **Debayer** and **Bayer pattern**, and three folded sections: **Trim**, **Calibration** (master flat) and **Display**. **Batch Stack…** sits at the bottom.
- **Middle, the view:** one image view with four modes, picked with the buttons above it: **Frames**, **Alignment Points**, **Blink** and **Result**. A strip under the view holds the controls of the current mode; under that are the quality graph and the folded **Log**.
- **Right, the steps:** four numbered cards, **1 Align**, **2 Analyze**, **3 Select frames** and **4 Stack**, with the advanced settings folded. **Analyze** and **Stack** are pinned at the bottom with the progress bar.

Each card shows its state on the right: *Not run yet*, *✓ 2400 frames*, *Settings changed: run again* (a setting the analysis used has changed since), *Points changed: re-align*, *Anchor needed*, *✓ Stacked*. A folded section shows a one-line summary of its settings, so nothing that is on hides behind a fold. The columns and the view/graph split can be resized by dragging their dividers; the window remembers its size, the dividers and which sections were open.

The window is non-modal: SASpro stays usable while it is open, and stacks open as new images in the main window.

## 2. Opening a clip

Click **Open Clip…** and pick one video file, or select several images to load them as a frame sequence, sorted by file name. You can also drop files on the window.

| Category | Extensions | Notes |
|---|---|---|
| SER video | `.ser` | The planetary capture format; carries pixel depth, colour ID and usually per-frame timestamps. |
| Other video | `.avi`, `.mp4`, `.mov`, `.mkv` | Decoded frame by frame. A raw Bayer video is detected when it opens (§14.17): the pattern is set to RGGB and a note says so. |
| Image sequence | `.tif`, `.tiff`, `.fit`, `.fits`, `.fz`, `.xisf`, `.png`, `.jpg`, `.bmp`, `.webp`, camera RAW | Every frame is read through SASpro's image loader (full bit depth, header, Bayer pattern), with a progress bar. |

The description under the button gives the file name, size, frame count, bit depth, colour type, the kind of source, and whether frame times are known (SER timestamps or a video frame rate: planet rotation needs them, §9). The last folder is remembered.

- **Debayer (color camera)** converts raw one-shot-colour frames to RGB for the view, the analysis and the stack. Off treats them as mono. No effect on mono data.
- **Bayer pattern**: **Auto** reads the pattern from the SER header. A video carries none, so a detected mosaic gets RGGB; if the colours look wrong, pick your sensor's pattern.

## 3. The view

> **Zoom & pan:**<br> 🖱️ **Drag** (left or middle button) — pan.<br> 🖱️ **Mouse wheel** — zoom at the cursor. On a trackpad, two-finger scrolling pans and pinching zooms; **Ctrl**+scroll (**⌘**+scroll on a Mac) zooms too.<br> **Zoom Out** / **Zoom In** / **1:1** / **Fit** buttons right of the mode buttons; the zoom level is shown beside them.<br> Past 200 % the view shows real pixels, not an interpolated blur.

Each mode keeps its own zoom and position: zoom into a feature in Blink, look at the result, come back, and Blink is where you left it.

| Mode | Shows | Available |
|---|---|---|
| **Frames** | The clip, frame by frame, at full frame size, with the ROI box (the area outside it dimmed), the surface anchor (blue) and the planet centre (yellow cross). | Once a clip is open |
| **Alignment Points** | The analysis's reference image with every alignment point; add and remove points with the mouse (§7). | After Analyze |
| **Blink** | The frames that will be stacked, aligned, best first; reject bad ones one by one (§8). | After Analyze |
| **Result** | The last stack (§11). | After Stack |

A mode with nothing to show yet is dimmed. Clicking it stays where you are and points at what to run first (Analyze or Stack); its tooltip says the same. **Review in Blink**, **Edit Points**, **Set Disk…** and **Export Aligned SER…** do the same before Analyze.

## 4. Frames mode

The slider under the view moves through the clip; **▶** plays it in a loop at about 30 frames per second. After Analyze the strip also says where the frame on screen ranks (*quality rank 7 of 2400 · kept*), and the quality graph marks it with a cyan line.

> **Frames mode keys** (click the view first so it has the keys):<br> **←** / **→**, **PgUp** / **PgDn** — previous / next frame.<br> **Home** / **End** — first / last frame.<br> **Space** — play / pause.<br> **Esc** — cancel Draw ROI or Draw Anchor (it never closes the window).<br> **Shift+drag** — draw the ROI. **Ctrl+Shift+drag** (on a Mac **⌃⇧-drag** or **⌘⇧-drag**), or **Shift + right-drag** — draw the surface anchor.

**Zoom to ROI** zooms the view onto the ROI box. The view is drawn with the Display settings (§12); they never change what is tracked or stacked.

## 5. Step 1: Align

### Tracking

- **Planetary** — follows the planet's brightness centre (§14.4), drawn as the yellow cross. For Jupiter, Saturn, Mars, Venus. **Threshold** (0–1, default 0.05) is the brightness above which pixels count toward the centre: lower takes in the dim limb, higher the core only. Watch the cross while you change it; it should sit steady on the disk as you scrub.
- **Surface** — follows a patch you mark, the **anchor**, searched for over the whole frame so jumps are followed (§14.5). For the Moon, the Sun, or a target that fills the frame. Click **Draw Anchor** (it turns blue, and a note at the top of the view says what to do; **Esc** cancels) and drag a box around a distinctive, high-contrast feature (a crater rim, a sunspot group, a filament tip) away from the frame edge; frames where it is out of view are dropped. The line above the button shows the anchor's size and position; **Clear** beside it removes it. Small anchors are grown to at least 32 px (or 12 % of the frame's short side), and each side is capped at 60 % of the frame so there is room to search. The card says *Anchor needed* until one is set, switching to Surface without one points at Draw Anchor, and Stack asks for it.
- **Off** — no alignment: frames are stacked where they are. For a clip that is already aligned, such as an exported aligned SER (§10).

### ROI

The ROI (region of interest) is the green box: only the area inside it is analyzed and stacked. That is faster, and it keeps other bright objects (a moon of Jupiter, a star) out of the tracking. The line above the buttons says what is in use: *ROI: whole frame*, or the box's size and position. To set it:

- **Fit to Planet** (Planetary tracking) — finds the planet in seven frames spread over the clip and puts the box around all of them, with a margin for drift.
- **Draw ROI**, then drag a box on the view. The button turns blue and a note at the top of the view says what to do; **Esc** cancels. **Shift+drag** on the view does the same at any time in Frames mode.
- Once a box is set, its **x**, **y**, **w**, **h** (full-frame pixels) appear below the buttons; type in them to adjust it.

**Clear** removes the ROI: the whole frame is used again. ROI values are always even, so a Bayer mosaic keeps its colour phase (§14.18). The anchor is drawn and kept in full-frame pixels, so moving the ROI never moves it off its feature; while an ROI is set, the anchor must lie inside it.

### Corrections (folded)

- **Correct field rotation** — also corrects each frame's small rotation, as on an alt-az mount without a field rotator, turning about the planet centre (Planetary) or the anchor (Surface). **Largest rotation** (1–45°, default 10°) is the search range: raise it for long clips. A two-pass coarse/fine search with a hysteresis quality gate (§14.11); frames that fail it are not rotated and fall out of the keep set.
- **Correct atmospheric dispersion** — Planetary tracking with Debayer on: lines up red and blue on green per frame, removing the colour fringes the atmosphere adds to a low planet (§14.12). Most useful below about 30° altitude.
- **Center the planet in the output** — Planetary tracking: puts the planet's centre at the centre of the stack instead of where it sits in the reference frame.

## 6. Step 2: Analyze

**Analyze** scores every frame (§14.1), builds the reference (§14.2), places the alignment points (§14.3) and measures each frame's shift, plus its rotation and dispersion when those corrections are on. It is optional: **Stack** runs it when needed. Run it yourself to look at the quality graph, the points or the frames before stacking.

- **Reference**: **Best N frames** (the default: the N sharpest, each aligned to the sharpest, then averaged; N defaults to 10) or **Best frame** (the sharpest frame alone; a little faster). Best N is the default because the alignment points pull every frame onto the reference: one frame carries its own seeing distortion into the stack, an average of N aligned frames does not (§14.2). Surface tracking always uses the first frame.
- **Alignment points** (folded): **Size** (16–256 px, default 64: larger is steadier, smaller follows finer seeing distortion), **Spacing** (default 48 px: below the size, boxes overlap), **Min mean** (0–1, default 0.03: points go only where the reference is brighter than this; raise it to keep them on the bright disk, lower it for a dim limb or terminator), **Scale** (**Single**, or **Multi-scale** at 2×, 1× and ½× the size, combined: slower, steadier when the scene has both fine and coarse detail, §14.8) and **Brute-force fine alignment** (tries every offset within 5 px instead of stepping downhill: slower, for frames that still look misaligned, §14.7).

The analysis remembers the settings it was made with. Change one of them (the clip, ROI, tracking, anchor, debayer, threshold, reference, field rotation, dispersion, centring, flat) and the card says *Settings changed: run again*; Stack then re-analyzes by itself. Settings used only at stack time (Keep %, drizzle, auto-crop, planet rotation) never invalidate the analysis.

## 7. Alignment Points mode

Shows the reference with every point as a green box. Edit the layout here, for example to concentrate points on crater rims or cloud bands, or to take them off a featureless or saturated area:

> 🖱️ **Left click** — add a point.<br> 🖱️ **Right click** — remove the nearest point (within about 60 % of the point size).<br> 🖱️ **Drag** — pan; **wheel** — zoom.<br> **Size** / **Spacing** / **Min mean** in the strip — the same settings as in step 2; a change places all the points again (after a short pause).<br> **Auto-Place** — replace all points with the automatic grid. **Clear** — remove every point, to place them by hand.<br> **Re-align** — measure every frame again with these points.

After an edit the Analyze card says *Points changed: re-align*. Re-align keeps the quality scores and the reference, so it is much faster than Analyze; Stack does it for you when the points changed. When Planet rotation is on and a disk was set by hand, the disk and its axis are drawn here too.

## 8. Step 3: Select frames

### Keep % and the quality graph

**Keep** (0.1–100 %, default 20) is the share of the frames, sharpest first, that go into the stack. Lower is sharper but noisier; 20–30 % is typical, more on steady nights. The card shows how many frames that is.

The quality graph under the view shows every frame's quality *sorted* from best (left) to worst (right):

- **Yellow vertical line** — the Keep cut-off: everything left of it is stacked. **Click or drag** on the graph to move it; Keep follows.
- **Double-click** — shows that frame (in Blink if it is kept, else in Frames mode). The double-click does not move the Keep line.
- **Cyan dashed line** — the frame on screen. **Red ticks** along the bottom — frames rejected in Blink.
- **Dashed grey** — midrange `(min + max) / 2`; **dotted grey** — the median, labelled **Med**.

Reading the curve: a long flat plateau on the left means consistent quality, so a higher percentage is safe; a fast decay means the top few percent are the sharp ones; a knee partway is usually where the seeing broke down: put the cut-off just before it.

### Blink

**Review in Blink** (or the Blink mode button) steps through the frames that will be stacked, best first, each shown aligned (shifted and, with field rotation, turned) the way the stack sees it before the local warp. Reject the ones that look bad despite a good score: a satellite or aircraft across a bright patch, a dropped-sync frame. A rejected frame gets a red border; the card and the graph count it. Blink only removes frames; it never adds frames below the Keep line.

> **Blink keys** (click the view first so it has the keys):<br> **R** or **Space** — reject the frame (or keep it again) and move on.<br> **Backspace** — the same, and go back.<br> **←** / **→**, **↑** / **↓**, **PgUp** / **PgDn** — previous / next. **Home** / **End** — first / last.<br> **Keep All** — put every rejected frame back.

Rejections belong to the frames, so they survive a change of Keep % and a re-align; opening another clip clears them. If every frame inside Keep % is rejected, Stack says so instead of running.

## 9. Step 4: Stack

**Stack** loads each kept frame, divides it by the flat (if any), moves it by its measured shift, turns it (field rotation), turns the planet back (planet rotation), corrects dispersion, applies the local warp from the alignment points, and accumulates it with its quality weight (§14.15) or drops it onto a drizzle grid (§14.14). Frames are warped in parallel.

- **Auto-crop edges** — crops the stack to the area every kept frame covers, removing the border that drift, field rotation and the local warp leave. Leave it off when stacks must match in size (R, G and B stacked separately, for example). With it off, an edge that no kept frame covers is black (no data), and an edge only some frames cover is the mean of those frames: real detail, but noisier than the middle (§14.15).

### Drizzle (folded)

Drizzle (Fruchter & Hook 2002) stacks onto a finer output grid. It can recover detail when the camera undersamples the planet (short focal ratios) and there are many good frames; on well-sampled data or in poor seeing it mostly enlarges blur and noise.

- **Scale**: Off, 1.5×, 2×, 3×, 4×. Time grows with the square of the scale (1.5× about 2.25 times as long, 2× about 4 times).
- **Drop size** (pixfrac, 0.30–1.00, default 0.80): how much of each input pixel lands on the output grid. Smaller is sharper but can leave gaps and noise. About 0.8 at 1.5×, 0.7 at 2× (switching the scale moves the default for you).
- **Drop width** (sigma): the width of each Gaussian drop in output pixels; **Auto** = half the drop size.

### Planet rotation (folded)

Jupiter turns about 0.6° of longitude a minute, so in a long capture its features drift across the disk and smear in a plain stack. **Undo the planet's rotation** turns every frame back, on a sphere, to the reference frame's instant before it is stacked (§14.13). Planetary tracking only.

- **Planet** sets the rotation rate:
  | Planet | Period | Rate (°/min) |
  |---|---|---|
  | Jupiter (System III) | 9.925 h | 0.6045 |
  | Saturn | 10.656 h | 0.5631 |
  | Mars | 24.623 h | 0.2437 |
  | Venus (retrograde) | 243.025 d | −0.001029 |
  | Mercury | 58.646 d | 0.004263 |
  | Uranus (retrograde) | 17.24 h | −0.3480 |
  | Neptune | 16.11 h | 0.3724 |
  | Moon | 27.321661 d | 0.009150 |
  | Custom rate | — | type it in **Rate** |
  For Saturn the planet also sizes the globe inside the rings.
- **Frame rate** — only for a clip without frame times (no SER timestamps, no video frame rate): the capture frame rate, so each frame's time is known. Otherwise *From the clip*.
- **The disk, the axis and the spin direction are measured from the clip.** The disk comes from the reference's limb; the axis and direction from how the features move between the best frames early and late in the capture. So the sign of the rate, the camera's orientation and a mirror diagonal don't matter. The log says what was found and how well it matched.
- **Set Disk…** (after Analyze) — mark the disk and its axis on the reference yourself if the log shows the automatic fit is off. Drag the circle onto the limb, set the radius, turn **Axis PA** until the line lies along the equator, and set **Equator tilt (b/a)**: how open the equator looks, the sine of the tilt of the pole toward you. 0 = the equator seen edge-on as a straight line; Jupiter is near 0.05, Mars and Saturn reach about 0.4. **Auto-detect disk** fills the centre, radius and PA from the limb and leaves the tilt alone (the limb's flattening is a different thing). **Automatic** forgets the hand-set disk. A disk set for one ROI is dropped when the ROI changes.
- **Use the axis from Set Disk** — on by default. Untick it to keep your disk but measure the axis from the clip, which is better for a round disk such as Mars, where the outline shows no axis. Even with your axis, the spin direction is measured.

With planet rotation the stack's time (`DATE-AVG`, and the WinJUPOS name) is the reference instant every frame was turned to. Everything off the disk is left as it is.

## 10. Export Aligned SER

**Export Aligned SER…** (after Analyze) writes a new SER whose frames are already aligned: uint16, at the ROI size. Choose **All frames** or **Kept frames only** (inside Keep %, minus those rejected in Blink), and whether to apply the field rotation correction, the planet rotation and the local warp. Where a frame has no data after its alignment, its edge is written black (0); a **Tracking Off** stack of the exported SER leaves those pixels out rather than averaging them in. Uses:

- **Fast re-stacking.** Open the exported SER here with **Tracking** set to **Off** and click **Stack**: Analyze only scores the frames and places points for the local warp; the shift, rotation and dispersion work is already done. Good for trying Keep %, drizzle or point layouts.
- **Other software** that reads SER.
- **Diagnostics:** open the aligned SER and scrub it to see how clean the alignment is.

## 11. Result and output

A finished stack is shown in **Result** mode, with what went into it (*Kept 480 of 2400 frames · drizzle 1.5× · derotated · 471×462*). With **Open each stack as a new image** ticked (the default) it also opens in SASpro right away; untick it to compare stacks here first and use **Open as New Image** for the one you keep. Each stack is named after its source clip (not after whatever image is active in SASpro) and carries the stacking diagnostics (frames kept of total, tracking mode, drizzle, derotation notes) and a FITS header with everything the capture recorded, which **Save As** writes into FITS and TIFF files:

- **Times (UTC):** `DATE-OBS` / `DATE-END` are the first and last frame of the capture. `DATE-AVG` is the stack's own time: the quality-weighted mean time of the frames that were stacked (with planet rotation, the reference instant every frame was turned to). They come from the SER per-frame timestamps, else the SER header's start time, else the file name. `DATE` is when the stack was made, not the capture.
- **Local time only:** some files record the capture start only on the capture computer's own clock — an AVI's `IDIT` chunk (VfW/AVICap capture programs such as K3CCDTools), or a SER whose header has no UTC date. The file doesn't say which time zone that clock was on, so it is written as `DATE-LOC` (as N.I.N.A. does), never as `DATE-OBS`, and the name gets no WinJUPOS stamp. The Lunar Solver and Lunar Relief read `DATE-LOC` and convert it with *this* computer's time zone, and say so next to the time — correct it there if the video was captured somewhere else.
- **Who and what:** `OBSERVER`, `INSTRUME` and `TELESCOP` from the SER header (fields filled with placeholder text such as `aaaa…` are ignored), `OBJECT` from the file or folder name (Jupiter, Saturn, Mars, Moon, Sun…), `NCOMBINE`, and HISTORY lines naming the source file and where each time came from. FITS sequences also carry their first frame's observational cards (OBJECT, FILTER, EXPTIME, GAIN, site…). AVIs carry their capture program as `SWCREATE` (from the `ISFT` chunk).

When the capture time is known, the image is named the **WinJUPOS way**: a `YYYY-MM-DD-HHMM_T` stamp of the stack's time (UTC, `T` = tenths of a minute), followed by the rest of the source name as your capture program wrote it, then `_stack`. So `2020-10-06-2105_9-Mars.ser` stacks to `2020-10-06-2105_9-Mars_stack` when the stacked frames average to 21:05.9, and the stamp moves if the best frames came later in the capture. A source with no time at all (for example a PIPP output with an empty SER header) keeps the `<source-basename>_stack` name.

The **Log** under the graph records the run: each phase, what was found, the derotation notes and the final kept-of-total count. Its last line shows when it is folded; it opens by itself when a run stops with an error.

## 12. Trim, Calibration, Display

### Trim

Keep a run of frames as a new SER: set **Start frame** and **End frame** (End can't be before Start) and click **Save Trimmed SER…**. The export runs in the background with a progress bar; **Cancel** stops at the next frame. A SER source is copied as is; a video or image sequence is saved as raw Bayer when a Bayer pattern other than Auto is picked, otherwise as 8-bit RGB. When it is done you can open the trimmed file here. Useful for cutting out a satellite pass or dropped frames, or splitting a huge capture.

### Calibration

**Apply master flat** divides every frame by a master flat before analysis and stacking, removing vignetting, dust shadows, Newton's rings and pixel-response differences. **Browse…** picks the flat (and ticks the box):

- `.ser` — a flat video, combined with **Combine (SER flat)**: **Median** (default, ignores outliers such as cosmic-ray hits) or **Mean** (a little smoother on clean flats).
- `.tif`, `.tiff`, `.fit`, `.fits`, `.fits.gz`, `.fz` — a single flat image, used as is.

The flat must match the clip's sensor size and binning. Each channel is normalised to a mean of 1 before dividing, so frames keep their brightness (§14.16).

### Display

How the view shows the data — display only, the analysis and the stack are not affected: **Stretch** (**Linear** as captured; **Levels** between the 1 % and 99.5 % brightness points; **Autostretch**, a strong stretch for faint detail), **Brightness** and **Gamma** (0.3–3.0). The planet-centre cross is computed on the data, not the display, so these never move it (§14.19).

## 13. Batch Stack, Reset and closing

- **Batch Stack…** opens the **Batch Planetary Stacker** with the settings in this window (tracking, ROI, anchor, debayer, Keep %, corrections, alignment points, drizzle drop size, planet rotation; the derotation disk is fitted to each file's own reference). The clip open here is added to its list. The batch window is separate: it keeps running if you close this one.
- **Reset** (lower right) puts every setting back to its default. It leaves the clip's own state alone: the frame, the trim range, the ROI and anchor, the display and the flat.
- Settings are remembered between sessions. Opening another clip resets the ROI to the whole frame and clears the analysis, rejections, result, hand-set disk and anchor.
- **Esc** doesn't close the window (a run, rejections and points would be lost); it cancels a Draw tool. Closing while a run is going asks first; the run then ends on its own in the background and nothing is opened from it.

## 14. Technical details

*The analysis and stacking pipeline, in order.*

### 14.1 Quality metric

Every frame is downsampled to a mono preview (long axis ≤ 512 px) and scored in two components, both computed only over pixels with signal above a **0.05** floor — so empty sky, black background, and off-planet regions don't dilute the score with their uniform noise. Let:

```math
M = \{(x,y)\;:\;I(x,y) > 0.05\}
```

#### Sharpness — variance of the in-mask Laplacian

Compute the Laplacian with a 5×5 kernel (`cv2.Laplacian(ksize=5)`, slightly more noise-resistant than 3), then take the variance over the signal mask:

```math
\sigma_{\mathrm{lap}}^2 = \mathrm{Var}_{M}(\nabla^2 I)
```

Variance (as opposed to mean absolute value) punishes frames where sharpness is spatially *inconsistent* — e.g., half the disc in focus while the other half is soft — which a mean-absolute metric would score the same as a uniformly-slightly-sharp frame.

Variance alone has arbitrary units, so SASpro log-compresses:

```math
S = \log\!\left(1 + 10^4\,\sigma_{\mathrm{lap}}^2\right)
```

which keeps the dynamic range in a comfortable scoring range and prevents one extreme outlier frame from dominating.

#### Feature richness — mean-over-max gradient magnitude

Compute the gradient magnitude via Sobel operators:

```math
\|\nabla I\| = \sqrt{(\partial_x I)^2 + (\partial_y I)^2}
```

then take the mean over the signal mask, normalised by the in-mask maximum:

```math
R = \frac{\overline{\|\nabla I\|}_M}{\max_M \|\nabla I\|}
```

This rewards frames with fine detail distributed across the signal region, as opposed to a single sharp limb edge that would peg the max but leave the rest soft.

#### Combine, half-pedestal-correct, use as weight

Weighted sum (70% sharpness, 30% richness):

```math
Q = 0.70\,S + 0.30\,R
```

After scoring every frame, SASpro subtracts half the minimum from all scores and clips at zero:

```math
Q' = \max(Q - 0.5\,Q_{\min},\;0)
```

This removes the DC pedestal that the log-compression introduces and broadens the relative spread, so differences between good and bad frames are more proportionally meaningful. The adjusted scores are used for both the Keep% ranking and the per-frame weights at stack time (§14.15).

### 14.2 Reference frame

In Planetary mode, the reference is either the mean of the top `N` by quality (**Best N frames**, the default) or the highest-quality single frame (**Best frame**). In Surface mode, the reference is always frame 0 regardless of this setting — because the surface coarse-tracking pass locks every frame to frame 0 as its reference anchor; using a quality-ranked frame instead would make the (0, 0) shift of the reference itself ambiguous.

With **Best N frames**, each of the N frames is aligned to the sharpest one before the mean is taken: its centroid shift (§14.4), polished by the SSD refinement (§14.7), as every frame is. Without that step the mean would be the N frames at N slightly different positions, a reference softer than any of them.

Why Best N is the default: the alignment points (§14.6, §14.10) move each part of each frame onto the reference. A single frame is bent by that moment's seeing, so every frame is pulled onto the same bend and the stack keeps it. In the mean of N aligned frames the seeing bends average out, so the frames are pulled onto the planet's true shape. Best frame is still offered; it saves building the mean.

With **Center the planet in the output**, the reference itself is shifted so the planet's centre sits at the image centre, before the alignment points are placed. The points, the frame shifts and the stack then all refer to the same centred image.

With planet rotation on (§14.13), the N frames were captured at different times, so the planet turned between them. When the stack (or an aligned export with the local warp) is made, the reference is built again with each of the N frames first turned to the reference instant, so the local warp aligns to a reference without rotational smear.

### 14.3 Alignment points (autoplace)

APs are placed on a regular grid over the reference frame. For each candidate position `(cx, cy)`:

- Extract an AP-sized patch centred at that position.
- If the patch fits entirely inside the image and its mean brightness ≥ `ap_min_mean`, accept it.

Grid spacing is `ap_spacing`, which can be less than `ap_size` for overlapping tiles (recommended). If no candidate passes the brightness test (e.g., a very dim target), SASpro falls back to a single AP at the image centre.

### 14.4 Planetary centroid tracker

In Planetary mode, each frame's shift is computed by finding the centre of the planet's bright area and matching it to the reference's. The centre is the mean position of the pixels above the threshold:

```math
x_c = \frac{1}{|M|}\sum_{(x,y)\in M} x, \qquad y_c = \frac{1}{|M|}\sum_{(x,y)\in M} y
```

with `M = {(x,y) : I(x,y) > τ}` and `τ` the **Threshold** setting in step 1 (default 0.05). The pre-threshold image is first smoothed with a Gaussian of `σ = 1.5` to suppress single-pixel noise spikes that would otherwise bias the moments.

Shift is then `(dx, dy) = (ref_cx − cur_cx, ref_cy − cur_cy)`, and the SSD refinement (§14.7) tightens it on every frame: the centre of a thresholded area moves with the limb's seeing and noise, the SSD follows the planet's detail. (Until 2026-12-06 the refinement ran only when the planet filled at least a quarter of the ROI, so a full-frame clip of a small planet never got it.)

### 14.5 Surface coarse tracking (anchor template, whole-frame search)

Surface mode uses a two-stage approach. First, a **coarse** pass finds your anchor in every frame, relative to frame 0. Second, AP phase correlation and the SSD refinement (§14.6–14.7) polish that to the whole field.

#### Why reference-locked rather than frame-to-frame?

Classical approach: find frame *i*'s shift relative to frame *i−1*, chain them. Problem: errors accumulate. Over a long clip, the chain drifts and the final frames end up aligned to an entirely different piece of the Moon than frame 0.

SASpro's approach: match every frame against frame 0's anchor *directly*. Drift cannot happen because the reference never moves.

#### Why search the whole frame?

Wind gusts, mount corrections and a bumped focuser make lunar and solar videos *jump*: the image can move tens or hundreds of pixels between two frames. A search window around the previous frame's position cannot follow a jump bigger than the window, and once it has lost the anchor it settles on the best wrong match inside the window and stays there. SASpro searches the **whole tracking area in every frame**, so a jump of any size is found as long as the anchor is still in view.

#### The pipeline

1. **Template.** The anchor rectangle, taken from frame 0. Very small anchors are grown to at least 32 px (or 12 % of the frame's short side, whichever is larger), and each side is capped at 60 % of the tracking area so there is always room to search. Without an anchor the central half of the frame is used. The tracking area is the ROI plus a 256 px margin, clipped to the frame.
2. **Band-pass.** Each frame is converted to mono and band-passed to remove the terminator, vignetting and transparency changes, so the match follows surface detail rather than brightness:
   ```math
   \mathrm{BP}(I) = G_{1}(I) - G_{8}(I)
   ```
3. **Whole-area search.** `cv2.matchTemplate` with `TM_CCOEFF_NORMED` over the entire tracking area. Big frames are searched at a reduced scale (long side ≤ 480 px) to keep this cheap. The 4 best well-separated NCC peaks are kept as candidates.
4. **Full-resolution refine.** Each candidate is re-matched at full resolution in a small window, and its subpixel position comes from a parabola through the NCC peak.
5. **One path for the whole capture.** A candidate costs `1 − NCC`; moving between consecutive frames costs up to 0.15, in proportion to the distance (full cost beyond 5 % of the frame size). The cheapest path through all frames is chosen (Viterbi). A one-frame excursion to a lookalike crater pays the move twice — out and back — so it must out-score the true match by 0.3 to win. A real jump, where the only strong match is somewhere new, pays once and is followed at once.
6. **Lost frames.** If a frame's chosen match scores below `max(0.2, ½ × the capture's median NCC)`, the anchor is treated as not found — out of view, cloud, a smeared frame. The frame is **dropped**: it moves to the end of the quality order and is never stacked or exported, even at Keep 100 %. The log reports how many.

#### Guard on the polish

The AP and SSD stages start from the anchor track. If they move a frame an *outlying* distance from it — beyond `max(3 px, median + 5 MAD-σ)` of this capture's own polish moves — the polish has settled in a wrong SSD minimum, and the frame keeps its anchor shift. On seeing-heavy data (Hα, for example) the whole-field consensus legitimately sits a few pixels from the anchor, which is why the limit follows the capture rather than a fixed number.

#### Parallelisation

No frame depends on its neighbour's result, so the search runs fully in parallel across a thread pool. Only the path choice at the end is sequential, and it works on a handful of numbers per frame.

### 14.6 AP phase correlation

For every AP on the reference, SASpro computes the per-AP shift that aligns the current frame's corresponding patch to the reference patch via phase correlation. Each AP:

1. Extract reference and current patches at the same location.
2. Downsample both to a common size (long axis ≤ `max_dim = 512`).
3. Phase-correlate:
   ```math
   (m_x,\,m_y) = \mathrm{phaseCorrelate}(\mathrm{ref},\,\mathrm{cur})
   ```
   a first estimate of how far the content moved, and a response value: the point's confidence.
4. Cut the current patch again, at subpixel precision, where its content now sits, and phase-correlate it with the reference patch once more under a Hann window, each patch's window-weighted mean removed. This second pass measures only what is left over, and adds it to the first estimate.
5. Negate (the content moved by `m`, so the frame is moved back by `−m`) and scale back up to full ROI pixels.

Why two passes: two patches cut at the same place share only part of their content. The part that differs, and the hard patch edges, pull a single phase correlation toward zero. On synthetic data with known shifts of up to 3 px, one pass recovered about two thirds of the move (slope 0.66, 0.68 px RMS error); the re-cut second pass gives slope 1.00 and 0.05 px RMS. The confidence stays the first pass's response, so the thresholds that use it keep their scale.

The result is per-AP arrays `(ap_dx, ap_dy, ap_resp)` that get combined into a global shift via the median (for a single global translation) or into a dense displacement field for local warping (§14.10).

### 14.7 SSD gradient refinement

After the coarse translation estimate (from centroid or AP phase correlation), SASpro polishes it by minimising the sum of squared differences between gradient images:

```math
\mathrm{SSD}(\Delta x,\Delta y) = \sum_{(x,y)} \left(G_{\mathrm{ref}}(x,y) - G_{\mathrm{cur}}(x+\Delta x,\,y+\Delta y)\right)^2
```

where `G` is the Sobel gradient magnitude (illumination-robust compared to raw intensity). The optimisation hinges on an aggressive precompute to make per-candidate SSD evaluation nearly free:

#### Prepare the reference once

The reference gradient is computed *once*, cropped to the central 80% to avoid edge artefacts, and cached.

#### Shift the current image once

The current image is shifted by the coarse `(dx_0, dy_0)` *once*, its gradient is computed once, and that cropped gradient is cached.

#### Evaluate candidates by slice-overlap SSD

For each candidate integer offset `(i, j)` in `[−r, +r]`, SASpro computes SSD directly between slices of the two cached cropped gradients — no warps, no FFTs, no new gradients. Just two array views and a subtraction. This is dramatically faster than the typical “warp-then-correlate” approach that most planetary stackers use.

#### Hill climb or brute force

By default SASpro hill-climbs from `(0, 0)` through the 8 integer neighbours, moving to whichever lowers SSD most, until no improvement is found or 6 steps have been taken. This finds the global minimum when the SSD surface is smooth (the usual case). If **SSD refine: brute force** is ticked, the full `(2r+1)²` window is scanned instead, which is slower but robust to multiple local minima.

#### Subpixel polish

Once the best integer offset `(i*, j*)` is found, a separable quadratic fit at `(i*±1, j*)` and `(i*, j*±1)` gives subpixel offsets:

```math
t = \frac{v_{-1} - v_{+1}}{2\,(v_{-1} - 2v_0 + v_{+1})}
```

clipped to `[−0.75, +0.75]`. No additional warps are needed — the four extra SSD evaluations are the same slice-overlap arithmetic as the integer search.

#### Confidence from the SSD surface

Confidence is derived from how sharp the minimum is relative to the surrounding surface:

```math
c = \exp\!\left(-\mathrm{SSD}_{\min}\,/\,\lambda\right)
```

with scale `λ = 0.002`, clipped to `[0, 1]`. A single, very deep minimum gives high confidence; a flat surface or multiple comparable minima give low confidence, which gates downstream stages like field rotation.

### 14.8 Multi-scale AP combination

When **AP scale = Multi-scale**, each AP's shift is computed at three sizes: 2× the base AP size, 1× (the base), and ½×. Each produces its own `(dx_k, dy_k, c_k)`. These are combined into a single AP shift via confidence-weighted average with a slight bias toward the larger scales (which are more stable):

```math
w_k = \max(c_k,\,10^{-3})\,\alpha_k
```

```math
\alpha_{2\times},\,\alpha_{1\times},\,\alpha_{0.5\times} = 1.25,\,1.00,\,0.85
```

```math
\Delta x = \frac{\sum_k w_k\,\Delta x_k}{\sum_k w_k}
```

Combined confidence is the same weighted average over `c_k`. The 1.25/1.00/0.85 weighting is deliberate: large APs give more stable estimates but miss fine detail; small APs catch fine detail but can lock onto noise; the weighted combination gets you the best of both.

### 14.9 MAD outlier rejection

Not every AP produces a usable shift — some may land on featureless patches, saturated highlights, or just drift. SASpro rejects outlier APs via a Median Absolute Deviation (MAD) test, which is robust to the exact kind of extreme outliers that break mean/std-based rejection.

For each component (`dx`, `dy`), among APs with confidence > 0.15:

```math
\mathrm{MAD}_x = \mathrm{median}(|x_i - \mathrm{median}(x)|)
```

```math
z_i = \frac{|x_i - \mathrm{median}(x)|}{\mathrm{MAD}}
```

APs with `z_x > 3.5` OR `z_y > 3.5` are rejected. The surviving set drives the dense displacement field in §14.10.

### 14.10 Dense displacement field (inverse-distance interpolation)

After rejection, the surviving per-AP shifts need to be turned into a smooth per-pixel displacement field so the current frame can be warped into alignment with the reference. SASpro uses inverse-distance-weighted (IDW) interpolation on a coarse grid, then upsamples with cubic interpolation.

At each coarse-grid point `p`, the weight contributed by AP `i` at position `p_i` is:

```math
w_i(p) = \frac{c_i}{\|p - p_i\|^q}
```

with power `q = 2`, confidence `c_i`, and an optional cutoff radius (3× AP size by default) beyond which an AP's weight is zero. The displacement at `p` is the weighted average:

```math
\mathbf{d}(p) = \frac{\sum_i w_i(p)\,\mathbf{d}_i}{\sum_i w_i(p)}
```

The coarse grid is 32×32 (adjusted for aspect ratio); the result is upsampled to full resolution with `cv2.resize(INTER_CUBIC)`. Warping is then `cv2.remap` with linear interpolation and replicate-border behaviour. This correctly handles differential seeing across the disc — one AP may say shift up-left, another may say shift down-right, and the field smoothly transitions between them without any discontinuity artefacts.

### 14.11 Field rotation search

With field rotation correction enabled, each frame's post-translation residual is checked for a small-angle rotation that would further reduce SSD against the reference. The search is two-pass with a hysteresis quality gate.

#### Pass 1 — coarse scan

Sweep angles from `−max_deg` to `+max_deg` in steps of `coarse_step` (default 2°), with a small hysteresis extension so the fine pass can refine against neighbours that fall outside the initial range. For each angle, apply `cv2.getRotationMatrix2D` + `cv2.warpAffine` about the rotation centre (planet centroid or surface anchor), compute the gradient, compute SSD against the cached cropped reference gradient. Pick the coarse minimum.

#### Pass 2 — fine scan

Sweep angles around the coarse minimum in steps of `step_deg` (default 0.5°). Keep the running minimum.

#### Centre crop for speed

Both reference and current are centre-cropped around the rotation centre to at most 640×640 pixels — this bounds the `warpAffine` cost without sacrificing accuracy (rotation signal is strongest near the centre anyway).

#### Hysteresis quality gate

A frame's rotation is only accepted if the SSD at the best angle is lower than both the SSD at `best_angle − hysteresis_steps × step` and `best_angle + hysteresis_steps × step`, by a minimum lift of 0.2% of the best SSD. If the hysteresis check fails, the rotation is set to 0° (no correction applied) and the frame's quality score is set to 0 so it falls out of the Keep set.

#### Subpixel polish

Same quadratic fit as the translation refinement, giving sub-degree angle precision.

### 14.12 Chromatic dispersion correction

Atmospheric refraction depends on wavelength, so at low altitudes a planetary disc shows R and B offset from G — the classic “chromatic fringe”. In Planetary mode with Debayer and dispersion correction both on, SASpro corrects this before the local AP warp.

For each frame (after global translation):

1. Find the G-channel centroid independently.
2. Find the R-channel centroid independently.
3. Find the B-channel centroid independently.
4. Compute the per-channel shift needed to align R and B centroids to G:
   ```math
   \Delta_c = (c_G - c_c),\;\; c \in \{R,\,B\}
   ```
5. Apply those shifts to the R and B planes of the frame; G is unchanged.

This runs at analysis time, so the correction is per-frame rather than a single global offset — which matters because dispersion varies with altitude over the course of a session.

### 14.13 Planet derotation

For a long clip of a fast rotator the planet turns measurably during the capture, smearing features in a plain stack. SASpro turns every frame back, on a sphere, to one instant before it is stacked. The disk is modelled as an orthographic sphere; latitude and longitude grids are built once per stack for the aligned frame, and each frame is resampled with its own longitude turn.

**Frame times.** SER per-frame timestamps, else the video's frame rate, else the **Frame rate** field. Without any, derotation is skipped and the log says why. The reference instant `tref` is the reference frame's time (for a Best N frames reference, the mean time of those N frames), and each frame's turn is

```math
\Delta\lambda_i = \omega\,(t_i - t_{\mathrm{ref}})
```

with `ω` the rate in degrees per minute.

**Disk.** From **Set Disk** when given, else fitted to the reference: the limb ellipse gives the centre and radius (for Saturn the fit spans the rings, so the globe radius is the fitted one divided by the rings-to-globe ratio). With **Center the planet in the output** the disk moves with the planet to the image centre.

**Geometry.** The axis is given as the position angle `PA` of the equator (the long axis of the Set Disk ellipse, clockwise from +x on screen) and the equator's opening `b/a`, which is the sine of the sub-observer latitude:

```math
b/a = \sin|B_{\mathrm{obs}}|
```

(0 = equator seen edge-on). The limb's own flattening is a different quantity, which is why Auto-detect in Set Disk does not copy it into the tilt.

**Spin axis and direction, measured from the clip.** The best frames of the first and of the last third of the capture are averaged (after the global alignment) into an early and a late image. The early image is derotated forward by `ω(tlate − tearly)` for every candidate axis PA from 0 to 360° (the PA also carries the direction), and the PA whose result best matches the late image, by normalised correlation of the fine detail on the inner disk, wins. With an axis from Set Disk only `PA` and `PA + 180°` are tried: the axis is yours, the direction is measured. The result is used when the features drifted at least 1 px at the disk centre and the match improved; then the rate's sign, the camera orientation and any mirroring no longer matter. Less drift than that means too little to matter, and the rate's own sign is used; the log reports the match before and after (for example `0.479 → 0.998 over 5.5 px of drift`).

**Resampling.** For each pixel on the disk, its latitude and longitude are computed, the longitude is shifted by `Δλi`, and the point is projected back to the image; the frame is sampled there with `cv2.remap`. Pixels off the disk, and points that would come from the far side, keep the frame's own values, so the sky and the limb stay intact. Derotation runs after the global shift and field rotation and before the local warp, both when stacking and when exporting an aligned SER.

**Time stamp.** A derotated stack shows the planet as it was at `tref`, so that instant becomes its `DATE-AVG` and WinJUPOS name rather than the weighted mean time of the frames.

### 14.14 Drizzle

Drizzle (Fruchter & Hook 2002) upsamples each input frame onto a finer output grid and deposits each input pixel's value with a kernel-weighted contribution. For planetary data, SASpro uses a Gaussian kernel exclusively:

```math
K(r) = \exp\!\left(-\frac{r^2}{2\,\sigma^2}\right)
```

with `σ` in output-pixel units. The output sigma is scaled by the drizzle factor to maintain consistent spatial smoothing:

```math
\sigma_{\mathrm{out}} = \sigma_{\mathrm{in}}\,\cdot\,s
```

and defaults to `max(10⁻³, pixfrac × 0.5)` when the user's sigma is zero. Deposits accumulate into two shared buffers: a weighted data buffer `D` and a weight buffer `W`. On finalisation:

```math
D(X,Y) = \frac{\sum_i w_i\,K(\|X - X_i\|)\,I_i}{\sum_i w_i\,K(\|X - X_i\|)}
```

Each input pixel's weight `w_i` is its frame's quality score — so better frames contribute more, exactly as in the non-drizzle weighted stack.

**Sub-pixel position.** When drizzling, a frame is moved by whole pixels only, and the fraction of its measured shift goes into where its drops land on the output grid: that sub-pixel spread between frames is where drizzle's extra resolution comes from. The local warp is measured on a copy moved by the fraction, so it holds the seeing distortion alone and the fraction is not applied twice.

The implementation uses Numba JIT-compiled kernels (`drizzle_deposit_kernel_mono_fast` / `drizzle_deposit_kernel_color_fast`) shared with SASpro's Stacking Suite. A pre-allocated scratch tile is reused per frame to avoid allocation overhead at thousands-of-frames scale.

### 14.15 Quality-weighted stacking

Without drizzle, the warped frames are accumulated as:

```math
S(x,y) = \frac{\sum_i w_i\,c_i(x,y)\,I_i(x,y)}{\sum_i w_i\,c_i(x,y)}
```

with `w_i` the half-pedestal-corrected quality score from §14.1 and `c_i` frame *i*'s coverage: 1 where the pixel holds the frame's own data after the shift, field rotation, planet rotation, dispersion shift and local warp, 0 where those moves left the frame's edge behind. The coverage is a mask carried through the same moves as the frame; a pixel any part of whose interpolation footprint is outside the frame counts as 0. A pixel no frame covers is 0.0 (no data, black) instead of a smear of repeated edge pixels; one some frames cover is their weighted mean. With Tracking **Off**, pixels that are exactly 0 in every channel (the black edge of an exported aligned SER) count as uncovered. Drizzle follows the same rule: an uncovered pixel is 0.0 and drops nothing. The accumulation happens serially on the main thread (while frames are warped in parallel), which avoids the overhead of per-pixel locks; the memory is one accumulator plus one per-pixel weight sum.

### 14.16 Flat-field calibration

If a master flat is loaded, every frame is divided by the flat before anything else:

```math
I'(x,y) = \frac{I(x,y)}{F(x,y)}
```

The flat is loaded once at full sensor size (via `load_flat_for_run`), then cropped to the current ROI per `get_frame` call via view-slicing (no copy). For SER-format flats with multiple frames, they're combined to a single master using the chosen method (median by default — robust to cosmic rays and satellite streaks in the flat sequence; mean for very clean runs). The resulting master is normalised to per-channel mean 1.0 before use, so the frames come out at the same brightness scale, just with the sensor's spatial response removed.

Values are clipped to `[0, 1]` after division to guard against the occasional negative pixel from a very dim master flat.

### 14.17 Sources and Bayer detection

SER, AVI/MP4/MOV/MKV and image sequences all go through one `PlanetaryFrameSource` interface returned by `open_planetary_source`: a `meta` block (width, height, frames, pixel depth, colour name, source kind, timestamp flag) and `get_frame(idx, roi=…, debayer=…, to_float01=…, force_rgb=…, bayer_pattern=…)`. Image sequences are read eagerly through SASpro's `load_image` (FITS, XISF, TIFF, PNG, JPEG, BMP, WebP and camera RAW; FITS Bayer mosaics via `BAYERPAT`), each file one frame of a virtual video. The SER reader is SASpro's own implementation of the Lumenera SER v3 layout; SER frames are turned 180° on reading (SASpro's SER orientation convention), and ROIs are given in that displayed orientation.

A video carries no Bayer pattern, so when one opens with **Bayer pattern** on **Auto**, frame 0 is tested for a raw mosaic: a centred 256×256 crop, mean removed, 2D FFT magnitude, and the ratio

```math
\rho = \frac{\overline{|\hat{I}|}\,\mathrm{corners}}{\overline{|\hat{I}|}\,\mathrm{rest}}
```

where the four Nyquist corners (4×4 pixels each) are compared with the rest of the spectrum outside a 17×17 DC region. A Bayer checkerboard concentrates energy at those corners; a debayered colour frame does not. `ρ > 2.5` sets the pattern to RGGB and says so under the clip description.

### 14.18 Even ROI and coordinates

The ROI origin and size are rounded down to even values (`& ~1`) and clamped inside the frame, minimum 2×2. An odd crop would start the mosaic on a different filter colour and the debayer would produce wrong colours. The clamp runs on typed values, drawn boxes and Fit to Planet alike.

The ROI and the surface anchor are kept in full-frame pixels, so the Frames view can always show the whole frame with both drawn on it. The anchor is converted to ROI coordinates only when a run starts (it must lie inside the ROI). The analysis, the alignment points, a hand-set derotation disk and the stack are in ROI coordinates; a disk set for one ROI is dropped when the analysis runs with another.

Fit to Planet reads seven frames spread over the clip, smooths each (Gaussian σ = 2), thresholds it at `max(Threshold, 0.1 × the 99.9th percentile)`, takes the largest connected component, and puts the union of those boxes, plus a margin of 30 % of its larger side (at least 24 px), into the ROI.

### 14.19 Display tone

The view's tone is stretch → brightness → gamma, clipped to `[0, 1]`:

```math
y = \mathrm{clip}\!\left(\mathrm{clip}(s(x) + b,\,0,\,1)^\gamma,\;0,\;1\right)
```

with `s` the stretch (Linear: none; Levels: the 1st and 99.5th percentiles of a 1-in-16 sample mapped to 0 and 1; Autostretch: SASpro's linked statistical stretch to a median of 0.25), `b` the brightness (−0.25 to +0.25) and `γ` the gamma (0.3 to 3.0). The planet-centre cross is computed on the untoned frame data inside the ROI (§14.4, threshold τ, Gaussian pre-smoothing σ = 1.5), so display settings never move it. Overlays are painted in screen pixels after the image is scaled, so lines keep their width at every zoom; at zoom ≥ 1 only the visible part of the frame is drawn.

> **Credits.** The Planetary Stacker — the quality metric (variance of in-mask Laplacian plus mean-over-max gradient richness, log-compressed and half-pedestal corrected), the SSD-prepared-reference hill-climb with slice-overlap SSD evaluation (no warp per candidate), the reference-locked parallel-chunked coarse surface tracking with keyframe seeding, the multi-scale AP combination with 1.25/1.00/0.85 confidence weighting, MAD-based AP outlier rejection, inverse-distance dense displacement field, two-pass hysteresis-gated field-rotation search with centre-crop acceleration, per-channel chromatic dispersion correction, the sphere derotation with the spin axis and direction measured from the clip, the one-window Align→Analyze→Select→Stack layout with in-view alignment-point editing and Blink review, the interactive quality graph, the multi-format source abstraction with FFT Bayer detection, even-ROI enforcement and trim-to-SER export — is original work by **Franklin Marek** for SetiAstro Suite Pro. Standard components credited to community: drizzle resampling follows **Fruchter & Hook (2002, PASP 114:144)**; phase correlation is **Kuglin & Hines (1975)**; normalised cross-correlation template matching is classical pattern recognition; log-polar Fourier-Mellin rotation estimation follows **De Castro & Morandi (1987)**; sigma-clipping is classical statistical outlier rejection; the MAD-based robust z-score follows the **Rousseeuw & Croux** convention; sum-of-squared-differences image registration and inverse-distance-weighted interpolation are textbook methods; the SER file format is the Lumenera SER v3 convention. **OpenCV** provides phase correlation (`cv2.phaseCorrelate`), template matching (`cv2.matchTemplate`), log-polar warp (`cv2.warpPolar`), affine warp (`cv2.warpAffine`), Sobel and Laplacian operators, Gaussian blur, connected components, resampling (`cv2.resize`, `cv2.remap`) and demosaic kernels. The drizzle deposit kernels are SASpro's own **Numba** JIT-compiled implementations (shared with the Stacking Suite). **Astropy** provides FITS I/O for flats; **FFmpeg** (via SASpro's platform decoder) handles AVI/MP4/MOV/MKV frames. **NumPy** provides the array engine and **PyQt6** the UI framework (the view and the quality graph are custom `QPainter`-drawn). The Batch Planetary Stacker, which runs this engine over many files, is documented separately.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
