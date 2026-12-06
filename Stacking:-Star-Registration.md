Align a batch of frames onto one reference image's pixel grid, by star matching or by plate solution. Targets can be files on disk or images open in SASpro. Aligned files go to an output folder; aligned open images come back into SASpro.

> **What this tool is for.** **Stellar Alignment** aligns one image to another, with a preview. **Star Registration** is the batch version: pick a reference, add any number of targets, press **Start Registration**. Every target is resampled onto the reference's pixel grid. FITS targets come out as `*_n_r.fit` files in the output folder, TIFF, PNG, JPEG and XISF targets come out in their own format, and open images are updated in place or opened as new views. The default **Stellar** method is the same registration engine Stacking Suite and Dither Analysis use, and it also writes an `alignment_transforms.sasd` file for drizzle. Use this window when you want aligned frames without an integration: to feed another tool, to inspect frames after alignment, or to register once and integrate several ways later.

Open it with **Stacking ▸ Stellar Register...** or its toolbar button. The window runs top to bottom in the order you use it: reference, targets, output folder, settings, Start. The grip at the bottom left makes a shortcut to this window: drag it onto the canvas for a desktop shortcut, or onto Essentials to add it there.

## 1. Picking the reference

The reference defines the output grid. Every aligned frame has the reference's width and height and lines up with it pixel for pixel. The **Reference Image** row has two buttons:

- **From View…** — opens a **Pick Reference View** list of the open images that have pixel data. The active image is preselected and marked *(active)*; double-click an entry to pick it at once. The row then shows `View: <title>`. If no image is open, SASpro offers to open one first.
- **From File** — loads the reference from disk: FITS (`.fit`, `.fits`), XISF, TIFF, PNG or JPEG. The row shows the file name.

You can also drag an image's **⧉** tab onto the reference row: onto the label that shows the reference, or onto the **From View…** button. That makes the view the reference, exactly as picking it in From View… does.

A view reference is read when you press Start, not when you pick it. Its current pixels and header (including any plate solution) are copied to a temporary FITS for the run, so clicking other images in between does not change the reference. Edits made to the reference view itself before Start are included.

What the reference needs depends on the method (§5). For **Stellar**, it needs enough detectable stars over the area the targets cover; a colour reference is averaged to grey for matching. For the two **WCS** methods, it needs a plate solution.

## 2. Adding targets

> **Select Files** — a multi-select file picker for FITS, XISF, TIFF, PNG and JPEG files. <br>**Select Directory** — adds every file with one of those extensions in one folder. Subfolders are not searched. <br>**From Views…** — opens an **Add Views as Alignment Targets** list of the open images. Ctrl-click or Shift-click to pick several. Views already on the list are greyed out and marked *(already added)*.

Dragging an image's **⧉** tab onto the target list, or onto the **From Views…** button, adds that view as a target. A view that is already on the list is refused: the cursor shows no-drop and nothing is added.

A view target is aligned from its current pixels, not from the file it was loaded from, so an unsaved stack or a work in progress can be registered. Like a view reference, its pixels are read when you press Start.

The list has two columns: **Targets to Align** (the file name or view title; hover a file for its full path) and **Source** (`File` or `View`). A file path that is already listed is not added again.

> **Remove Selected** — removes the highlighted rows. Click, Ctrl-click or Shift-click to select rows. <br>**Clear All** — empties the list. <br>Neither button touches files on disk.

## 3. Output folder and file names

**Select Output Folder** sets where aligned files are written. A folder is required when the list has at least one file target. When every target is an open view it is optional: the run works in a temporary folder, the results go back into SASpro (§4), and nothing is left on disk.

Output names are built from the input file name:

| Input | Output |
|---|---|
| `M31_0001.fit` | `M31_0001_n_r.fit` |
| `M31_0001_n.fit` (a Stacking Suite normalized frame) | `M31_0001_n_r.fit` — a trailing `_n` is dropped before `_n_r` is added |
| `M31_0001_n_r.fit` | `M31_0001_n_r.fit` — the name is kept |
| `M31_0001.tif` | `M31_0001_n_r.tif` |

