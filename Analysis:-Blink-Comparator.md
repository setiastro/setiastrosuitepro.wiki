A quality-assessment and culling station for a night's worth of sub-exposures. Load a folder, blink through the frames to spot clouds, trails, bad guiding, and focus drift, measure every frame's FWHM / eccentricity / background / star count / Grade / sensor temperature / background rate, let the **Analysis** flag the obvious suspects, drag threshold lines to catch the rest, then hand the survivors to the Stacking Suite.

Blink is designed around the astrophotographer's actual Monday-morning workflow: you shot a hundred lights last night, roughly half are usable, and you need to decide which half quickly. Visual blinking catches things the metrics miss (satellites that dodged the detector, a single frame with reflection ghosts); the interactive metrics and the relative **Grade** catch things the eye misses (gradual focus drift, a quietly-rising sensor temperature, a night that slowly goes soft). All of those views share the same list and the same flag state.

## 1. Loading images

At the top of the left column:

- **Select Images** — file dialog for picking individual frames. Supports PNG, JPG, TIFF, FITS (including `.fit.gz`, `.fits.gz`, `.fz`), XISF, and raw camera formats (CR2, CR3, NEF, ARW, DNG, RAF, ORF, RW2, PEF).
- **Select Directory** — pick a folder and Blink walks it recursively, loading everything with a supported extension. With **Lights only** ticked (the default, at the end of the **Load at:** row) it loads only light frames, see below.
- **Add Additional** — append to the current session rather than replacing it. Duplicates (by path) are skipped.
- **Drag and drop** — drop files or folders from your file manager anywhere on the Blink window. Into an empty list they load as Select Images / Select Directory would; with frames already loaded they are added, as Add Additional does, and frames already in the list are skipped. A dropped folder is read with its subfolders and follows **Lights only**; dropping a folder again after new subs land adds just the new ones. Files that aren't images are skipped and counted on the status line. A drop made while frames are still loading waits for that load to finish. Blink only reads the files: a drop never moves them.

Files are sorted *naturally* — `frame_2.fits` comes before `frame_10.fits`, not after. The last-used folder is remembered across sessions.

**Lights only** keeps a session folder's calibration frames out of Blink: flats, darks, bias frames, dark flats and master darks / flats are skipped, and the status line says how many. Blink reads each file's header first (nothing is decoded) and decides the way the Stacking Suite does: `IMAGETYP`, then the name of a subfolder below the one you picked (`Lights`, `Flats`, `Darks`, `Bias`…), then the file name (`MasterFlat_Ha`, `FLAT_0001`). A frame nothing identifies is loaded, and so is a finished stack. If a folder holds nothing but calibration frames, Blink asks whether to load them anyway. Untick it to load everything, as before. It applies to Select Directory and dropped folders only; files you pick or drop one by one are always loaded.

### 1.1 Load scale (1:1 / 1:2 / 1:4 / 1:8)

Choose how much to downsample on load. 1:1 keeps full resolution and is what you want for publishable work; 1:2, 1:4, and 1:8 progressively cut both dimensions in half, which cuts RAM use and makes blink / zoom responsive on very large sensors or long sessions. The setting persists across sessions. Star-size metrics still report in *full- resolution pixel units* — FWHM at 1:4 and FWHM at 1:1 are directly comparable.

At **1:4 and 1:8**, plain FITS and XISF files take a faster route: instead of reading the whole frame and shrinking it, Blink reads only the rows the downsampled frame needs, straight off disk. On a 6000×4000 uint16 FITS that is roughly **2× faster at 1:4 and 7× faster at 1:8**; the gain grows with frame size. 1:1 and 1:2 use the classic full read, because at 1:2 the strided read would have to touch every row anyway and would come out slower. Anything the fast path cannot reproduce exactly falls back automatically — see § 13.10 for the full list and the trade-offs it makes.

### 1.2 PreLoad vs Stream

The **Frames:** row picks how Blink gets pixels into memory.

- **PreLoad** — decode every frame when the folder is opened and hold it in memory. Slowest to open, instant to blink. This is how Blink has always worked, and it is still the right choice for a session that fits comfortably in RAM.
- **Stream** — read only the headers on open, then decode a frame when you select it. The folder appears almost immediately (header reads cost about a millisecond per FITS file), memory stays flat no matter how many subs are in the folder, and each frame costs one read the first time you look at it.

Stream mode is not just lazy loading. Recently viewed frames stay in a memory-capped cache, and the next few frames in your direction of travel are fetched in the background, so playback and arrow-keying stay smooth after the first pass. **Interactive Metrics streams too**: it loads, measures and releases each frame in turn rather than needing them all resident at once, so you can measure a 500-sub folder on a laptop. See § 13.11 for the internals.

The two directions behave differently on purpose. Switching **to** Stream releases the resident pixels immediately, so you get the memory back at once and frames reload as you visit them. Switching back to **PreLoad** takes effect on the *next* load, so that flipping a radio button never silently decodes hundreds of frames.

**Which should I use?** PreLoad if the whole session fits in RAM and you are going to blink back and forth repeatedly. Stream for a big folder, a quick triage pass, a machine with limited memory, or whenever you just want the list on screen *now*.

### 1.3 Keep color on CFA frames

Only relevant to one-shot-colour (CFA / Bayer) data at 1:4 and 1:8.

- **Checked** (default) — OSC frames stay in colour. Blink reads a quad-aligned subsample that preserves the Bayer phase, so the result is still a real mosaic, and debayers that small frame instead of the full one.
- **Unchecked** — CFA frames are averaged into a grey luminance preview and the debayer never runs at all.

Counter-intuitively, the unchecked option is the *slower* of the two: building a grey frame of the same size needs twice as many rows off disk as building the mosaic does. Its real argument is that it touches no numba code whatsoever, so it is worth trying if you ever hit a threading problem during loads (§ 13.7). Mono frames are unaffected either way, and the setting takes effect on the next load, like the resolution buttons above it.

### 1.4 What Blink does to each frame on load

Every frame goes through the same pipeline:

