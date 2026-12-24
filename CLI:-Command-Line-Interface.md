SASpro runs from a terminal or a script as well as from its window. From the command line you can:

- open images in SASpro
- plate-solve images, blind or with coordinates (`solve`)
- run Cosmic Clarity: sharpen, aberration correction, denoise, super-resolution, satellite-trail removal and DarkStar star removal (`cc`)
- run SASpro's own processing tools, one at a time or several in one pass, on one image or a whole folder (`process`)
- run a Python script in the SASpro window that is already open (`--run-script`)
- write a diagnostics report to attach to a bug report (`report`)

Apart from `--run-script`, none of these opens a window or needs SASpro to be running.

Every command prints its full options with `--help`, and `setiastrosuitepro help` lists them all. This page explains how they fit together. The option tables near the end of each section are generated from that same help.

## Running it

The command is the same everywhere. How you reach it depends on how SASpro was installed:

| Installed with | Run |
|---|---|
| Windows installer | `"C:\Program Files\SetiAstroSuitePro\setiastrosuitepro.exe"` (the default install folder) |
| macOS app | `/Applications/SetiAstroSuitePro.app/Contents/MacOS/setiastrosuitepro` |
| pip or pipx (Windows, macOS, Linux) | `setiastrosuitepro` |
| From source | `python -m setiastro.saspro` |

In PowerShell, a quoted program path needs `&` in front of it:

```powershell
& "C:\Program Files\SetiAstroSuitePro\setiastrosuitepro.exe" --help
```

To type less, make an alias. The examples on this page are written as plain `setiastrosuitepro`.

```powershell
# PowerShell (add it to your $PROFILE to keep it)
Set-Alias setiastrosuitepro "C:\Program Files\SetiAstroSuitePro\setiastrosuitepro.exe"
```

```bash
# macOS (add it to ~/.zshrc to keep it)
alias setiastrosuitepro="/Applications/SetiAstroSuitePro.app/Contents/MacOS/setiastrosuitepro"
```

A pip or pipx install also has `cosmicclarity`, a shortcut for `setiastrosuitepro cc`.

## Commands

| Command | What it does |
|---|---|
| `setiastrosuitepro` | Opens SASpro. |
| `setiastrosuitepro IMAGE [IMAGE ...]` | Opens SASpro with these images. |
| `setiastrosuitepro solve ...` | Plate-solves images. Also `platesolve`. |
| `setiastrosuitepro cc COMMAND ...` | Cosmic Clarity. Also `cosmicclarity`; the `cc` may be left out. |
| `setiastrosuitepro process TOOL ...` | SASpro's processing tools. |
| `setiastrosuitepro --run-script SCRIPT.py` | Runs a script in the SASpro that is open. |
| `setiastrosuitepro report` | Prints a diagnostics report. |
| `setiastrosuitepro help [COMMAND or TOOL]` | Help for everything, or for one command or tool. |
| `setiastrosuitepro --version` | The installed version. |

`-h`, `--help`, `-help`, `--h`, `-?`, `/?` and `help` all show help, at the top level and after any command or tool:

```
setiastrosuitepro help solve
setiastrosuitepro process abe --help
setiastrosuitepro cc denoise -?
```

**Exit codes:** 0 on success, 1 when the work failed, 2 for a usage or file error, so a script can check the result. `--run-script` has a few more, listed in its section.

## Opening images

```
setiastrosuitepro light1.fits light2.tif
```

- Each argument that isn't an existing file is ignored.
- If SASpro is already open, the images open in that window and the new launch exits. This is also how a double-click or *Open with* in your file browser reaches the running SASpro.
- `--new-instance`, or the environment variable `SASPRO_NEW_INSTANCE=1`, starts a second SASpro instead.
- `--firstrun` starts SASpro the way a brand-new install starts: empty settings, default layout, the first-run window. Your real settings are not touched, and the throwaway ones are deleted when it closes. Only the location of your Gaia databases is carried over. Put a language after it to see a first run in that language, for example `--firstrun es`. This is a quick way to find out whether a problem comes from your settings.

## Plate solving: `solve`

`solve` writes a WCS solution into images without opening SASpro. It uses SASpro's own Gaia DR3 solver, then falls back to ASTAP and then Astrometry.net. `--solver` picks one of them.

It uses what you set up in SASpro: the Gaia library folders, the ASTAP program and the Astrometry.net API key. Set those in SASpro first. `solve` reads them and never changes them.

**Blind solving.** When the header has no RA/Dec, the field is found from the star pattern alone. This uses the quad index SASpro builds from your local Gaia data (see [Analysis: Plate Solver](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Plate-Solver)). `--index-status` shows which index layers are built. When the header *has* coordinates but they are wrong, add `--force-blind`.

**Where the solution goes:**

- a new FITS (`-o`)
- the input file itself (`--in-place`)
- a `.wcs` sidecar beside the image (`--wcs`, or `--wcs-only` to leave the image untouched)
- an ASTAP-style `.ini` (`--ini` or `--ini-only`), which is what N.I.N.A. and other ASTAP-driven programs read back

```
# Solve one image, writing a new FITS
setiastrosuitepro solve -i light.fits -o light_solved.fits

# No coordinates in the header: solved blind
setiastrosuitepro solve -i unknown.fits -o solved.fits

# The header has coordinates but they are wrong
setiastrosuitepro solve -i light.fits --in-place --force-blind

# You know roughly where it points: RA and Dec in degrees, scale in arcsec/px
setiastrosuitepro solve -i light.fits -o solved.fits --ra 10.68 --dec 41.27 --scale 1.2

# A whole folder, with a machine-readable result
setiastrosuitepro solve -i ./lights -o ./solved --batch --json

# Only a .wcs sidecar, or only an ASTAP-style .ini; the image is left as it is
setiastrosuitepro solve -i light.fit --wcs-only
setiastrosuitepro solve -i light.fit --ini-only
```