FITS targets are read directly. TIFF, PNG, JPEG and XISF targets are first converted to a temporary 32-bit float FITS, because the alignment workers read FITS only. After the run, each aligned result is written back in its source format, with the source's bit depth and mono or colour layout, and the temporary FITS is deleted. PNG and JPEG results are always 8-bit. For these converted targets, any character in the file name other than a letter, digit, `.`, `_` or `-` becomes `_`.

**Bottom-up FITS.** Siril stores FITS with the bottom row first and tags them `ROWORDER = 'BOTTOM-UP'`; SASpro turns such files the right way up when it opens them. It does the same for a file with no `ROWORDER` card whose `PROGRAM`, `CREATOR` or `SWCREATE` starts with Siril or IRIS. With the Stellar method, each such target is first copied to a temporary top-down FITS, with its plate solution turned to match, so it is matched against the reference the way SASpro shows both. The output keeps the usual name, is stored top-down and is tagged `ROWORDER = 'TOP-DOWN'`. The original file is not changed. The WCS methods read FITS the way SASpro opens them, so they need no copy.

> **Use a separate output folder.** Output names come from the input file name only, not its folder. Two targets with the same name (from two folders, or a FITS and a TIFF with the same stem) get the same output name, and one result overwrites the other. An input that already ends in `_n_r.fit` keeps its name, so if the output folder is that input's own folder, the input is overwritten. Writing into the source folder also mixes originals and aligned copies, which a later run or Stacking Suite can pick up again.

## 4. View output

When the list has at least one view, a **View output (how aligned views are returned to SASpro)** box appears above the status line:

- **Overwrite source view** (default) — the view's pixels are replaced by the aligned result. The change goes into the view's history as *Star Registration*, so it can be undone.
- **Open as new view** — the aligned result opens as a new image titled `<title> [Registered]`. The original view is not changed.

Either way, the aligned file the engine wrote for the view is deleted once its pixels are back in SASpro. If a view's alignment fails, that view is left unchanged.

## 5. Method and alignment settings

The **Advanced — Alignment Settings** box is collapsed when the window opens; tick its title to show the fields. The values are used whether or not the box is ticked.

These settings are shared with Stacking Suite and the Stellar Alignment dialog. **Start Registration** saves the current values back, so a change made here carries into the next stacking run. The **Alignment workers** box saves itself as soon as you change it.