1. Load the raw image + header.
2. Debayer if the file is a mono mosaic (CFA pattern detected from header).
3. Optionally downsample per load-scale setting. On the fast path (§ 1.1) steps 1–3 collapse into a single strided read that produces the downsampled frame directly.
4. Measure background on the pre-stretch linear data (SEP) and cache the result — this is what the Background and Bg Rate metrics report.
5. Auto-stretch to a target median of 0.25 (per channel for colour, global for mono) for display purposes.
6. Store as **uint16**. Blink used to pick a storage dtype from available RAM — uint8 on small machines, float32 on large ones — and both ends were wrong. The array has already been stretched and clipped to \[0, 1\] by this point, so float32 was spending two extra bytes a pixel on precision no display can show, while uint8 was below what the Aggressive Stretch needs and produced visible banding on exactly the machines least able to spare the quality. See § 13.12.

In Stream mode only the header part of this runs at open time; the rest happens the first time you select the frame.

Failed loads are automatically retried twice with a short delay before being reported as failures — useful on NAS-backed folders where one or two files occasionally take a moment to become readable.

## 2. The tree view

Loaded frames are grouped as **Object → Filter → Exposure → files**, inferred from each frame's FITS header (`OBJECT`, `FILTER`, `EXPTIME`). Headers missing a key fall back to “Unknown” so no file disappears. This hierarchy makes multi-filter LRGB sessions readable at a glance.

In **Stream** mode the grouping comes from a header-only probe, so it is built before any pixels are read. FITS and XISF give up their headers cheaply and group correctly from the start. Formats that keep no cheap header — raw camera files, and PNG/TIFF/JPEG that SASpro did not write — land under “Object: Unknown” until you open them, at which point the real header replaces the blank one.

### 2.1 Columns

The tree has ten columns:

- **Image Files** — the filename. Flagged frames show a red ⚠️ prefix.
- **Sat** — satellite trail detection result: ⚠ (orange) if a trail was found, ✓ (green) if the frame was checked and clean, blank if detection hasn't run *or could not be run on that frame*.
- **Stars** — detected star count.
- **FWHM** — full-width at half-maximum of the star profile in full-resolution pixels.
- **Ecc** — median eccentricity.
- **BG** — pre-stretch background level \[0, 1\].
- **Grade** — relative quality 0–100 within the same target / filter / exposure group (higher is better). Filled by **Interactive Metrics, Culling, and Analysis** (§ 5).
- **Temp** — sensor temperature in °C from the FITS header.
- **BG/s** — background rate in ADU per second (OFFSET-corrected).
- **Quality** — why the analysis (§ 5.6) flagged the frame, in red, or a note that does not flag it, such as a slightly brighter sky or a satellite trail.

Column widths and order are preserved across sessions. Drag column dividers to resize; drag column headers to reorder. Click a column header to sort by it — metric columns sort numerically, filenames sort naturally, and the Object / Filter / Exposure group rows keep their own order regardless of which column you sorted on. Sorting is purely visual; it never reorders the underlying session.

### 2.2 Show filter

The **Show** dropdown above the tree filters what's visible:

- **All** — every loaded frame.
- **Sat Detected** — only frames with trails.
- **Flagged Only** — only frames that have been flagged.
- **Clean Only** — frames that are neither flagged nor sat-detected. Before any detection run this means simply “not flagged”; once detection has run, a frame that could *not* be checked is not presented as clean.

Group headers (Object / Filter / Exposure) auto-hide when they'd be empty, so the view stays tidy. The choice is remembered across sessions.

### 2.3 Group by filter only

Tick **Group by filter only**, next to Show, to drop the Exposure level: the list becomes **Object → Filter → files**. A column sort then ranks all of a filter's frames together, so subs taken at 180 s and 200 s on different nights land in one FWHM order instead of two, and the Metrics window plots them in that order. The Show filter, the sort, the flags and the selected frames stay as they were when you switch. The analysis and the **Grade** column still compare each exposure length on its own. The choice is remembered across sessions, and Reset leaves it alone.

## 3. Blinking through frames

### 3.1 Playback controls

The row of transport buttons below the Metrics / Sat buttons:

- **←** — previous frame (loops at the top).
- **▶** — start automatic playback.
- **⏸** — pause.
- **→** — next frame (loops at the bottom).

The **Speed** slider and spin box set playback rate from 0.1 to 10 FPS, synchronised to each other.

In Stream mode the first pass through a folder is limited by how fast frames decode, because each one is being read as you reach it. Blink prefetches ahead in whichever direction you are travelling, so the second pass — and any back-and-forth blinking within the cached window — runs at the full requested rate.

### 3.2 Keyboard shortcuts

When the file tree has focus:

- <kbd>Space</kbd> — toggle play / pause.
- <kbd>F</kbd> — flag or unflag the current frame, then advance to the next. The typical blink-cull workflow is “Space to start, F whenever you see something wrong.”
- <kbd>↑</kbd> / <kbd>↓</kbd> — next / previous (standard tree navigation).

## 4. Preview area

### 4.1 Main preview

Occupies the right side of the window. The current frame is shown stretched for display. Controls:

- **Zoom In** / **Zoom Out** / **Fit to Preview** toolbuttons at the top of the preview.
- `Ctrl + wheel` — cursor-anchored zoom (0.05× to 3×). Also responds to trackpad pinch gestures on supported platforms.
- Left-click-drag — pan.
- Right-click — pin the Zoom Panel's crop box here (see § 4.3).

Pan and zoom are preserved across frame switches, so blinking shows you the *same patch of sky* on consecutive frames — which is the whole point. Clicking **Fit to Preview** also turns on fit-on-switch, so new frames keep arriving fit-sized; zooming manually turns that back off. The preference persists across sessions.

### 4.2 Aggressive Stretch toggle

The amber **Aggressive Stretch** button applies an extra asinh boost on top of the already-stretched display, revealing faint signal and making subtle defects (dim streaks, gradient asymmetry) obvious at the cost of noise and star bloat. It's purely a display setting — nothing is written back to the frame data. Also noticeably slower to render large frames; turn off when you don't need it.

### 4.3 Zoom Panel (loupe)

The right-hand pane shows a magnified crop of the current frame. Controls:

- **Zoom factor** dropdown: 2×, 4×, 8×, or 16×.
- **Lock** toggle — pin the loupe to a fixed position instead of tracking.
- Right-click on the main preview to pin the loupe to that spot (automatically engages Lock).
- A yellow rectangle on the main preview shows where the loupe is sampling from.
- Pixel coordinates of the crop centre are shown under the loupe.
- **Hide Zoom Panel** / **Show Zoom Panel** toggle collapses or restores it. Visibility is persisted.

