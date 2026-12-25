Run the Stacking Suite's **Run Full Pipeline** with no window: build the master darks and flats, calibrate, register and integrate, with your own Stacking Suite settings. For scripts, scheduled jobs and imaging software that hands off a night's frames.

> **In one line**<br> `setiastrosuitepro stack -i ./M42 -o ./M42/stacking` → the stacks are in `./M42/stacking/Master_Light`.<br> It is the window's own run, not a second engine: the same intake, the same masters picked for each group of lights, the same registration Sets, rejection, weighting and drizzle, the same folder layout.

## Examples

```text
# A night's frames in one folder: lights, darks, flats and masters together
setiastrosuitepro stack -i ./M42 -o ./M42/stacking

# Lights with their calibration given separately (raw frames or masters)
setiastrosuitepro stack -i ./lights --darks ./darks --flats ./flats -o ./stacking

# Masters you already have, drizzled 2x, Winsorized rejection
setiastrosuitepro stack -i ./lights --darks MasterDark_300s.fit --flats ./masters/flats -o ./stacking --drizzle 2 --rejection winsorized

# Your saved profile, or a settings file from Export Settings, for this run only
setiastrosuitepro stack -i ./lights -o ./stacking --profile "Narrowband"
setiastrosuitepro stack -i ./lights -o ./stacking --settings my_stacking.json

# What the run would make, without running it
setiastrosuitepro stack -i ./M42 -o ./M42/stacking --list
```

## The frames

- **-i** takes files and folders. Folders are searched with their subfolders, and the Suite's own output folders (*Calibrated*, *Aligned\_Images*, *Master\_Light*…) are skipped, so the stacking folder may sit inside the folder of frames. Each file goes where its `IMAGETYP` card, else its file or folder name, says, exactly as **Add Directory** sorts it: lights to the Lights tab, raw darks and flats to theirs, masters to the master lists, finished stacks left out. A file that says nothing is taken as a light.
- **--darks** and **--flats** take frames or masters in the same way; a file that says nothing is taken as a dark or a flat. Flat darks go with the darks. A file named in two places goes in once, where it was named first (darks, then flats, then lights).
- **--bias FILE** subtracts a master bias from every light (CCD cameras; CMOS cameras don't need one).
- **--reference FILE** registers to that frame. Without it the Suite picks the best frame, as with *Auto-accept* on. Name one of the lights (the original file is fine). When the lights hold several targets, each `OBJECT` is registered as its own set: the named frame anchors its own set and the others pick their best frame.
- Frames with no `FILTER` card are grouped as *Unknown*.

## The stacking folder (-o)

**-o** is the stacking folder, created if needed. It gets the usual layout: `Calibrated/`, `Aligned_Images/`, `Master_Calibration_Files/` (masters built from raw darks and flats) and the stacks in `Master_Light/`, named as the window names them. Calibrated and aligned frames that an earlier run of the same lights left there are reused, as **Run Full Pipeline** does; **--clean** calibrates and registers everything again (the Pipeline tab's *Force clean slate*).

## Settings

The run uses a **copy** of your Stacking Suite settings, made when it starts and deleted when it ends, so nothing it does is written back to SASpro. These change the copy, in this order:

| Option | What it does |
|---|---|
| `--recommended`<br>`--profile NAME` | Start from Frank's recommended settings, or one of your saved profiles, instead of your current settings. |
| `--settings FILE` | A file from the Stacking Suite's **Export Settings**, applied on top. |
| `--rejection NAME` | `winsorized`, `kappa-sigma`, `esd`, `trimmed`, `biweight`, `modz`, `average`, `median` or `max`. |
| `--drizzle 1|2|3`<br>`--no-drizzle` | Also drizzle each master at that scale, or not. |
| `--weighting MODE` | `balanced`, `psf`, `snr` or `stars`. |
| `--autocrop`<br>`--no-autocrop` | Also save an auto-cropped copy of each master, or not. |
| `--set KEY=VALUE` | Any other setting, by its key as Export Settings writes it (`stacking/` may be left off), for example `--set sigma_high=2.5`. May be given more than once. |

The master lists saved in the window and a reference frame picked by hand are not carried over: a run uses only the frames and masters it is given.

## Questions the window would ask

Where the window stops and asks, the command takes the answer **Run Full Pipeline** leans to and prints both the question and the answer (lines starting `->`), so the log shows every decision made for you:

- **Before the run** ([the pre-run check](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stacking-Suite#14-before-you-run-settings-that-cost-quality)): it runs with your settings, except where a later step would ask again and recommend a change: ESD rejection on a stack too shallow for it switches to Winsorized, and CFA drizzle on too few frames uses the debayered frames. Mismatched darks or flats are reported and used as picked.
- **The reference frame** is accepted (*Auto-accept*).
- **Sub rejection** applies its automatic rule; the interactive review is not shown.
- **Not enough free space** in the stacking folder stops the run: give another **-o**.

**--strict** stops at the first question instead, and prints it; nothing after it runs (exit code 3). Use it when a script should never get an answer it didn't choose.

## Checking before you run: --list

**--list** reads the frames, then prints the run summary that Run Full Pipeline shows before it starts (what it builds, calibrates and reuses, and each master it makes with its frame count and total exposure) and the dark and flat each group of lights would use, with the same warnings as the Lights tab. Nothing is written. Masters that the run would build from raw darks and flats don't exist yet, so those groups show *Auto: none fits*.

## Output, stopping and exit codes

- The Suite's log goes to the error stream, so the output stream carries only the **--json** result (the stacks, the calibration masters made, every question and its answer, errors, run time and the run summary). **-q** shows only errors; **--verbose** also shows the Suite's debug lines.
- **Ctrl+C** stops after the frame in hand, as the Monitor's Stop does; a second Ctrl+C quits at once.
- Exit codes: **0** the run finished, **1** it failed or was stopped, **2** a usage or file problem (no light frames, a settings file that can't be read…), **3** **--strict** stopped at a question.

`setiastrosuitepro stack --help` lists every option.

## What it leaves out

Comet stacking, multi-frame deconvolution, star trails and the interactive reviews (flat strength, sub review, reference review) stay in the window for now: the command turns them off for its run. [Quick Stack](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Quick-Stack) has its own command, `setiastrosuitepro quickstack`, for a fast look at a night's data.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