| Setting | Default | What it does |
|---|---|---|
| **Method** | Stellar (astroalign) | **Stellar (astroalign)**: matches stars; no plate solution needed. **WCS (plate-solve reproject)**: reprojects each target through its own plate solution (SIP distortion included) onto the reference grid; the reference and every target must be plate-solved. **WCS → Stellar refine**: the WCS reprojection first, then one star-matching correction per frame. |
| **Model** | Affine (fast) | Shape of the final transform. **Affine (fast)**: shift, rotation, scale and shear. **Homography (projective)**: adds perspective (tilt). **Polynomial (order 3)** / **(order 4)**: a curved fit for wide-field edge distortion. Stellar only. |
| **Solve downsample** | 3 (1–8) | The star solve runs on frames shrunk by this factor; the result is scaled back to full resolution. Higher is faster, lower is finer. Stellar only. |
| **Detection threshold (σ)** | 12.0 | How far above the background a star must be, in σ. Lower finds more stars, including noise. Stellar and WCS → Stellar. |
| **Max stars (limit)** | 500 (50–5000) | Cap on the stars used for matching per frame. Stellar only. |
| **Min area (px)** | 10 (1–100) | Smallest connected pixel area that counts as a star. For Stellar it is counted on the downsampled solve grid. Stellar and WCS → Stellar. |
| **Min FWHM (px)** | 1.20 | Detections narrower than this are rejected as hot pixels or cosmic-ray hits. Stellar only. |
| **Max ellipticity** | 0.60 | Detections more elongated than this (1 − b/a) are rejected. Stellar only. |
| **RANSAC reproj (px)** | 3.00 | Match tolerance: a star farther than this from its fitted position is treated as a bad match. In this window's engine it is used by the Homography fit; the Affine and Polynomial paths don't use it. Stellar only. |
| **Stall timeout** | 300 s (30–3600) | Watchdog. If no frame finishes within this time, the frames still running are abandoned and counted as alignment failures, so the run can finish. It is not a per-frame limit: a slow frame is fine as long as others keep finishing. Stellar only. |
| **Warp interpolation** | Lanczos4 | Kernel for the final full-resolution resample: **Lanczos4** (sharpest; rings on bright stars), **Bicubic / Mitchell** (less ringing, slightly softer), **Bilinear** (softest; no ringing). The anti-ring guard runs with each of them. It applies to the Stellar warp and to the WCS → Stellar correction; the WCS reprojection step itself always uses Lanczos4 with the anti-ring guard. |
| **Alignment workers** | Auto | Processes for the Stellar solve passes. **Auto** uses the **Optimize…** result if you have run it, otherwise a value derived from your GPU memory; the hint beside the box shows what Auto comes to. **Optimize…** measures this computer and also sets the star-detection backend and whether the anti-ring warp uses the GPU. |

Fields that a method does not use are greyed out. With **WCS**, only Method, Warp interpolation and Alignment workers stay active. With **WCS → Stellar refine**, Detection threshold and Min area are active too, because the correction step detects stars.

### Trial Detect

**🔍 Trial Detect** runs star detection with the current Detection threshold on the reference and on the *first* target in the list, and shows the counts beside the button. Green ✓ means a usable count. Yellow ⚠ means 0 stars (lower the threshold), more than 10,000 (consider raising it), more than 50,000 (raise it), or a detection buffer overflow (raise it). It counts on the full-resolution images and without the Min area, Min FWHM and Max ellipticity filters, while registration detects on the downsampled solve grid with those filters, so registration works with fewer stars than Trial Detect reports. Use it as a guide for σ. With the pure **WCS** method it shows a note instead, since no stars are detected.

### The two reset buttons

> **Reset to Stacking Suite Defaults** (inside the Advanced box) — reloads the fields from the shared saved settings, the values Stacking Suite and the last run used. It does not save anything. <br>**Reset** (beside Start Registration) — puts every setting back to its factory default: the values in the table above, Alignment workers to Auto, and View output to Overwrite source view. The reference, the target list, the output folder and whether the Advanced box is open are left alone. Like any edit, the factory values reach the shared settings on the next Start. Reset does nothing while a run is in progress.

## 6. Running a registration

Press **Start Registration**. If something is missing, SASpro points at the button you need instead of starting: the reference buttons when there is no reference, **Select Files** when the list is empty, **Select Output Folder** when there are file targets but no folder. Otherwise it copies view targets, a view reference, non-FITS file targets and, for the Stellar method, bottom-up FITS targets (§3) to a temporary folder, saves the settings, and starts the run in the background. The status line turns green and reads `Status: Running…`, and **Start Registration** is unavailable until the run ends.

The window has no Cancel button. Once started, a run goes to the end; for the Stellar method, the Stall timeout is what ends a run that hangs. The window can't be closed while a run is going: SASpro says so and keeps it open.

### The status line

Progress is shown on one status line, not in a log or a progress bar. It shows the most recent message only and refreshes up to ten times a second, so fast messages replace each other. A Stellar run goes through these stages:

1. **Start** — `Alignment model = affine`.
2. **Refinement passes** — `⏳ Refinement Pass 1/3…`, `Using 16 processes for stellar alignment (refine=affine).`, then one line per frame such as `Astroalign delta for M31_0012.fit (refine=affine, final=affine): dx=1.42, dy=0.87`. Each pass ends with `Pass 1 delta shifts: [...]` (the first ten frames) and `Within tolerance (≤ 0.20px): N frame(s)`. Later passes start with `Skipping N frame(s) already within 0.20px.`, and `✅ Convergence reached! Stopping refinement.` ends the passes early.
3. **Finalize** — `📝 Finalize: 8 workers x 2 cv2 threads`, `📝 Finalizing aligned outputs with 8 processes…`, then per frame `🌀 Distortion Correction on M31_0001.fit: warp=affine` and `💾 Wrote M31_0001_n_r.fit [affine]`.
4. **Wrap-up** — `📌 Marked … as the registration reference (SAS_REF).` when the reference file is also a target, and `✅ Transform file saved as alignment_transforms.sasd`.

A WCS run shows `WCS registration started — method=wcs, N frames.`, then `WCS reproject: …` for each frame and, with WCS → Stellar refine, `Stellar refine: …`.

### When the run ends

A **Registration Complete** box shows the summary:

- Stellar: `Registration complete. Valid frames: 41/42.` — frames that got an aligned output, out of the frames in the list.
- WCS: `WCS registration complete. · 40/42 frames written · 2 skipped (no WCS).`, plus `N failed` when frames raised an error.
- Then, when they apply: `N view(s) overwritten` or `N view(s) opened as new doc`, `N view(s) skipped (no aligned output)`, and `N target(s) written in their source format`.

Always check the count: frames that fail are skipped, never written as broken outputs, so `41/42` means one frame has no aligned file. If the run fails outright, for example because the reference can't be read, a **Registration Error** box gives the reason and the status line turns red. A run that aligned no target at all is a failure too: the box reads `None of the 42 target(s) could be aligned to the reference, so nothing was written.` For the Stellar method it adds a reminder to check that the reference shows the same part of the sky; for the WCS methods, that targets without a plate solution are skipped.

### Reference without a plate solution

With a WCS method, a reference that has no usable plate solution stops the run with a **Reference Not Plate-Solved** prompt:

- **Plate Solve and Retry** (recommended) — solves the reference with the Plate Solver and starts again. A file reference is opened in SASpro and solved there, and that view becomes the reference; the file on disk is not changed.
- **Register by Stars Instead** — switches Method to Stellar and starts again.
- **Open the Plate Solver** — opens the Plate Solver window, so you can pick the solver and its settings yourself.

Targets without a plate solution are skipped with `⚠ M31_0007.fit: no usable WCS; skipping (plate-solve it first).` and counted as skipped in the summary.

## 7. Messages that point to a problem

| Status message | What it means | What to do |
|---|---|---|
| `Error: Astroalign failed for X – skipping (no transform returned)` | The star solve found no transform for this frame in this pass. | A frame that fails is tried again from scratch in the next pass, if there is one. If it keeps failing, check that it overlaps the reference, and look for clouds, a trail across the brightest stars, or bad focus. Lowering the Detection threshold can help sparse fields. |
| `Error: Astroalign failed for X: …` | The solve raised an error, for example astroalign ran out of matching triangles. | As above. Run Trial Detect on the reference and this frame. |
| `Error: Could not load X` | The frame could not be read. | Check the file. |
| `Could not prepare 'X' (a BOTTOM-UP FITS) for registration: …; skipping.` | The temporary top-down copy of a bottom-up FITS (§3) could not be written, so the frame is left out rather than matched upside down. | Check the file and the free space on the system drive, which holds the temporary folder. |
| `⏭️ Skipping X — alignment failed, not writing output.` | At finalize, this frame has no transform, so no output is written. | See the first rows. |
| `⏱️ Alignment stalled: nothing completed in 300s. …`<br>`⏱️ Finalize stalled: nothing completed in 300s. …` | The Stall timeout fired. The frames still running are counted as failures. | Raise Stall timeout for very large frames or crowded fields, or lower Alignment workers if the computer is overloaded. |
| `⚠️ Finalize error X: …` | The final solve or the write failed for this frame. With Homography or Polynomial, `astroalign produced too few matches (finalize)` means the extra finalize solve found too few stars. | Lower the Detection threshold, or use Affine. |
| `⚠ Stellar refine skipped (keeping WCS result): …` | WCS → Stellar could not find the star correction for this frame; the WCS-only result is written. | Usually fine. If the stars look doubled after stacking, check both plate solutions. |
| `Within tolerance (≤ 0.20px): N frame(s)` | N frames moved 0.2 px or less in this pass; later passes skip them. | Nothing; this is normal progress. |