The yellow rectangle marks the region the loupe is showing, measured in real image pixels. That means it gets *smaller* as you zoom the main preview out — correctly so, because the loupe really is showing you a smaller fraction of what is on screen. When the image is zoomed out far enough to sit letterboxed inside the preview pane, the rectangle stays glued to the image rather than to the pane.

Drag the vertical splitter between the main preview and the loupe to adjust their relative widths.

### 4.4 Align Stars

Blink unaligned subs and every star jumps by the dither offset, so a zoomed-in view drifts off the patch you were watching. Click the frame to align to, then the amber **Align Stars** button: every other frame is shown lined up with that one. A zoomed-in view then stays on the same stars from frame to frame, and only real changes move.

- It uses the star positions the frame metrics measure. If Interactive Metrics, Culling, and Analysis has already run, matching is quick: a few milliseconds a frame for dithered subs, a tenth of a second for a rotated one. If not, the measuring pass runs first, with a progress bar, and fills the metric columns and the measurements the analysis uses as it goes. With PreLoad at **Load at** 1:4 or coarser it finds the stars on the frames already in memory instead, and reads nothing from disk; the metrics, which re-read each file at 1:2, wait for the Metrics button.
- Dithers, drift, field rotation, a meridian flip and a different binning are all handled. A frame of another target or panel, or one too cloudy to match, is **shown as captured** and listed in *italics*; hovering its name says why. The status line says how the frame on screen relates to the reference.
- To change the reference frame, turn Align Stars off, click another frame and turn it on again.
- Frames added while it is on are measured and matched straight away. Loading a new set turns it off. Removing the reference frame from the list does not: the rest stay aligned to it.
- It changes only what you see, like the stretch. **Export Video** shows the aligned frames, but metrics, flags, moves, renames and the Stacking Suite all work on the frames as captured, and nothing is written to disk. It starts off each time Blink opens.

## 5. Interactive Metrics, Culling, and Analysis

Click **Interactive Metrics, Culling, and Analysis** to measure every frame, judge each one against its filter and the rest of its night (§ 5.6) and open two windows: **Frame Metrics**, with seven live scatter plots — one per plotted metric — across every loaded frame (the large right-hand plot is **Grade**), and the **Analysis Summary** (§ 5.7).

The frames are measured and judged once per set. Clicking the button again just reopens the windows, so a frame you unflagged by hand stays unflagged. Loading or adding frames measures again.

In **Stream** mode the measurement pass loads, measures and releases each frame in turn, with a progress dialog you can cancel. The numbers are what persist, along with each frame's header, bit depth and background — so once a sweep has finished, the tree's metric columns are fully populated even though almost no pixels are resident.

### 5.1 The plotted metrics

- **FWHM (px)** — star full-width at half-maximum, in full-resolution pixels. Higher = soft stars, bad seeing, defocus.
- **Eccentricity** — how elongated the stars are, 0 = round, approaching 1 = streaks. Higher = tracking errors, periodic error, wind.
- **Background** — mean pre-stretch background level. Higher = light pollution flare, moonrise, dawn.
- **Star Count** — number of detected stars. Lower = clouds, haze, dew.
- **Grade** — relative quality 0–100 within the same target / filter / exposure group (§ 13.3). Higher = better. This panel is larger than the others because a single sort on Grade is often enough to triage a night.
- **Sensor Temp (°C)** — from the FITS header (`CCD-TEMP`, `DET-TEMP`, and friends). Higher = cooling slipped, dark current rising.
- **Bg Rate (ADU/s)** — background per second of exposure, OFFSET-corrected. Compares frames across different exposure times on a common scale.

Behind the scenes the same SEP pass also measures **noise** (global RMS), **patchiness** (how uneven the background RMS map is), and a **high-end trail** score (80th-percentile star eccentricity). Those feed Grade; they are not separate tree columns.

### 5.2 Interacting with points

- **Click** a dot to flag or unflag that frame. Flagged dots turn red; the corresponding tree entry gets a red ⚠️ marker.
- **Shift-click** a dot to pop a quick preview window of that frame — useful for “what does that outlier actually look like?” without leaving the metrics view. In Stream mode this fetches the frame on demand if it is no longer cached.

### 5.3 Threshold lines

Each plot has a red horizontal line you can drag. For an exact value, type it in the **Flag above** / **Flag below** box under the plot; it applies when you press Enter or leave the box, and the arrows step it by about a hundredth of the plotted spread. Dropping a frame on the wrong side of the line flags it automatically:

- For **FWHM, Eccentricity, Background, Sensor Temp, Bg Rate** (higher = worse) — frames *above* the line are flagged. The line parks just above the data on open; drag down to begin flagging.
- For **Star Count, Grade** (lower = worse) — frames *below* the line are flagged. The line parks at zero on open; drag up.

Thresholds are **per-filter** and persist for the session: your threshold for Luminance stays set when you switch to Ha. A frame is flagged if *any* group's threshold triggers it, which keeps the per-filter tuning from unflagging a frame someone else wanted gone.

### 5.4 Guide lines

The **Show median and ±1σ/2σ/3σ guides** checkbox draws dashed horizontal guides on every plot:

- White solid at the **median**.
- Yellow at **±1σ**.
- Orange at **±2σ**.
- Red at **±3σ**.

σ here is the MAD-based robust estimator (§ 13.5), so individual outliers don't skew it the way a plain standard deviation would.

The guides are computed from the frames on screen: on “All” they describe the whole session, and with a filter selected (§ 5.5) they describe that filter's frames alone, so a Luminance set with many more frames or stars doesn't set the lines for OIII.

### 5.5 Filter selector

The dropdown above the plots restricts the display to one FILTER value, so you can threshold Ha and OIII independently. “All” shows every frame. The status bar at the bottom reports “Flagged Items X/Y (Z%)” for whatever subset is on screen.

### 5.6 The analysis

