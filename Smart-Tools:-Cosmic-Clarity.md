> **The complete in-house AI processing suite for SASpro.** Five modes in one dialog — stellar aberration correction, stellar and non-stellar sharpening, luminance and color denoise, super-resolution upscaling, and Dark Star star removal — all powered by SetiAstro's own trained neural network models. Add in sister tool Satellite Removal for frame-by-frame trail cleanup, and you have a full AI pipeline that runs entirely locally on your machine, with no cloud, no subscription, no licensing phone-home. Supports GPU acceleration across Windows (CUDA/DirectML), macOS (CPU and MPS where available), and Linux (CUDA); gracefully falls back to CPU when the GPU path breaks. Includes mask-aware blending, new-view output, preset drag-and-drop, and automatic chunk/overlap tiling for images of any size.

> **SetiAstro Cosmic Clarity — original neural network models by Franklin Marek** ([setiastro.com](https://setiastro.com)). Every network in this dialog — the stellar aberration correction (V1 and V2), the stellar sharpening model, the non-stellar sharpening model, the standard denoise, the Lite denoise, the Walking Noise specialist, the super-resolution upscaler, the Dark Star star-removal models, and the satellite-trail segmenter — was architected, trained, and optimized in-house by SetiAstro, on datasets curated from real deep-sky integration data. The weights ship with SASpro; nothing talks to a remote server at inference time.

## 1. The modes

The **Mode** dropdown selects the pipeline for this run:

- **Sharpen** — stellar and/or non-stellar deconvolution-equivalent sharpening. Optionally preceded by Stellar Correction (aberration cleanup).
- **Denoise** — luminance and chrominance noise reduction. Three model variants (Standard, Walking Noise, Lite).
- **Both** — Sharpen followed by Denoise, with stage-weighted progress. One-click AI pass for a stacked integration.
- **Super Resolution** — 2×/3×/4× upscaling that invents detail from a learned prior, intended for cropping into small objects or printing larger than your native resolution would allow.
- **Dark Star (Star Removal)** — SASpro's own star removal, the same Dark Star as **Remove Stars** → CosmicClarity Dark Star (§5).
- **Dust and Donut Remover (AI5, beta)** — finds and removes the dust shadows and donuts the flats did not fully take out. Cosmic Clarity 5 only (§1.1).

The dialog's left column holds the **Sharpen** and **Denoise** groups (or the **Dark Star** group); the right column holds **Super Resolution** and **Advanced** (chunk, overlap, temporary-stretch assist). Only the groups and controls relevant to the current Mode are visible; the others are hidden to keep the dialog compact. Super Resolution leaves the left column empty, so its groups take the full width.

The dialog works on the active view and follows it: click another image window and the next Execute runs on that image. A run already in progress stays on the image it started with.

## 1.1. Cosmic Clarity 5 — the AI5 models

The **AI Model** choice at the top of the dialog picks the generation of models a run uses:

- **AI4** — the free models. Sections 2 to 9 describe these, and nothing about them has changed.
- **AI5 (Cosmic Clarity 5)** — a newer set of models, sold separately at [setiastro.com](https://www.setiastro.com/cosmic-clarity-ai5) and unlocked with a personal licence key.

The choice applies to Sharpen, Denoise, Both, Super Resolution and Dark Star. The **Dust and Donut Remover** exists only in Cosmic Clarity 5, so the choice is greyed out in that mode.

### Unlocking AI5

The button beside the AI Model choice follows the state of this computer:

- **Enter licence key…** — AI5 is locked. Copy your key on the AI5 member page, press **Paste** (or **Open Key File…**), then **Unlock AI5**. A key starts with `SASPRO-AI5`.
- **Download AI5 models…** — the key is good and the models still have to be downloaded (about 570 MB, once; about 1.1 GB on a Windows computer whose graphics card is AMD or Intel, which also gets the models in the form DirectML runs). A download that was stopped carries on from what has already arrived.
- **AI5 licence…** — AI5 is ready. The window shows who the key is licensed to, and has **Check for New Models** and **Remove Licence…**.

The key is checked on your own computer. An internet connection is needed only to download the models; after that AI5 runs offline: on an NVIDIA GPU (CUDA), on an AMD or Intel GPU under Windows (DirectML), on the GPU of an Apple Silicon Mac (MPS, from SASpro 2.3.0.post2), or on the CPU. If DirectML or the Mac's GPU cannot run a model, AI5 carries on with the CPU; the result line names what the run used. The Dust and Donut Remover uses CUDA, the Mac's GPU or the CPU, never DirectML; it takes seconds either way. If a run is started with AI5 chosen while it is still locked, the licence window opens first.

### What changes in the dialog

AI5 takes its amounts as inputs to the network instead of blending a result with the original, and it has one tiling and one stretch, the ones it was tested with. So the AI4-only choices are hidden while AI5 is chosen: model versions, the PSF controls, the per-channel options, Compatibility Mode, and the whole **Advanced** group (chunk, overlap, temporary stretch).

- **Sharpen** — **Stellar Correction** (Correct Only / Correct + Sharpen / Sharpen Only) uses AI5's own correction model. **Stellar Amount** and **Non-Stellar Amount** set how far stars and extended detail are sharpened. **Keep the faint far ends of diffraction spikes as they are** leaves the far ends of long spikes alone. Each star keeps the color it came in with.
- **Denoise** — **Denoise Option** picks what is removed, one option per run: **Normal** (ordinary noise; large-scale brightness is left exactly as it is), **Banding** (only banding that runs along whole rows or columns; it has no amounts), **Frequency (fine / coarse)** (fine grain and coarse blotches by separate amounts for luminance and color, with **Fine / Coarse Split (px)** and **Coarse Only Below SNR**, which keeps the coarse removal to where the signal is weak: 3 is the default, 0 = everywhere), and **Walking Noise** (the streaks left by drift between frames). To combine two, run it again with the other option.
- **Both** — AI5 Sharpen, then AI5 Denoise.
- **Dark Star** — the same choices as §5, run with AI5's own mono and color models.
- **Super Resolution** — **Scale Factor** 2x / 3x / 4x. AI5 enlarges the image and gives back the sharpness the enlargement costs. It does not invent detail, and it does the most for undersampled images, where the stars are only a pixel or two wide. **Grain** (0–1) adds new fine grain, matched to the image's own noise, so the result does not look smooth beside an image taken at that scale. That grain is new noise, not recovered detail; 0 adds none. The GPU choice stays visible: AI5 Super Resolution runs on the GPU or the CPU.
- **Dust and Donut Remover (beta)** — finds the shadows dust leaves when the flats did not fully remove it (dark spots and donuts) and takes them out. Run it on a linear, calibrated image, before any stretch; it is not for raw, uncalibrated frames. **Strength** (0–2) is how much of what was found is corrected, 1 = all of it. **Correction** is Divide (as a flat would) or Subtract (add the missing light back). **Also open the dust map as a new image** shows what was found, in a view whose name ends in `_dustmap`: mid grey = nothing, dark = a dust shadow, bright = light the dust added.

> Presets and shortcut buttons remember the AI Model. One saved with AI5 runs AI5 wherever it is dropped; one saved before AI5 existed keeps running AI4.

## 2. Sharpen mode

The Sharpen group bundles two independent capabilities — stellar aberration correction and sharpening itself — behind a single Execute. The **Stellar Correction** radio row at the top of the group decides which:

- **Correct Only** — run the aberration correction model and stop. Fixes elongated stars from pinched optics, coma from poorly-collimated Newtonians, chromatic smearing from refractors, and seagulls from edge-of-field aberrations. No sharpening is applied; the output looks like what your scope would produce if it were perfectly collimated and corrected. All sharpening sub-controls hide when this is selected.
- **Correct + Sharpen** — run correction first, then sharpen the output. Best for images where stars are both misshapen *and* soft.
- **Sharpen Only** — skip correction, go straight to the sharpening model. Use this when star shapes are already clean and you only need deconvolution-equivalent lift.

> **V1 vs V2 correction model.** The **Correction Model** dropdown appears when a correction option is selected. V2 is the latest-generation model with updated weights and improved correction quality — it's the default when installed. V1 is the original release, kept available because some users prefer its slightly milder behavior on already-good data. V2 is marked disabled in the dropdown if its weights aren't installed; use Preferences → AI Models → Download/Update to pull it. The **Conservative White Compression** checkbox below applies to correction only — it reduces tiling seams on images with extreme contrast within a single tile (bright core + black background) by compressing white points more aggressively before inference.

Once correction is handled (or skipped), the sharpening controls take over:

- **Sharpening Mode** — Both, Stellar Only, or Non-Stellar Only. "Both" runs the stellar network over detected stars and the non-stellar network over everything else, and blends them. "Stellar Only" leaves nebulosity and galaxy structure untouched; useful when the field is sharp but stars are soft. "Non-Stellar Only" leaves stars alone and lifts only extended structure.
- **Sharpen RGB channels separately** — runs the mono sharpening model independently on R, G, B instead of using the color-aware path. Expensive, slower, but sometimes helpful for difficult color data where channels need different treatment.
- **Auto Detect PSF** — the model estimates the point-spread function from the image itself and uses it to shape the non-stellar sharpening kernel. Uncheck and set the PSF manually (1.0-8.0) if you know your seeing was unusually good or bad.
- **Stellar Amount** (0-1) — strength of the stellar sharpening blend. The equation is a linear interpolation between the input and the fully-sharpened result:
  ```math
  \mathrm{out} = (1 - a_s) \cdot \mathrm{src} + a_s \cdot \mathrm{sharpen}(\mathrm{src})
  ```
  At 0.0 the input is unchanged; at 1.0 you get the full model output. 0.5 is a sensible default that gives visible lift without ringing or hollow cores.
- **Non-Stellar Amount** (0-1) — same formulation, applied to the non-stellar path.

## 3. Denoise mode

The Denoise group has three distinct model options behind a single dropdown:

- **Standard** — the general-purpose AI4 denoise network. Trained on a broad mix of light-polluted and dark-site data. Best default for most images.
- **Walking Noise** — a specialist model trained specifically on *fixed-pattern drift streaks* that appear in untracked or poorly-tracked data. If you've ever seen diagonal striping across the background from polar misalignment, periodic error without guiding, or short-exposure uncorrected stacks, this is the model for that. Also handles ordinary noise, so it's safe to use even when drift isn't the main problem.
- **Lite (faster)** — a smaller, faster variant with slightly less detail recovery. Useful on very large images or when iterating quickly.

Independent of model choice, three sliders tune the output:

- **Luminance Denoise** (0-1) — strength on the luminance channel. The dominant noise component in most astro data.
- **Color Denoise** (0-1) — strength on chrominance. Chroma noise is more objectionable visually per unit; a slightly higher value here than for luminance often looks right.
- **Denoise Mode**: **full** treats the input as RGB and processes luminance and chroma together; **luminance** extracts the luma, denoises only that, and recombines. "Luminance" preserves color detail better in regions with real chroma structure (emission nebulosity, galaxy color gradients); "full" denoises more aggressively overall.

**Denoise RGB channels separately** runs the mono denoise model on each of R, G, B independently. When this is enabled, Color Denoise and the full/luminance mode selector are disabled — the mono model has no concept of chroma, so those controls would do nothing. The tooltip on the greyed-out controls explains why.

> **GPU Compatibility Mode.** The checkbox at the bottom of the Denoise group forces conservative GPU inference: batch size 1, no tensor-cores, no half-precision autocast. Significantly slower, but survives on older GPUs, GPUs with low VRAM, and the handful of Windows laptops where the normal path crashes with cryptic kernel errors. Enable this if sharpen or denoise fails, hangs, or produces visibly corrupted output on your hardware. Compatibility Mode applies to all AI stages in this dialog, not just denoise.

## 4. Super Resolution mode

Super Resolution upscales the image by 2×, 3×, or 4× using a learned prior. The output size is exactly the input size multiplied by the scale:

```math
\mathrm{out} \in \mathbb{R}^{(s H) \times (s W) \times C}
```

Unlike interpolation (bilinear, bicubic, Lanczos), the model *invents* plausible high-frequency detail based on patterns it learned during training. On stars this produces tight, round cores at the new resolution. On extended structure (nebulosity, galaxy arms, dust lanes) it produces plausible texture that reads correctly at the new scale but is not literally what a longer-focal-length scope would have captured. Use with the understanding that this is upscaling with invention, not resolution recovery — it's for printing larger, for cropping into small objects, and for making web-sized versions of large captures look pin-sharp.

GPU is used unconditionally for Super Resolution (the models are heavy enough that CPU inference would be prohibitively slow); the GPU dropdown is hidden when this mode is selected. The sharpen and denoise sub-controls are also hidden — super-resolution runs in isolation — and so are Chunk Size and Overlap, which super-resolution does not use.

The paragraphs above describe AI4. With **AI Model** set to AI5, Super Resolution does not invent detail, keeps the GPU choice visible and adds a **Grain** amount (§1.1).

## 5. Dark Star mode

**Dark Star (Star Removal)** is SASpro's own star removal: the same Dark Star as **Remove Stars** → CosmicClarity Dark Star, one mode switch away from sharpening and denoising. The two windows share one set of Dark Star settings (what you choose in one is what the other shows next time) and run the same code. The starless result, the history step, the optional `_stars` image and the Replay entry are the same whichever window you start from.

- **Star Removal Mode** — **unscreen** or **additive**: how the stars-only image is computed, for adding the stars back with a Screen or an Add blend. The starless result is the same either way.
- **Processing Path** — **Mono AI per channel** (three passes, slowest), **Hybrid Luma + Color** (mono-model brightness with the color model's color; two passes, the best balance), or **Color AI only** (one pass, fastest).
- **Show Extracted Stars** — also opens the removed stars as a new image whose name ends in `_stars`, for adding back later with Add Stars.
- **GPU Compatibility Mode** — processes fewer tiles at a time: slower, but uses less GPU memory. This is Dark Star's own setting, separate from the Sharpen/Denoise one.
- **Chunk Size (power of two)**, **Overlap (%)** and **Edge Padding** — Dark Star's tiling, shown in the Advanced group in place of the Sharpen/Denoise tiling and the temporary stretch (Dark Star stretches inside its engine). Chunk Size defaults to 1024 (512 with DirectML), Overlap to 12.5%, and Edge Padding to a 64 px mirrored border that is cropped off afterwards.

**Unscreen or additive?** Unscreen, the default, returns each star at its own brightness. Additive is a plain subtraction: it takes away whatever the starless image holds under a star, so the same star comes back dimmer, and tinted, wherever the nebula behind it is bright. Every star in this test scene is identical:

![Stars-only image by Subtract and by Unscreen, on a test scene of identical stars over a nebula that gets brighter to the right](https://raw.githubusercontent.com/setiastro/setiastrosuitepro/dev/src/setiastro/saspro/docs/darkstar_unscreen_vs_subtract.png)

Dark Star always replaces the image (Undo brings it back), so **Apply to** is hidden in this mode. An active mask limits the change to its white areas, and **Use GPU** = No runs it on the CPU. A Dark Star run cannot be cancelled once it starts. In this mode the grip drags a **Remove Stars (Dark Star)** shortcut, the one Remove Stars' Dark Star window makes, and each run is recorded for Replay as Remove Stars. The Remove Stars help page covers the stars-only maths and the tiling in detail.

## 6. Tile chunk, overlap, and temporary stretch

All AI networks process images in tiles rather than all at once (memory, mostly, and because the training patch size doesn't match arbitrary image sizes). The Advanced group exposes the two knobs that control tiling behavior:

- **Chunk Size** — the tile size in pixels (128, 192, 256, ..., 1024). Default 512, or 256 with DirectML, which runs 256 px tiles at most whatever is set. Larger tiles leave fewer seams (§13.12); up to 512 the batch shrinks as the tiles grow, so GPU memory stays about the same. Smaller tiles produce more seams; drop to 192 or 128 for 4GB GPUs. 1024 leaves fewest seams but needs two to three times the GPU memory of 512; it suits 12GB+ cards. Super Resolution ignores it, and the aberration-correction pass always runs on tiles of at most 256 px.
- **Overlap (% of tile)** — how much adjacent tiles overlap, as a percentage of the chunk size. Default 25%. The pixel overlap is computed as:
  ```math
  O_{\mathrm{px}} = C \cdot (\mathrm{pct} / 100)
  ```
  and capped at 50% of the tile (so runtime doesn't explode):
  ```math
  O_{\mathrm{px}} = \min(C/2,\; \lfloor C \cdot \mathrm{pct}/100 \rfloor)
  ```
  Higher overlap = fewer visible seams at tile boundaries, at the cost of more total tiles (runtime climbs steeply above 30%). Lower overlap = fewer tiles, faster, but seams may appear on soft gradients.<br><br> Sharpen and Denoise never overlap tiles by less than 32 px. When the tiles are stitched, the outer 16 px of each tile are discarded, because that is where the network's output is least reliable. With a smaller overlap, a strip between two tiles would get no tile at all and come out black. So 0, 5 and 10% at 256 px tiles all run at 32 px, and so does the aberration-correction pass, whose tiles are at most 256 px whatever the Chunk Size. Until December 2026 the correction pass had no such floor: at Chunk Size 512 and Overlap 10% its tiles overlapped by 26 px, and it laid a black grid over the whole image.

**Temporary Stretch for AI (linear assist)** is the second major Advanced control. All of these networks were trained on data that's already been visually stretched — because that's what humans look at. If you hand the model raw linear integration data (median pixel value \~0.001, nothing above 0.05) it has nothing to work with and the output looks almost identical to the input. The temporary stretch applies an MTF stretch to the image before inference, runs the network, then reverses the stretch on the output so the result lands in your original linear space.

The **Target Median** slider (0.01-0.50) sets what median value the stretched image should land at. 0.25 is a good default for most data. If your linear data is already somewhat stretched (bright nebulosity, little background), use a smaller target like 0.15; for very dim linear data (narrowband, short-exposure LRGB), 0.30 may give the model more to work with. The relationship between the median after stretch and the MTF stretch parameter `m` is:

```math
M(x) = \frac{(m - 1) \cdot x}{(2m - 1) \cdot x - m}
```

where `M` is the stretch function, `x` is the input value, and `m` is solved to make `M(median) = T`. The reverse applies `M⁻¹` with the same `m`.

## 7. GPU use and provider fallback

The **Use GPU** dropdown is a simple Yes/No. "Yes" means SASpro picks the best available GPU backend (CUDA on NVIDIA, DirectML on any Windows DX12 GPU including Intel/AMD, MPS on Apple Silicon where available, otherwise CPU). "No" forces CPU for the whole run — useful when the GPU is busy with something else or when you want deterministic output for comparing results across machines.

If GPU inference fails mid-run with a recognizable hardware error (kernel mismatch, missing library, CUDA driver mismatch), SASpro catches the exception and reports it with the exact underlying message — not a generic "please install drivers" dialog. This matters because the real error is often "torch and torchvision built against different releases" (which surfaces as `operator torchvision::nms does not exist`) or "the installed torch expects a HIP/CUDA library the driver doesn't actually support" (which surfaces as an undefined-symbol or load failure). Those are searchable strings; a generic message is not.

## 8. Mask-aware application and output targets

If the active document has a mask active when you Execute, SASpro blends the AI output with the original using the mask as alpha:

```math
\mathrm{out} = m \cdot \mathrm{processed} + (1 - m) \cdot \mathrm{src}
```

Mask values are normalized to \[0, 1\] regardless of their stored dtype (uint8, uint16, float32). White areas get full AI effect; black areas keep their original pixels; grays blend smoothly. Mask size is reconciled to the output size by nearest-neighbor subsampling if different (relevant when super-resolution is active — the mask gets upsampled to the output's larger dimensions). If the mask is identically zero everywhere, the blend is skipped and the original is returned unchanged (prevents a blank mask from silently discarding the processing).

The **Apply to** dropdown picks the output target:

- **Overwrite active view** — replace the active document's image with the result. Logged as an undo-aware step with the full preset recorded in metadata.
- **Create new view** — open a fresh document window with the result, leaving the active view untouched. The new view's title is `<original name> [Cosmic Clarity – <mode>]` so you can tell them apart.

The **mono preservation** behavior deserves a note: Cosmic Clarity's networks are RGB-only (they expect 3-channel input). If the active image is mono, SASpro expands it to RGB before inference and *collapses the output back to a single channel* at the end (by averaging the three channels, which are near-identical for mono input). Your mono image stays mono.

## 9. Clear AI Cache

The **Clear AI Cache** button in the bottom-left of the dialog flushes the model weights SASpro has loaded into RAM/VRAM during the current session (Sharpen, Denoise and Dark Star). The next AI run will take longer because models must reload from disk, but you free up (sometimes substantial) memory. Use when:

- You're low on RAM/VRAM and about to run a different heavy task.
- You're troubleshooting a model-related issue and want a clean reload.
- You updated the AI model files on disk and want the new weights picked up without restarting SASpro.

The button is disabled during an active run to prevent clearing cache while a model is in use.

## 10. Preset drag and Replay Last

The grip handle at the bottom-left of the dialog captures the current UI state as a preset. Drag it onto the SASpro canvas to create a shortcut button for one-click reuse. Drop it directly onto an image to apply the current settings headlessly — no dialog, no further clicks. The preset captures every control: mode, GPU setting, sharpening amounts, denoise strengths, model variants, chunk size, overlap percentage, temporary stretch settings, super-resolution scale, mask application, and target (overwrite vs new view). In Dark Star mode the grip makes a Remove Stars (Dark Star) shortcut instead (§5).

SASpro also registers each run as the "Replay Last Action" command, so your bound shortcut (default varies by platform) re-runs Cosmic Clarity with your most recent settings against the current view.

## 11. Sister dialog — Satellite Removal

The **Cosmic Clarity Satellite** dialog is a separate tool with its own icon and menu entry, built for batch processing frame-by-frame satellite trail removal from individual subs *before* stacking. Key features:

- Input + output folder selection with live file-system watcher.
- Three run modes: single image (opens the active view or a file picker), batch (processes all files in input), live monitor (watches the input folder and processes files as they arrive — useful during a session).
- Sensitivity slider (0.01-0.50) for clip threshold — lower is more aggressive.
- Clip Trail to 0.000 — write segmented trail pixels as pure black (otherwise they blend with the AI-interpolated replacement).
- Skip Save if No Trail Detected — don't write an output file if the segmenter found nothing.
- Delete Original After Saving — permanent, with a one-time confirmation dialog before any run. Useful for in-session cleanup; dangerous for careless clicks.
- Input/output tree views with right-click delete/rename and double-click preview (opens the image in the standard SASpro preview dialog).

The Satellite dialog has its own ❔ button and its own doc entry; this doc covers the main Sharpen/Denoise/Super Resolution/Dark Star dialog.

## 12. Workflow recipes

> **First-light AI pass on a stacked integration.** Open your master stack. Open Cosmic Clarity. Mode = Both. Stellar Correction = Correct + Sharpen (V2). Stellar Amount 0.5, Non-Stellar Amount 0.3. Denoise Luma 0.4, Color 0.5, Mode = full. Temp Stretch on, Target Median 0.25. Execute. One-click AI cleanup of a linear stack.

> **Fix soft stars without touching nebulosity.** Mode = Sharpen. Stellar Correction = Sharpen Only (skip correction). Sharpening Mode = Stellar Only. Stellar Amount 0.6. Non-stellar controls hide automatically. Execute. Only star cores change; the galaxy or nebula underneath is untouched.

> **Fix elongated stars from a tilt or collimation issue.** Mode = Sharpen. Stellar Correction = Correct Only (no sharpening pre-pass). Correction Model = V2. Execute. Stars snap into round. Then run a second pass with Sharpen Only if you want deconvolution lift on top.

> **Walking-noise cleanup on untracked data.** Mode = Denoise. Denoise Model = Walking Noise. Luminance 0.6, Color 0.4, Mode = luminance (preserves chroma on the drift streaks). Execute. The diagonal striping is cut without flattening real nebula structure.

> **Super-res a crop for printing.** Crop your image to the object of interest at native resolution. Open Cosmic Clarity. Mode = Super Resolution. Scale = 2x (3x and 4x work but take proportionally longer and invent more). Target = Create new view (keep the native-resolution original intact for reference). Execute. Compare the two side by side; use the super-res version for the print.

> **Difficult color data (nebulae with narrowband mapping).** Mode = Sharpen. Correct + Sharpen (V2). Enable "Sharpen RGB channels separately" so each channel gets its own mono-model pass. Longer run, but channels that need different treatment (e.g., SII with low SNR vs Hα with strong signal) get appropriate individual sharpening.

> **Localized correction with a mask.** Paint or generate a mask that's white only on the corners (a radial gradient inverted). Enable the mask on the document. Open Cosmic Clarity. Correct Only. Execute. Only the corner stars get touched by the correction model; the center of the frame — where stars were already clean — stays untouched.

> **Troubleshooting pass on a difficult GPU.** First run failed with a kernel error. Enable GPU Compatibility Mode. Execute again. The slower, safer path usually survives — batch size drops to 1, half-precision autocast is off, tensor-cores are bypassed. If it still fails, switch GPU dropdown to No and re-run on CPU; the error dialog will show the underlying issue so you can fix the environment.

## 13. Credits

> **Models and training.** Franklin Marek, SetiAstro — all neural network architectures, training pipelines, datasets, and weights for stellar aberration correction (V1, V2), stellar sharpening, non-stellar sharpening, standard denoise (`deep_denoise_mono_AI4`, `deep_denoise_color_AI4`), Lite denoise, Walking Noise denoise (`deep_denoise_*_AI4.1w`), super-resolution, Dark Star star removal, and satellite segmentation (`satelliteRemovalAI4`). All models are developed and trained in-house at SetiAstro; the suite is marketed as **SetiAstro Cosmic Clarity** and distributed as part of SetiAstro Suite Pro.<br><br> **Hubble and Webb images.** Since model set 5.7.0 (December 2026), AI5 non-stellar sharpening also learns from public press images of the Hubble and James Webb space telescopes, which serve as the sharp reference for fine detail in galaxies and nebulae. They come from the ESA/Hubble ([esahubble.org](https://esahubble.org)) and ESA/Webb ([esawebb.org](https://esawebb.org)) archives and are used under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) licence. They were changed for training (stars removed, cropped, binned, blurred, noise added). The pictures themselves are not part of SASpro or of the model files. Each picture's credit is listed in §14.14.<br><br> **SASpro integration.** Dialog UI, preset system, mask blending, mono-preservation, undo-aware history, Hann-blended tiled inference wrappers, GPU provider selection with fallback, temporary-stretch linear assist, Compatibility Mode plumbing, Satellite Removal batch/live-monitor engine, and cache management — all Franklin Marek as part of [SetiAstro Suite Pro](https://setiastro.com).<br><br> **Techniques.** Tiled inference with Hann-windowed overlap-add synthesis is standard practice for processing large images with fixed-input-size networks. MTF (midtone transfer function) stretch for the temporary-stretch assist follows the PixInsight-style formulation with boundary conditions M(0)=0, M(m)=0.5, M(1)=1. Mask blending uses standard alpha composition. Local channel attention in Sharpen and Denoise (§14.12) follows TLC, the Test-time Local Converter of Chu et al., "Improving Image Restoration by Revisiting Global Information Aggregation" (ECCV 2022).<br><br> **Runtime.** PyTorch ([pytorch.org](https://pytorch.org)) for all neural network inference; the GPU acceleration path selects CUDA (NVIDIA) or DirectML / MPS as available on the host system, with transparent CPU fallback.

## Technical details

### 14.1. Mode pipeline composition

Each mode is a stage sequence. "Both" chains Sharpen then Denoise with equal progress weighting; "Sharpen", "Denoise", and "Super Resolution" are single-stage. "Dark Star" is not a Cosmic Clarity stage: it hands the image to Remove Stars' Dark Star run, which shows its own progress window. Progress is reported as:

```math
\mathrm{frac} = (\mathrm{stage}\_i + \mathrm{sub}\_\mathrm{frac}) / N_{\mathrm{stages}}
```

where `stage_i` is the current stage index, `sub_frac` is the current stage's own 0-1 progress, and `N_stages` is the total count. The wait dialog's bar updates smoothly across the entire run even when it crosses stage boundaries.

### 14.2. Tiled inference with Hann overlap-add

All networks process the image in overlapping tiles blended with a 2D Hann window:

```math
w(n) = 0.5 \cdot (1 - \cos(2\pi n / (N - 1)))
```

```math
w_{2D}(i,j) = w(i) \cdot w(j)
```

Tile positions along each image axis start at 0 and advance by stride = chunk − overlap pixels:

```math
\mathrm{stride} = C - O_{\mathrm{px}}
```

with the final tile anchored at `N - C` so the last tile always ends at the image edge. The output is reconstructed as the pixelwise weighted mean:

```math
\mathrm{out}[i,j] = \frac{\sum_k \mathrm{tile}_k[i,j] \cdot w_{2D}[i_k,j_k]}{\sum_k w_{2D}[i_k,j_k]}
```

Hann windows sum to a near-constant across the overlap region, so this is a true overlap-add synthesis — no seams, no hot spots, no edge dimming. Weight values that happen to be zero (shouldn't occur with Hann + non-zero overlap, but defensively) are replaced with 1 before the divide.

### 14.3. Overlap percentage and cap

The UI stores overlap as a percentage of chunk size for scale-invariance (so changing chunk size doesn't invisibly change the effective overlap). The pixel count is computed per run:

```math
O_{\mathrm{px}} = \min(C/2,\; \lfloor C \cdot \mathrm{pct}/100 \rfloor)
```

The `C/2` cap exists because overlap above 50% would mean adjacent tiles overlap by more than half their area — the number of tiles explodes and the Hann windows produce diminishing returns in seam suppression. Pre-cap percentages up to 50% are allowed; higher values clamp silently. A legacy pixel-count setting from older SASpro versions is auto-migrated to a percentage at first load.

### 14.4. Temporary MTF stretch

The networks were trained on visually-stretched data. The temporary-stretch option applies a PixInsight-style midtone transfer function:

```math
M(x) = \frac{(m - 1) \cdot x}{(2m - 1) \cdot x - m}
```

with boundary conditions M(0)=0, M(m)=0.5, M(1)=1. Given a target median T (the Target Median slider value), the midtone parameter `m` is solved to satisfy:

```math
m = \mathrm{solve}\{M(\mathrm{median}(x)) = T\}
```

M is applied to the input, the network runs, and the output is unstretched with M⁻¹ using the same `m`. The round-trip is numerically stable as long as the input median is above zero (which real integration data always is).

### 14.5. Sharpening blend

Both stellar and non-stellar sharpening use a linear blend between the network output and the input, controlled by the Amount slider:

```math
\mathrm{out} = (1 - a_s) \cdot \mathrm{src} + a_s \cdot \mathrm{sharpen}(\mathrm{src})
```

At a=0 the input is unchanged (the model still runs, but its output is discarded). At a=1 you get the full model output. The linear interpolation is pixelwise, so you can also mask the result after the fact if the global amount isn't quite right in some regions.

### 14.6. Mask-aware blending

When a mask is active, the pixelwise alpha composition:

```math
\mathrm{out} = m \cdot \mathrm{processed} + (1 - m) \cdot \mathrm{src}
```

runs after all stages (including super-resolution). Mask values are normalized to \[0, 1\]: uint masks divide by `np.iinfo(dtype).max`, floats above 1 divide by their max, zero-valued masks skip the blend entirely to prevent silent discard. The mask is resampled to the output size via nearest-neighbor index arrays when sizes differ (relevant for super-resolution, where the output is 2-4× the mask dimensions). A final `np.isfinite` check guards against NaN propagation; a non-finite result causes the processed-only output to be returned instead.

### 14.7. Mono preservation

Cosmic Clarity's networks are RGB-only — they expect (H, W, 3) float32 input in \[0, 1\]. If the active image is mono (shape (H, W) or (H, W, 1)):

1. The input is expanded to 3-channel by repeating the single channel.
2. The network processes it as RGB.
3. The output is collapsed back to mono by averaging the three channels (which are near-identical for mono input but may differ slightly due to network stochasticity).

The `_orig_was_mono` flag records the input state at Execute time so the result handler can collapse correctly, even if the user changes the active view mid-run.

### 14.8. Compatibility Mode plumbing

GPU Compatibility Mode sets three downstream flags on the engine presets:

- `execution_mode` → `"compatibility"` (vs `"auto"`) — selects a safer code path in each engine, with no half-precision autocast and no tensor-core-specific kernels.
- `batch_size_override` → `1` (vs `0` for auto-batching) — one tile per inference call.
- `sharpen_execution_mode` and `denoise_execution_mode` individually, so each engine knows to use its safe path.

The cost is substantial — Compatibility Mode runs can be 3-10× slower than normal — but the safety is real: this is the path that survives on older GPUs, low-VRAM GPUs, and some problematic Windows laptops where the normal path fails cryptically.

### 14.9. Settings persistence

Every control's value is saved to QSettings on change (under the `cc/` prefix) and restored on dialog open. The load path blocks signals on every widget during setValue/setChecked to prevent a save-during-load cascade — otherwise the first widget would fire its save, which would overwrite the just-loaded values of all later widgets. Chunk size and overlap percentage have their own key pair (`cc/chunk_size`, `cc/overlap_pct`) with legacy-pixel-overlap migration on first load from older versions. Dialog geometry is saved to `cc/dialog_geometry` and restored on open, with a deferred resize via `QTimer.singleShot(0, ...)` so the restore wins over the layout engine's own sizing pass. Dark Star mode's controls are the exception to the `cc/` prefix: they read and save Remove Stars' `darkstar/` keys, so both windows always show the same Dark Star settings.

### 14.10. Satellite removal mechanics (summary)

The satellite segmenter is a separate network from the sharpen/denoise models. Its output is a trail mask; the dialog's Sensitivity slider sets the threshold below which mask values are treated as background:

```math
\mathrm{dst}[\mathrm{mask} < s] = 0
```

Lower sensitivity = more aggressive segmentation (catches dim trails but may false-positive on bright stars). Default 0.10. "Clip Trail to 0.000" replaces segmented trail pixels with pure black (otherwise the AI-interpolated replacement is used, which gives smoother blending into the surrounding sky). The batch and live-monitor paths run through a dedicated QThread (`SatelliteEngineThread`) that loads models once and processes files one at a time, emitting per-file progress to the wait dialog.

### 14.11. Super-resolution output shape

For scale factor s and input shape (H, W, C):

```math
\mathrm{out} \in \mathbb{R}^{(s H) \times (s W) \times C}
```

The channel count is preserved (RGB stays RGB; mono — after the usual expand/collapse round-trip — stays mono). Memory footprint scales as s² for the output buffer; a 4× pass on a 6000×4000 input needs \~1.1 GB just for the output float32 buffer, so the Compatibility Mode batch=1 path is often the only viable option on consumer GPUs at 4×.

### 14.12. Local channel attention (TLC)

Every network block scales its features by a learned function of their average (simplified channel attention). The models were trained on 256 px crops, so with a whole-tile average each tile's output follows that tile's own statistics: moving the tile grid changes the result, and tiles larger than 256 px see averages the training never did, which shows as whole-tile blocks in galaxy cores and dark-sky corners. Sharpen and Denoise therefore take the average over a local window the size of the training crop, in every block:

```math
\mathrm{sca}(y)[i,j] = W \cdot \frac{1}{k_l^2} \sum_{|u|,|v| < k_l/2} y[i+u,\,j+v], \qquad k_l = 256 / 2^{l}
```

where `l` is the block's level in the network (resolution 1/2<sup>l</sup>) and `W` the block's learned 1×1 weights. With a Chunk Size of 256 or less the window covers the whole tile and nothing changes; with larger Chunk Sizes neighbouring tiles stop disagreeing, so larger tiles now mean fewer seams. The weights are unchanged (inference only). The local average is computed on a grid pooled by k/32 and upsampled bilinearly. The aberration-correction models are the exception: they keep the whole-tile average, and their pass always runs on tiles of at most 256 px, with the overlap scaled to match, whatever the Chunk Size. DirectML runs 256 px tiles at most, so it is unaffected.

### 14.13. Aberration correction in dark areas

The correction pass normalizes the whole image with one curve (median to 0.1, then a pedestal and white compression), so every tile is a crop of the same image. Both correction models replace a tile whose level is below about 0.072 on that scale with a flat background near 0.29; that showed as bright square blocks over dark nebulae and dark-sky corners. Before the models run, dark areas are therefore lifted by a smooth field to a level of at least 0.10:

```math
L = \mathrm{blur}\big(\mathrm{dilate}(\max(0,\ 0.10 - \mathrm{med}_{32}))\big)
```

where `med32` is the median of the channel mean over 32 px blocks. L is added to all channels, the tiles run, and L is subtracted again after stitching, so the background keeps its level. Images without dark areas are not changed. If a tile's level still rises by more than 0.03, which the models never do otherwise, that tile keeps its input and the log says how many tiles were left uncorrected.

### 14.14. Hubble and Webb image credits

The pictures used to train and test AI5 non-stellar sharpening since model set 5.7.0 (see §13). Each entry gives the picture's title on its archive page, linked to that page, then the credit as the archive gives it. Pictures from the ESA/Hubble and ESA/Webb archives are used under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) licence. All were changed for training: stars removed, cropped, binned, blurred, and noise added.

**Hubble Space Telescope** (ESA/Hubble, [esahubble.org](https://esahubble.org))

- [Iridescent Glory of Nearby Planetary Nebula Showcased on Astronomy Day](https://esahubble.org/images/heic0307a/): NASA, NOAO, ESA, the Hubble Helix Nebula Team, M. Meixner (STScI), and T.A. Rector (NRAO)
- [Out of this whirl: The Whirlpool Galaxy (M51) and companion galaxy](https://esahubble.org/images/heic0506a/): NASA, ESA, S. Beckwith (STScI), and The Hubble Heritage Team (STScI/AURA)
- [Most detailed image of the Crab Nebula](https://esahubble.org/images/heic0515a/): NASA, ESA and Allison Loll/Jeff Hester (Arizona State University). Acknowledgement: Davide De Martin (ESA/Hubble)
- [Hubble's sharpest view of the Orion Nebula](https://esahubble.org/images/heic0601a/): NASA, ESA, M. Robberto (Space Telescope Science Institute/ESA) and the Hubble Space Telescope Orion Treasury Project Team
- [Largest ever galaxy portrait - stunning HD image of Pinwheel Galaxy](https://esahubble.org/images/heic0602a/): Image: European Space Agency & NASA. Acknowledgements: Project Investigators for the original Hubble data: K.D. Kuntz (GSFC), F. Bresolin (University of Hawaii), J. Trauger (JPL), J. Mould (NOAO), and Y.-H. Chu (University of Illinois, Urbana). Image processing: Davide De Martin (ESA/Hubble). CFHT image: Canada-France-Hawaii Telescope/J.-C. Cuillandre/Coelum. NOAO image: George Jacoby, Bruce Bohannan, Mark Hanna/NOAO/AURA/NSF
- [The magnificent starburst galaxy Messier 82](https://esahubble.org/images/heic0604a/): NASA, ESA and the Hubble Heritage Team (STScI/AURA). Acknowledgment: J. Gallagher (University of Wisconsin), M. Mountain (STScI) and P. Puxley (NSF)
- [Colliding galaxies make love, not war](https://esahubble.org/images/heic0615a/): NASA, ESA, and the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration. Acknowledgement: B. Whitmore (Space Telescope Science Institute) and James Long (ESA/Hubble)
- [Stellar nursery in the arms of NGC 1672](https://esahubble.org/images/heic0706a/): NASA, ESA
- [Star birth in the extreme](https://esahubble.org/images/heic0707a/): NASA, ESA, N. Smith (University of California, Berkeley), and The Hubble Heritage Team (STScI/AURA)
- [Hubble photographs grand design spiral galaxy M81](https://esahubble.org/images/heic0710a/): NASA, ESA and the Hubble Heritage Team (STScI/AURA). Acknowledgment: A. Zezas and J. Huchra (Harvard-Smithsonian Center for Astrophysics)
- [Holiday wishes from the Hubble Space Telescope](https://esahubble.org/images/heic0719a/): NASA, ESA, and The Hubble Heritage (STScI/AURA)-ESA/Hubble Collaboration
- [Hubble snaps heavyweight of the Leo Triplet](https://esahubble.org/images/heic1006a/): NASA, ESA and the Hubble Heritage (STScI/AURA)-ESA/Hubble Collaboration. Acknowledgement: Davide De Martin and Robert Gendler
- [Flocculent spiral NGC 2841](https://esahubble.org/images/heic1104a/): NASA, ESA and the Hubble Heritage (STScI/AURA)-ESA/Hubble Collaboration. Acknowledgment: M. Crockett and S. Kaviraj (Oxford University, UK), R. O'Connell (University of Virginia), B. Whitmore (STScI) and the WFC3 Scientific Oversight Committee
- [Spectacular Hubble view of Centaurus A](https://esahubble.org/images/heic1110a/): NASA, ESA, and the Hubble Heritage (STScI/AURA)-ESA/Hubble Collaboration. Acknowledgment: R. O’Connell (University of Virginia) and the WFC3 Scientific Oversight Committee
- [Hubble's panoramic view of a star-forming region](https://esahubble.org/images/heic1206a/): NASA, ESA, ESO, D. Lennon and E. Sabbi (ESA/STScI), J. Anderson, S. E. de Mink, R. van der Marel, T. Sohn, and N. Walborn (STScI), N. Bastian (Excellence Cluster, Munich), L. Bedin (INAF, Padua), E. Bressert (ESO), P. Crowther (Sheffield), A. de Koter (Amsterdam), C. Evans (UKATC/STFC, Edinburgh), A. Herrero (IAC, Tenerife), N. Langer (AifA, Bonn), I. Platais (JHU) and H. Sana (Amsterdam)
- [Hubble view of Messier 106](https://esahubble.org/images/heic1302a/): NASA, ESA, the Hubble Heritage Team (STScI/AURA), and R. Gendler (for the Hubble Heritage Team). Acknowledgment: J. GaBany
- [Hubble view of barred spiral galaxy Messier 83](https://esahubble.org/images/heic1403a/): NASA, ESA, and the Hubble Heritage Team (STScI/AURA). Acknowledgement: William Blair (Johns Hopkins University)
- [New view of the Pillars of Creation — visible](https://esahubble.org/images/heic1501a/): NASA, ESA/Hubble and the Hubble Heritage Team
- [Revisiting the Veil Nebula](https://esahubble.org/images/heic1520a/): NASA, ESA, Hubble Heritage Team
- [The Bubble Nebula](https://esahubble.org/images/heic1608a/): NASA, ESA, Hubble Heritage Team
- [A close galactic pair](https://esahubble.org/images/heic1709a/): NASA, ESA, and M. Mutchler (STScI)
- [Hubble's 28th birthday picture: The Lagoon Nebula](https://esahubble.org/images/heic1808a/): NASA, ESA, STScI
- [Celestial composition](https://esahubble.org/images/opo0324a/): NASA/ESA, The Hubble Heritage Team and A. Riess (STScI)
- [Hubble mosaic of the majestic Sombrero Galaxy](https://esahubble.org/images/opo0328a/): NASA/ESA and The Hubble Heritage Team (STScI/AURA)
- [A new view of the Helix Nebula](https://esahubble.org/images/opo0432d/): NASA, ESA, C.R. O'Dell (Vanderbilt University), and M. Meixner, P. McCullough, and G. Bacon (Space Telescope Science Institute)
- [A poster-size image of the beautiful barred spiral galaxy NGC 1300](https://esahubble.org/images/opo0501a/): NASA, ESA, and The Hubble Heritage Team (STScI/AURA)
- [Full ACS image of NGC 5866](https://esahubble.org/images/opo0624b/): NASA, ESA, and The Hubble Heritage Team (STScI/AURA)
- [Edge-on beauty](https://esahubble.org/images/potw1220a/): ESA/Hubble & NASA. Acknowledgement: Nick Rose
- [A galactic disc, edge-on and up close](https://esahubble.org/images/potw1228a/): ESA/Hubble & NASA
- [25 years of stunning definition](https://esahubble.org/images/potw1850a/): NASA, ESA
- [Survey of the Stars](https://esahubble.org/images/potw2040a/): ESA/Hubble & NASA, J. Lee and the PHANGS-HST Team. Acknowledgement: Judy Schmidt (Geckzilla)
- [The dancer in Dorado](https://esahubble.org/images/potw2344a/): ESA/Hubble & NASA, D. Calzetti and the LEGUS team, R. Chandar

**James Webb Space Telescope** (ESA/Webb, [esawebb.org](https://esawebb.org); Herbig-Haro 46/47 and NGC 346 were taken from the Space Telescope Science Institute's release of the same pictures)

- [Webb peers behind bars](https://esawebb.org/images/potm2305a/): ESA/Webb, NASA & CSA, J. Lee and the PHANGS-JWST Team
- [M51 (NIRCam image)](https://esawebb.org/images/potm2308b/): ESA/Webb, NASA & CSA, A. Adamo (Stockholm University) and the FEAST JWST team
- [No tricks, just treats (M83 NIRCam image)](https://esawebb.org/images/potm2310b/): ESA/Webb, NASA & CSA, A. Adamo (Stockholm University) and the FEAST JWST team
- [A galactic treasury](https://esawebb.org/images/potm2402a/): ESA/Webb, NASA & CSA, A. Leroy, J. Lee and the PHANGS Team
- [The hidden intricacies of Messier 106](https://esawebb.org/images/potm2407a/): ESA/Webb, NASA & CSA, J. Glenn
- [Catching the edge of the Phantom Galaxy (NIRCam image)](https://esawebb.org/images/potm2410b/): ESA/Webb, NASA & CSA, A. Adamo (Stockholm University) and the FEAST JWST team
- [Sombrero Galaxy (NIRCam image)](https://esawebb.org/images/sombrerogalaxy1/): NASA, ESA, CSA, STScI
- [NIRCam Image of the “Cosmic Cliffs” in Carina](https://esawebb.org/images/weic2205a/): NASA, ESA, CSA, and STScI
- [Tarantula Nebula (NIRCam Image)](https://esawebb.org/images/weic2212a/): NASA, ESA, CSA, and STScI
- [Webb Takes a Stunning, Star-Filled Portrait of the Pillars of Creation (Full View)](https://esawebb.org/images/weic2216b/): NASA, ESA, CSA, STScI; J. DePasquale, A. Koekemoer, A. Pagan (STScI)
- [Webb Inspects NGC 346 (NIRCam Image)](https://esawebb.org/images/weic2301a/): NASA, ESA, CSA, STScI, A. Pagan (STScI)
- [The Orion Bar region (NIRCam image)](https://esawebb.org/images/weic2315b/): ESA/Webb, NASA, CSA, M. Zamani (ESA/Webb), the PDRs4All ERS Team
- [Herbig-Haro 46/47 (NIRCam image)](https://esawebb.org/images/weic2319a/): NASA, ESA, CSA, J. DePasquale (STScI)
- [Webb captures detailed beauty of Ring Nebula (NIRCam image)](https://esawebb.org/images/weic2320b/): ESA/Webb, NASA, CSA, M. Barlow, N. Cox, R. Wesson
- [The Crab Nebula](https://esawebb.org/images/weic2326a/): NASA, ESA, CSA, STScI, T. Temim (Princeton University)
- [Cas A (NIRCam image)](https://esawebb.org/images/weic2330a/): NASA, ESA, CSA, STScI, D. Milisavljevic (Purdue University), T. Temim (Princeton University), I. De Looze (University of Gent)
- [NGC 628](https://esawebb.org/images/weic2403c/): NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team
- [NGC 1300](https://esawebb.org/images/weic2403e/): NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team
- [NGC 1566](https://esawebb.org/images/weic2403j/): NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), R. Chandar (UToledo), D. Calzetti (UMass), PHANGS Team
- [Horsehead Nebula (NIRCam image)](https://esawebb.org/images/weic2411a/): ESA/Webb, NASA, CSA, K. Misselt (University of Arizona) and A. Abergel (IAS/University Paris-Saclay, CNRS)

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