Because the status line keeps only the latest message, most of these are visible only briefly. The dependable checks after a run are the count in the Registration Complete box and which aligned files are in the output folder.

## 8. What gets written

### Aligned frames (every method)

- 32-bit float FITS with the reference's width and height. Colour targets stay colour (written channels-first, `NAXIS3 = 3`); mono stays mono.
- The header is the target's own header plus the registration cards listed below.
- Converted TIFF, PNG, JPEG and XISF targets end up in their own format (§3); views go back into SASpro (§4).

### Stellar method

- **`alignment_transforms.sasd`** — one plain-text file in the output folder listing each frame's transform, for drizzle integration and other tools that read it. Each run replaces the previous file in that folder. Format in §12.8.
- **`SASDZ*` header cards** in each aligned FITS. They describe the frame's transform so a drizzle integration can rebuild it even without the `.sasd` file. Details in §12.9.
- **`SAS_REF = T`** on the aligned copy of the reference, when the reference file is also in the target list. Stacking Suite's **Skip Registration and Integrate** uses it to find the reference among aligned frames.

### WCS methods

- Each aligned FITS gets `SASREGMD = 'WCS'` or `'WCS_STELLAR'`, the method that produced it.
- No `.sasd` file and no `SASDZ*` cards are written.

## 9. No-data and negative pixels

Parts of the reference grid that a frame does not cover are written as 0, SASpro's no-data value, so integration ignores them. With the Stellar method, NaN pixels in an input frame (for example satellite-trail no-data) stay NaN in the aligned copy and spread slightly through the resampling kernel; infinite values become 0. Star detection works on a copy in which non-finite pixels are replaced with 0, so NaN does not upset the solve.

The anti-ring warp floors its result at 0, so negative pixel values in an input frame become 0 in the aligned copy.

## 10. Workflow recipes

> **Register once, integrate several ways.** Run Star Registration with the Stellar method into an empty output folder. Load the aligned `*_n_r.fit` frames as lights in Stacking Suite and press **Skip Registration and Integrate**, once per integration you want to compare. No frame is registered twice. The `SASDZ*` cards let drizzle rebuild each frame's transform even if the `.sasd` file has since been replaced.

> **Align open images without saving them.** Pick the reference with **From View…** or by dragging its **⧉** tab onto the reference row. Drag the other images' tabs onto the target list. Choose **Open as new view** if you want to keep the originals. No output folder is needed, and nothing is written to disk.

> **Combine data from two telescopes.** Plate-solve every image first. Use the image whose framing you want as the reference, set Method to **WCS → Stellar refine**, and run. The WCS step handles the different scale, rotation and field; the star correction tightens the final fit.

> **One night at a time.** To add each night's frames to the same grid, use the same reference every time and add only that night's frames. The aligned frames collect in the output folder, but `alignment_transforms.sasd` is replaced on each run, so rename it (for example `alignment_night3.sasd`) before the next run if you want to keep it.

> **Frames from another program.** Add TIFF or XISF frames from another tool with **Select Files**. They are aligned and come back as `*_n_r.tif` or `*_n_r.xisf` in the output folder, at their original bit depth.