Each frame is judged twice, against its **filter** and against its own **night**, and the larger difference counts. Its filter is every frame of the same target, filter, exposure, binning and frame size, all nights together; its night is those frames with no gap of more than six hours between them. Every number is compared with the median in robust σ (1.4826 × MAD). The filter catches a night that is soft, bright or hazy all through, which can't stand out against itself; the night catches a slip in the middle of a good night. When the filter's numbers are the ones that count, the Quality column says “for this filter”. **5σ or more is flagged**, in red, with the reason in the **Quality** column; **3–5σ is a note** and does not flag. A night of fewer than 8 frames is compared with its filter only; a set of fewer than 5 frames is not judged.

- **Bad light** — a brighter sky: light pollution, the Moon, dawn or dusk. A night that is bright all through (a run of only twilight frames, or the Moon up all night) is caught by the comparison with its filter. A saturated sky is bad light and nothing else: whatever is found in it is not stars.
- **Out of focus** — a larger FWHM than the night or the filter, or twice the ideal star size for the optics in the header (FOCALLEN, XPIXSZ, APTDIA, with 2″ seeing). A night that is twice the ideal all through gets a note instead: that is the optics or the sky, not a focus slip.
- **Tracking / guiding** — stars drawn out in one direction. Blink adds up every star in the middle of the frame and measures the shape of the average star: coma and tilt point different ways across the field and cancel out, a tracking error drags every star the same way and does not. The Quality column gives how many times longer than wide that average star is, next to the usual value for the night (about 1.1–1.3x on round stars): 2x or more is flagged, 1.5x is a note. Eccentricity far above the night is flagged too, and so is a frame where every star was dragged into a streak partway through (four or more parallel streaks), even when the stars are round the rest of the time.
- **Doubled stars / guider jump** — a second image of every star (a guider jump or wind mid-exposure), with the distance between the two; or twice the stars of the frames either side.
- **Haze / clouds** — 3σ fewer stars than the night or the filter, and nothing else to explain it.
- **Satellite / plane trails** — long straight lines across the frame. A note only: rejection in the stack takes trails out. Each trail is outlined in amber on its frame, with the trail itself left visible between the two lines (the green overlay is Detect Satellite Trails'). Lines that sit in the same place in three or more frames (the sensor's own) are ignored.

The flags are for you to look at: nothing is moved or deleted. **Clear Flags** removes them (and any other flags) without clearing Grades or metrics; **Judge Again** in the Analysis Summary puts the analysis flags back.

**Workflow suggestion.** Interactive Metrics, Culling, and Analysis → check the flagged frames from the Analysis Summary → move or rename them → blink / threshold what remains. Grade stays useful even when you do not flag: a frame can be good enough to keep and still sit at Grade 40–70.

### 5.7 Analysis Summary

One group per finding — Tracking / guiding, Doubled stars / guider jump, Out of focus, Bad light, Haze / clouds, Satellite / plane trails and Notes — with how many frames each holds and why. Empty groups are listed too, so you can see what was checked. Click a frame, or move through the list with the arrow keys, to show it in Blink. A frame with two findings is in both groups.

Flag or unflag right here: **F** toggles the selected frame and moves to the next one, as in Blink's list; **Flag / Unflag** and the right-click menu toggle it without moving on. Flagged frames show in red with ⚠, in every group they sit in, and follow flags you set anywhere else in Blink. The line at the top gives what the analysis flagged and, once you change that, how many are flagged now.

## 6. Satellite Trail Detection

The **Detect Satellite Trails** button runs the Cosmic Clarity ResNet detection model (a two-stage classifier) over every loaded image, flagging frames that likely contain a trail. See § 13.6 for the algorithm. Results populate the **Sat** column: ⚠ (orange) for detected, ✓ (green) for clean, blank for a frame that could not be checked.

### 6.1 Fast vs Highlight trails

The **Mode** dropdown next to the button picks how much work to do:

- **Fast** — runs the detection models only, and marks the Sat column. This is the pass you want for triage.
- **Highlight trails (slower)** — runs Fast first, then pushes the surviving frames through the full removal pipeline so the trail pixels can be painted bright green in the preview. On a frame that really has a trail this also runs the NAFNet removal model, which is substantially slower — expect seconds to a minute per flagged frame depending on your GPU. A one-time warning explains this before the first run; it can be dismissed permanently.

Both modes share exactly the same scan, so they can never disagree about which frames or tiles hold a trail. Highlight mode only adds the painting step on top.

A mark only counts when it is part of a **line at least 150 px long** (full-resolution pixels; a quarter of the short side on a small frame). The models also fire on cosmic rays, which are a few dozen pixels long, so a frame whose only marks are that short gets ✓, and only the trail itself is painted. A trail the mask breaks into pieces still counts when the pieces lie on one line. An **amp-glow ray** — a short straight line running in from the frame edge, under a quarter of the way across — does not count either. The report says how many frames were set aside this way.

### 6.2 Advanced settings (the wrench)

- **Ignore edges within *N* px** — amp glow in the outermost ring of a sensor reads as a bright streak that the detection models like to flag. Widening this suppresses those false positives. Default 128 px; set to 0 to disable the edge filter entirely.
- **Concurrent workers** — how many images are *loaded and prepared* in parallel. Default 2. GPU inference itself is always serialised, one image at a time, regardless of this number: interleaving GPU work from several threads onto one device is what causes DirectML adapter resets. Raising this only overlaps file reads, stretching and tiling with inference that is already running, and each worker holds a full-resolution frame in RAM. Drop to 1 if memory is tight.

This is a *pre-pass*, not a verdict — it can occasionally false-positive on big diffraction spikes or on bright edge stars. Use it to narrow down what to look at, not to automatically delete.

Once detection has run, right-click → **Flag All Satellite Detections** promotes every ⚠ to a flag in one shot.

**Sats vs the analysis.** Satellite detection marks the **Sat** column; it does not by itself set Grade or Quality. The analysis (§ 5.6) notes the long trails it finds in the Quality column without flagging them. Promote Sat hits to flags with right-click → **Flag All Satellite Detections** when you want them in the same cull pile as the analysis's suspects.

## 7. Stacking Suite integration

Three buttons under the metrics / sat row push the current session to the Stacking Suite:

