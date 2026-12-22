Pick a set of subs, press one button, get an image. Quick Stack is a fast look at what you have: calibrated with master darks and flats if you have them (or with masters it makes from your single dark and flat frames) and weighted by the stars in each frame, but with no distortion model and no calibrated or aligned files on disk. It is not a replacement for the **Stacking Suite**.

> **Workflow**<br> **Add Files…** or **Add Folder…** (or drop them on the window: lights, darks and flats together, masters or single frames) → check the groups in the list, and the dark and flat under each → optionally choose a **Reference** → press **⚡ Quick Stack**. Each group opens as its own new image in the main window, behind this one, and is listed at the bottom of Quick Stack with a preview: double-click it, or press **Show in SASpro**, to bring it forward. The stacks are not saved until you save them. Stacking the same frames again opens a second copy, named with *\_1* on the end.

> **Looking for the full pipeline?** The guided calibrate / register / integrate page is the **Pipeline** tab of the Stacking Suite (it was called Quick Stack in older versions). This tool is separate.

## What it does to each frame

- **Load.** FITS, XISF, TIFF and camera RAW, linear, 32-bit.
- **Calibrate,** if you loaded masters, on the mosaic and in memory: the dark is subtracted, then the flat is divided out (normalised to its own median, per colour plane for a Bayer sensor). It is the same arithmetic as the Stacking Suite with one difference: nothing is clipped at zero, because a stack has to keep the negative half of the noise.
- **Debayer.** One-shot-colour frames are debayered with the bilinear method.
- **Align.** A single similarity transform: position, rotation and scale. It comes from the same star matching the registration tools use, including the meridian-flip check. There is no distortion correction, so if your optics' distortion differs between the two pier sides a flip can leave the stars slightly soft, mostly near the corners.
- **Normalize.** A simple one: a single offset per colour channel per frame (its sky level, the median of the frame, minus the reference’s), so every frame sits at the reference’s sky level and frames with a brighter sky are compared fairly by the trim. Frames are not scaled.
- **Weight.** Each frame counts in proportion to the stars found in it when it was aligned: a frame with half the stars counts half as much. Clouds, a brighter sky, poor seeing, a focus shift and guiding trouble all cost a frame stars, so the count catches all of them. No frame is thrown out for its count; even a poor frame adds a little signal.

## Weighting

The count is every star the alignment finds at your detection sigma (*Star detect σ*, under Alignment in the Stacking Suite’s settings), on the same reduced-size copy of the frame it matches stars on, not just the few hundred it keeps for matching. A frame that only matches after the sigma is lowered (thin cloud, narrowband) is still counted at your sigma, so it weighs what it is worth.

The log gives the range, for example *Weighted by the stars found in each frame: 212 to 498, so weights 0.43 to 1.00 (the frames count as 37.2 equal ones)*. The last figure is how many equally weighted frames the stack is worth: close to the number of frames on a clear night, lower when some frames are much worse than the rest.

When the reference shows fewer than 20 stars at your sigma, the counts are too small to say much, and every frame weighs the same; the log says so. If the graphics card has the memory for the stack but not for the weights as well, the stack stays on the card with every frame weighing the same, and the log says that too.

## Masters

Load as many **master darks** and **master flats** as you have (FITS, XISF or TIFF, the same size as the subs): one flat per filter, darks for each exposure. Drop them on the window with the lights, or use **Add Masters…**. Every group in the list shows, right under it, the **Dark** and the **Flat** it will be calibrated with, and why:

- **Dark:** the same size, then the same gain, then the nearest exposure.
- **Flat:** the same size, then the same filter: as written, then written another way (*O3* for *OIII*, *H-alpha* or *Ha 7nm* for *Ha*, *S2*, *Lum*, *Red*…), then named in the file or folder name of a flat that has no FILTER card (*MasterFlat\_Ha.fits*, *Flats/OIII/*). If you load only one flat, it is used for every group of its size.

The badge beside each says how it was picked: ✓ auto, ≈ matched by another spelling or by the file name, ✎ your choice, or ⚠ when nothing fits or the pick does not quite match (another filter, exposure or gain). To change a group’s pick, open its list and choose another master, **None**, or **Add a master …** to load one just for it. Your choice holds for that group until you change it back to **Auto**; masters of another size are greyed out.

What you add is sorted by its IMAGETYP card, or else by its file or folder name (*Flats*, *Darks 300s*, *MasterFlat\_Ha*). Lights go to the list, master darks and flats to the masters, and single dark and flat frames are made into masters (below). Bias and flat-dark frames are left out, and the log lists them. A master that says nothing about what it is is asked about when you add it with **Add Masters…**.

### Single dark and flat frames

You do not need masters: add your dark and flat frames as they came off the camera, with the lights, with **Add Masters…**, or from a group’s list (**Add a master dark or dark frames…**). A file is a master when it says so (MASTER in IMAGETYP, *master* in its name, NCOMBINE above 1, or floating-point pixels); anything else is a frame.

- **Darks** are grouped by exposure, gain, size and binning, **flats** by filter, size, binning, gain and night (DATE-OBS), since dust moves between nights. Each group stands in the lists like a master, for example *46 dark frames, 900 s* or *25 Ha flat frames, 2026-07-19*, and is picked by the same rules. When a filter has flats from several nights, Auto takes the night nearest the lights’.
- The first stack that uses one combines its frames with the same trimmed mean as the lights, and keeps the master in memory: every later stack in the window uses it as it is, and nothing is written to disk. The log says how long it took (46 frames of 46.8 MP take a few seconds). **Clear Masters**, or closing the window, lets them go.
- Each flat is divided by its own level first (per Bayer site on a colour sensor), so flats of different brightness combine properly. No dark or bias is taken off the flats: at a flat’s exposure the offset moves the corner correction by a few tenths of a percent.
- A frame that cannot be read, or is another size, is left out of its master and the log says so.

The log names the masters each group used and repeats the warnings. A group that nothing fits is stacked without that master. Masters cannot be applied to X-Trans RAW frames.

A master does not have to be stored the way the subs are:

- **A debayered (colour) master on raw one-shot-colour subs** gives its Bayer mosaic back: at each pixel, the sample the camera measured there is taken back out of it. That is exact for any demosaic that keeps the measured samples, which SASpro’s all do.
- **A raw mosaic master on subs that were debayered elsewhere** is debayered to match, with the pattern on its BAYERPAT card (or the subs’). A dark with no pattern is applied to each colour channel alike; a flat with no pattern is left out, since its colour planes cannot be told apart.

What cannot be made to fit is not guessed at. A master of another size (turned 90°, or at another binning), a dark far brighter than the subs (another camera’s, or in other units), or a file that cannot be read is left out, the log says why, and the group is stacked without it. A master never stops a stack: a single sub that does not fit the masters is skipped and listed, like any other bad sub.

## Combining: trimmed mean

For every pixel the brightest and faintest samples are dropped, the same number off each end, and the rest are averaged, each by its frame’s weight. Which samples are dropped depends only on their values, never on the weights. That removes hot pixels, cosmic rays and bright streaks that appear in only one or two frames. A trail in several frames is weakened, not removed. The noise is close to a plain average’s: up to about 5% higher on the smallest stacks, next to nothing on deep ones.

| Frames at that pixel | Dropped |
|---|---|
| Fewer than 6 | Nothing (plain average) |
| 6 to 14 | The highest and the lowest |
| 15 or more | The two highest and the two lowest |

## Groups

Frames are stacked together only when their filter, exposure, size, binning and Bayer pattern match. The list shows the groups; each one becomes one image. Select rows and press **Remove Selected** to leave frames out.

If a header is wrong, for example the filter wheel was left on *Empty* while the filter was in place, select those frames (or their group’s row), right-click, and choose **Set Filter** or **Set Exposure**: the menu lists the filters and exposures already in the list and among the masters, or **Other…** to type one. The frames move to the group that matches and pick their dark and flat by the new value. Values set by hand show a ✎ and, on hover, what the file says; **Use the File’s Filter and Exposure** puts them back. Your files are not changed. The stack’s FILTER and EXPTIME cards say what you set, with a HISTORY line noting it.

## Reference

If you do not choose one, Quick Stack picks one reference per target and every filter of that target lines up on it, so the L, R, G and B (or Ha, OIII and SII) stacks come out on the same pixels, ready to combine. The target is the header’s `OBJECT` (or `OBJNAME`, `TARGNAME`, `TARGET`), read the way the Stacking Suite reads it; frames of different targets are never stacked together, and each target lines up on itself. The target’s largest group is stacked first and its first frame with enough stars becomes the reference; the other groups are aligned to it without stacking it. A group with a different frame size (binned colour next to unbinned L) gets a reference of its own. If no frame of a group matches the shared reference (two targets with no name in the header), the group is stacked on its own first frame instead, and the log says it will not line up with the others.

A reference you choose takes the automatic one’s place for its own target: it is stacked only with the group it belongs to, and the target’s other groups are aligned to it. Groups of another target, or of another frame size, line up on a reference of their own.

## Frames that cannot be used

A frame that cannot be opened, has a different size, or cannot be matched to the reference is skipped, and the log says why. If nothing aligns at all you get an error, never a stack of the reference alone.

## Speed

Frames are read, aligned and added in parallel, and only running totals are kept, so memory use does not grow with the number of frames. The number of worker processes is limited by free memory.

With a **GPU** that SASpro’s hardware acceleration can reach, the debayer, star detection, warping and averaging run on the card, and only reading files and matching stars stay on the CPU. Every kind SASpro installs is used: NVIDIA (CUDA), AMD (ROCm), Intel (XPU), DirectML on Windows (AMD, Intel and other DirectX 12 cards) and Apple Silicon (Metal). On NVIDIA, AMD (ROCm) and Apple Silicon the pixel steps run as kernels compiled for the card; on the others, and wherever the compile fails, as standard GPU operations, which take several times as long. After each stack the log gives how many milliseconds each GPU step took per frame and how long the GPU waited for the CPU: include that line when you report a slow stack. Before it stacks anything, the GPU process checks its arithmetic on your card against the CPU’s, and a card that does not match is not used. The window starts the GPU as soon as it opens (it takes several seconds), and shows which engine it will use beside the buttons. If the card cannot be used, or fails partway, the stack is done on the CPU instead and the log says why. DirectML never gives video memory back while the GPU process runs, so if a DirectML card runs out of it, the GPU process is restarted (a few seconds) and the next stack uses the card again. *Use hardware acceleration if available* in Stacking Settings turns the GPU off.

## From the command line

Quick Stack also runs with no window, for scripts and imaging software: `setiastrosuitepro quickstack`. It is the same engine, grouping, masters and shared reference as the window, on the GPU when there is one, and it uses your SASpro settings (star detection, *Use hardware acceleration if available*). Each group’s stack is written to a file instead of opening as a view.

```text
setiastrosuitepro quickstack -i ./lights -o ./stacks
setiastrosuitepro quickstack -i ./lights --darks ./darks --flats ./flats -o ./stacks
setiastrosuitepro quickstack -i ./M42 -o ./stacks
setiastrosuitepro quickstack -i ./lights/Ha -o M42_Ha.fit
setiastrosuitepro quickstack -i ./M42 --list
```

- **-i** takes files and folders (searched with their subfolders, skipping the Stacking Suite’s output folders). Darks and flats can be mixed in with the lights: each file is sorted by its `IMAGETYP` card, else its file or folder name, as when you drop files on the window. **--darks** and **--flats** take files that are darks or flats whatever they say. Masters are used as they are; single dark and flat frames are made into masters in memory and are not saved.
- **-o** is a folder for one file per group, named as the window names its stacks (`QuickStack_M42_Ha_40x300s.fit`), or a file name when the frames make one group. A name that is already taken gets `_2`, `_3`… unless you add **--overwrite**. **--format** xisf or tif changes the format in a folder; **--bit-depth** 16, 32u or 32f (default 32-bit float).
- **--list** shows the groups in the order they would be stacked, and the dark and flat each would use, without stacking anything.
- **--reference** chooses the reference; **--cpu** stacks on the CPU even with a GPU; **--json** prints a machine-readable result; **Ctrl+C** stops between frames.

Progress goes to the error stream, so the output stream carries only the **--json** result. The exit code is 0 when every group was stacked and written, 1 when a group failed or the run was stopped, and 2 for a usage or file problem. `setiastrosuitepro quickstack --help` lists every option.

## What it leaves out

No bias or flat-dark frames (a master flat should already be calibrated, and flats made from single frames are not dark-subtracted), no cosmetic correction, no rejection by quality (a poor frame is weighted down, never dropped), no scaling or local normalization, no drizzle, no distortion correction. Use the Stacking Suite when you want those.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