## 11. Shared engine and settings

The Stellar method runs the same registration engine as Stacking Suite and Dither Analysis. For star detection with SEP and its hot-pixel filters, triangle matching with astroalign, the downsample lift, the anti-ring warp and the WCS reprojection, see [Stellar Alignment](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stellar-Alignment). This page covers what is specific to the batch window.

The settings are stored under `stacking/align/` in SASpro's settings, shared with Stacking Suite and the Stellar Alignment dialog: `method`, `model`, `downsample`, `det_sigma`, `limit_stars`, `minarea`, `min_fwhm`, `max_ellipticity`, `h_reproj`, `timeout_per_job_sec`, `kernel` and `workers`.

## 12. Technical details

*How the Stellar pipeline is staged, the refinement model, workers and timeouts, and the formats of the files it writes.*

### 12.1 Pipeline structure

A Stellar run has two phases: the **refinement passes** and the **finalize pass**. The refinement passes work on the downsampled solve grid and only compute transforms; nothing is written. The finalize pass then reads each frame once at full resolution, applies the final transform, and writes the aligned file. Refinement may touch a frame up to three times, so it stays small; the expensive full-resolution warp happens exactly once per frame.

The reference is converted to grey (the mean of its channels for colour), and its downsampled copy is saved once to a temporary file that every worker memory-maps, instead of being sent to each worker with each job.

### 12.2 Multi-pass refinement

Each pass solves for the delta between the frame, already warped by its accumulated transform, and the reference. The accumulated transform is updated by matrix composition, starting from identity:

```math
T_i^{(k)} = \Delta T_i^{(k)} \cdot T_i^{(k-1)}, \quad T_i^{(0)} = I
```

The size of a pass's correction is the length of the delta's translation part:

```math
d_i^{(k)} = \sqrt{(\Delta t_x)^2 + (\Delta t_y)^2}
```

A later pass skips every frame whose last delta was below the tolerance ε, and refinement stops early once the largest delta in a pass is below it:

```math
\max_i \; d_i^{(k)} < \varepsilon, \quad \varepsilon = 0.2\ \mathrm{px}
```

The window uses at most 3 passes and a tolerance of 0.2 px; neither is adjustable here. Refinement always fits an affine transform, whatever Model is chosen; the model only matters at finalize. A frame that fails in the first pass has no transform and is tried again from identity in the next pass, if there is one.

Every pass reads the original input frame and applies the accumulated transform to it, rather than reading the previous pass's output. No intermediate files are written, and resampling errors don't pile up from pass to pass.

### 12.3 The star solve

Stars are detected on the solve grid with SEP: a 64×64 background mesh, a threshold of σ times the background RMS, then the Min area, Min FWHM and Max ellipticity filters (see [Stellar Alignment](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stellar-Alignment) §10.2). Survivors are taken brightest first into a 4×4 grid of cells, at most 25 per cell, up to Max stars. Because of the 25-per-cell limit, this detector returns at most 400 stars, so Max stars values above 400 change nothing here. The reference's star list is detected once per worker process and reused for every frame that worker handles. When hardware acceleration and GPU star detection are on, a GPU detector can stand in for SEP and picks stars by the same grid rule.

Each frame is first warped onto the reference's solve grid with its accumulated transform, then matched against the reference; the result is lifted back to full resolution (see [Stellar Alignment](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stellar-Alignment) §10.6). If the solve comes out near a quarter turn (90°, 180° or 270°, as after a meridian flip or a camera rotation), it is repeated on an exactly rotated copy of the frame, and the exact rotation is folded into the transform. The final warp then only has to resample a small residual.

### 12.4 Finalize

- **Affine** — the accumulated refinement transform is the final transform; there is no further solve.
- **Homography** — one more solve on the solve grid, on the frame pre-warped by the refinement transform. A homography is fitted to the matches with RANSAC (RANSAC reproj), lifted to full resolution and composed with the refinement transform.
- **Polynomial (order 3 / 4)** — one more solve on the solve grid, then a 2-D polynomial of that order is fitted to the matched star pairs by least squares and evaluated into a per-pixel coordinate map for the resample.