- **→ Stacking: Lights** — sends the selected frames to the Stacking Suite's **Light** tab. A selected Object, Filter or Exposure heading sends its frames that are not flagged; with nothing selected, every frame that is not flagged goes. A frame row you select yourself goes even if it is flagged. The usual workflow: cull in Blink (flag with **F**), then send the keepers.
- **→ Stacking: Integration** — same, but to the Image Integration tab. Use when you have calibrated frames you want to integrate straight through. After the Stacking Suite's sub review sent its subs here (*Stop stacking and look at them in Blink*), a send decides each filter it covers: the subs you send are the ones stacked, and that filter's other reviewed subs leave the Stacking Suite's lists (files untouched). A send of only red subs just adds them back.
- **⚙ Stacking Settings** — opens the Stacking Suite's preferences dialog without launching the full Stacking Suite. Useful for setting the stacking directory or precision before pushing frames. Changes save immediately but a running Stacking Suite needs to be restarted to pick them up.

These buttons hand over *file paths*, not pixels, so they behave identically in PreLoad and Stream mode. They are also in the right-click menu (§ 9).

## 8. Video Export

The **Export Video…** button creates an MP4 or AVI of the current session, suitable for timelapses or satellite-trail walkthroughs:

- **Size** — 1280×720, 1920×1080, or 1080×1080. Frames are letterboxed to fit without stretching.
- **FPS** — 0.1 to 60.
- **Export only selected frames** — otherwise all frames in tree order are included.

Blink tries multiple codec combinations in order (mp4v, avc1, H264, MJPG, XVID) and falls back to the imageio-ffmpeg backend if none of them opens. The best available is used automatically; if nothing works, Blink says so and suggests installing FFmpeg.

Export works in Stream mode as well — it pulls each frame as it reaches it — so a long export is disk-bound rather than memory-bound.

## 9. Right-click menu

Right-clicking any leaf (file) in the tree opens a context menu with these actions. Right-click an **Object**, **Filter** or **Exposure** heading instead and the same menu (less Open and Rename) works on every frame under it, collapsed or not; its first line says how many. A selected heading counts the same way for the Remove Selected button and Export only selected frames. Frames the Show filter hides are left out.

- **Open in Document Window** — push this frame to the main SASpro document manager as a new document, preserving the full original header and metadata.
- **Rename** — rename this one file on disk.
- **Batch Rename Selected…** — add a prefix and/or suffix to the filenames of every selected leaf.
- **Move Selected Items** — move the selected files to a destination folder *and* remove them from the session.
- **Delete Selected Items** — permanently delete the selected files from disk and remove them from the session.
- **Delete All Flagged Images** — the main culling hammer. Permanently deletes every flagged frame.
- **Move All Flagged Images** — move every flagged frame to a “rejects” folder of your choosing. The safer version of Delete All Flagged.
- **Rename Flagged Images…** — add a prefix (default `Bad_`) to every flagged frame's filename, so you can cull later via a filename filter in your stacker of choice without losing anything. SASpro's Stacking Suite leaves `Bad_` files out of folder adds and its Calibrated folder.
- **Flag All Satellite Detections** — convert all Sat ⚠ entries to flags.
- **Send to Stacking → Lights / Integration** — same as the main buttons.
- **Remove Selected from List** — drop these frames from the current session without touching the files on disk.

Frames you move, delete or rename here also leave the Stacking Suite's Lights and Image Integration lists, when the Stacking Suite opened this Blink session (*Check Subs in Blink* or the sub review). A renamed frame counts as culled, whatever the new name.

When frames leave the list (moved, deleted or removed), their rows are taken out where they are and headings left empty go with them. The list keeps its scroll position, collapsed headings stay collapsed and the Show filter stays as it was. If the frame you were viewing left, Blink shows the next frame on screen after it. Renaming works the same way: the rows take their new names where they are (re-sorted if you sort by name) and the list stays put.

**Delete is permanent.** “Delete Selected Items” and “Delete All Flagged Images” both call `os.remove()` — there is no undo and no trash. If you're not sure, use the Move variants (which are reversible by moving the files back) or Rename Flagged (which just renames).

## 10. Other buttons

- **Clear Flags** — unflag every frame in the session. Does not touch files, metrics, or Grade values.
- **Remove Selected** — drop the selected leaves from the session without touching disk. Also in the right-click menu.
- **Clear Images** — wipe the whole session. Prompts for confirmation.

## 11. Persistence

Blink saves nearly everything about its state across sessions. Window geometry (main and Metrics windows), tree column widths and order (`tree_header_state_v2`), the main / preview and zoom-panel splitter positions, and Zoom Panel visibility are all remembered. The named settings keys are:

| Key | Default | What it does |
|---|---|---|
| `blink/last_folder` | — | Folder the file dialogs open in. |
| `blink/load_scale` | 1 | 1:1 / 1:2 / 1:4 / 1:8 (§ 1.1). |
| `blink/stream` | false | PreLoad (false) or Stream (true) (§ 1.2). |
| `blink/stream_budget_mb` | 1024 | How much decoded imagery Stream mode keeps resident. |
| `blink/cfa_color` | true | Keep colour on CFA frames (§ 1.3). |
| `blink/dir_lights_only` | true | Select Directory skips calibration frames (§ 1). |
| `blink/fast_read` | true | Kill switch for the strided reader (§ 13.10). |
| `blink/aggressive_stretch` | false | Aggressive Stretch toggle state. |
| `blink/auto_fit` | false | Keep fitting new frames to the preview. |
| `blink/play_fps` | 1.0 | Playback rate. |
| `blink/tree_filter` | all | The Show dropdown's selection. |
| `blink/sat_detect_mode` | fast | Fast or Highlight trails (§ 6.1). |
| `blink/sat_edge_exclusion_px` | 128 | Amp-glow edge filter width (§ 6.2). |
| `blink/sat_detect_workers` | 2 | Concurrent satellite-detection loaders (§ 6.2). |
| `blink/thread_safety` | auto | `auto`, `safe` or `fast` (§ 13.7). |

## 12. Keyboard shortcuts summary

| Shortcut | Action |
|---|---|
| <kbd>Space</kbd> | Toggle play / pause (when tree has focus). |
| <kbd>F</kbd> | Flag or unflag the current frame, then advance. |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Previous / next frame. |
| `Ctrl + wheel` | Zoom the main preview around the cursor. |
| Left-drag on preview | Pan. |
| Right-click on preview | Pin the Zoom Panel to this spot. |

## 13. Technical details

*Blink runs the metric computations in parallel threads using `ThreadPoolExecutor`, with SEP (Source Extractor Python) doing the per-frame source extraction and numpy / OpenCV handling the pixel-level work. The threading model — and specifically its interaction with numba's resolved threading layer — is unusually subtle and is covered in § 13.7.*