**Telescope pointing.** `--pointing` solves for the centre, scale and rotation and stops there. It skips the distortion fit and needs far fewer stars, which is all a mount or rotator needs. N.I.N.A. can use SASpro as its plate solver through SASproSolver.exe, which stands in for ASTAP; see [setiastro.com/nina](https://www.setiastro.com/nina).

### Options

<!-- cli-ref:solve:start -->
<!-- generated by wiki_sync/sync.py from the CLI's own help; edits inside these markers are replaced -->

**General**

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` |  | Input image, or input directory with --batch. |
| `-o`, `--output` `PATH` |  | Output FITS path, or output directory with --batch. Omit with --in-place. |
| `--batch` | off | Treat --input as a directory and solve every image in it. |
| `--in-place` | off | Write the solved header back over the input file instead of to a new one. |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |

**Solver**

| Option | Default | What it does |
|---|---|---|
| `--solver` `all\|astap\|astrometry\|gaia` | `all` | Which backends to try (default: all, in the usual fallback order). |
| `--blind` / `--no-blind` | on | Use the local quad index when the header carries no RA/Dec (default: on). |
| `--force-blind` | off | Ignore any RA/Dec in the header and locate the field from the star pattern. Use when the coordinates are wrong rather than missing. |
| `--stretch-backend` `auto\|numpy\|numba` | `auto` | Which kernels the internal stretch uses. 'auto' (default) picks numpy for a single image and numba for --batch: the solver performs exactly one stretch per frame, and numba costs ~700ms to import plus JIT compilation to save ~100ms of arithmetic, so it only pays off amortised over many frames. 'numba' forces the JIT kernels, 'numpy' forces the plain ones. The solution is identical either way. |
| `--pointing` | off | Pointing only: solve for centre, scale and rotation and stop there. Skips the SIP distortion fit and detects a few hundred stars instead of over a thousand, which is all a mount needs to centre and a rotator needs to turn. For N.I.N.A., SGP and anything else solving to point a telescope rather than to measure a frame. The CD matrix is identical either way; what is dropped is the polynomial on top of it. |

**Manual seed**

| Option | Default | What it does |
|---|---|---|
| `--ra` `FLOAT` |  | Seed RA in degrees (requires --dec). |
| `--dec` `FLOAT` |  | Seed Dec in degrees (requires --ra). |
| `--scale` `FLOAT` |  | Pixel scale in arcsec/px. |
| `--radius` `FLOAT` |  | ASTAP cone search radius in degrees (default: auto). |

**Sidecar**

| Option | Default | What it does |
|---|---|---|
| `--wcs` | off | Also write a .wcs sidecar (header-only FITS) beside the output, the way ASTAP and Astrometry.net do. May be used on its own to solve WITHOUT rewriting the image. |
| `--wcs-only` | off | Solve and write ONLY the sidecar, leaving the image untouched. Same effect as --wcs with no output, said out loud so a script declares its intent and a contradictory -o is caught rather than obeyed. |
| `--wcs-path` `VALUE` |  | Explicit path for the sidecar. Single-image mode only; implies --wcs. |
| `--ini` | off | Also write an ASTAP-style .ini result file (plain KEY=VALUE: PLTSOLVD, CRVAL/CRPIX, the CD matrix). This is what N.I.N.A. and other ASTAP-driven software read back, and it needs no FITS parser. A failed solve still writes PLTSOLVD=F with the reason. May be used on its own. |
| `--ini-only` | off | Solve and write ONLY the .ini, leaving the image untouched. |
| `--ini-path` `VALUE` |  | Explicit path for the .ini. Single-image mode only; implies --ini. |

**Output**

| Option | Default | What it does |
|---|---|---|
| `--json` | off | Emit the result as JSON on stdout. Implies --quiet. |
| `--quiet` | off | Suppress solver progress; show it only on failure. |
| `--index-status` | off | Report which blind-solve quad index layers are built, then exit. |

<!-- cli-ref:solve:end -->

## Cosmic Clarity: `cc`

The same Cosmic Clarity models as **Smart Tools > Cosmic Clarity**, run with no window. Install the models first, from SASpro: **Preferences > AI Models > Download/Update Models**. It runs on the GPU SASpro is set to use; `--no-gpu` runs it on the CPU.

| Command | What it does |
|---|---|
| `sharpen` | Stellar and non-stellar sharpening. `--stellar-correct-mode correct_sharpen` corrects star aberrations first. |
| `correct` | Star aberration correction only, no sharpening. |
| `denoise` | Luminance and colour denoise, with the standard, Walking Noise or Lite model. |
| `both` | Sharpen, then denoise. |
| `superres` | Upscales 2×, 3× or 4×. |
| `satellite` | Finds satellite trails and removes them. |
| `darkstar` | DarkStar star removal. |

The `cc` can be left out (`setiastrosuitepro denoise ...`), and on a pip install `cosmicclarity denoise ...` does the same.

**Linear images.** The sharpen, correct, denoise and both commands take `--temp-stretch`. It stretches the image to `--target-median` before the model runs and undoes that stretch afterwards, so the result is still linear.

**Tiles.** Images are processed in tiles of `--chunk-size` pixels with `--overlap` pixels of overlap. Larger tiles are faster but need more GPU memory; more overlap hides seams.

**Progress** is printed as `PROGRESS: 0%` … `PROGRESS: 100%` lines, so other programs can follow it.

```
# Denoise
setiastrosuitepro cc denoise -i in.tif -o out.tif --denoise-luma 0.6 --denoise-color 0.4

# Sharpen a linear stack, correcting star aberrations first
setiastrosuitepro cc sharpen -i stack.fits -o sharp.fits --temp-stretch --stellar-correct-mode correct_sharpen

# Sharpen and denoise in one run
setiastrosuitepro cc both -i in.tif -o out.tif --stellar-amount 0.6 --nonstellar-amount 0.4 --denoise-luma 0.5

# Upscale 2x
setiastrosuitepro cc superres -i in.tif -o in_2x.tif --scale 2

# Satellite trails: trail pixels are set to 0 so the stacker's rejection ignores them
setiastrosuitepro cc satellite -i sub_001.fits -o sub_001_clean.fits --sensitivity 0.1

# Star removal
setiastrosuitepro cc darkstar -i in.tif -o starless.tif
```

### Options

<!-- cli-ref:cc:start -->
<!-- generated by wiki_sync/sync.py from the CLI's own help; edits inside these markers are replaced -->

Every Cosmic Clarity command takes these:



#### cc sharpen

Sharpen only.

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Input image path |
| `-o`, `--output` `PATH` | required | Output image path |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |
| `--gpu` / `--no-gpu` | on | Enable GPU if available |
| `--chunk-size` `INT` | `256` | Tile size for processing (e.g. 256, 384, 512). Larger = faster but more VRAM/RAM. |
| `--overlap` `INT` | `64` | Tile overlap in pixels to reduce seams (typically chunk_size/4). |
| `--temp-stretch` / `--no-temp-stretch` | off | Temporarily stretch linear data before AI processing, then unstretch after. |
| `--target-median` `FLOAT` | `0.25` | Target median used for temporary stretch (default: 0.25). |
| `--sharpening-mode` `Both\|Stellar Only\|Non-Stellar Only` | `Both` | What to sharpen: the stars, everything but the stars, or both. |
| `--stellar-amount` `FLOAT` | `0.5` | Stellar sharpening strength, 0 to 1 (0 leaves the stars unchanged). |
| `--nonstellar-amount` `FLOAT` | `0.5` | Non-stellar sharpening strength, 0 to 1. |
| `--nonstellar-psf` `FLOAT` | `3.0` | Non-stellar PSF radius in pixels, 1.0 to 8.0. Used only with --no-auto-psf. |
| `--auto-psf` / `--no-auto-psf` | on | Measure the PSF from the image, tile by tile, instead of using --nonstellar-psf. |
| `--sharpen-channels-separately` | off | Run the mono sharpening model on R, G and B separately instead of the colour path. |
| `--stellar-correct-mode` `sharpen_only\|correct_only\|correct_sharpen` |  | Stellar correction mode: sharpen_only (the default with AI4), correct_only (aberration correction, no sharpen), or correct_sharpen (aberration correction then sharpen; the default with AI5). |
| `--ai-version` `AI4\|AI5` | `AI4` | Cosmic Clarity generation: AI4, or AI5 (Cosmic Clarity 5; needs its licence and models on this computer). With AI5 the AI4-only options (PSF, sharpening mode, separate channels, denoise mode and model, chunk, overlap, temporary stretch) are not used. |
| `--ai5-spike-rule` / `--no-ai5-spike-rule` | on | AI5: keep the faint far ends of diffraction spikes as they are. |

#### cc correct

Aberration correction only (no sharpening).

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Input image path |
| `-o`, `--output` `PATH` | required | Output image path |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |
| `--gpu` / `--no-gpu` | on | Enable GPU if available |
| `--chunk-size` `INT` | `256` | Tile size for processing (e.g. 256, 384, 512). Larger = faster but more VRAM/RAM. |
| `--overlap` `INT` | `64` | Tile overlap in pixels to reduce seams (typically chunk_size/4). |
| `--temp-stretch` / `--no-temp-stretch` | off | Temporarily stretch linear data before AI processing, then unstretch after. |
| `--target-median` `FLOAT` | `0.25` | Target median used for temporary stretch (default: 0.25). |
| `--ai-version` `AI4\|AI5` | `AI4` | Cosmic Clarity generation: AI4, or AI5 (Cosmic Clarity 5; needs its licence and models on this computer). With AI5 the AI4-only options (PSF, sharpening mode, separate channels, denoise mode and model, chunk, overlap, temporary stretch) are not used. |

#### cc denoise

Denoise only.

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Input image path |
| `-o`, `--output` `PATH` | required | Output image path |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |
| `--gpu` / `--no-gpu` | on | Enable GPU if available |
| `--chunk-size` `INT` | `256` | Tile size for processing (e.g. 256, 384, 512). Larger = faster but more VRAM/RAM. |
| `--overlap` `INT` | `64` | Tile overlap in pixels to reduce seams (typically chunk_size/4). |
| `--temp-stretch` / `--no-temp-stretch` | off | Temporarily stretch linear data before AI processing, then unstretch after. |
| `--target-median` `FLOAT` | `0.25` | Target median used for temporary stretch (default: 0.25). |
| `--denoise-luma` `FLOAT` | `0.5` | Luminance denoise strength, 0 to 1. |
| `--denoise-color` `FLOAT` | `0.5` | Colour denoise strength, 0 to 1. |
| `--denoise-mode` `full\|luminance` | `full` | full denoises luminance and colour together; luminance denoises only the luminance and recombines. |
| `--separate-channels` | off | Run the mono denoise model on R, G and B separately. --denoise-color and --denoise-mode then do nothing. |
| `--denoise-walking` | off | Use Walking Noise specialist model instead of standard. |
| `--denoise-lite` | off | Use Lite (smaller/faster) denoise model. |
| `--ai-version` `AI4\|AI5` | `AI4` | Cosmic Clarity generation: AI4, or AI5 (Cosmic Clarity 5; needs its licence and models on this computer). With AI5 the AI4-only options (PSF, sharpening mode, separate channels, denoise mode and model, chunk, overlap, temporary stretch) are not used. |
| `--ai5-denoise-mode` `normal\|banding\|freq\|walking` | `normal` | AI5 denoise option, one at a time: normal noise, banding along whole rows / columns, freq (fine and coarse noise by separate amounts), or walking noise. |
| `--ai5-dn-fine-luma` `FLOAT` | `1.0` | AI5 freq option: share of fine luminance noise removed, 0 to 1. |
| `--ai5-dn-coarse-luma` `FLOAT` | `1.0` | AI5 freq option: share of coarse luminance noise removed, 0 to 1. |
| `--ai5-dn-fine-color` `FLOAT` | `1.0` | AI5 freq option: share of fine colour noise removed, 0 to 1. |
| `--ai5-dn-coarse-color` `FLOAT` | `1.0` | AI5 freq option: share of coarse colour noise removed, 0 to 1. |
| `--ai5-dn-scale` `FLOAT` | `6.0` | AI5 freq option: detail size in pixels where fine noise ends and coarse begins, 1.5 to 32. |
| `--ai5-dn-snr` `FLOAT` | `3.0` | AI5 freq option: coarse noise is removed only where the signal is below this SNR (0 = everywhere). |

#### cc both

Sharpen then denoise.

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Input image path |
| `-o`, `--output` `PATH` | required | Output image path |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |
| `--gpu` / `--no-gpu` | on | Enable GPU if available |
| `--chunk-size` `INT` | `256` | Tile size for processing (e.g. 256, 384, 512). Larger = faster but more VRAM/RAM. |
| `--overlap` `INT` | `64` | Tile overlap in pixels to reduce seams (typically chunk_size/4). |
| `--temp-stretch` / `--no-temp-stretch` | off | Temporarily stretch linear data before AI processing, then unstretch after. |
| `--target-median` `FLOAT` | `0.25` | Target median used for temporary stretch (default: 0.25). |
| `--sharpening-mode` `Both\|Stellar Only\|Non-Stellar Only` | `Both` | What to sharpen: the stars, everything but the stars, or both. |
| `--stellar-amount` `FLOAT` | `0.5` | Stellar sharpening strength, 0 to 1 (0 leaves the stars unchanged). |
| `--nonstellar-amount` `FLOAT` | `0.5` | Non-stellar sharpening strength, 0 to 1. |
| `--nonstellar-psf` `FLOAT` | `3.0` | Non-stellar PSF radius in pixels, 1.0 to 8.0. Used only with --no-auto-psf. |
| `--auto-psf` / `--no-auto-psf` | on | Measure the PSF from the image, tile by tile, instead of using --nonstellar-psf. |
| `--sharpen-channels-separately` | off | Run the mono sharpening model on R, G and B separately instead of the colour path. |
| `--stellar-correct-mode` `sharpen_only\|correct_only\|correct_sharpen` |  | Stellar correction mode for the sharpen pass (default: sharpen_only with AI4, correct_sharpen with AI5). |
| `--denoise-luma` `FLOAT` | `0.5` | Luminance denoise strength, 0 to 1. |
| `--denoise-color` `FLOAT` | `0.5` | Colour denoise strength, 0 to 1. |
| `--denoise-mode` `full\|luminance` | `full` | full denoises luminance and colour together; luminance denoises only the luminance and recombines. |
| `--separate-channels` | off | Run the mono denoise model on R, G and B separately. --denoise-color and --denoise-mode then do nothing. |
| `--denoise-walking` | off | Use Walking Noise specialist model instead of standard. |
| `--denoise-lite` | off | Use Lite (smaller/faster) denoise model. |
| `--ai-version` `AI4\|AI5` | `AI4` | Cosmic Clarity generation: AI4, or AI5 (Cosmic Clarity 5; needs its licence and models on this computer). With AI5 the AI4-only options (PSF, sharpening mode, separate channels, denoise mode and model, chunk, overlap, temporary stretch) are not used. |
| `--ai5-spike-rule` / `--no-ai5-spike-rule` | on | AI5: keep the faint far ends of diffraction spikes as they are. |
| `--ai5-denoise-mode` `normal\|banding\|freq\|walking` | `normal` | AI5 denoise option, one at a time: normal noise, banding along whole rows / columns, freq (fine and coarse noise by separate amounts), or walking noise. |
| `--ai5-dn-fine-luma` `FLOAT` | `1.0` | AI5 freq option: share of fine luminance noise removed, 0 to 1. |
| `--ai5-dn-coarse-luma` `FLOAT` | `1.0` | AI5 freq option: share of coarse luminance noise removed, 0 to 1. |
| `--ai5-dn-fine-color` `FLOAT` | `1.0` | AI5 freq option: share of fine colour noise removed, 0 to 1. |
| `--ai5-dn-coarse-color` `FLOAT` | `1.0` | AI5 freq option: share of coarse colour noise removed, 0 to 1. |
| `--ai5-dn-scale` `FLOAT` | `6.0` | AI5 freq option: detail size in pixels where fine noise ends and coarse begins, 1.5 to 32. |
| `--ai5-dn-snr` `FLOAT` | `3.0` | AI5 freq option: coarse noise is removed only where the signal is below this SNR (0 = everywhere). |

#### cc superres

Super resolution.

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Input image path |
| `-o`, `--output` `PATH` | required | Output image path |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |
| `--gpu` / `--no-gpu` | on | Enable GPU if available |
| `--chunk-size` `INT` | `256` | Tile size for processing (e.g. 256, 384, 512). Larger = faster but more VRAM/RAM. |
| `--overlap` `INT` | `64` | Tile overlap in pixels to reduce seams (typically chunk_size/4). |
| `--scale` `2\|3\|4` | `2` | Upscale factor. |
| `--ai-version` `AI4\|AI5` | `AI4` | Cosmic Clarity generation: AI4, or AI5 (the Cosmic Clarity 5 Super Resolution model; needs the AI5 licence and models on this computer). With AI5, chunk and overlap are not used. |
| `--ai5-sr-grain` `FLOAT` | `0.0` | AI5: new fine grain added to the enlarged image, matched to the image's own noise, 0 to 1 (0 = none, 1 = as much as an image taken at this scale would have). |

#### cc satellite

Satellite trail removal.

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Input image path |
| `-o`, `--output` `PATH` | required | Output image path |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |
| `--gpu` / `--no-gpu` | on | Enable GPU if available |
| `--chunk-size` `INT` | `256` | Tile size for processing (e.g. 256, 384, 512). Larger = faster but more VRAM/RAM. |
| `--overlap` `INT` | `64` | Tile overlap in pixels to reduce seams (typically chunk_size/4). |
| `--mode` `full\|luminance` | `full` | full finds trails in all three channels; luminance works on the luminance only, about 3x faster. |
| `--clip-trail` / `--no-clip-trail` | on | Set trail pixels to 0, which the stacker's rejection treats as no data. --no-clip-trail fills them in with the AI instead. |
| `--sensitivity` `FLOAT` | `0.1` | Detection threshold, 0.01 to 0.50. Lower catches dimmer trails but may also take bright star edges. |
| `--skip-save` | off | Skip saving output if no satellite trail is detected. |

#### cc darkstar

DarkStar star removal.

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Input image path |
| `-o`, `--output` `PATH` | required | Output image path |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |
| `--gpu` / `--no-gpu` | on | Enable GPU if available |
| `--chunk-size` `INT` | `512` | DarkStar chunk size. |
| `--overlap-frac` `FLOAT` | `0.125` | DarkStar chunk overlap fraction. |
| `--star-removal-mode` `unscreen\|additive` | `unscreen` | How the stars-only image is made (see --show-extracted-stars); the starless image is the same either way. unscreen: stars = (original - starless) / (1 - starless), to put back with a screen blend. additive: stars = original - starless, to put back by adding. |
| `--processing-path` `mono_per_channel\|hybrid_luma_color\|color_only` | `hybrid_luma_color` | DarkStar processing path. |
| `--show-extracted-stars` / `--no-show-extracted-stars` | off | Also save the stars-only image, beside the output as &lt;output name>_stars (same format). |
| `--edge-padding` `INT` | `64` | Reflect-padding applied before DarkStar to reduce edge artifacts. |
| `--compatibility-mode` / `--no-compatibility-mode` | off | Enable DarkStar GPU compatibility mode. |
| `--ai-version` `AI4\|AI5` | `AI4` | Cosmic Clarity generation: AI4, or AI5 (the Cosmic Clarity 5 Dark Star models; needs the AI5 licence and models on this computer). With AI5, chunk, overlap, padding and compatibility mode are not used. |

#### cc dust

Dust and donut removal (Cosmic Clarity 5, beta; for linear, calibrated images).

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Input image path |
| `-o`, `--output` `PATH` | required | Output image path |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |
| `--gpu` / `--no-gpu` | on | Enable GPU if available |
| `--dust-strength` `FLOAT` | `1.0` | How much of the dust found is corrected, 0 to 2. |
| `--dust-correction` `divide\|subtract` | `divide` | divide: divide by a dust flat made from what was found (as a real flat does); subtract: add the missing light back. |

#### cc planetary

Planetary sharpening (Cosmic Clarity 5): stacks of the Sun, the Moon and the planets; not stretched.

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Input image path |
| `-o`, `--output` `PATH` | required | Output image path |
| `--row-order` `source\|top-down\|bottom-up` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. |
| `--gpu` / `--no-gpu` | on | Enable GPU if available |
| `--blur` `VALUE` | `auto` | The blur to take out: auto (measured from the image) or its width in px (FWHM). A larger width sharpens more, but never removes more blur than the image has. |
| `--amount` `FLOAT` | `1.0` | How much of the result is used, 0 to 1. |

#### cc licence

Cosmic Clarity 5 (AI5): enter or remove the licence key, download the models, show the status.

| Option | Default | What it does |
|---|---|---|
| `--key` `KEY` |  | The licence key from your member page (it starts with SASPRO-AI5). Use - to read it from standard input. |
| `--key-file` `FILE` |  | A text file that holds the key (the member page's Save as a file). Keeps the key out of the shell history. |
| `--remove` | off | Forget the licence on this computer. The downloaded models stay; they cannot be used without a key. |
| `--download` | off | Download the AI5 models, or bring them up to the current release. Runs by itself after --key / --key-file. |
| `--no-download` | off | With --key / --key-file: save the key only. |
| `--json` | off | Print the status as JSON. |

#### cc license

.

| Option | Default | What it does |
|---|---|---|
| `--key` `KEY` |  | The licence key from your member page (it starts with SASPRO-AI5). Use - to read it from standard input. |
| `--key-file` `FILE` |  | A text file that holds the key (the member page's Save as a file). Keeps the key out of the shell history. |
| `--remove` | off | Forget the licence on this computer. The downloaded models stay; they cannot be used without a key. |
| `--download` | off | Download the AI5 models, or bring them up to the current release. Runs by itself after --key / --key-file. |
| `--no-download` | off | With --key / --key-file: save the key only. |
| `--json` | off | Print the status as JSON. |

<!-- cli-ref:cc:end -->

## SASpro's processing tools: `process`

`process` runs SASpro's own tools on image files with no window. It uses the same code and the same preset keys as the app's shortcuts and presets, so a setting gives the same pixels here as it does in the app.

```
setiastrosuitepro process list                 # every tool, with what it does
setiastrosuitepro process stat_stretch --help  # one tool's options and examples
```

**How images are read and written.** Images open the way **File > Open** opens them: as 32-bit float, rescaled into 0 to 1. Anything negative is shifted up, and anything above 1 is divided down by the maximum. Mono stays mono. The result is written by the same saver as **File > Save As**, in the format the output's extension names (FITS, XISF, TIFF, PNG or JPEG). It is 32-bit float wherever the format can hold it, and 8-bit for PNG and JPEG; `--bit-depth` chooses otherwise. FITS headers and WCS are carried through.

**Settings.** Each tool option has a preset key, shown in brackets in the tool's `--help` and in the tables below. It is the same key the app's shortcuts store. Give settings as options, as a whole preset with `--preset` (inline JSON or a `.json` file), or both; options on the command line win.

Yes/no options take a value: `--linked true`, `--rbf false`.

```
setiastrosuitepro process stat_stretch -i stack.fits -o stretched.fits --target-median 0.2 --linked true
setiastrosuitepro process curves -i in.tif -o out.tif --preset curves.json --amount 0.3
```

Inline JSON needs quoting that differs between shells; a `.json` file avoids that. In bash or zsh:

```bash
setiastrosuitepro process stat_stretch -i stack.fits -o out.fits --preset '{"target_median": 0.15, "hdr_compress": true}'
```

**Whole folders.** `--batch` processes every image in the input folder into the output folder and keeps each file's name. `--format` changes the format and `--overwrite` replaces files that are already there. A file that fails doesn't stop the others; the exit code is then 1, and `--json` reports each file.

```
setiastrosuitepro process abe -i ./stacks -o ./abe --batch --format tif --bit-depth 16
```

**Several tools in one pass.** `process pipeline` runs a list of steps in order and writes only the final image. The steps are in [Function Bundle](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Function-Bundles) form, inline or in a `.json` file, and can use any tool in the table below:

```json
[{"command_id": "abe", "preset": {"degree": 2}},
 {"command_id": "background_neutral"},
 {"command_id": "white_balance", "preset": {"mode": "star"}},
 {"command_id": "stat_stretch", "preset": {"target_median": 0.22}}]
```

```
setiastrosuitepro process pipeline -i stack.fits -o final.tif --steps steps.json
setiastrosuitepro process pipeline -i ./stacks -o ./finished --batch --steps steps.json
```

A pipeline takes the same options as a single tool, except `--preset`.

**Repeatable runs.** Background Neutralization and star-based White Balance search the image at random for a background box. `--seed` fixes that search, so the same input always gives the same output. The default is 0.

### Options every tool takes

<!-- cli-ref:process-common:start -->
<!-- generated by wiki_sync/sync.py from the CLI's own help; edits inside these markers are replaced -->

**Input and output**

| Option | Default | What it does |
|---|---|---|
| `-i`, `--input` `PATH` | required | Image to process, or a folder with --batch. |
| `-o`, `--output` `PATH` | required | Where to write the result, or the output folder with --batch. The format follows the extension (FITS, XISF, TIFF, PNG, JPEG). |
| `--batch` | off | Process every image in the input folder into the output folder, keeping each file's name. |
| `--format` `EXT` |  | With --batch: output format (fits, xisf, tif, png, jpg). Default: each input's own format. One of: `fit`, `fits`, `fts`, `jpeg`, `jpg`, `png`, `tif`, `tiff`, `xisf`. |
| `--bit-depth` `DEPTH` |  | Output sample format: 8, 16, 32u or 32f. Default: 32f wherever the format holds it (FITS, XISF, TIFF); 8 for PNG and JPEG. One of: `8`, `16`, `32u`, `32f`. |
| `--row-order` `ORDER` | `source` | FITS row order: source (the input's own: a bottom-up FITS, such as Siril's, stays bottom-up), top-down or bottom-up. Other formats are always top-down. Default: source. The mask and extra outputs follow the output. One of: `source`, `top-down`, `bottom-up`. |
| `--overwrite` | off | Replace output files that already exist. |
| `--seed` `N` | `0` | Seed for the random search Background Neutralization and star-based White Balance use to find a background box, so runs repeat exactly. Default: 0. |
| `--preset` `JSON` |  | Preset as JSON, inline or a .json file: the same keys the app's shortcuts and presets use. Options given here override it. |

**Reporting**

| Option | Default | What it does |
|---|---|---|
| `--json` | off | Print a machine-readable result on stdout (implies --quiet). |
| `-q`, `--quiet` | off | Only report errors. |

<!-- cli-ref:process-common:end -->

### Tools

<!-- cli-ref:process-tools:start -->
<!-- generated by wiki_sync/sync.py from the CLI's own help; edits inside these markers are replaced -->

| Tool | Name | What it does | Also callable as |
|---|---|---|---|
| [`abe`](#abe-automatic-background-extraction) | Automatic Background Extraction | Fit and remove a smooth background gradient. | `automatic_background_extraction`, `background_extraction` |
| [`background_neutral`](#background_neutral-background-neutralization) | Background Neutralization | Make the sky background neutral grey. | `bn`, `background_neutralization`, `backgroundneutral` |
| [`banding_blaster`](#banding_blaster-banding-blaster) | Banding Blaster | Reduce row (horizontal) or column (vertical) banding. | `banding`, `banding_reduction` |
| [`clahe`](#clahe-clahe) | CLAHE | Contrast-limited adaptive histogram equalisation. |  |
| [`curves`](#curves-curves) | Curves | A tone curve from a built-in shape or your own points. | `curve` |
| [`halo_b_gon`](#halo_b_gon-halo-b-gon) | Halo-B-Gon | Reduce star halos. | `halobgon`, `halo_reduction`, `halo` |
| [`levels`](#levels-histogram-transform) | Histogram Transform | Black point, midtone and white point (Histogram Transform Pro). | `histogram_transform`, `histogram_transform_pro`, `htp`, `histogram` |
| [`morphology`](#morphology-morphological-operations) | Morphological Operations | Erosion, dilation, opening or closing with an elliptical kernel. | `morph`, `morphological` |
| [`pedestal`](#pedestal-remove-pedestal) | Remove Pedestal | Subtract each channel's floor so the darkest pixels sit at zero. | `remove_pedestal`, `pedestal_removal` |
| [`remove_green`](#remove_green-remove-green-scnr) | Remove Green (SCNR) | Limit one channel (green by default) to a neutral level set by the other two. | `scnr`, `removegreen` |
| [`rgb_align`](#rgb_align-rgb-align) | RGB Align | Register the red and blue channels onto green. | `rgbalign`, `channel_align` |
| [`satchroma`](#satchroma-saturation--chroma) | Saturation / Chroma | Hue-selective saturation (HSV) or chroma (Lab) adjustment. | `saturation`, `saturation_chroma`, `sat_chroma` |
| [`star_stretch`](#star_stretch-star-stretch) | Star Stretch | Strong non-linear stretch suited to star-only images. | `starstretch` |
| [`stat_stretch`](#stat_stretch-statistical-stretch) | Statistical Stretch | Stretch to a target background median, with optional highlight compression. | `statistical_stretch`, `statstretch`, `stretch` |
| [`texture_clarity`](#texture_clarity-texture--clarity) | Texture & Clarity | Texture (band-pass), unsharp mask and clarity (local contrast), weighted to the midtones; dehaze over the whole image. | `textureclarity`, `texture`, `clarity` |
| [`wavescale_dark_enhance`](#wavescale_dark_enhance-wavescale-dark-enhancer) | WaveScale Dark Enhancer | Bring out dark structure (dust lanes, dark nebulae) across wavelet scales. | `dark_enhance`, `wavescale_de`, `wavescalede`, `dse`, `wavescaledarkenhance` |
| [`wavescale_hdr`](#wavescale_hdr-wavescale-hdr) | WaveScale HDR | Compress bright structure across wavelet scales (HDR). | `hdr`, `wavescalehdr` |
| [`white_balance`](#white_balance-white-balance) | White Balance | Star-based (default), gray-world or manual white balance. | `wb`, `whitebalance`, `star_white_balance` |

#### abe: Automatic Background Extraction

Fit and remove a smooth background gradient.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--degree INT` | `2` | 0 to 6 | `degree` | Polynomial degree of the background model (0 = RBF surface only). |
| `--samples INT` | `120` | 20 to 100000 | `samples` | Background sample points. |
| `--downsample INT` | `4` | 1 to 64 | `downsample` | Fit at 1/N resolution. |
| `--patch INT` | `15` | 5 to 151 | `patch` | Sample patch size in pixels. |
| `--rbf true\|false` | `true` |  | `rbf` | Add an RBF surface for local structure. |
| `--rbf-smooth FLOAT` | `1.0` | at least 0 | `rbf_smooth` | RBF smoothing. |
| `--correction-mode VALUE` | `subtract` | `subtract`, `divide` | `correction_mode` | subtract for additive gradients (light pollution), divide for multiplicative ones (vignetting). |
| `--save-background true\|false` | `false` |  | `make_background_doc` | Also write the background model, as &lt;output name>_&lt;model name>.&lt;ext>. |
| `--points JSON` |  |  | `manual_points` | Sample at these [[x, y], ...] image pixels instead of choosing points automatically. |

The multi-scale gradient option (preset key "multiscale") can be given through --preset.

```
setiastrosuitepro process abe -i stack.fits -o abe.fits --degree 3 --samples 200
setiastrosuitepro process abe -i stack.fits -o abe.fits --correction-mode divide --save-background true
```

#### background_neutral: Background Neutralization

Make the sky background neutral grey.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--mode VALUE` | `auto` | `auto`, `rect` | `mode` | auto finds a dark background box itself; rect uses --rect. |
| `--rect JSON` |  |  | `rect_norm` | Background-only box for --mode rect: [x, y, width, height] as fractions 0..1 of the image. |

```
setiastrosuitepro process background_neutral -i stack.fits -o bn.fits
setiastrosuitepro process background_neutral -i stack.fits -o bn.fits --mode rect --rect "[0.05,0.05,0.1,0.1]"
```

#### banding_blaster: Banding Blaster

Reduce row (horizontal) or column (vertical) banding.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--direction VALUE` | `horizontal` | `horizontal`, `vertical` | `direction` | horizontal: row banding (Canon DSLRs); vertical: column banding. |
| `--amount FLOAT` | `1.0` | 0 to 4 | `amount` | Strength; 1 brings each row's median to the image median. |
| `--protect-highlights true\|false` | `true` |  | `protect_highlights` | Leave stars and bright cores out of the row medians. |
| `--sigma FLOAT` | `1.0` | 0.01 to 5 | `sigma` | With --protect-highlights: how far above the median a pixel is left out, in robust sigmas. Lower leaves out more. |

```
setiastrosuitepro process banding_blaster -i stack.fits -o out.fits
setiastrosuitepro process banding_blaster -i stack.fits -o out.fits --direction vertical --amount 0.8 --sigma 0.5
```

#### clahe: CLAHE

Contrast-limited adaptive histogram equalisation.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--clip-limit FLOAT` | `2.0` | 0.1 to 20 | `clip_limit` | Contrast limit. |
| `--tile-px INT` | `128` | 8 to 4096 | `tile_px` | Tile size in pixels (the dialog's setting); overrides --tile. |
| `--tile INT` |  | 2 to 128 | `tile` | Older presets' tiles across the short side; used only when --tile-px is not given. |
| `--blend FLOAT` | `1.0` | 0 to 1 | `blend` | Mix with the original (1 = full effect). |
| `--precision VALUE` | `16` | `16`, `8` | `precision` | Working precision in bits: 16 or 8. |

```
setiastrosuitepro process clahe -i in.tif -o out.tif --clip-limit 2.5 --tile-px 128
setiastrosuitepro process clahe -i in.tif -o out.tif --clip-limit 1.5 --blend 0.5
```

#### curves: Curves

A tone curve from a built-in shape or your own points.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--mode TEXT` | `k` |  | `mode` | Channel the curve acts on: k (every channel), r, g, b, lab-l, lab-a, lab-b, chroma or saturation. A mono image has only k and lab-l (through L* lightness); any other mode acts as k there. |
| `--shape TEXT` | `linear` |  | `shape` | Built-in curve: linear, s_mild, s_med, s_strong, lift_shadows, crush_shadows, fade_blacks, rolloff_highlights, flatten. |
| `--amount FLOAT` | `1.0` | 0 to 1 | `amount` | Strength of --shape (1 = the full shape). |
| `--points JSON` |  |  | `points_norm` | Your own curve instead of --shape: [[x, y], ...] in 0..1. (0, 0) and (1, 1) are added if missing, unless the first point is on y = 0 (a moved black point) or the last on y = 1 (a moved white point), as the editor draws it. |

A multi-channel curve saved by the Curves tool (its preset has "kind": "curves_multi") can be given whole with --preset; --mode/--shape/--points are then ignored.

```
setiastrosuitepro process curves -i in.tif -o out.tif --shape s_med --amount 0.6
setiastrosuitepro process curves -i in.tif -o out.tif --mode saturation --points "[[0,0],[0.5,0.6],[1,1]]"
```

#### halo_b_gon: Halo-B-Gon

Reduce star halos.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--reduction INT` | `0` | 0 to 3 | `reduction` | Strength: 0 extra low, 1 low, 2 medium, 3 high. |
| `--linear true\|false` | `false` |  | `linear` | The image is linear (not yet stretched). |

```
setiastrosuitepro process halo_b_gon -i in.tif -o out.tif --reduction 1
```

#### levels: Histogram Transform

Black point, midtone and white point (Histogram Transform Pro).

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--black FLOAT` | `0.0` | 0 to 1 | `black` | Shadows clipping point. |
| `--mid FLOAT` | `0.5` | 0.0001 to 0.9999 | `mid` | Midtones balance, applied after the black/white rescale. Below 0.5 brightens, above darkens. |
| `--white FLOAT` | `1.0` | 0 to 1 | `white` | Highlights clipping point. |
| `--channel VALUE` | `K` | `K`, `L`, `R`, `G`, `B` | `channel` | K = every channel (the dialog's default for colour), L = luminance (keeps colour ratios), or one of R, G, B. Ignored for mono. |

```
setiastrosuitepro process levels -i in.tif -o out.tif --black 0.02 --mid 0.4 --white 0.98
setiastrosuitepro process levels -i in.tif -o out.tif --mid 0.45 --channel K
```

#### morphology: Morphological Operations

Erosion, dilation, opening or closing with an elliptical kernel.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--operation VALUE` | `erosion` | `erosion`, `dilation`, `opening`, `closing` | `operation` | erosion, dilation, opening or closing. |
| `--kernel INT` | `3` | 1 to 31 | `kernel` | Kernel diameter in pixels (even sizes round up). |
| `--iterations INT` | `1` | 1 to 10 | `iterations` | Times the operation is repeated. |

```
setiastrosuitepro process morphology -i stars.tif -o smaller.tif --operation erosion --kernel 3
```

#### pedestal: Remove Pedestal

Subtract each channel's floor so the darkest pixels sit at zero.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--mode VALUE` | `min` | `min`, `percentile`, `first_nonzero`, `fixed` | `mode` | What to subtract: min (the minimum), percentile (a low percentile, ignoring outliers), first_nonzero (the smallest value above zero) or fixed (the amount given with --value). |
| `--percentile FLOAT` | `0.1` | 0 to 50 | `percentile` | For --mode percentile: 0.1 means the 0.1th percentile. |
| `--value FLOAT` | `0.0` | 0 to 65535 | `value` | For --mode fixed: the amount to subtract from every channel, in 16-bit ADU (value / 65535 on the 0-1 scale). The Stacking Suite's Pedestal uses the same units. |
| `--per-channel true\|false` | `true` |  | `per_channel` | Each channel its own value (true) or one value for all (false). |

```
setiastrosuitepro process pedestal -i stack.fits -o out.fits
setiastrosuitepro process pedestal -i stack.fits -o out.fits --mode percentile --percentile 0.1
```

#### remove_green: Remove Green (SCNR)

Limit one channel (green by default) to a neutral level set by the other two.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--amount FLOAT` | `1.0` | 0 to 1 | `amount` | How much of the excess to remove. |
| `--mode VALUE` | `avg` | `avg`, `max`, `min` | `mode` | The neutral level: avg (mean of the other two), max (the larger) or min (the smaller). |
| `--preserve-lightness true\|false` | `true` |  | `preserve_lightness` | Rescale so luminance is unchanged. |
| `--channel VALUE` | `G` | `R`, `G`, `B`, `C`, `M`, `Y` | `channel` | Channel to limit: R, G, B, or C, M, Y. |

```
setiastrosuitepro process remove_green -i in.fits -o out.fits
setiastrosuitepro process remove_green -i in.fits -o out.fits --mode max --amount 0.8
```

#### rgb_align: RGB Align

Register the red and blue channels onto green.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--model VALUE` | `edge` | `edge`, `homography`, `affine`, `poly3`, `poly4`, `planet-centroid` | `model` | edge (star matching, homography), homography, affine, poly3, poly4, or planet-centroid (translation only, for planetary discs). |
| `--sep-sigma FLOAT` | `3.0` | 0.5 to 50 | `sep_sigma` | Lowest SEP sigma for --model edge. Detection steps down 100, 50, 20, 10, 5, 3 and stops at 500 green stars or 100 edge matches. |

```
setiastrosuitepro process rgb_align -i stack.fits -o aligned.fits
setiastrosuitepro process rgb_align -i jupiter.tif -o aligned.tif --model planet-centroid
```

#### satchroma: Saturation / Chroma

Hue-selective saturation (HSV) or chroma (Lab) adjustment.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--mode TEXT` | `saturation` |  | `mode` | saturation (HSV) or chroma (Lab). |
| `--strength FLOAT` | `1.0` | 0 to 3 | `strength` | Scales the whole curve (1 = as given). |
| `--points JSON` | `flat` |  | `points` | Hue curve [[hue, multiplier], ...]: hue 0..1 (0 red, 1/6 yellow, 1/3 green, 1/2 cyan, 2/3 blue, 5/6 magenta, 1 red), multiplier 0..3 (1 = unchanged). Default: flat at 1. |

Mono images are refused: there is no colour to adjust.

```
setiastrosuitepro process satchroma -i in.tif -o out.tif --strength 1.3
setiastrosuitepro process satchroma -i in.tif -o out.tif --points "[[0,1.4],[0.33,1],[0.66,1.4],[1,1.4]]"
```

#### star_stretch: Star Stretch

Strong non-linear stretch suited to star-only images.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--stretch-factor FLOAT` | `5.0` | 0 to 8 | `stretch_factor` | Stretch strength (0 = none). |
| `--color-boost FLOAT` | `1.0` | 0 to 2 | `color_boost` | Colour saturation (1 = unchanged). |
| `--scnr-green true\|false` | `false` |  | `scnr_green` | Remove a green cast (green limited to the mean of red and blue). |

```
setiastrosuitepro process star_stretch -i stars.tif -o stars_stretched.tif --stretch-factor 4 --scnr-green true
```

#### stat_stretch: Statistical Stretch

Stretch to a target background median, with optional highlight compression.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--target-median FLOAT` | `0.25` | 0.001 to 0.99 | `target_median` | Background median after the stretch. |
| `--linked true\|false` | `false` |  | `linked` | Colour: stretch the channels together (true) or each on its own (false). |
| `--normalize true\|false` | `false` |  | `normalize` | Scale the result so its maximum is 1. |
| `--blackpoint-sigma FLOAT` | `5.0` | 0.5 to 10 | `blackpoint_sigma` | Black point at the median minus this many noise sigmas. |
| `--no-black-clip true\|false` | `false` |  | `no_black_clip` | Use the image minimum as the black point, clipping nothing. |
| `--hdr-compress true\|false` | `false` |  | `hdr_compress` | Compress the highlights. |
| `--hdr-amount FLOAT` | `0.15` | 0 to 1 | `hdr_amount` | Highlight compression strength. |
| `--hdr-knee FLOAT` | `target_median + 0.10` | 0.1 to 0.95 | `hdr_knee` | Level where highlight compression starts (the dialog's knee follows the target the same way). |
| `--luma-only true\|false` | `false` |  | `luma_only` | Colour: stretch luminance only, keeping colour ratios. |
| `--luma-mode TEXT` | `rec709` |  | `luma_mode` | Luminance weights for --luma-only: rec709, rec601, rec2020, equal, max, median, snr, or a sensor profile (an unknown name uses rec709). |
| `--luma-blend FLOAT` | `0.6` | 0 to 1 | `luma_blend` | With --luma-only: 0 = linked stretch, 1 = pure luminance. |
| `--apply-curves true\|false` | `false` |  | `apply_curves` | Add a curves boost after the stretch. |
| `--curves-boost FLOAT` | `0.2` | 0 to 1 | `curves_boost` | Curves boost strength. |

```
setiastrosuitepro process stat_stretch -i stack.fits -o stretched.fits --target-median 0.2
setiastrosuitepro process stat_stretch -i stack.fits -o stretched.tif --linked true --hdr-compress true --hdr-amount 0.3
```

#### texture_clarity: Texture & Clarity

Texture (band-pass), unsharp mask and clarity (local contrast), weighted to the midtones; dehaze over the whole image.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--texture FLOAT` | `0.0` | -1 to 1 | `t_amt` | Texture amount (negative softens). |
| `--texture-radius FLOAT` | `1.0` | 0.1 to 10 | `t_rad` | Texture radius. |
| `--unsharp FLOAT` | `0.0` | 0 to 2 | `u_amt` | Unsharp mask amount. |
| `--unsharp-radius FLOAT` | `2.0` | 0.1 to 10 | `u_rad` | Unsharp mask radius. |
| `--unsharp-threshold FLOAT` | `0.0` | 0 to 0.1 | `u_thr` | Unsharp mask threshold. |
| `--clarity FLOAT` | `0.0` | -1 to 1 | `c_amt` | Clarity amount (negative softens). |
| `--clarity-radius FLOAT` | `3.0` | 0.1 to 10 | `c_rad` | Clarity radius. |
| `--midtone-mask FLOAT` | `1.0` | 0 to 1 | `mask_str` | Midtone weighting: 1 = midtones only, 0 = everywhere. |
| `--dehaze FLOAT` | `0.0` | 0 to 1 | `dh_amt` | Dehaze amount: darkens the haze veil over the whole image and deepens colour, without clipping. |

```
setiastrosuitepro process texture_clarity -i in.tif -o out.tif --texture 0.3 --clarity 0.25
setiastrosuitepro process texture_clarity -i in.tif -o out.tif --unsharp 0.8 --unsharp-radius 1.5 --midtone-mask 0
```

#### wavescale_dark_enhance: WaveScale Dark Enhancer

Bring out dark structure (dust lanes, dark nebulae) across wavelet scales.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--n-scales INT` | `6` | 2 to 10 | `n_scales` | Number of wavelet scales. |
| `--boost-factor FLOAT` | `5.0` | 0.1 to 10 | `boost_factor` | Dark-structure boost. |
| `--mask-gamma FLOAT` | `1.0` | 0.1 to 10 | `mask_gamma` | Gamma on the darkness mask. |
| `--iterations INT` | `2` | 1 to 10 | `iterations` | Enhancement passes. |
| `--amount FLOAT` | `1.0` | 0 to 1 | `amount` | Mix with the original (1 = full effect). |

Also takes `--save-mask [PATH]`, which writes the darkness mask the enhancement used (the app's mask window; with several iterations, the last pass's) from the same run.

```
setiastrosuitepro process wavescale_dark_enhance -i in.tif -o out.tif --boost-factor 4 --iterations 2
setiastrosuitepro process wavescale_dark_enhance -i in.fits -o out.fits --save-mask dark_mask.tif
```

#### wavescale_hdr: WaveScale HDR

Compress bright structure across wavelet scales (HDR).

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--n-scales INT` | `5` | 2 to 10 | `n_scales` | Number of wavelet scales. |
| `--compression-factor FLOAT` | `1.5` | 0.1 to 5 | `compression_factor` | Coarse-scale compression. |
| `--mask-gamma FLOAT` | `5.0` | 0.1 to 10 | `mask_gamma` | Gamma on the luminance mask; higher confines the effect to the brightest areas. |
| `--amount FLOAT` | `1.0` | 0 to 1 | `amount` | Mix with the original (1 = full effect). |

Also takes `--save-mask [PATH]`, which writes the luminance mask the HDR blend used (the app's HDR Mask window) from the same run.

```
setiastrosuitepro process wavescale_hdr -i in.tif -o out.tif --n-scales 6 --compression-factor 2
setiastrosuitepro process wavescale_hdr -i in.tif -o out.tif --save-mask --json      (mask: out_mask.tif)
```

#### white_balance: White Balance

Star-based (default), gray-world or manual white balance.

| Option | Default | Range | Preset key | What it does |
|---|---|---|---|---|
| `--mode VALUE` | `star` | `star`, `auto`, `manual` | `mode` | star: make the median star neutral (the background is neutralised too); auto: gray world; manual: --r-gain/--g-gain/--b-gain. |
| `--auto-sigma true\|false` | `true` |  | `auto_sigma` | Star mode: choose the detection threshold automatically. |
| `--threshold FLOAT` | `50.0` | at least 0.5 | `threshold` | Star mode: detection threshold in sigmas, used when --auto-sigma is false. |
| `--auto-sigma-min-stars INT` | `1200` | at least 1 | `auto_sigma_min_stars` | Star mode: stars the automatic threshold aims for. |
| `--use-color-matrix true\|false` | `false` |  | `use_color_matrix` | Star mode: also fit a 3x3 colour matrix to the stars. |
| `--matrix-strength FLOAT` | `0.7` | 0 to 1 | `matrix_strength` | How much of the colour matrix to apply. |
| `--r-gain FLOAT` | `1.0` | at least 0 | `r_gain` | Manual mode: red gain. |
| `--g-gain FLOAT` | `1.0` | at least 0 | `g_gain` | Manual mode: green gain. |
| `--b-gain FLOAT` | `1.0` | at least 0 | `b_gain` | Manual mode: blue gain. |

If star detection fails, the tool falls back to gray world and the run reports a warning.

```
setiastrosuitepro process white_balance -i stack.fits -o wb.fits
setiastrosuitepro process white_balance -i stack.fits -o wb.fits --mode manual --r-gain 0.95 --b-gain 1.08
```

<!-- cli-ref:process-tools:end -->

## Running a script in the open SASpro: `--run-script`

```
setiastrosuitepro --run-script C:\scripts\my_script.py
```

This runs the script in the SASpro that is already open, on the image you are looking at, exactly as the **Scripts** menu would. It calls the script's `run(ctx)` (or `main(ctx)`) on the GUI thread, so the script may open dialogs. The file is read from disk each time, so you can edit it and run it again straight away. [Scripting](https://github.com/setiastro/setiastrosuitepro/wiki/Scripting) explains how to write one.

The command waits until the script is done, meaning `run(ctx)` has returned and any window it opened is closed. Meanwhile, `print()` and `ctx.log()` output comes back on stdout a line at a time, and errors come back on stderr, with the full traceback for an exception. Output is UTF-8.

| Exit code | Meaning |
|---|---|
| 0 | The script finished. |
| 1 | The script failed: an exception, or `sys.exit()` with a non-zero code. |
| 2 | Usage: no such file, not a `.py` file, or no `run(ctx)` or `main(ctx)` in it. |
| 3 | SASpro is not open. |
| 4 | SASpro is still running another script from this command. |
| 5 | The SASpro that is open is older than 2.0. |

## Diagnostics report: `report`

```
setiastrosuitepro report                    # print it
setiastrosuitepro report --save             # also save it in SASpro's support/reports folder
setiastrosuitepro report --output report.md # save it where you say
```

The report lists versions, paths, the GPU and the libraries SASpro found. Attach it to a bug report.

## Batch examples

Cosmic Clarity works on one image per run, so loop over a folder. `solve` and `process` loop by themselves with `--batch`.

**PowerShell**

```powershell
$saspro = "C:\Program Files\SetiAstroSuitePro\setiastrosuitepro.exe"

# Denoise every TIFF in this folder
Get-ChildItem *.tif | ForEach-Object {
    $out = Join-Path $_.DirectoryName ($_.BaseName + "_dn.tif")
    & $saspro cc denoise -i $_.FullName -o $out --denoise-luma 0.6
    if ($LASTEXITCODE -ne 0) { Write-Warning "failed: $($_.Name)" }
}

# Remove satellite trails from every sub, in subfolders too
Get-ChildItem -Recurse *.fits | ForEach-Object {
    $out = Join-Path $_.DirectoryName ($_.BaseName + "_clean.fits")
    & $saspro cc satellite -i $_.FullName -o $out --sensitivity 0.1
}

# Plate-solve a folder and keep the log
& $saspro solve -i .\lights -o .\solved --batch *> solve.log
```

**macOS and Linux (bash or zsh)**

```bash
# Denoise every TIFF in this folder
for f in *.tif; do
  setiastrosuitepro cc denoise -i "$f" -o "${f%.*}_dn.tif" --denoise-luma 0.6 \
    || echo "failed: $f"
done

# Remove satellite trails from every sub, in subfolders too
find . -name "*.fits" -print0 | while IFS= read -r -d '' f; do
  setiastrosuitepro cc satellite -i "$f" -o "${f%.*}_clean.fits" --sensitivity 0.1
done

# Gradient removal on a folder, then a pipeline on the results
setiastrosuitepro process abe -i ./stacks -o ./abe --batch --degree 3
setiastrosuitepro process pipeline -i ./abe -o ./finished --batch --steps steps.json > process.log 2>&1
```

## File formats

`process` reads and writes FITS (`.fits`, `.fit`, `.fts`), XISF, TIFF, PNG and JPEG. Cosmic Clarity reads and writes the same formats. In every command the output format follows the extension of the output file.