For Homography and Polynomial, this finalize solve also checks for a leftover 180° rotation and applies an exact one if it finds it.

The full-resolution resample uses the anti-ring warp: the Warp interpolation kernel's result is clipped to the local minimum and maximum of a bilinear warp, blended toward the bilinear warp around bright stars (a mask grown about 6 px and feathered), and floored at 0. Colour frames are warped in one call, so the star mask comes from the brightest channel. When the GPU warp setting is on (off by default; **Optimize…** can turn it on), a mono frame on the Affine or Homography path with the Lanczos4 kernel can be warped on the GPU; its line then reads `💾 Wrote … [affine +gpu]`.

### 12.5 Workers and executors

The refinement passes use one pool of worker processes for all passes. Its size starts at

```math
n_{\mathrm{solve}} = \max(2, \min(N_{\mathrm{cores}}, 32))
```

and the **Alignment workers** setting (or Auto) can only lower it, never raise it. The pool is replaced if a worker crashes or stalls, and is shut down before finalize starts.

Finalize uses its own, smaller pool, because each worker holds a full-resolution frame and its warp buffers in memory. To keep the remaining cores busy, each worker's OpenCV gets several threads, passed to the workers through the `SASPRO_FINALIZE_CV2_THREADS` environment variable:

```math
n_{\mathrm{fin}} = \max(2, \min(N_{\mathrm{cores}}, 8)), \quad n_{\mathrm{cv2}} = \max(1, \lfloor N_{\mathrm{cores}} / n_{\mathrm{fin}} \rfloor)
```

On a 16-core machine that is 8 workers × 2 OpenCV threads. Refinement workers use one OpenCV thread each.

Both pools are spawn-mode process pools; each worker opens SASpro's settings store so it sees the same switches as the main program. When SASpro's worker check has found that worker processes can't start (usually a NumPy/SciPy mismatch or mixed Python environments), or a process pool can't be created, a thread pool is used instead. Registration then still completes, but the star solves run one at a time behind a lock, so it is slower.

The WCS methods do not use a pool; they process one frame at a time on the background thread.

### 12.6 Stall timeout and cancellation

Both phases wait on their workers in half-second steps. If no frame has finished for longer than the Stall timeout, the unfinished frames are given up: in the first pass they are marked as failed, in later passes they keep the transform they already had, and at finalize they are marked as failed and not written. The pool is then shut down without waiting for them. A slow frame alone does not trigger the timeout as long as other frames keep finishing.

The engine also checks a cancel flag between frames, but that flag belongs to host windows such as Stacking Suite. The Star Registration window has no Cancel button.

### 12.7 Progress accounting

The engine counts progress in units: one per frame per refinement pass, plus one per frame at finalize. For N frames and P passes the total is

```math
U = N \cdot P + N
```

Skipped, converged and failed frames still count their unit. A pass that never runs because refinement converged early adds no units. Stacking Suite and Dither Analysis use this count for their progress bars; the Star Registration window shows only the status line.

### 12.8 The alignment\_transforms.sasd format

A plain-text UTF-8 file, one block per input frame, blocks separated by blank lines:

```text
REF_SHAPE: 4168, 6252
REF_PATH: D:\M31\Reference.fit
MODEL: mixed

FILE: D:\M31\Light_0002.fit
KIND: affine
MATRIX:
0.9999871252418291, -0.004521138742904102, 12.34518302135938
0.004521138742904102, 0.9999871252418291, -8.763120847330211

FILE: D:\M31\Light_0003.fit
KIND: homography
MATRIX:
0.9998012233645971, -0.004498150322115201, 11.20416639512207
0.004503317428812266, 0.9997659917348126, -8.104337281945712
1.203398814327185e-08, -8.112460335902127e-09, 1

FILE: D:\M31\Light_0004.fit
KIND: affine
MATRIX:
UNSUPPORTED
```