### 13.1 Per-frame SEP pipeline

For each frame, metric computation runs on a 2×-downsampled copy of the storage image. The downsample is for speed and RAM — SEP's background modelling is the slow part, and a 2× downsample is enough to keep sub-pixel precision in the result. The pipeline:

1. Convert the storage image to float32 in \[0, 1\] (collapsing colour to a mean plane). NaN/Inf are replaced with 0 / 1 / 0 before SEP sees anything.
2. Resize to half size with `cv2.INTER_AREA`.
3. Build a SEP `Background` model. From it Blink keeps the global RMS as **noise**, and a **patchiness** score `std(rms map) / median(rms)` for uneven backgrounds. If RMS is non-finite (uniform background, pure sky), detection falls back to `None` and lets SEP decide its own error.
4. Try the detection threshold cascade:
   ```math
   \{\,7\sigma \text{ (minarea 4)},\; 5\sigma \text{ (4)},\; 4\sigma \text{ (3)},\; 3.5\sigma \text{ (2)}\,\}
   ```
   taking the first threshold that returns any stars. On very clean frames the 7σ pass finds hundreds of sources; on cloudy frames the cascade drops down until something comes back. This is what lets Blink continue to produce a star-count metric even on bad frames.
5. From the catalogue: median FWHM and eccentricity as before, plus the **80th-percentile eccentricity** as a high-end trail score (catches a minority of trailed stars that the median would hide).

In Stream mode step 1 is preceded by a just-in-time decode of the frame, performed on the measuring worker's own thread. The decode deliberately bypasses the frame cache: routing it through the cache's two-thread pool would funnel every measuring worker through the same bottleneck, and would evict the frames you are actually looking at in favour of frames measured and dropped a moment later.

### 13.2 FWHM and eccentricity

From each SEP source's second-moment axes `a` and `b` (semi-major and semi-minor), the sigma of an equivalent circular Gaussian is `σ = sqrt(a·b)`, and FWHM ≈ 2.3548 · σ. Blink reports the median across all detected sources, scaled back to full-resolution pixel units:

```math
\mathrm{FWHM} \;=\; \mathrm{median}\!\left(2.3548\,\sqrt{a\,b}\right) \;\cdot\; 2 \;\cdot\; s_{\mathrm{load}}
```

where the factor of 2 compensates for the 2× downsample and `sload` is the load-scale factor (1 at 1:1, 2 at 1:2, etc.), so FWHM values from any load scale compare directly.

Eccentricity from the same axes:

```math
e \;=\; \sqrt{1 \;-\; (b/a)^2}
```

reported again as the median across sources. Perfect round stars give 0, highly elongated streaks give values approaching 1.

### 13.3 Grade

Grade replaces the old absolute Weighted Score. Every measured frame is compared to a **robust reference** built from the other frames in the same object / filter / exposure / bin / size group (medians and MAD-based σ, plus a high-end star-count reference so a mostly cloudy night does not redefine “normal”).

**Grade** starts at 100 and subtracts continuous penalties for thinner star fields, brighter sky, higher noise, higher patchiness, softer FWHM, and higher elongation (high-end trail when available, otherwise median eccentricity). The result is clamped to 0–100.

Grade does not flag frames: the analysis (§ 5.6) does, with its own rules. Two whole-set checks from the Grade pass still show in the Quality column: “no stars in this set”, and a set with no stars whose sky is much brighter than the rest of the target.

**How to use it.** Treat Grade as the attention / weighting ladder — many frames you would still keep for stacking sit in the middle of the scale.

### 13.4 Bg Rate (ADU per second)

Converts the cached pre-stretch background from its stored normalised value back to raw ADU, subtracts the sensor OFFSET pedestal from the header, and divides by exposure time:

```math
\mathrm{BG/s} \;=\; \frac{\mathrm{bg} \,\cdot\, (2^{B} - 1) \;-\; \mathrm{OFFSET}}{t_{\mathrm{exp}}}
```

where `B` is the file's bit depth. OFFSET falls back to 0 when not in the header (common on SGP captures with default templates, and some ASCOM drivers) — which means within-session *relative* ordering is preserved for culling, only the absolute ADU/s value is inflated by the missing pedestal / exposure. Blink exploits this: BG/s is used for ranking, not for calibration, so a missing OFFSET doesn't break the metric.

### 13.5 Robust sigma estimator for guides

The ±1σ, ±2σ, ±3σ guides on the metrics plots use the median-absolute-deviation estimator:

```math
\hat{\sigma} \;=\; 1.4826 \,\cdot\, \mathrm{median}(|y - \tilde{y}|)
```

where &ytilde is the median. The constant 1.4826 is 1 / Φ⁻¹(0.75), which makes `σ̂` an unbiased estimator of the standard deviation for Gaussian data. The point of using MAD rather than the usual std is immunity to outliers: one or two really bad frames in a session don't push the σ lines out so far that they become useless.

### 13.6 Satellite detection

A two-stage classifier runs on 256×256 interior tiles of the raw (linear, un-stretched) frame, on a fixed non-overlapping grid. The grid has to be fixed, because of what happens next.

After every frame has been scanned, Blink builds a **fixed-pattern map** per rig configuration: tiles that keep passing in the *same sensor position* across many frames are not satellites — they are diffraction spikes, amp glow, or a hot column. Those tiles are vetoed, and a frame whose only evidence was a fixed-pattern tile is cleared. This is why the detection grid cannot overlap: on a fixed grid a stationary artefact lands in the same tile every frame and the map catches it, while on an overlapping grid it lands in a different subset each time and the common region shrinks to nothing.

**Short marks.** A frame whose hit tiles are only small patches (no group of touching tiles larger than 2×2) can hold nothing longer than a cosmic ray yet. For those frames the scan runs the removal model on just those tiles and keeps them only if its mask holds a line of 150 px or more. Highlight mode applies the same test to its whole mask: marks are grouped into lines (one direction, centres within a few pixels of the line, pieces covering at least 30 % of the span), and anything not on such a line is neither painted nor counted.

