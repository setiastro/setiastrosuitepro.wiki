SASpro's complete calibration-and-integration pipeline: from raw camera RAW/TIFF through master darks and flats, debayer, cosmetic correction, satellite trail masking, registration against any alignment model up to 4th-order polynomial, star-measured local normalization (Aperture Flux Normalization), drizzle, up to multi-panel mosaic sets, multi-frame deconvolution, and a final rejected-and-weighted integrated master — all driven from one window, with CPU, CUDA, MPS and DirectML backends shared across every heavy stage.

The Stacking Suite is laid out as five tabs along the top (*Pipeline*, *Darks*, *Flats*, *Lights*, *Image Integration*) with a bar below them on every tab (Add Darks / Flats / Lights / Directory, wrench, folder path, Change…, Open Log, Monitor, document) and almost every parameter you'll want to touch living in the orange-wrench **Stacking Settings** dialog. The sections below walk through each tab in the order you'll meet them, then cover the Settings dialog, then the maths and plumbing behind the scenes.

> **From the command line.** Run Full Pipeline also runs with no window, for scripts and imaging software: `setiastrosuitepro stack -i ./M42 -o ./M42/stacking`. See [Stacking Suite from the Command Line](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stacking-Suite-from-the-Command-Line).

> ### Contents
>
> - [The bottom bar & the wrench](#the-bottom-bar--the-wrench)
> - [1. Pipeline](#1-pipeline)
> - [1.3 Adding files: what goes where](#13-adding-files-what-goes-where)
> - [1.4 Before you run: settings that cost quality](#14-before-you-run-settings-that-cost-quality)
> - [2. Camera RAW and TIFF frames](#2-camera-raw-and-tiff-frames)
> - [3. Darks](#3-darks)
> - [4. Flats](#4-flats)
> - [5. Lights](#5-lights)
> - [6. Image Integration](#6-image-integration)
> - [7. Stacking Settings dialog](#7-stacking-settings-dialog--wrench)
> - [7.6 Local Normalization (Aperture Flux)](#76-local-normalization-aperture-flux)
> - [7.13 Optimize… — tuning for your hardware](#713-optimize--tuning-for-your-hardware)
> - [8. Profiles](#8-profiles)
> - [9. Technical details](#9-technical-details)
> - [9.1 Calibration pipeline](#91-calibration-pipeline)
> - [9.2 Master-frame integration](#92-master-frame-integration)
> - [9.3 Normalization & gradient](#93-normalization--gradient)
> - [9.4 Aperture Flux Normalization](#94-aperture-flux-normalization)
> - [9.5 Registration](#95-registration)
> - [9.6 Frame weighting](#96-frame-weighting)
> - [9.7 Rejection algorithms](#97-rejection-algorithms)
> - [9.8 Drizzle](#98-drizzle)
> - [9.9 Multi-frame deconvolution](#99-multi-frame-deconvolution)
> - [9.10 Registration Sets](#910-registration-sets)
> - [9.11 GPU backends](#911-gpu-backends)
> - [9.12 Hardware tuning — how the optimizer decides](#912-hardware-tuning--how-the-optimizer-decides)
> - [9.13 File layout & cleanup](#913-file-layout--cleanup)
> - Credits

## The bottom bar & the wrench

Two rows sit below the tabs and stay visible whichever tab is open:

| Control | What it does |
|---|---|
| **Add Darks…**, **Add Flats…**, **Add Lights…** | Add files as that kind, from any tab. A master among them goes to the Master Darks or Master Flats list instead (§1.3). |
| **Add Directory…** | Scans a folder (and its subfolders, when **Subfolders** is ticked) and sorts everything in it: raw darks, flats and lights to their tabs, masters to the master lists, finished stacks and rejection maps left out (§1.3). A bubble says how many of each went where, and the tab titles show the counts. |
| **Subfolders** | The same setting as *Recurse subfolders* on the Darks, Flats and Lights tabs. |
| **🔧 wrench (orange)** | Opens the **Stacking Settings** dialog — profiles, distortion/transform, alignment, performance, drizzle, MFDeconv tuning, rejection, cosmetic correction, comet, comet star removal. See §7. |
| **Current Stacking Folder** | Live display of the folder every intermediate file and master will land in. Reads from `stacking/dir` and tooltips the full path. |
| **Change…** | Picks a new stacking folder. The suite creates `Calibrated/`, `Normalized_Images/`, `Aligned_Images/` and `Masters/` underneath it on demand. |
| **Open Log** | Raises the dockable Stacking Suite log window. Everything the suite prints is tee'd to this log *and* to `stacking_log.txt` inside the stacking folder, so you have a timestamped record of every run. |
| **Monitor** | Opens the execution monitor, which shows what a run is doing. |
| **📄 document** | This help page. Added at the far right of the row. |

## 1. Pipeline

The default tab, and the easiest way to get a stack out the door. Five cards walk you top-left to bottom-right through the pipeline, each with a traffic-light indicator:

> **Workflow**<br> 1 Darks → 2 Flats → 3 Lights → 4 Calibrate → 5 Register + Integrate.<br> Cards go **red** when nothing is loaded, **yellow** when raw frames are present but no master has been built, and **green** when the step is complete.

The page lights the **one** button to press next in orange, and the line under the top cards says why: *Add Dark Folder…* first, then *Add Flat Folder…*, then *Add Light Folder…*. Each step is optional (no darks? go straight to flats or lights), and once lights are loaded nothing on the cards is lit and **Run Full Pipeline** turns from dim to full orange. With only calibrated lights in the stacking folder, *Register & Integrate All* is lit.

### 1.1 Card controls

- **1) Darks** — *Add Dark Folder…*, *Add Dark Files…*, *Add Master Dark…*, *Build Master*, *Darks Tab*. Flat darks and bias frames go here too. A master dark, master bias or master flat dark added with any of these goes to the Master Darks list; a master flat goes to Master Flats (§1.3).
- **2) Flats** — *Add Flat Folder…*, *Add Flat Files…*, *Add Master Flat…*, *Build Master*, *Flats Tab*.
- **3) Lights** — *Add Light Folder…*, *Add Light Files…*, *Check Subs in Blink…* and *Lights Tab*. **Check Subs in Blink…** opens the loaded lights in the Blink Comparator, which grades them; frames you flag there and move away with *Move All Flagged Images* (right-click its list) leave this stack too.
- **4) Calibration** — *Calibrate Lights* runs the pipeline (dark sub → flat div → optional pedestal → cosmetic correction → optional satellite masking). *Refresh Status* re-counts raw and master files.
- **5) Register + Integrate** — *Register & Integrate All* runs the full back-half, *Integrate All (Already Aligned)* integrates the aligned frames already in the stacking folder without registering again, and *Image Integration Tab* hands off to the advanced view.

### 1.2 Pipeline buttons at the bottom

These stay in view at the bottom of the page; on a short screen the cards above them scroll.

- **👁 Interactive** — the steps that stop and show you a preview, so you decide before the run goes on: **Interactive flat strength** (§5.2), **🔬 Tune Cosmetic Correction σ…** (§5.4) and **Review subs interactively before stacking** (§6.11). They are the same switches as on the Lights and Image Integration tabs: tick one here and it is ticked there.
- **Force clean slate — recalibrate & re-register all frames** — Run Full Pipeline normally reuses the calibrated and aligned frames already in the stacking folder and processes only new ones. Tick this to redo every frame.
- **🗑️ Clean Up Intermediate Files** — deletes `Normalized_Images/`, `Aligned_Images/` and loose `.dat`/`.npy`/`.tmp` inside the stacking folder to reclaim disk space between runs.
- **🚀 Run Full Pipeline** — chains everything: build master darks → build master flats → calibrate lights → register & integrate. Honours the current traffic-light state (will skip steps you don't need) and uses the current Settings for every stage. Dim until lights are loaded.
- **⚠ line under it** — shown when a setting would cost this stack quality (§1.4): red when one of them makes the stack noticeably worse, amber otherwise. Click it to see the list and fix them.

### 1.3 Adding files: what goes where

Every way of adding files (the bar at the bottom, the Pipeline cards, the Add buttons on each tab) looks at each file before it goes in:

- **Masters go to the master lists**, whichever button brought them in. A file is a master when its `IMAGETYP` says so (*Master Dark*, *Master Flat*, *MasterBias*: PixInsight writes these, in FITS and in XISF's `imageType`), when its file name says *master* or *stacked* as a word of its own (SASpro's `MasterDark_…`, PixInsight's `masterFlat_BIN-1_…`, Siril's `dark_stacked`), or when `NCOMBINE` or `STACKCNT` says it combines more than one frame. Master darks, master bias frames and master flat darks go to **Master Darks**; master flats to **Master Flats**. 32-bit float pixels alone don't make a master: Siril converts raw frames to float.
- **Raw frames** go by `IMAGETYP`, then by a folder named Darks, Flats, Lights…, then by the file name (`dark_001`, `FLAT_Ha_0001`). Bias and flat-dark frames count as darks.
- **Left out**: finished stacks (`MasterLight_…`, `IMAGETYP = MASTER STACK`) and rejection, weight and slope maps. They are not frames to calibrate.
- **Culled frames**: files named `Bad_…` (any case), the prefix Blink's *Rename Flagged Images* adds, are left out of folder scans and of the Calibrated folder's frames on the Image Integration tab. A file picked by hand with Add Files still goes in.
- **Files that say nothing** about their kind: from an Add Darks/Flats/Lights button they are taken as that kind. From **Add Directory…** at the bottom, the suite asks once what they are (lights, darks, flats, or leave them out).

After a folder scan, or when a file went somewhere other than the button's own tab, a bubble lists how many of each kind went where.

### 1.4 Before you run: settings that cost quality

**Run Full Pipeline**, **Calibrate Lights**, **Register & Integrate** and **Integrate** first check the settings, masters and filter names against the frames loaded. When one would cost the stack quality, a **Before You Run** window lists it with a way to fix it (a green button, or for masters the group's master list); **Run Anyway** runs with the settings as they are (red when something on the list makes the stack noticeably worse), and **Cancel** stops. The checks:

| Setting | Why it costs quality | Fix |
|---|---|---|
| ESD on a group of fewer than 16 frames | ESD is the most cautious method and needs depth: under 8 frames it behaves close to a plain average (red), from 8 to 15 it is weak (amber). Trails and hot pixels stay. | Switch to Winsorized |
| Kappa-Sigma on *kappa*² frames or fewer | Its spread is measured about the median over the n frames, so no frame can sit more than √n of it away: at kappa 3 nothing at all is rejected on 9 frames or fewer. | Switch to Winsorized |
| Sigma or Kappa below 2 | Throws out good data with the outliers: at 1.5 / 1.5 about 13% of every pixel's clean values. | Set back to 3 |
| Simple Average (No Rejection) | Trails, cosmic rays and hot pixels all go into the master. | Switch to Winsorized |
| Simple Median (No Rejection) | Up to 25% more noise than an average of the same frames. | Switch to Winsorized |
| Trimmed Mean trimming 25% or more from each end | Drops half of every pixel's values or more, good or bad. | Set Trim to 0.1 |
| Max Value outside Star Trail mode | Keeps every trail, hot pixel and noise peak. | Switch to Winsorized |
| SNR-weighted frame weighting | Scores noise alone, so dew, haze and cloud score well. | Switch to Balanced |
| CFA Drizzle on fewer than 64 frames (96 at 3×) | Too few samples to cover every output pixel: patches. | Drizzle the debayered frames, for this run |
| Apply Bias Subtraction with a master dark | A master dark built from raw darks already holds the bias, so it comes off twice and pixels pushed below zero are lost. | Turn off Bias Subtraction |
| Split dual-band OSC with lights that aren't dual-band | The split stacks emission lines only and replaces every group with its line groups. Next to a dual-band filter, a colour group whose filter it doesn't know (L-Pro, UV/IR) is split as Hα + OIII and gets no colour master; mono L/R/G/B frames, and colour frames through a single line filter, get no master at all (red). | Turn off the split, and stack those groups in a run of their own |
| A master dark or flat that doesn't match its lights | Darks: another size, an exposure more than 5% off, another gain or offset, or a temperature more than 5 °C away take off the wrong amount of dark current (the Lights tab badge already flags 2 °C). Flats: another size, filter or gain. Every frame is checked against the master it actually gets, masters picked per frame included (amber). | Each group that is off is listed with its master list, the one in its Dark or Flat row on the Lights tab: pick another master, or *Add a master dark…* / *Add a master flat…* to load one from disk. Under each list the window says whether a loaded master would match, or which master to build (“No loaded master dark is 30 s, gain 110, −10 °C”). **Run Anyway** calibrates with the masters shown. |
| Two filter names that may be one filter, not answered yet | Duo-Band next to HO or SO, say, left for later when the lights were added (§5.1). Kept apart, each name makes its own master from part of the frames (amber). | Stack Them Together; **Run Anyway** keeps them apart |

**Calibrate Lights** on its own checks only the bias, the masters and the filter names; with *Auto-register & integrate after calibration* on, it checks everything. **Register & Integrate** and **Integrate** don't check the masters: calibration is done by then. Groups of fewer than 3 frames are left out of the rejection checks (no method can reject on 2). Star Trail mode picks Max Value on purpose. What you decide here is not asked again during the run: the ESD and CFA questions that used to come up after registration stay quiet. To start runs without the window, untick **Show these warnings before each run** in it, or **Warn about problems before each run** in Stacking Settings → General; the ⚠ line on the Pipeline page stays.

## 2. Camera RAW and TIFF frames

Darks, Flats, Lights and Image Integration take frames as they come off the camera: FITS, XISF, TIFF and DSLR / mirrorless raws (CR2, CR3, NEF, ARW, DNG, RAF, ORF, RW2, PEF). Add them with the usual **Add Files** / **Add Directory** buttons; there is no conversion step. (Up to 2.0 a *Convert Camera RAW/TIFF* tab wrote debayered FITS copies first. It is gone: SASpro reads these formats itself.)

- **Bayer raws** stay a mosaic. Darks and flats are applied to the mosaic, and the calibrated frame is debayered with the rest, by the method in Settings, using the Bayer pattern LibRaw reports for the camera (written to the calibrated frame as `BAYERPAT`). Converting first debayered before calibration, so its masters were colour.
- **X-Trans raws** (Fujifilm X-series) are demosaiced by LibRaw when loaded, as the converter did, so their lights, darks and flats are calibrated in colour.
- **Exposure, ISO, date and camera** come from the raw's EXIF. A raw has no `IMAGETYP` or `FILTER`: the frame type comes from the tab you add it to (or a folder named Darks, Flats, Lights… in a directory scan), and a missing filter is asked for once, as for any frame without one. (For FITS and XISF frames the filter comes from `FILTER`, or, when that is missing, from `FILTER1`, `INDI FILTER` or `ESO INS FILT1 NAME`.)
- **TIFF** frames load as stored. A TIFF that SASpro wrote keeps its embedded header; any other has none, so the same rules as raws apply.
- In **Image Integration**, raws added directly (already calibrated elsewhere, or not at all) are debayered at registration.

## 3. Darks

Groups raw dark/flat-dark/bias frames and turns them into master darks. Raw darks are on the left and master darks on the right; drag the divider between them to give either more room. The options sit in one row under both, and **Turn Those Darks Into Master Darks** at the bottom.

### 3.1 Left: raw darks tree

- **Dark Frames tree** — grouped by exposure (seconds) and image size; metadata column shows file count, total integration time, temperature, gain and offset; each dark's row also shows the night it was shot. Temperatures are grouped in the steps set in Settings (*Temp grouping step*), but the rows show the darks' real temperatures, and master darks are named by their median temperature.
- **Add Dark Files**, **Add Dark Directory** — adds files or scans a folder. The directory scan honours *Recurse subfolders* and sorts by `IMAGETYP`: darks stay here, flats are routed to the Flats tab, lights to the Lights tab, and masters to the Master Darks and Master Flats lists (§1.3). Files that say nothing about their kind are taken as darks.
- **Remove Selected** — removes highlighted items from the list only.
- **Clear All** — removes every dark from the list, after asking. Files on disk are not touched.

### 3.2 Options and the build button

- **Recurse subfolders** — shared with the Flats and Lights tabs via the `stacking/recurse_dirs` setting. Darks don't use sessions, so the tab has no session controls; capture dates split them instead (*New master after a gap of*, below).
- **Exposure Tolerance (seconds)** — 0–30 s window around each exposure for grouping (default 5 s). Prevents a 299.8 s dark being orphaned from a 300.0 s group.
- **New master after a gap of** — darks with the same exposure, size, temperature, gain and offset make one master until there is a gap of more than this many days between the nights they were shot (default 30 days; *every night* makes one master per night). A dark library shot over a few nights stays one master, while darks from other months or years become separate masters, named by their first night (`MasterDark_2025-11-20_300s_…`). Darks with no capture date combine as before. Each light, and each flat group, then uses the master nearest its own date (the Dark rows on the Flats and Lights tabs show which).
- **Turn Those Darks Into Master Darks** — the big yellow-bordered button. Builds one master per unique (exposure, size, temperature bucket, gain, offset) group, split where the darks' capture dates leave a gap (above), using the **Calibration Rejection Algorithm** set in Settings (default: Winsorized Sigma Clipping).

### 3.3 Right-click & context

### 3.4 Master Darks list

On the right: every master dark currently loaded, with its exposure and file path. **Load Master Dark** adds a pre-built master from disk; **Remove Selected** removes items from the list and persists the change, and **Clear All Masters** removes every master dark from it (the Master Flats list on the Flats tab has the same two buttons). Files on disk are not touched.

## 4. Flats

Same shape as Darks, with filter awareness: raw flats on the left, master flats on the right, options in two rows under both and the build button at the bottom. Each flat group shows the master dark it will use, and you can change it there.

### 4.1 Left: raw flats tree

- **Flat Frames tree** — two columns: Filter & Exposure, Metadata. Under each group: its **Dark** row (§4.3) and an **N frames** row; click that to list or hide the group's frames.
- **Add Flat Files** / **Add Flat Directory** — same semantics as Darks.
- **Remove Selected**, **Clear All** — as on the Darks tab.

### 4.2 Options and the build button

- **Recurse subfolders**, **Auto-detect session** — shared toggles. When Auto-detect is off, the **Manual Session** field beside them applies to every new flat.
- **Manual Session** — freeform tag (e.g. `Night1`, `2025-12-13`, `SessionA`). Only used when Auto-detect is off, and master flats always include their session in the key.
- **Exposure Tolerance (seconds)** — sub-second precision (0–30 s, step 0.01), persisted. Flats are usually short, so a tight tolerance groups 1.1 s and 1.2 s shots correctly.
- **Auto-Select Closest Master Dark** — for every flat group, picks a master dark of the same size, then with matching GAIN/OFFSET (within 1 count), then the nearest exposure, then the nearest date, then the nearest temperature. When none matches both gain/offset and exposure, it picks by measured dark level, as for lights (§5.1, Dark). Unchecked, a group gets no dark unless you pick one in its Dark row.
- **Turn Those Flats Into Master Flats** — builds one master flat per (filter, size, session) group.

### 4.3 Each group's master dark

The **Dark** row under a flat group lists:

- **Auto: &lt;name>** — what Auto-Select picks for this group.
- Every loaded master dark, with its exposure, gain, temperature and size. One of another size is listed but greyed out.
- **None** — flats go through without any dark subtraction. Useful for cameras where the flat-dark pedestal is baked in.
- **Add a master dark…** — loads one (as *Load Master Dark* does) and uses it for this group.

The badge beside it says why: **✓ auto**, **✎ your choice** or **✎ none**, plus a **⚠** when the dark is another size, its exposure differs by more than 5% (or the exposure tolerance), its gain or offset differs, its temperature differs by more than 2 °C, or its darks were shot further from the frames than *New master after a gap of* (3.2). **Turn Those Flats Into Master Flats** uses exactly the dark each row shows.

Right-click a flat group for **Set Session Tag…**, which retags the whole group.

## 5. Lights

Where you load the actual signal data, apply the calibration pipeline, and optionally hand off straight to registration.

### 5.1 Lights tree

Five columns: Filter & Exposure, Metadata, Master Dark, Master Flat, Corrections. Grouped by filter at the top level and by (exposure, size) beneath. Each frame shows the masters it gets (**✎** marks a frame's own pick, §5.6).

**One filter under two names.** Groups follow the filter name in each frame's header, and capture programs write one filter in different ways. Names that differ only in spelling join one group as the lights come in, without asking: Hα, Ha, H-alpha and Hydrogen; SII, S2 and Sulfur; OIII, O3 and Oxygen; L, Lum and Luminance; R and Red; Ha/OIII, HaO3 and HO; SII/OIII, SiO3 and SO; “Ha 7nm” and “H-alpha 7 nm”. The group keeps the name loaded first, and the log says which names joined it. A bandwidth or a maker's name keeps names apart: Ha 3nm and Ha 7nm, or L-eXtreme and L-Ultimate, are two filters.

Names that may or may not be one filter are asked about once the lights are added: a dual-band name that doesn't say which lines it passes next to a dual-band name that does (Duo-Band and HO, or Duo-Band and SO: older Dwarf files say Duo-Band, newer ones HO), and the same lines written two ways where one name is only the lines (Ha and Baader Ha 7nm).

- **Same Filter: Stack Together** makes one group. It takes the name that says which lines it passes (HO, not Duo-Band, since the dual-band split reads the lines from the name), else the name with more frames.
- **Different Filters: Keep Apart** keeps one group, and one master, per name, and isn't asked again.
- **Decide Later** leaves the question to the pre-run check (§1.4).

Calibration writes the group's name into each calibrated frame's FILTER, so registration and integration keep the grouping. The Image Integration tab groups calibrated frames the same way. The answers last until **Clear All**.

Under each group:

- **Dark** — the master dark for the whole group. Auto picks one of the same size, then with matching GAIN/OFFSET, then the nearest exposure, then the nearest date, then the nearest temperature. Frames of one group shot far apart can get different darks; the row then says how many. <br>**When no master matches both the gain/offset and the exposure**, Auto measures instead of ranking by the headers: gain numbers mean different things from one camera maker to the next, so “nearest gain” would be a guess. It measures each master dark's level (its median, read once per file), draws a straight line *level = pedestal + dark current × exposure* through those points, reads off the level a master at the frames' own exposure and gain would have, and picks the master closest to it. The line comes from the masters at the frames' gain when there are two or more exposures of them; with one, from that master's level and the slope measured on the other gains; with none, from one line through every master. Fewer than two exposures in all: Auto falls back to the header ranking. The badge then reads *✓ auto, by measured dark level*, still with the gain or exposure warning, and the stacking log has a `📏 Auto dark` line with the numbers. An exact match always wins without measuring.
- **Flat** — one row per session (night) in the group, since flats are matched by night. Auto picks a master flat of the same filter and size from the same night, else the nearest night, preferring a matching gain.
- **N frames** — click to list or hide the group's frames.

Each Dark and Flat row lists **Auto: &lt;name>**, every loaded master (one of another size greyed out), **None** and **Add a master dark/flat…**. Its badge says why: **✓ auto**, **✓ same night**, **≈ nearest night: &lt;date>**, **✎ your choice**, **✎ none**, and a **⚠** when nothing fits or the master is another size, another filter, another gain, or an exposure or temperature away from the frames. When a row's frames would get different masters (different temperatures, say), it reads **Auto: N masters, picked per frame**. **Calibrate Light Frames** uses exactly what each frame shows.

The buttons under the list, in one row:

- **Add Light Files**, **Add Light Directory** — files or recursive folder scan.
- **Remove Selected** — removes highlighted leaves from the tree only.
- **Clear All** — removes every light from the list, after asking, along with any Dark/Flat picks you made for them. Files on disk are not touched.
- **Override Dark Frame**, **Override Flat Frame** — for the selection (§5.6).

### 5.2 Layout, sections and the Interactive strip

Under the list, the options are in two sections that fold to one line each. The line says what is on (*Darks and flats · Cosmetic correction · pedestal 50*), so a closed section hides nothing. Click it to open or close it; the suite remembers. **Calibration** (§5.3) starts open. Drag the divider above the sections to give the list more room.

- **Loading & Sessions** — **Recurse subfolders** and **Auto-detect session** (shared toggles), and the **Manual Session** field: same as Flats, shared via `stacking/session_keyword`.

At the bottom, always in view:

- **👁 Interactive** — the steps that stop and show you something before calibration goes on:
  - **Interactive flat strength** — before saving each calibrated group, pops a side-by-side preview letting you tune α (0 = no flat, 1 = normal, 2 = doubled correction) with a live “raw / corrected” view. Lifesaver when your flats slightly over- or under-correct vignetting.
  - **🔬 Tune Cosmetic Correction σ…** — §5.4.
  - **Check Subs in Blink…** — opens the loaded lights in the Blink Comparator, as on the Pipeline page (§1.1).
- **🚀 Calibrate Light Frames 🚀**, with **Auto-register & integrate after calibration** beside it — when that is checked, the moment calibration finishes the suite switches to Image Integration and clicks *Register and Integrate Images* for you.

### 5.3 Calibration section

- **Enable Cosmetic Correction** — MAD-based hot/cold pixel detector with structure protection. On by default. Tuning lives in the Settings dialog (§7.10); the Lights tab has a **🔬 Tune Cosmetic Correction σ…** button that opens a dedicated preview dialog on your selected frame.
- **Apply Pedestal** — adds a small positive constant to each light *after* the dark is subtracted and the flat divided out, so a near-black sky never clips at zero. It goes on after the flat so the flat cannot shape it. **Pedestal (0–1000)** below is the DN value; divided by 65535 internally (so 50 ≈ +0.000763 in 0–1 units).
- **Auto** (beside the pedestal value) — works the pedestal out for each light instead of using the value you typed: just enough to lift the darkest part of that frame's sky clear of zero, and nothing at all when the sky is already clear. It never adds more than 1000 ADU. After calibration the log gives the median and the range used, and warns when a frame asked for more than the limit, which usually means the master dark does not match the lights. See §9.1.
- **Apply Bias Subtraction (For CCD Users)** — subtracts a scaled master bias. Modern CMOS cameras use correlated double sampling and don't need this; tooltip reminds you. Ticking it asks for the master bias once; unticking it stops the subtraction. With a master dark built from raw darks the bias would come off twice, and the check before a run says so (§1.4).
- **Remove Satellite Trails During Calibration** and its **Workers** — §5.5.

### 5.4 🔬 Tune Cosmetic Correction σ…

In the 👁 Interactive strip of the Lights tab and the Pipeline page. Opens the standalone Cosmetic Correction dialog on your selected light (or the first available). Use the ◀ / picker / ▶ bar at the top to bounce between frames. Adjust Hot σ and Cold σ with the live preview until you're happy with how it handles hot pixels without eating star cores. “Save σ Settings” writes the values back here so calibration uses them.

### 5.5 Satellite trail masking

- **Remove Satellite Trails During Calibration** — after calibration, a CNN finds satellite trails and clips affected pixels to zero. Those pixels are then treated as no-data and excluded during integration, so trails are rejected cleanly without leaving residual bands. Because the trail is baked into the frame, it stays perfectly aligned through registration.

### 5.6 Overrides & context

- **Override Dark Frame**, **Override Flat Frame** (in the row under the list) — file pickers that load a master and use it for the selection: selected frames get it as their own pick (**✎**), a selected exposure or filter group gets it in its Dark or Flat rows.
- **🚀 Calibrate Light Frames 🚀** — the big orange button at the bottom. Runs the two-phase GPU pipeline (see §9.1).
- **Right-click a light** — *Override Dark Frame*, *Override Flat Frame*, *Use the Group's Dark and Flat* (drops the frames' own picks) and *Set Session Tag…*. Can be applied to a whole exposure group at once.

## 6. Image Integration

The back half of the pipeline. At the top, the list of calibrated lights ready for registration + integration, its buttons, and the reference frame (§6.4). Under it, every option sits in a section that folds to one line: **Output**, **Drizzle**, **Grouping & Debayer**, **Registration Sets**, **Special Modes**, **MFDeconv** and **GPU Acceleration**. Each line says what is set in it (*Off*, *On · 2x · drop 0.65*, *Auto-crop 95% · plate solve*); it turns bold when something that changes the result is on (drizzle, MFDeconv, a special mode, more than one set), so a closed section never hides a mode that is running.

- Click a section's line to open or close it. The suite remembers which are open. Before you have chosen, a section starts open only when its mode is on.
- Ticking **Enable Drizzle**, **Enable MFDeconv**, the comet stack, Star-Trail Mode or the dual-band split opens its section.
- The sections take the height of what is open in them and the list the rest; drag the divider between them to change that.
- At the bottom, always in view: the **👁 Interactive** strip and the run buttons (§6.11).

### 6.1 Calibrated Light Frames tree

Four columns: Filter – Exposure – Size, Metadata, Drizzle (per-group indicator), Set (registration-set membership). Grouping follows filter + (exposure ± tolerance) + size, with the tolerances set below.

- **Add Light Files** — adds calibrated `_c.fit` files directly; useful if you pre-calibrated outside the suite.
- **Remove Selected** — drop frames from this run only.
- **Clear All** — drops every frame from the list, after asking. Like Remove Selected, the files stay in `Calibrated/` and stay out of the list until you close Stacking Suite. A frame you calibrate again, or add again with **Add Light Files**, comes back.

### 6.2 Output and Grouping & Debayer sections

**Output**:

- **Auto-crop output** + **Coverage %** — crops the final image to pixels covered by at least this fraction of frames (default 95%). Prevents the ragged, dark-cornered borders you get from registered mosaics.
- **Plate solve master(s) before saving** — runs the Gaia → ASTAP → Astrometry.net waterfall on the final master and merges the WCS into the saved FITS header.
- **Save rejection layers with master lights**, **Save per-frame rejection masks** — §6.9.

**Grouping & Debayer**:

- **Exposure Tolerance (sec)** — 0–900, step 5. 0 = exact match.
- **Gain Tolerance** — 0–500, step 5 (default 10). 0 = exact match; 500 = ignore gain. Keeps high-gain and low-gain subs from being stacked together by accident.
- **Debayer** — RCD (default) / Edge-aware / AHD / VNG / Bilinear / Strict CFA. Only used for non-drizzle OSC integration; ignored when CFA Drizzle is on.

### 6.3 Drizzle section

- **Enable Drizzle** — master toggle.
- **Scale** — 1×, 2×, 3× output grid.
- **Drop Shrink** — the pixfrac, 0–1.0 (default 1.0). Smaller values give sharper output at the cost of noise and empty pixels.
- **CFA Drizzle** — maps R/G/B CFA samples directly into channels (no interpolation). Requires Enable Drizzle; the suite's native way to drizzle one-shot colour.

### 6.4 Reference frame

In the row under the list, outside the sections.

- **Select Reference Frame** — manual pick, locks the reference until you unlock. When the lights fall into several registration sets (§6.5), the pick anchors the set that holds that frame and the other sets choose their own best frame. Picking the original light works as well as picking its calibrated copy. A frame from outside the lights is used only when there is a single set.
- **Auto-accept measured reference** — the best-scoring frame (by the weighting criteria in §9.6) is used automatically. Checking this disables the manual Select button and unlocks any previously locked reference.

### 6.5 Registration Sets section

A full subsystem for independent references — use it for mosaic panels or completely different targets loaded in one run. See §9.10 for the full logic. Controls:

- **Active set** dropdown + **New Set…** — create a named set.
- **Assign Selected → Set** — moves the highlighted frames (or whole groups) into the active set.
- **Reset Selected → Default** — unassigns.
- **Filename keyword** + **Assign from filenames** — looks in each filename for the keyword (default: `Panel`) followed by a separator (space, underscore, hyphen, or dot) and a tag — e.g. `Panel 1`, `Panel_2`, `Panel-3` → three sets. Unmatched frames stay in Default.
- **Reference for active set** — Pick… (manual) / Auto (best in set).

> Each registration set integrates separately into its own master, with its own reference. Unassigned frames use the Default set and the global reference above. “Already registered” precheck decisions are reused across every set in a single multi-set run so you only get prompted once.

### 6.6 MFDeconv — Multi-Frame Deconvolution

SASpro's multi-frame deconvolution engine, implementing the ImageMM method of Sukurdeep et al. (2025) with original engineering extensions for real astrophotography data — most notably a **rejection-aware MM update** that reuses the stacking rejection maps to exclude satellite trails, aircraft, transient defects and hot-pixel outliers from the per-iteration updates (this is exactly what the *Rejection Strength* control blends).

> **Implementation whitepaper — Franklin Marek (2026):** *“ImageMM: Multi-Frame PSF-Aware Deconvolution — Practical Notes & Implementation Diagram”*, Zenodo working paper, DOI `10.5281/zenodo.17252270` (GPL v3). Documents SASpro's forward model, MM update, super-resolution path, and the rejection-aware extension that is original to this implementation.

Controls (see §9.9 for the maths):

- **Enable MFDeconv during integration** — master toggle.
- **Super Resolution** + **×** factor — reconstruct on an r× super-res grid using SR PSFs. Compute grows roughly as r^4, so 2× is practical, 3× is heavy, 4× is heroic. Drizzle usually gives better results per minute.
- **Save intermediate iterative images** — dumps the seed and every iteration into a subfolder next to the final output. Essential for diagnosing bad κ/δ.
- **Iterations (max)**, **Min iters** — iteration bounds.
- **Update clip (κ)** — limits per-iteration multiplicative step. κ=1 means no change; 1.05–1.5 is conservative, \~2 is punchier. Tooltip walks through this.
- **Color mode** — *PerChannel* (RGB independently) or *Luma* (luminance only).
- **ρ (loss)** — Huber or L2.
- **Huber δ** — cutoff between quadratic and linear regimes. **Negative values** mean *scale×RMS* (so δ = −2 uses 2×RMS); smaller \|δ\| → more pixels counted as outliers.
- **Rejection Strength** — how much the stacking rejection maps count, 0–1. At 1 rejected samples are left out; in between they keep a weight of 1 − strength, in a single solve.
- **Auto Star Mask**, **Auto Noise Map** — session-only toggles (always default to on). Star masks protect stellar cores from ringing; the variance map (noise map) weights the data term per pixel.

> **Dark rings around ordinary stars?** Raise *Dilate (+px)* in the tuning dialog (§7.8) so the stars' region covers the ring, or lower *Star detect σ* so it takes in more stars. A faint ring left around the very brightest stars forms during their own *Star iterations*, before they stop; fewer star iterations soften it.

> **Sharpening an MFDeconv master.** MFDeconv is an analytic deconvolution, not a neural network. It fits a physical model to your own subframes — each frame's measured PSF and noise — with no training data and nothing learned from other images. The method (ImageMM) was developed by professional astronomers for restoring real research data.<br><br>The master it produces is already deconvolved. AI sharpeners such as BlurXTerminator were trained to remove the blur of an ordinary stack and never saw already-deconvolved data, so on an MFDeconv master they over-sharpen: hard, artificial-looking stars and rings. Use any further sharpening or deconvolution with caution — skip it, or apply it gently and check the stars at 100 %. For more detail, push MFDeconv itself as far as your data supports: a more negative Huber δ, more iterations, or a larger κ.

### 6.7 Special Modes section

- **🌠 Create comet stack (comet-aligned)** — registers on the comet nucleus instead of stars. Mutually exclusive with Drizzle, MFDeconv and Star-Trail.
- **★★ Star-Trail Mode ★★ (Max-Value Stack)** — skip registration/alignment and use Maximum-Intensity projection for star trails. Mutually exclusive with the others.
- **Split dual-band OSC before integration** — splits one-shot narrowband data into channels (SII/OIII → R=SII, G=OIII; Hα/OIII → R=Hα, G=OIII). Produces two mono masters per group. When the loaded colour lights name a dual-band filter (L-eXtreme, L-Enhance, L-Ultimate, ALP-T, NBZ, HaO3, HO, SiO3, SO…) and the split is off, a line under it names them, as does the section's summary when it is folded. The split makes line masters only: stack broadband colour (L-Pro, UV/IR) and mono L/R/G/B groups in a run of their own; the pre-run check names any it would split or leave out.
- **Advanced Dual NB Split (matrix)** — plate-solves a few subs per dual-band filter, fits an empirical NBExtract mixing matrix, and applies it per-frame instead of the naive R→Hα/G→OIII assignment. The star colours for the fit are measured on those subs' calibrated Bayer mosaics demosaiced bilinear, which keeps each channel's own light; RCD and the other sharper demosaics blend an undersampled star's channels and would overstate the cross-talk. Each line frame is the blend of unmixed line and raw channel that NBExtract's Extract makes, kept linear for integration, and the log lists the R, G and B weights each line gets. Only applies to non-drizzle groups.

### 6.8 Comet options (Special Modes)

- **Pick comet center…** — opens the reference frame and lets you click the nucleus. Enabled only when comet mode is on.
- **Also output Stars+Comet blend** — produces a feathered blend of the star-aligned and comet-aligned stacks alongside both masters.
- **Mix** — 0–1 opacity of the comet layer in the blend (default 1.0).
- **Save all starless comet-aligned frames** — keeps every intermediate starless frame for inspection. Requires comet star removal to be enabled in Settings (§7.12), otherwise greyed with a hover reason.

### 6.9 Rejection output (Output section)

**Save rejection layers with master lights** — off in the recommended settings that new installs and Factory Reset use. When on, master light FITS files are saved as multi-extension FITS (MEF) with extra HDUs containing the rejection any-mask, fraction map, and count map — useful for post-mortem analysis and for feeding back into MFDeconv. Off = smaller single-HDU FITS.

**Save per-frame rejection masks** — off by default. When on, the integration also writes one small FITS mask per frame to `Rejection_Masks/<group>/` in the stacking directory, on the registered grid: white (255) = rejected by the rejection algorithm (in any channel), grey (128) = no data in that frame (alignment borders, trails already removed at calibration), black (0) = used. Use it to check what rejection removed from individual frames, for example by blinking the masks against the master. While integrating it holds one byte per pixel per frame in memory (100 frames of 26 MP: about 2.6 GB), as drizzle already does. Applies to normal stacking; comet stacks don't write them.

### 6.10 GPU Acceleration section

- **Backend: …** — shows the currently detected acceleration backend (CUDA, MPS, DirectML, or CPU).
- **Install/Update GPU Acceleration…** — downloads PyTorch with the right backend for your hardware. One-time per machine; needs supported Python (3.12/3.13/3.14).
- **?** — help popup for “GPU still not being used” troubleshooting steps.

### 6.11 The Interactive strip and the run buttons

Pinned at the bottom of the tab.

- **👁 Interactive: Review subs interactively before stacking** — after the subs are measured, a plot of every sub's weighted score per filter, with a red line you drag: subs below it get weight 0 and stay out of this stack (the files are not touched). Its Advanced view shows FWHM, eccentricity, background, star count and noise side by side. It needs *Reject score outliers* on in Stacking Settings (§7.9) and at least 10 subs of a filter; without the review, subs below median − k·σ of the score are left out automatically. The same switch as on the Pipeline page. <br>Its **Red subs** list says what happens to the red ones:
  - **Keep the files, leave them out of this stack** (recommended) — weight 0 for this stack only; a later run measures them again.
  - **Move them to a folder after stacking** — Apply asks for the folder. Once the stack is written, each red sub's original light file and SASpro's calibrated copy of it are moved there (a name already in the folder gets `_1`, `_2`…), and both leave the Lights and Image Integration lists.
  - **Delete them permanently after stacking** — asks first. Once the stack is written, the same files are deleted. There is no undo.
  - **Stop stacking and look at them in Blink** — the run stops there, and every sub the review showed opens in the Blink Comparator with the red ones flagged (“Sub review: below the red line” in its Quality column). The red subs leave the Image Integration list, but their files are not touched. Cull in Blink (flag with **F**, or remove frames from its list), then click **→ Stacking: Integration**: with nothing selected every unflagged sub goes back, or select the ones to send. For each filter you send, the subs sent are the ones stacked, and that filter's other reviewed subs leave the Image Integration list and their lights the Lights list (files untouched). A filter you don't send stays as it was, so filters can be sent one at a time, and culling more and sending again decides it again. A send of only red subs just adds them back. Frames you move or delete from Blink's right-click menu leave the Stacking Suite's lists too. Then run the stack again. Offered when the Stacking Suite was opened from the main window.
  Move and Delete wait until the stack is written, since the run still reads the frames (MFDeconv too). A run that is stopped or fails moves and deletes nothing.
- **🔥🚀 Register and Integrate Images 🔥🚀** — the full back-half: register every group against its reference, normalize, reject, weight, integrate, and save.
- **Skip Registration and Integrate** — integrate only. Expects `_r.fit` registered frames to already exist (from a previous run). Great for re-running integration with different rejection settings.
- **🗑️ Clean Up Temp Files** — same cleanup action as on the Pipeline tab.

**Adding new lights to an earlier session.** The Image Integration list shows every frame in `Calibrated/`, so after you calibrate new lights it holds the earlier frames too. When some of them already have registered versions in `Aligned_Images/`, Register and Integrate asks what to do:

- **Register N New → Integrate All** — registers only the new frames, then integrates them together with the earlier ones into one master.
- **Register N New → Integrate New Only** — registers only the new frames and integrates just them, into a master of their own. The earlier registered frames are not touched. The new frames are registered onto the same grid as the earlier ones, so a later Integrate All can still combine everything.
- **Register All** — registers and integrates every frame from scratch.

## 7. Stacking Settings dialog (🔧 wrench)

Two scrollable columns. Every parameter is live-persisted to QSettings (`stacking/…` keys), and OK triggers `save_stacking_settings` for a few derived fields. Cancel reverts the dialog's uncommitted changes but keeps anything already persisted mid-session.

### 7.1 Profiles (top strip)

Snapshot/restore your entire stacking configuration under named profiles. **New…** saves the current state under a new name; **Save** overwrites the selected profile; **Load** replaces the current configuration (and restarts the Stacking Suite dialog to force every control to re-sync); **Delete** removes a profile; **Export…** / **Import…** round-trip profiles via JSON. See §8 for the detail.

### 7.2 Distortion / Transform

- **Model** — Affine (fast), No Distortion (rotate/translate/scale), Homography (projective), Polynomial 3rd-order, Polynomial 4th-order.
- **Max control points** — 20–2000 (default 250). Caps the astroalign triangle set.
- **Solve grid downsample** — 1–8 (default 3). Lower is finer but slower.
- **RANSAC reproj (px)** — 0.1–10 (default 3.0). Only used for Homography and No-Distortion models.

### 7.3 Alignment

- **Refinement** — Fast (1 pass) or Accurate (3 passes).
- **Accept tolerance (px)** — 0.05–5.0 (default 0.2). Residual the solver must get under for success.
- **Accept max shift (px)** — 0–50 (default 2.0). Reject frames whose residual shift exceeds this after alignment.
- **Star detect σ** — 0.5–50 (default 20). Detection threshold above background.
- **Auto threshold (fit Max stars on reference)** — tries SEP thresholds 50→25→12→6→3σ on the reference and picks the lowest that does not exceed Max stars. Prevents oversaturation in dense fields.
- **Min star area (px)** — connected-pixel floor (default 10). Rejects hot pixels and noise.
- **Min star FWHM (px)** — 0.5–5.0 (default 1.2). Hot pixels are typically &lt;1 px FWHM.
- **Max ellipticity** — 0.1–1.0 (default 0.6). Rejects cosmic rays and satellite streaks (0 = round, 1 = line).
- **Max stars** — 50–5000 (default 100). Astroalign `max_control_points` cap.
- **Alignment workers** — how many processes the registration solve pass may use. **Auto** (0, the default) lets SASpro decide and the hint beside the box shows what that currently resolves to, e.g. `Auto → 4 (measured (gpu))`. Type a number to pin it. This is the same setting as **Alignment workers** in the Star Registration window's Advanced panel — one value, `stacking/align/workers`, shared between the two the way **Warp interpolation** already is. The **Optimize…** button sets it by measurement; see §7.13.

> **Why this matters more with the GPU detector than with SEP.** SEP is pure CPU and scales cleanly to every core. The GPU star detector does not: each worker process builds its own CUDA context, so past a certain count the card thrashes instead of going faster. Measured on an 8 GB card at 12 MP, 8 workers was the optimum and 16 wedged the card outright. Leave this on Auto unless you have a reason not to.

### 7.4 Performance

- **Use hardware acceleration if available** — master GPU toggle. Falls back to CPU automatically when unsupported.
- **MFDeconv Engine** — three radios: *Normal*, *Normal (cuDNN-free)* (fallback for older CUDA stacks), *High-Octane (Let 'er rip)* for maximum throughput.
- **Detected backend** — read-only readout.

### 7.5 Normalization & Gradient (ABE Poly²)

Optional 2nd-order background removal applied to every frame before stacking. See §9.3.

- **Remove background gradient (ABE Poly²)** — master toggle (default off).
- **Mode** — *Subtract (additive)* for sky-glow / amp-glow residuals; *Divide (flat-like)* for multiplicative illumination issues.
- **Sample points** — 20–600 (default 120) ABE-style background samples.
- **Downsample (AREA)** — 1–16 (default 6). Scales the frame down before fitting to speed things up and smooth out small structure.
- **Patch size (small)** — 5–51 odd (default 15). Local median window inside each sample.
- **Skip if strength &lt;** — 0–0.20 (default 0.01). A frame is corrected only when its fitted gradient spans at least this fraction of its sky level (0.010 = 1%); flatter frames are left unchanged. A pedestal added at calibration is not counted as sky, so the same value picks the same frames whatever the pedestal setting. After a run the log says how many frames were corrected and how many were left alone, and lists the gradient measured on each night, so one run is enough to choose this value.
- **Divide gain limits** — *lo*/*hi* clip for the division gain map (default 0.20 / 5.0). Division mode only.

### 7.6 Local Normalization (Aperture Flux)

Matches every registered frame to the rest of the set, region by region, just before integration. Stars measure where each frame was dimmed, and the frame is brought back to match. See §9.4 for how it works.

- **Aperture Flux Normalization** — master toggle (default off). When on, it runs once per integration group, after registration and before rejection. It writes no new frames.
- **Also match the sky background** — default on, and only available with the toggle above. After the brightness is matched, it also removes differences in sky glow between frames (light pollution, moon, airglow). The target cancels in that comparison, so nebulae and galaxies are not mistaken for gradient. The gradient every frame shares is left for ABE Poly² or for gradient tools on the finished stack. With it off no sky map is fitted, but each frame's sky *level* is still matched to the set with a single number, so the brightness scale cannot leave the frames at different sky levels.

> **When to turn it on:** data from several nights, thin cloud or haze in some subs, a wide field where extinction changes across the frame, frames from both sides of a meridian flip, or a flat that doesn't quite match every session. If your frames already agree, it does no harm: a clear frame gets one overall scale, which is ordinary global normalization.

It works alongside ABE Poly² (§7.5) or instead of it. Drizzle and frame weights need no settings of their own: drizzle applies the same maps to each original frame as it is deposited, and frame weights are unchanged.

### 7.7 Drizzle (advanced)

- **Kernel** — Square (pixfrac), Circular (disk), Gaussian.
- **Kernel width** — pixfrac/radius, 0–1 (default 1.0).
- **Gaussian σ (px)** — 0.05–3.0, enabled only when Gaussian kernel is selected.

### 7.8 Multi-frame Deconvolution (tuning)

- **Seed image** — *Integrated prepass image* uses the already rejection-cleaned master; *Robust μ–σ (live stack)* is a running mean with sigma clipping; *Median (Sukhdeep et al.)* is a tiled median stack.
- **Star mask** block — Star detect σ, Dilate (+px), Feather σ (px), Max star radius (px), Max stars kept, Keep-floor (0=hard mask, 0.2=gentle), Ellipse scale.
- **Variance map** block — VarMap sample stride, VarMap smooth σ, VarMap floor (log10, e.g. −8 = 1e−8 DN²).
- **Star iterations** (3), **Shadows stop** (3e-4), **Highlights stop** (3e-5) — where MFDeconv stops (§9.9). The stars get *Star iterations* and then keep their state while the nebula carries on; the stars' region is the star mask, so its *Dilate* sets how far around each star that reaches; a bright star's region also reaches as far as its own light does. The faint nebula stops at *Shadows stop* and the bright nebula at *Highlights stop*; a larger value stops sooner.
- **Reset MFDeconv to Recommended** — restores a known-good seed+mask+varmap set in one click.

### 7.9 Rejection

- **Algorithm** — 9 options:
  - *Weighted Winsorized Sigma Clipping* (default — sigma thresholds only)
  - *Kappa-Sigma Clipping* (sigma + kappa + iterations)
  - *Simple Average (No Rejection)*
  - *Simple Median (No Rejection)*
  - *Trimmed Mean* (trim fraction)
  - *Extreme Studentized Deviate (ESD)* (threshold)
  - *Biweight Estimator* (tuning constant)
  - *Modified Z-Score Clipping* (threshold)
  - *Max Value* (star-trail mode internally)
  Only the parameters relevant to your choice are shown.
- **Frame weighting** — *Balanced*, *PSF-weighted*, *SNR-weighted*, *Star-count-weighted*. See §9.6 for how each shifts the term exponents.
- **Sigma thresholds** — High / Low (0.1–10 each, default 3.0 / 2.0). Used by all sigma-based algorithms.
- **Kappa** — 0.1–10 (default 2.5). Used by Kappa-Sigma.
- **Iterations** — 1–10 (default 3).
- **ESD threshold**, **Biweight constant**, **Trim fraction**, **Modified Z threshold** — one row each, enabled according to the chosen algorithm.
- **Reject score outliers below median − k·σ** + **k** — after the subs are measured, a sub whose weighted score sits that far below its filter's median (σ from the MAD) gets weight 0 for this stack. Only filters with at least 10 subs, and only when the scores actually spread out. **Default to interactive review** ticks *Review subs interactively before stacking* (§6.11) in new sessions; **Start review in Advanced mode** opens that review on its per-metric view.
- **Analyze subs the way Blink does (flags only)** — on by default. While measuring, each sub also gets Blink's analysis (Blink help, §5.6): bad light (LP, Moon, dawn / dusk), focus, tracking / guiding, doubled stars, haze / clouds and satellite trails, each sub against its filter (all nights) and its own night. The stacking log lists every flagged sub and why, and the **Analysis Summary** window (the same one as Blink's, read-only here) pops up with the findings grouped by cause; *Review subs interactively* rings those subs in amber, a click on a dot gives the reason, and its *Analysis Summary* button brings the window back on top of it. It never rejects a sub or changes a weight: only the red lines do that. It costs about a second per sub on each core the first time and is kept with the cached measurement, so a re-stack does not pay it again. It needs 5 or more subs of one target, filter and exposure.

Choices here that would cost the stack quality on the frames loaded (ESD or Kappa-Sigma on too few frames, no rejection, a median, thresholds under 2, SNR weighting) are named under Run Full Pipeline and before each run (§1.4).

### 7.10 Cosmetic Correction (Advanced)

- **Hot σ**, **Cold σ** — 0.1–20 (recommended 10 / 5). Calibration uses the values shown. To pick them against a live preview of your own lights, use **🔬 Tune Cosmetic Correction σ…** on the Lights tab (§5.4).
- **Protect σ** — always applied. 2–50 (default 5.0). Patches whose local median sits this many σ above background are treated as real signal (star / nebula cores) and left untouched by the hot pass. A lone hot pixel can't move a median, so it's still corrected. Lower = protect more; higher = correct more aggressively. Set very high to disable protection.
- **Restore Recommended** — one-click defaults.

### 7.11 Comet (High-Clip Percentile tuning)

**High-clip k** / **Percentile p** — parameters of the High-Clip Percentile reducer used for comet nucleus stacks (defaults 1.30 / 25.0). See `_high_clip_percentile` in §9.7.

### 7.12 Comet Star Removal (Optional)

- **Remove stars on comet-aligned frames** — master toggle.
- **Tool** — StarNet, Cosmic Clarity DarkStar, SyQon (NAFNet), StarXTerminator.
- **Protect core radius (px)** — keep a disc around the nucleus from being “destarred” (default 22).
- **Core mask feather (px)** — soften the edge of that disc (default 6).

### 7.13 Optimize… — tuning for your hardware

Beside **Rows per pass** in the General column is an **Optimize…** button. It measures this computer rather than guessing, and writes three settings: which star detector registration uses, how many worker processes it uses, and how many rows go into one integration pass.

The answers are genuinely machine-specific. The same code on the same card picks different values at different sensor sizes, and on a high-core-count CPU with a modest GPU the CPU path can win outright. There is no constant that is right for everyone, which is why this exists.

#### Running it

> **Frame size (H / W)** — use your real sensor. The answer depends on it: the same 8 GB card was happy with 16 workers at 2048×2048 and wedged solid at 3000×4000. <br>**Frames in stack** — a typical session depth. Deeper stacks shift the band-height answer; at 24 frames one machine wanted 32 rows, at 128 frames the same machine wanted 16. <br>**Measure** — the two sweeps are independent and either can be run alone.

All four inputs are remembered, saved both when you press Run and when you close the window, so a large sensor is typed once. If the lights you have loaded disagree with the remembered size, the dialog says so beside the field rather than overriding your choice.

A run takes a few minutes and the GPU will be busy. Cancel stops at the next batch boundary. A configuration that overloads the card is abandoned automatically — see §9.12 for why that matters.

#### Reading the result

```text
GPU (torch) sweep:
   gpu x1      3.14s     30.55 frames/s
   gpu x2      2.21s     43.35 frames/s
   gpu x4      1.98s     48.47 frames/s
   gpu x8      2.29s     41.91 frames/s
   gpu: past the peak at 4 workers — stopping
CPU (SEP) sweep:
   cpu x32     3.13s     30.67 frames/s
GPU wins: 4 workers, 48.47 frames/s — 1.60x the best CPU (32 workers, 30.67 frames/s).
```

Each line is a real batch of detections through a spawn pool built exactly like registration's, so the numbers are what the pipeline will actually see rather than a synthetic benchmark.

> **The winner is not always the fastest row, and the log says why.** Anything within 3% of the best worker count, or 10% of the best band height, is treated as a tie and the *smaller* value wins — fewer workers means less VRAM and one less CUDA start-up each; a smaller band means less host RAM. When that happens the sweep names the faster option it passed over, the gap, and the threshold:
>
> ```text
> ✓ Band height 16 rows: 4.5 Mpx/s.
>    32 rows was fastest at 4.62 Mpx/s, but 16 is within 2.6% of it and holds
>    32.4 MB per band against 64.8 MB.
>    Anything within 10% of the best counts as a tie and the smaller band wins,
>    because band timings move about that much between runs. Set 'Rows per pass'
>    by hand for the outright fastest.
> ```

#### What it writes

| Setting | Key | Where it shows |
|---|---|---|
| Star detector (GPU torch or SEP) | `stacking/align/gpu_detect` | chosen automatically; a CPU verdict turns the GPU detector off |
| Registration workers | `stacking/align/workers` | **Alignment workers**, §7.3 — and the same box in Star Registration |
| Integration band height | `stacking/chunk_height` | **Rows per pass**, General column |

All three are ordinary settings afterwards: override any of them by hand, and they travel with profiles (§8) like everything else. Re-run the optimizer after changing GPU or camera — a stored measurement records the hardware it was taken on and is discarded if that no longer matches, with the hint beside **Alignment workers** saying so.

> **What Optimize does not tune.** Only the registration solve pass and the integration band height. The calibration, measurement, write and prefetch pools are CPU- and I/O-bound and stay at full core count — capping those to a GPU-derived number would make stacking slower, not faster.

## 8. Profiles

Profiles exist to let you save a complete working configuration — sigma thresholds, weighting mode, drizzle, MFDeconv tuning, cosmetic sigmas, every setting in §7 — under a name, and bring it back later.

- Changes made in the Settings dialog are saved *live* to QSettings. “Loading” a profile overwrites those keys and **restarts the Stacking Suite dialog** so every control re-reads them. Expect a brief flicker as the dialog re-opens.
- **Frank’s Settings (Recommended)** is built in, and a fresh install starts on exactly these settings. When SASpro ships new recommendations the profile is refreshed (your live settings only change when you click *Load*). If you had saved your own settings over it, they are kept as a profile named *My Saved Settings*.
- Export writes a JSON file with just the shareable keys (nothing machine-specific like absolute paths). Import validates and merges; incompatible or old-format keys are mapped forward where possible.

## 9. Technical details

*What the suite actually does under the hood, in the order a stack passes through it.*

### 9.1 Calibration pipeline

Calibration is a two-phase pipelined worker system (`calibrate_lights`):

**Phase 0 — master upload.** Every master dark, master flat and master bias is loaded to CPU, normalized where needed, and uploaded to the GPU exactly once. Interactive flat-strength dialogs (if enabled) are collected upfront so you can configure and walk away.

**Phase 1 — three-thread pipeline.** A producer thread reads raw lights from disk; a GPU thread runs dark subtraction, flat division and cosmetic correction; a consumer thread writes calibrated frames to `Calibrated/`. The three run concurrently so I/O, compute and I/O overlap. Per frame:

```math
C = \mathrm{clip}\!\left(\frac{L - D_{\mathrm{scaled}}}{F_{\mathrm{norm}}} + P,\;0,\;\infty\right)
```

The pedestal is added after the flat division. Added before it, the constant would be divided by the flat too and come out as `P / F_norm`: brighter wherever the flat is darker, a faint bowl across every light (80 ADU becomes 114 ADU in a corner the flat puts at 70%).

**Automatic pedestal.** A pedestal is there because 0.0 means “no data”: a sky pixel that dark subtraction pushes to zero is not just black, it is left out of the stack. With **Auto** on, each light gets its own `P`, measured after the flat. The frame is cut into an 8×8 grid of blocks, and each block's sky level `m` (median) and noise `σ` (1.4826 × MAD) are measured; a colour sensor's four Bayer positions are measured separately, since they sit at different levels. The pedestal is what the darkest block needs to sit four sigma above zero:

```math
P = \min\!\left(\max_{\mathrm{blocks}}\left(4\,\sigma - m\right),\;1000\ \mathrm{ADU}\right),\qquad P \ge 0
```

rounded up to a whole ADU. Four sigma leaves about 3 sky pixels in 100,000 at zero. A median and a MAD do not see hot pixels, cold pixels or stars, so a few extreme pixels cannot inflate the pedestal; a rule such as “no more than N pixels at zero” would chase exactly those. Pixels that were 0.0 in the raw light (a registration border, a masked trail) are left out of the measurement. The 1000 ADU limit is there because a master dark that does not match its lights can ask for any amount. Each frame's pedestal can differ; normalization matches the frames' backgrounds afterwards, so the stack does not see the difference.

Here `P` is the pedestal (if enabled), `D` is the chosen master dark (bias-scaled when a master bias is loaded), and `F_norm` is the normalized master flat (median = 1 per channel). With interactive flat strength on, the effective flat is

```math
F_{\mathrm{eff}} = 1 + \alpha(F_{\mathrm{norm}} - 1)
```

with your chosen α. Cosmetic correction then replaces hot and cold outliers with a 3×3 ring median using a MAD-based sigma estimate:

```math
\sigma = 1.4826 \cdot \mathrm{MAD} = 1.4826 \cdot \mathrm{median}(|x - \mathrm{median}(x)|)
```

```math
x_i \to \mathrm{median}(\mathrm{ring}_i)\quad \mathrm{if}\;|x_i - m_i| > k \cdot \sigma_i
```

with `k` taken from Hot σ / Cold σ. Patches above the `protect_sigma` threshold are left untouched (star / nebula cores). The GPU uses `unfold` for the 3×3 neighbourhoods; the Numba fallback handles cold-cluster guards.

**Phase 2 — satellite trail removal.** After Phase 1 fully completes, every master tensor and cosmetic buffer is freed and the CUDA cache emptied, *then* the satellite CNN runs on the saved frames one at a time. Separate phases mean the CNN never competes with the calibration working set for VRAM — critical on small cards where GPU memory cannot page to host.

### 9.2 Master-frame integration

Master darks group by (exposure, size, temperature bucket, gain, offset); master flats by (filter, size, session). Each group is read in row-band tiles sized for your RAM budget, stacked with the Calibration Rejection Algorithm (Winsorized Sigma Clipping by default), and written as 32-bit FITS with a header merged from the input group's representative frame.

Temperature bucketing:

```math
T_{\mathrm{bucket}} = \mathrm{round}(T / \Delta T) \cdot \Delta T
```

with `ΔT = 1°C` by default (`stacking/temp_group_step`). Bias scaling for CCD users:

```math
B^{*} = B + (\mathrm{median}(L) - \mathrm{median}(B))
```

### 9.3 Normalization & gradient

Before registration, each frame is normalized to a common target median. The method is min-offset + median-match on the luminance channel, with no clipping:

```math
L = 0.2126\,R + 0.7152\,G + 0.0722\,B
```

```math
f' = (f - \min L)\cdot \frac{m^{*}}{\mathrm{median}(L) - \min L}
```

Rec. 601 luminance for mono treatment of RGB, so colour balance is preserved and only the overall level is matched.

Optional ABE-style poly² gradient removal fits the model

```math
G(x,y) = a + bx + cy + dx^2 + exy + fy^2
```

to robustly selected background sample points on a downsampled frame, then either subtracts or divides it back on the full resolution. The “Skip if strength &lt;” guard compares the 5–95% span of `G` with the sky level, so clean skies pass through untouched. The sky level is the level every frame of the filter was matched to, less the pedestal calibration added to that filter's reference frame, and never less than the frame's own pixel noise (a dark narrowband sky sits near zero, where a share of it means nothing). That same number is logged for the run and for each night, with the sky level it refers to.

ABE fits each frame on its own, before registration. Matching the frames to *each other* after registration is a separate step, Aperture Flux Normalization (§9.4).

### 9.4 Aperture Flux Normalization

SASpro's local normalization. After registration every frame sits on the reference grid, and at each pixel

```math
F_i(x,y) = T_i(x,y)\,S(x,y) + B_i(x,y)
```

$`S`$ is the sky and the target, the same in every frame. $`T_i`$ is how much of it reached the sensor: thin cloud, haze, the extinction gradient across a wide field, dew, a flat that no longer quite matches. It **multiplies**. $`B_i`$ is light pollution, moon, airglow and scattered light, and it **adds**. Both vary across the field and from frame to frame. One brightness scale per frame cannot represent a cloud edge across one corner, and that is where most normalization schemes stop: one global scale per frame, with at most a local additive correction.

#### Two maps from two kinds of evidence

**Brightness (multiplicative), from stars.** Each star is measured with aperture photometry. The local sky is taken from an annulus around it and subtracted:

```math
\Phi_{i,k} = \sum_{\mathrm{aperture}} F_i - n_{\mathrm{ap}}\,\mathrm{median}_{\mathrm{annulus}}(F_i)
```

Subtracting the annulus is what isolates the multiplicative part. Haze or moonglow adds light both inside the aperture and in the annulus around it, so the additive sky cancels at every star. What remains is the dimming, which scales the star itself. Each star is compared with its own median across the whole set:

```math
\ln r_{i,k} = \ln\frac{\Phi_{i,k}}{\mathrm{median}_j\,\Phi_{j,k}} \approx \rho_i(x_k, y_k)
```

and a smooth surface $`\rho_i`$ is fitted through those log ratios. The frame's gain map is $`g_i = e^{-\rho_i}`$.

**Sky (additive), from the background.** This one is measured *after* dividing out the brightness map, on a grid of star-masked sky cells. Once the dimming is taken out, a frame and the set differ only by sky, so the target cancels in the difference. There is no need to find “pure background” around a nebula or galaxy, which is the hard part of ABE. The gain is applied first, and it turns about the frame's sky level, not about zero. The stars say how much of the *signal* reached the sensor. The sky glow under it, and any pedestal under that, were not dimmed by that amount, so the gain must not scale them. With $`s_i`$ the frame's own sky level (the median of its sky cells), the gain acts only on what stands above or below that level:

```math
G_i = (F_i - s_i)\,g_i + s_i
```

About zero instead, a gain map 1% lower in the centre would press a 1% bowl into the frame's whole sky and pedestal level. White balance follows the same rule: scale about the background, so the background does not move. The frame's offset map $`o_i`$ is then fitted to

```math
G_i - \mathrm{median}_j(G_j)
```

over those cells. The correction applied to the frame is

```math
F_i^{\prime} = (F_i - s_i)\,g_i + s_i - o_i
```

With “Also match the sky background” off, $`o_i`$ is not a map but one number per frame and channel: the median of that same difference. Normalization matched every frame's background before registration. Whatever the gain leaves of a frame's level beside the set's, rejection would read as scatter, and drizzle would print as a faint pixel grid, because which frames cover an output pixel changes from pixel to pixel. A single number cannot follow a gradient, so it cannot copy one from the set.

The two maps come from different evidence and are never solved jointly. Fitting a gain and an offset from the same pixels is degenerate on real data: the solver trades one against the other, flattens frames to grey and lifts the sky. The two-map split keeps the problem well posed.

#### The reference is the whole set

Each star's reference brightness is its median over every frame in the group, and each sky cell's is the median sky. No single frame's noise or cloud is copied into the others, and nothing depends on choosing a reference frame.

**Meridian flips.** After a flip, the optics' own field pattern (vignetting residue, a flat that doesn't match one side) turns 180° with the frame. A plain median then sides with whichever orientation has more frames. On one real Hα set, 21 of 55 frames came out about 15% brighter on one side than the rest. When the frames are on both sides of a flip, the reference is **balanced**: a median is taken within each orientation, and the reference is their geometric mean. The two orientations then pull equally, and the frames on each side are tilted half-way, in opposite directions, so they meet in the middle. Orientation comes from the alignment's own 180° flag, or from the pier side or position angle in the header.

#### Each frame earns only the detail its stars support

How flexible each frame's map may be is decided per frame by cross-validation. Some stars are held out, the map is fitted to the rest, and it is scored on how well it predicts the held-out stars. The candidates form a ladder from rigid to flexible:

```text
constant → plane → quadratic → smooth (wide) → cubic → smooth → smooth (fine) → smooth (finest)
```

Flexible steps are offered only when there are stars to support them: fewer than 12 stars gets only the constant, the smooth maps need 40 or more, and the two finest need 120 and 300. Candidates are compared paired, star by star, on a winsorized loss, so a few variable stars or cosmic-ray hits can't swing the choice. A frame gets the simplest map that predicts its held-out stars as well as the best one does. A clear frame lands on the constant, which is plain global normalization. A frame with a cloud edge across it earns a flexible map, because that map predicts stars it never saw. Detail the held-out stars don't support is not added, which is what keeps the correction from mottling the stack. The sky maps are chosen the same way, on held-out sky cells.

Safety rails: a brightness map is never extrapolated past the range its own stars support, and never scales any pixel by more than 2× either way. A sky map is held to the range of its fitted cells. When a rail engages, the log reports it as information, not as a problem.

#### 0.0 is no-data

A star is used only if no 0.0 (or non-finite) pixel falls inside its outer annulus. A sky cell uses non-zero samples only. When the correction is applied, 0.0 stays exactly 0.0, and a real pixel the correction would push to zero or below is floored just above it, so it can never turn into a registration border.

#### Where it runs, and what it costs

It runs per integration group, between registration and integration. The maps are small grids (about 128 cells on the long axis), and each frame's correction is applied as its tiles are read by the integration, in both the normal and Low RAM Safe Mode readers. No corrected frames are written, which on a slow drive is most of what a separate normalization pass would cost. Measuring and fitting use every core. As a guide, 403 full-frame 8288×5644 frames took just over a minute from a cold drive.

Measurements and maps are cached in `Measurements/afn/` in the stacking folder. Re-integrating the same frames with different rejection settings reuses them and takes a fraction of a second. Changing any frame invalidates the cache for that group.

#### Drizzle

Drizzle deposits from the original, unregistered frames (§9.8), while the maps live on the reference grid. Each original frame is corrected before it is deposited, with the maps sampled through the same transform that places its pixels. Every raw pixel therefore gets the correction of the sky position it lands on, exactly as its registered counterpart did in the integration. This matters for rejection too: drizzle reuses the integration's rejection masks, and those were computed on corrected pixels. Sparse CFA planes keep their empty pixels.

#### Why it helps rejection

Rejection judges each pixel against the spread of the stack at that pixel. A frame dimmed by a passing cloud sits low everywhere under the cloud, so rejection either throws its good photons away or, when the spread is wide enough, lets the dimming into the master. Matching the frames first makes the per-pixel spread tight again. Rejection then removes satellites and cosmic rays rather than weather, and keeps more real signal.

#### Reading the results

The log reports, per group, the photometry stars used, the aperture and annulus, the sky grid, how the maps were chosen, and how much better they predict held-out stars than a single global scale. The **Log Analysis (Beta)** tab gathers all of this on its **Local Normalization** page: one row per group, and a plain-language readout of what was measured and corrected when you select a row.

The best single number to read is **held-out stars better**. A median near 0–2% means the frames already agreed and AFN mostly applied one overall scale each. Tens of percent means real spatial differences, such as clouds, haze or a flip, were found and taken out. AFN only corrects what it can verify on stars it was not fitted to.

### 9.5 Registration

Reference selection: either you lock a frame (Pick… / Select Reference Frame), or the suite measures every candidate by its combined quality score (see §9.6) and picks the best. Reference lock survives tab changes; auto-accept unlocks it.

Each non-reference frame is solved against the reference with astroalign-style triangle matching on detected stars (SEP, with filters: min area, min FWHM, max ellipticity), then refined by the chosen transform model:

- **Affine** — six degrees of freedom, closed-form least-squares.
- **No Distortion** — four DoF (rotate / translate / isotropic scale) via RANSAC with the user's reprojection threshold.
- **Homography** — eight DoF, RANSAC with the user's reprojection threshold.
- **Polynomial 3rd / 4th order** —
  ```math
  x' = \sum_{i+j \leq N} a_{ij}\,x^i\,y^j
  ```
  used for wide-field or lens-distorted systems. The first fit comes from the star pairs of the solve. The suite then looks up the reference frame's stars (up to 1,200, spread evenly over the frame) in the full-size frame, measures each one's centre there, and fits the polynomial again on those. The log line `[poly] order=3 fit on K of M stars measured on the full frame, rms R px` reports it. The second fit is kept only when at least half of the measured stars agree and the rms is 0.75 px or less; otherwise the first fit stands, and when that one is not usable either the frame is registered with a homography and the log says so.

Accurate mode re-runs the solve 3 times with the previous solution as warm start; shift tolerance and max shift gate acceptance. Rejected frames are logged and skipped.

### 9.6 Frame weighting

Every frame gets a weight from five measured terms — detected star count (c), mean eccentricity (ε), background level (bg), FWHM proxy, and MAD-based noise estimate — combined multiplicatively with per-mode exponents:

```math
w = c^{a_c}\,(1 - \varepsilon)^{a_e}\,b^{a_b}\,s^{a_s}\,n^{a_n}
```

with

```math
b = \frac{2}{\sqrt{\mathrm{bg}} + 1} - 1
```

```math
s = \mathrm{clip}\!\left(\frac{\mathrm{FWHM}_{\mathrm{ref}}}{\mathrm{FWHM}},\;\frac{1}{3},\;3\right)
```

```math
n = \mathrm{clip}\!\left(\frac{\mathrm{noise}_{\mathrm{ref}}}{\mathrm{noise}},\;\frac{1}{3},\;3\right)
```

The modes change only the exponents (*a*s):

| Mode | count | ecc | bg | sharp | snr |
|---|---|---|---|---|---|
| **Balanced** (default) | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 |
| PSF-weighted | 0.5 | 1.0 | 0.5 | 2.0 | 0.0 |
| SNR-weighted | 0.5 | 0.5 | 1.0 | 0.5 | 2.0 |
| Star-count-weighted | 2.0 | 0.5 | 0.5 | 0.5 | 0.0 |

The sharpness and SNR ratios are measured against the population median and clamped to \[1/3, 3\] so a single mismeasured frame can't dominate. A frame measured far tighter than the population (ratio &lt; 0.4× or &lt; 0.25×) is treated as a mismeasurement and set neutral.

### 9.7 Rejection algorithms

Rejection runs per output pixel across the registered stack, honouring per-frame weights where applicable. All reducers are implemented in NumPy (CPU) and PyTorch (GPU; cuDNN-free fallback and DirectML workarounds included). Each writes a 3-layer rejection map alongside its scalar output: *any-mask*, *fraction* (fraction of frames rejected), *count* (total frames rejected). These layers can be saved into master lights as additional FITS HDUs.

#### Weighted Winsorized Sigma Clipping (default)

The Pix Insight / APP style: seed with median and robust sigma, Winsorize at *k* sigma, re-measure, iterate:

```math
\mu_{\mathrm{win}} = \mathrm{mean}(\mathrm{clip}(x,\,\mu - k\sigma,\,\mu + k\sigma))
```

```math
\sigma_{\mathrm{winsor}} = 1.134\,\sqrt{\mathrm{Var}(x_{\mathrm{clipped}})}
```

The 1.134 factor is Huber's exact correction for `k = 1.5`. Outliers (satellite trails) cannot inflate σ, so the rejection bounds track the clean distribution; final output is the weighted mean of survivors only.

#### Kappa-Sigma Clipping

```math
\mathrm{keep}_i = (\mu - \kappa\sigma \leq x_i \leq \mu + \kappa\sigma)
```

Median center, std of the kept sample, monotone shrink (rejected pixels stay rejected across iterations), weighted mean of survivors.

#### Extreme Studentized Deviate (ESD)

Generalized ESD (Rosner), externally studentized, vectorized per pixel. Sequentially removes the most extreme remaining value and tests it against the leave-one-out mean/std of the remaining sample (defeats masking); no early stop — the outlier count is the largest step whose test passed. The critical value adjusts for sample size:

```math
R = \frac{|x_i - \overline{x}|}{s},\quad R > \lambda_{n,\alpha}
```

```math
\lambda_{n,\alpha} = t_{n-2,\,1-\alpha}
```

so your `threshold` keeps its literal “sigmas” meaning on large stacks and inflates automatically on small ones (controls the false-rejection cascade a fixed cutoff would cause).

#### Biweight Estimator (Tukey)

```math
\hat{\mu} = M + \frac{\sum_{|u_i|<1} (x_i - M)(1-u_i^2)^2}{\sum_{|u_i|<1}(1-u_i^2)^2},\quad u_i = \frac{x_i - M}{c\,\mathrm{MAD}}
```

with `c` from the tuning-constant setting. Smooth down-weighting of outliers, no hard clip.

#### Trimmed Mean

```math
\overline{x}_{\alpha} = \frac{1}{N - 2k} \sum_{i=k+1}^{N-k} x_{(i)},\quad k = \lfloor \alpha N \rfloor
```

Drops the lowest and highest `αN` frames at each pixel before weighted averaging.

#### Modified Z-Score Clipping (Iglewicz & Hoaglin)

```math
M_i = \frac{0.6745\,(x_i - \mathrm{median}(x))}{\mathrm{MAD}}
```

Rejects where `|M_i|` exceeds the threshold. Robust to small samples where mean/std fail.

#### Simple Average, Simple Median, Max Value

No rejection. *Max Value* is the engine behind Star-Trail mode: per-pixel maximum across all frames.

#### Comet reducers

Specialised for comet-aligned stacks where stars become trails that must be rejected: Comet Median, Comet High-Clip Percentile (parameters k and p in §7.11), Comet Lower-Trim (30%), Comet Percentile (40th). The high-clip percentile combines a percentile-centre with a sigma-style cap:

```math
P_{40}(x_{xy}) = \mathrm{quantile}_{0.40}(x_{xy})
```

```math
\mathrm{keep}: x_i \leq \mu + k\,|x_i - P_p|
```

### 9.8 Drizzle

Variable-pixel linear reconstruction, after Fruchter & Hook (2002):

```math
I'(X,Y) = \frac{\sum_i w_i\,A_i(X,Y)\,I_i(x_i,y_i)}{\sum_i w_i\,A_i(X,Y)}
```

where each input pixel is “drizzled” onto the output grid as a kernel of area `A_i(X,Y)` centred on the warped position. The kernel is:

- **Square (pixfrac)** — a square of side `p × s`, where `p` is the Drop Shrink (pixfrac, 0–1) and `s` is the pixel size in output units. `p = 1` is PixInsight's “drizzle at native scale”; `p < 1` sharpens at the cost of empty-pixel noise.
- **Circular (disk)** — a disc of the same radius; smoother than square for small datasets.
- **Gaussian** — a Gaussian with user-set σ; smoothest, but weakest resolution gain.

Scale 2× / 3× means the output grid has 4× / 9× the pixels of the input. With CFA Drizzle on, R/G/B samples from the Bayer pattern are drizzled directly into the three output channels — no interpolation step, which is the only way to *gain* resolution from one-shot colour.

A frame registered with a polynomial (§9.5) has no single matrix to place its pixels with. Drizzle inverts that same polynomial and places each original pixel with a base matrix plus a small shift read from a grid, a few pixels at most toward the corners, so a drizzled star lands where its registered copy did. The rejection masks follow the same map. A set registered by an earlier version stored no polynomial: its polynomial frames are drizzled from the registered frames, and the log says so, until the set is registered again.

With Aperture Flux Normalization on, each original frame is corrected with the integration's own maps before it is deposited, sampled through the same transform as its pixels (§9.4).

### 9.9 Multi-frame deconvolution

ImageMM — a majorization-minimization (MM) framework for joint multi-frame restoration and super-resolution (Sukurdeep et al. 2025). The latent sky image `I` is recovered by iteratively minimising a surrogate of the robust data fit across all frames, with per-frame PSFs `H_j` and per-pixel noise variances `v_j`. The multiplicative update, with your κ cap and ρ loss:

```math
I^{(k+1)} = I^{(k)} \cdot \mathrm{clip}\!\left(\frac{\sum_j H_j^{T}\!\left(\rho'(d_j)/v_j\right)}{\sum_j H_j^{T}(1/v_j)},\;\frac{1}{\kappa},\;\kappa\right)
```

where `H_j` is the forward operator (blur + warp + down-sample) for frame `j`, `d_j = D_j - H_j I^{(k)}` is the data residual, and `v_j` is the per-pixel variance:

```math
v_j(x,y) = g\,I_j(x,y) + \sigma_r^2
```

Huber loss (L2 if you prefer the quadratic regime everywhere):

```text
  rho(d) =
    (1/2) d^2            if |d| <= delta
    delta|d| - (1/2) delta^2  if |d|  > delta
```

Negative δ means scale×RMS (so δ = −2 uses 2×RMS as the cutoff). Lower \|δ\| → more pixels treated as outliers.

Star masks protect stellar cores from ringing by clamping update ratios near 1:

```math
M = 1 - \mathrm{keep\_floor} \cdot (1 - M_{\mathrm{raw}})
```

**Where it stops.** Each iteration MFDeconv measures how much the update is still changing, `mean |u_k/u_(k-1) - 1|`, separately for three regions. The **stars** (the star mask, with its Dilate; a bright star's region reaches on out to where its own light fades into the noise, since its halo spans far more than the Dilate) get *Star iterations* and then keep their state: deconvolved for the whole run they turned into hard dots, and the nebula right around them, iterated on, dug a dark ring. The rest of the nebula is split by the seed's signal-to-noise (a soft split around 10). The **shadows** stop at the looser *Shadows stop*, before more iterations only add mottle; the **highlights** run on to the tighter *Highlights stop*, where the data supports more detail. The run ends when all three have stopped, or at the iteration limit. The regions' edges are feathered, so there is no seam where one stopped and the next carried on. Once the stars have stopped, the data under their region also drops out of the nebula's update, so the nebula around a star learns only from the nebula.

Super-resolution reconstructs `I` on an r× grid; each `H_j` then includes an r× down-sampling step. Cost scales roughly as r^4.

**Rejection-aware MM — SASpro extension (Marek 2026, DOI `10.5281/zenodo.17252270`).** Before MFDeconv runs, the suite performs its usual robust integration prepass and keeps the per-frame rejection maps that would normally live in the master light's extra FITS HDUs (any-mask, fraction, count — see §9.7 and §6.9). Those rejected pixels — satellite trails, aircraft, cosmic rays, transient defects, hot-pixel outliers — are then *excluded* from the forward operator for the frames that saw them, so the sums `Σ_j H_j^T(·)` only run over good samples per output pixel. The **Rejection Strength** control (§6.6) sets how much those maps count: at 0.0 they are ignored, at 1.0 rejected samples are left out, and in between they keep a weight of 1 − strength in one solve (this matches running both endpoints and blending them, at the cost of one). This is why the suite recommends leaving *Save rejection layers with master lights* on when you plan to run MFDeconv — those layers are the extension's input.

### 9.10 Registration Sets

A set is an orthogonal partition that sits above the filter / exposure grouping. Each set has its own reference and integrates to its own master. The queue runs sets serially, buffering the per-set summaries and flushing them as a single run report; the “already registered” precheck choice is remembered across all sets in one run so you aren't prompted repeatedly.

Filename-based assignment uses a regex equivalent to

```text
keyword[\s_\-.]([^\s_\-.]+)
```

so `M31_Panel 1_2024-01-02.fit`, `M31_Panel_02.fit` and `M31.Panel.3.fit` all match. Unmatched frames stay in the Default set, which keeps the global reference.

### 9.11 GPU backends

> The Stacking Suite shares one PyTorch runtime (installed via *Install/Update GPU Acceleration…*) across every heavy stage: calibration, cosmetic correction, satellite CNN, rejection reducers, MFDeconv. Backend auto-detection picks the first available of CUDA, MPS (Apple Silicon), DirectML (Windows GPUs via `torch-directml`), falling back to CPU. The `stacking/use_hardware_accel` master toggle disables the GPU path app-wide.

DirectML needs a workaround for a known `torch-directml` bug: `nanmedian`/`nanquantile`/`nanstd` can return empty tensors, so those reductions are forced to CPU and the results moved back to device (one-time warning per session). CUDA uses `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` to reduce fragmentation between the cosmetic pass and the satellite CNN; a device-wide RLock serialises the two so they don't both resident at once (which OOMs small cards on Linux/CUDA where VRAM cannot page).

Supported Python runtimes for GPU install: 3.12, 3.13, 3.14. The installer refuses older/newer versions with platform-specific tips.

### 9.12 Hardware tuning — how the optimizer decides

Two independent questions, measured separately because one does not imply the other. Worker count is about how many *processes* may hold a CUDA context at once; band height is about how much work goes into *one* rejection call in the parent process.

#### Why registration needs a worker cap at all

`star_alignment._make_executor` spawns up to `max(2, min(cpu_count, 32))` processes and every one of them calls `find_transform`. With SEP that pool was free parallelism — pure CPU, no shared resource. With the GPU detector each worker builds its own CUDA context, several hundred megabytes and seconds of start-up apiece, and the pool becomes a contended one. Measured on a 36-core box with an 8 GB card, 24 frames of 2048×2048:

| workers | GPU frames/s | SEP frames/s |
|---|---|---|
| 1 | 33.11 | 5.33 |
| 4 | 98.40 | 22.31 |
| 8 | **108.62** | 41.00 |
| 16 | 76.12 | 51.23 |
| 32 | 0.11 | **70.95** |

32 workers on the GPU is not a plateau, it is a thousandfold collapse with the card pegged at 100% — 32 CUDA contexts do not fit in 8 GB, so it thrashes. Note also what the last column says about the comparison: SEP spreads over every core, so on a 36-core machine the GPU's advantage through the pool is 1.5×, not the 8× a single-frame measurement suggests. The GPU wins by more as core count falls, which is most users.

#### Resolution order

When registration asks how many workers to use, the answer comes from the first of these that applies:

1. an explicit `stacking/align/workers` above zero — honoured exactly as given, never second-guessed;
2. a stored measurement whose hardware fingerprint *and* frame size still match;
3. a VRAM-derived default, roughly 400 MB per worker plus 25 MB per megapixel against 75% of the card — 8 workers on an 8 GB card at 12 MP, 3 at 47 MP.

So an install that never opens the optimizer still gets a safe number, and one that does gets a measured one.

#### The watchdog

A worker count too large for the card does not fail, it thrashes: the batch never returns and the GPU sits at 100%. Cancellation cannot help, because a task already running on a wedged device will not notice it. So each batch gets a budget derived from the measurement itself — 1.5× the single-worker time for the same batch, since N workers can never legitimately be slower than one — and on expiry the child processes are terminated, joined and killed. A rung that blows its budget ends the climb; the rung below it stands.

One exception: a timeout on the *first* rung does not end the sweep. One worker is the slowest configuration there is, so a timeout there says the batch is too big for a single process, not that the backend is hopeless — the sweep keeps climbing until a rung lands and sets the scale.

The ladder (1, 2, 4, 8, 12, 16, 24, 32) is coarse, so after the climb stops up to two midpoint probes run between the best rung and whatever ended the sweep above it. If 16 works and 24 is abandoned, 20 and then 22 are tried.

#### Band height

`torch_rejection` and `torch_calibration` have no worker count — they run in the parent process and the former already serialises GPU access through its own lock. Their tunable is the number of full-width rows handed to one rejection call. Measured on a 3070 Ti at 12 MP, 24 deep, time is almost perfectly *linear* in rows and throughput varies only 1.2× across a 64× range of band sizes, so integration is bound by the rejection arithmetic itself — three iterations of `nanmedian`/`nanstd`, each sorting N values per pixel — not by per-band overhead. The shipped default of 16 is a sound starting point; the optimizer's job here is confirming that on your hardware rather than finding a large win.

Band timings move around 18% between runs, which is why the band tie-break is 10% where the worker one is 3%. Tightening it does not help: on one measured curve a 3% threshold picks 128 rows — eight times the band RAM — to chase a difference smaller than the run-to-run noise.

### 9.13 File layout & cleanup

Inside your chosen stacking folder the suite creates:

| Folder | Contents |
|---|---|
| `Masters/` | Master darks, flats, biases — keep these. |
| `Calibrated/` | Calibrated lights (`*_c.fit`). Delete after integration if disk is tight. |
| `Normalized_Images/` | Normalized, pre-registration frames. Intermediate; always deletable. |
| `Aligned_Images/` | Registered `*_r.fit` frames. Keep if you plan to re-integrate with different rejection. |
| `Measurements/` | Cached frame measurements, and the Aperture Flux Normalization measurements and maps (`afn/`). Always deletable; it costs one re-measure. |
| loose `.dat` / `.npy` / `.tmp` | Memmap scratch, transform caches, star catalogues. Always deletable. |
| `stacking_log.txt` | Timestamped log of every run. |

Both *Clean Up* buttons remove the intermediate folders and loose scratch files, but never `Masters/` or `Calibrated/`.

> **Credits.** SASpro's Stacking Suite is written and maintained by **Franklin Marek** (SetiAstro). It integrates many standard astronomy-image-processing conventions, which are credited to their originators here.
>
> - **Winsorized Sigma Clipping** — after Huber (robust statistics). Reduction formulation familiar to users of PixInsight's ImageIntegration and Astro Pixel Processor.
> - **Kappa-Sigma Clipping** — standard astronomy convention.
> - **Extreme Studentized Deviate (ESD)** — Rosner, B. (1983). *Percentage points for a generalized ESD many-outlier procedure.* Technometrics 25(2), 165–172.
> - **Biweight Estimator** — Tukey, J. (1977). *Exploratory Data Analysis*.
> - **Modified Z-Score** — Iglewicz & Hoaglin (1993). *How to Detect and Handle Outliers.*
> - **Drizzle** — Fruchter, A. S. & Hook, R. N. (2002). *Drizzle: A Method for the Linear Reconstruction of Undersampled Images.* PASP 114, 144–152.
> - **Multi-frame deconvolution (ImageMM)** — method of **Sukurdeep, Y., Budavári, T., Connolly, A. J. & Navarro, F.** (2025). *ImageMM: Joint multi-frame image restoration and super-resolution*, arXiv:2501.03002. SASpro's PyTorch implementation, PSF handling, star-mask floor, variance-map tuning, super-resolution path, and the rejection-aware extension are documented in **Marek, F.** (2026). *ImageMM: Multi-Frame PSF-Aware Deconvolution — Practical Notes & Implementation Diagram*, Zenodo working paper, DOI `10.5281/zenodo.17252270` (GPL v3).
> - **ABE Poly² gradient model** — follows the Automatic Background Extraction conventions popularised by PixInsight; SASpro's sample-point selector, downsampled fit and division-mode gain clip are original.
> - **Rec. 601 luminance weights** (0.2126, 0.7152, 0.0722) — standard colorimetric convention.
> - **Astroalign triangle matching** — Beroiz, M. (2020). SASpro supplies the pre-filter (SEP + ellipticity/FWHM gating), transform selection, and multi-pass refinement.
> - **SEP (Source Extractor on Python)** — Barbary, K. (2016), based on Bertin & Arnouts (1996). Used for star detection in reference auto-pick and alignment.
> - **Satellite trail CNN** — third-party CNN packaged with SASpro's runtime; invoked here as a post-calibration pass.
> - **Spectrophotometric Standard Star Calibration** work that informs the plate-solve-first master handling — Franklin Marek, DOI `10.5281/zenodo.23107662` (CC-BY 4.0).
>
> Aperture Flux Normalization (star-measured multiplicative and sky-measured additive maps, per-frame cross-validated model selection, the flip-balanced set reference), pipeline design, the Pipeline-tab card UI, the shared GPU runtime, the three-thread calibration pipeline, Registration Sets, dual-band advanced split, the frame-weighting modes, and the per-group dark/flat overrides are original to this suite.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