- `REF_SHAPE: H, W` — the reference size in pixels.
- `REF_PATH` — the reference file's path. For a view reference, or a bottom-up FITS reference that is also a target (§3), it is the path of the temporary copy made at Start, which is deleted when the run ends.
- `MODEL: mixed` — informational; the real kind is given per frame.
- `FILE` — the path of the input frame the engine read, not the aligned output. For view targets, converted TIFF, PNG, JPEG or XISF targets and bottom-up FITS targets, that is a temporary file deleted after the run, so only top-down FITS file targets have a lasting path here. In a run with only view targets, the `.sasd` file itself is written to the temporary folder and deleted.
- `KIND` and `MATRIX` — `affine` with two rows of three, or `homography` with three rows of three. Frames registered with a Polynomial model are listed as `affine` with their refinement transform, since a polynomial map has no small matrix. `UNSUPPORTED` marks a frame that never got a transform, or whose finalize stalled.

Numbers are written with up to 16 significant digits (`{:.16g}`).

### 12.9 FITS header stamps

Every aligned FITS from the Stellar method carries a `SASDZ*` stamp that lets drizzle integration rebuild the frame's transform without the `.sasd` file:

- `SASDZ = T` — the stamp is present.
- `SASDZKND` — transform kind: `affine`, `homography`, `poly3` or `poly4`.
- `SASDZRFH`, `SASDZRFW` — reference height and width in pixels.
- `SASDZORG` — the input frame's file name; a `COMMENT` card `SASDZORGPATH=…` holds its full path.
- `SASDZNR`, `SASDZNC` — matrix rows and columns (2 × 3 for affine, 3 × 3 for homography).
- `SASDZ00` to `SASDZ05` (affine) or `SASDZ00` to `SASDZ08` (homography) — the matrix elements, row by row. FITS keywords are limited to 8 characters, hence one card per element.

For targets that went through a temporary copy (views, converted files, bottom-up FITS), `SASDZORGPATH` names that copy, which no longer exists after the run; a drizzle integration of those outputs then deposits the aligned pixels as they are instead of resampling the original. Polynomial frames carry only the kind, the reference size and the input name; drizzle treats them as already warped. The aligned copy of the reference gets `SAS_REF = T` when the reference file is also a target. WCS-method outputs carry `SASREGMD` instead of the `SASDZ*` stamp.

### 12.10 The WCS methods

For each target, the reference's WCS maps each output pixel to the sky and the target's WCS (with SIP) maps that sky position back to a target pixel, where the image is sampled. Only the part of the reference grid that the target covers is processed, in 512-pixel tiles. The map is solved exactly on a grid of nodes and interpolated between them; cells that fail a self-check are solved pixel by pixel. A round-trip check drops pixels where the SIP inverse diverged; those pixels, like everything outside the target's footprint, are 0.

WCS → Stellar refine then runs one astroalign match between the reprojected frame and the reference at full resolution, with the Detection threshold and Min area settings, and applies the resulting correction with the anti-ring warp. If no correction is found, the WCS result is kept.

> **Credits.** SASpro Star Registration — the two-phase refinement/finalize split, the pass-skip convergence model with frame-level composition, the progress unit accounting, the `.sasd` sidecar format, the FITS `SASDZ*` self-description stamp, the process-vs-thread executor fallback, the open-view targets, and the batch WCS methods — is original work by **Franklin Marek** for SetiAstro Suite Pro. The underlying alignment math (star detection, triangle matching, RANSAC, warp, WCS reprojection) is the shared engine documented in [Stellar Alignment](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stellar-Alignment); see that document for citations to astroalign, SEP, OpenCV, scikit-image, scipy, astropy, and the SIP convention.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