**Amp-glow rays.** A line is dropped as an amp-glow ray when one end is near the edge exclusion, it runs within 20° of straight in from that edge, it is under a quarter of the way across, and the model's mark (before the edge exclusion) reaches the frame's own edge. That last test keeps a real short streak that merely starts close to the edge. A ray the model marks in the same place on several frames is already removed by the fixed-pattern map; this catches one that shows on a single frame. In Fast mode a group of hit tiles running in from the edge of the scanned area (2 tiles thick, under a quarter of the way across) gets the same check as a small patch.

Frames that could not be scanned at all are left *unknown* (blank Sat cell) rather than being recorded as clean. If the GPU adapter is lost mid-run, the run aborts, GPU acceleration is disabled for the rest of the session, and Blink says so plainly rather than silently finishing on partial results.

### 13.7 Thread safety and numba threading layer

Blink's parallel loader is where a notorious cross-platform hazard lives. SASpro's debayer path is accelerated with numba; numba's *resolved* threading layer varies by platform and build. On boxes whose numba fell back to the non-threadsafe `workqueue` layer (seen on some StellarMate / Linux and macOS builds), running the debayer kernel from several threads at once aborts the process.

Blink works around this by:

- Waiting for the background numba warmup to finish before fanning out, so the threading layer is known.
- Deciding serialize-vs-concurrent from the *resolved* layer: `workqueue` → serialize, anything threadsafe (OpenMP / TBB) → concurrent.
- Falling back to serialize if warmup hasn't finished (e.g. on a very slow machine) rather than guessing from the OS and potentially aborting.
- Exposing a **Thread safety** override under QSettings key `blink/thread_safety` with values `auto` (default), `safe`, or `fast` for people who want to force a mode.

Worker counts scale with the mode: safe mode caps at `min(cpus − 1, 8)`; fast mode uses `min(cpus − reserved, 60)` with reserved = 25% of cores (capped at 4). The SEP metric path uses its own smaller pool (4 to 12 workers depending on frame size) because SEP's internal C allocator is itself contended, and in Stream mode that pool is capped at 4, because there every in-flight worker is also holding a full-resolution frame it just decoded.

Stream mode applies the same numba guard before its cache workers start, and its prefetch pool is only two threads wide — so it is a far gentler load on this machinery than the PreLoad fan-out. Turning off **Keep color on CFA frames** (§ 1.3) removes the debayer from the Stream path entirely.

### 13.8 Header-aware exposure labels

Exposure values on the tree — the “300s” part — are canonicalised so that `300`, `300.0`, `"300 s"`, and `"300 seconds"` all end up in the same bucket. Temperature values are similarly tolerant of units (“-10 C”, “−10 C”, “-10 °C” are all recognised) and EXIF-style shutter fractions (“1/125”) are parsed as floats. The temperature keyword list prefers actual sensor temps (CCD-TEMP, DET-TEMP, SENSOR-TEMP and friends) over cooler setpoints (SET-TEMP, SETPOINT), matching the Stacking Suite's own precedence.

### 13.9 Push to Document

Right-click → Open in Document Window creates a new SASpro document from the current frame, preserving the original FITS header, bit depth, is-mono flag, and metadata dict. Only the numpy array is new — everything else that `load_image` originally returned rides along, so plate-solving, WCS, and any other header-aware tool in SASpro will see the correct metadata.

### 13.10 The strided reader (1:4 and 1:8)

Both FITS and XISF store pixels the same way once you know the byte offset: uncompressed, row-major, one contiguous plane per channel. So at 1:4 and 1:8 Blink skips `load_image` entirely and reads only the rows the downsampled frame needs, through a plain per-thread file handle. It is deliberately *not* memory-mapped — SASpro's FITS loader moved to `memmap=False` precisely because faulting mmap pages from a parallel loader corrupts the heap, and a seek/read handle shares no state at all.

Each output pixel is the mean of a `2 × step` box centred in its `step × step` cell. The rows are what cost I/O; the columns are already in the buffer and therefore free. That transfers `2/step` of the pixel block, and it is why 1:2 is excluded: at step 2 the box needs every row, so it would move the whole file in thousands of small reads and lose to one big read plus `cv2.INTER_AREA`.

**CFA frames** get a different box. Naively striding a Bayer mosaic is a trap — *any* even stride samples the same position of every quad, so `data[::4, ::4]` on an RGGB frame returns a pure red plane. Instead Blink reads two rows out of every `2×step`, both quad-aligned, and averages each CFA channel separately. That yields one intact quad per cell, so the result is still a genuine mosaic at the target size and the ordinary debayer turns it into colour — and it transfers only `1/step`, half what the grey path needs.

What it costs, measured against the full-read-then-INTER\_AREA path (ratios above 1 are noisier than before):

| Path | 1:4 | 1:8 |
|---|---|---|
| Mono / RGB | 1.41× | 2.00× |
| CFA, red | 0.93× | 1.18× |
| CFA, green | 1.26× | 1.66× |
| CFA, blue | 0.92× | 1.16× |

Red and blue come out at or near parity because the colour path spends its whole sample budget on real CFA samples rather than interpolated ones. Green is the weak channel: the sensor gives it twice the density, and the old full-cell average exploited that. Reading all `step` rows would match the old noise exactly and save no I/O whatsoever, which is the entire point of the exercise.

The reader declines anything it cannot reproduce exactly as `load_image` would, and the classic path picks it up silently. It declines: gzipped and tile-compressed FITS; compressed, inline or big-endian XISF; the FITS sample formats `load_image` min-max normalises (BITPIX 32 and 64, plain signed 16-bit), because a min/max taken over a subsample is not the frame's min/max and the same file would then normalise differently at 1:1 and 1:4; 3-D data that is not planar RGB; frames too small for the seeks to pay; and BOTTOM-UP CFA frames in colour mode, because flipping a mosaic vertically swaps row parity and therefore changes the effective Bayer pattern. `blink/fast_read` disables it outright.

**Side effect worth knowing.** Finding the header cheaply for Stream mode turned up a long-standing cost in `get_valid_header`: it located the image HDU by testing `hdu.data is not None`, which with `memmap=False` materialises the entire pixel block. Since `load_image` calls it and then reopens the file to read the pixels again, *every* FITS load in SASpro was reading the data twice. The test is now header-based (NAXIS plus non-zero NAXIS*n*), which is 39.6 ms → 0.6 ms on a 48 MB frame and speeds up FITS loading everywhere, not just in Blink.

### 13.11 Stream mode internals

Opening a folder in Stream mode runs a header-only probe per file — about 0.9 ms for a FITS frame, roughly 375× cheaper than decoding it — and builds the tree from that. Entries exist with no pixels attached.

Decoded frames live in an LRU cache under a byte budget (`blink/stream_budget_mb`, 1 GB by default), evicted oldest-first. A single frame larger than the entire budget is still kept, because evicting it would mean never being able to display it. Two background worker threads run the prefetch, three frames ahead in whichever direction you are travelling; an interactive click cancels any queued-but-unstarted prefetch so it never waits behind speculative work. Concurrent requests for the same frame collapse onto one decode.

The cache is keyed by **file path, not row index**. That matters more than it sounds: deleting a row shifts every index after it, and an index-keyed cache would then be able to serve one frame's pixels under another frame's row. With path keying a stale entry can only ever waste a little memory — never show you the wrong picture, which is the one failure a blink comparator must not have.

Metadata and pixels have different lifetimes. When a frame is decoded, its header, bit depth, mono flag and background are folded back onto the entry permanently; only the pixel array is subject to eviction. So a frame that has been viewed or measured once keeps its tree grouping and its metric columns forever, at a cost of a few hundred bytes.

### 13.12 Storage dtype

Blink stores display data as uint16 unconditionally. The frame has already been stretched and clipped to \[0, 1\] by the time it is stored, and the only thing that re-expands it is the Aggressive Stretch, whose steepest slope is `k / arcsinh(k) = 2.07×` at `k = 3.7 × 1.25`. Working through what each width survives that boost:

- **float32** — 16.7M levels become about 8.1M, for an 8-bit display. Measured against uint16 on a stretched frame, the final displayed frame differs by at most 1 LSB on 0.4% of pixels and carries the same number of distinct levels. Two extra bytes a pixel for nothing anyone can see.
- **uint8** — 255 levels become about 123, which is *below* the 255 the display wants. Measured: 65% of pixels differ from the float32 reference, and the frame carries 73 distinct levels where float32 carries 136. That is visible banding, and the old RAM tier was applying it on exactly the machines least able to spare the quality.

uint16 is the only width that is neither lossy nor wasteful. A 6000×4000 frame drops from 96 MB to 48 MB, so a 500-frame session that used to want 48 GB now wants 24 GB — and the real memory levers remain the load-scale buttons (4× / 16× / 64×) and Stream mode.

### 13.13 Align Stars matching

The measuring pass (§ 13.1) already holds a full SEP catalogue for every frame, so it keeps the 100 brightest detections' positions, converted to native pixels: a measured pixel that covers *s* native ones maps as `xnative = (x + 0.5)·s − 0.5`, SEP putting the first pixel's centre at 0. Matching two frames never reads pixels again:

1. **Shift vote.** Every pairing of the 50 brightest stars on each side votes for the offset between them, in 8-pixel bins. Dithered subs from one night pile into one bin; the median of its votes is the starting shift.
2. **Refine.** Mutual nearest neighbours within 24, then 8, then 3 native pixels, each round followed by a least-squares similarity fit (rotation, uniform scale, shift). That absorbs drift and a few tenths of a degree of rotation.
3. **Fallback.** When the shift does not hold (a meridian flip, field rotation, another binning, a mirrored frame), the triangle matcher Star Alignment uses runs on the two star lists, and its answer is refitted on every star it pairs up.
4. **Acceptance.** A fit counts only if at least 6 stars land within 3 native pixels of a reference star (on the shift path, also a quarter of the shorter list), at a scale between 0.2 and 5×. Chance pairings at that radius come to about 0.1 a frame even for 100 stars on a 1920×1080 sensor, so an unrelated field cannot pass. A frame that fails is left unaligned rather than placed by a guess.

The pixel figures above are for stars measured at 1:2, the metrics' scale. With PreLoad at 1:4 or 1:8 the stars are measured on the frames as held, so each position is 2 or 4 times coarser in native pixels; both lists are then matched in 1:2-equivalent units (native pixels divided by the load scale over 2), which keeps every radius, and the odds of a chance pairing, the same in measured pixels.

Each frame keeps one 3×3 matrix, native frame pixels to native reference pixels. On display it is rescaled for both frames' load scales and applied to the finished 8-bit display frame with a bilinear warp onto the reference frame's pixel grid, after the stretch and the satellite overlay, so the stretch never sees the black border the warp adds.

Measured on real subs: 43 Dwarf mini frames spread over a night (1920×1080, rotation within ±0.6°) all matched on the shift path in 2–6 ms each and agreed with a pixel-level astroalign solve to 0.16 px. In a folder holding two targets (mono LRGB, 2×2), every frame of the other target was rejected and every frame of the reference's target matched, across filters. Measured on the frames as held at 1:4, both sets matched in full; against a fit from 1:2 stars the median difference was 0.5 displayed pixels for the Dwarf (at most 1.0) and 0.1 for the 2×2 mono set. At 1:8 the 2×2 mono set matched 20 of 23. A Dwarf mini frame at 1:8 is 240×135 pixels with about 12 detectable stars, too few to match, so nearly all of those frames are shown as captured.

> **Credits.** Blink Comparator is **SASpro**'s own tool. Star measurement uses **SEP** (Barbary 2016), the Python port of E. Bertin and S. Arnouts' **Source Extractor** (SExtractor), which is where the `a` / `b` second-moment axes and the background model come from. Satellite trail detection uses **Cosmic Clarity**'s ResNet dual-classifier model (see the Cosmic Clarity suite documentation for model provenance). Image loading and debayering use SASpro's existing engines (`setiastro.saspro.legacy.image_manager` for loads, `setiastro.saspro.debayer` for the canonical debayer path shared with the Stacking Suite). XISF parsing uses the **xisf** Python module (Sergio Díaz), and the XISF format specification is PixInsight's. The MAD-based robust-sigma guide line uses the classical 1.4826 Gaussian-consistency factor (Rousseeuw & Croux 1993). Align Stars' fallback matcher is SASpro's adaptation of **astroalign** (Beroiz, Cabral & Sanchez 2020, Astronomy and Computing 32:100384). Video export uses **OpenCV**'s VideoWriter with codec fallbacks and **imageio-ffmpeg** as a portable last resort.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
