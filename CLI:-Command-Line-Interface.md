---

# Seti Astro Suite Pro — Command Line Interface (CLI)

Seti Astro Suite Pro includes a full **command-line interface (CLI)** for running Cosmic Clarity tools without launching the GUI.

This is ideal for:

* Batch processing
* Automation
* Headless workflows

---

## Available CLI Entry Points

There are **two ways** users may be running Seti Astro Suite Pro:

1. **Installed Python package** (via `pip` / Poetry)
2. **Frozen application** (PyInstaller build: `.exe`, `.app`, Linux binary)

The commands available depend on which one they’re using.

---

### If installed via `pip` / Poetry (Python package install)

When installed via `pip` or Poetry, the following commands are available:

#### Main Application

```bash
setiastrosuitepro
```

* Launches the GUI by default
* Can also dispatch to CLI tools

#### Cosmic Clarity CLI

```bash
cosmicclarity
```

* Direct access to Cosmic Clarity processing
* Recommended for scripting and automation

#### Utility Commands

```bash
saspro-export-requirements
saspro-write-build-info
saspro-prime-matplotlib-cache
```

---

### If running the Frozen Application (Windows / macOS / Linux)

In a frozen build, you typically **do not** have the `cosmicclarity` command available system-wide.
Instead, you run the CLI via the application executable and the **dispatcher**:

#### Windows (PyInstaller `.exe`)

From a Command Prompt or PowerShell **in the folder containing the EXE**:

```powershell
.\setiastrosuitepro.exe cc --help
```

Or, if it’s installed somewhere like `C:\Program Files\...`:

```powershell
"C:\Program Files\SetiAstroSuitePro\setiastrosuitepro.exe" cc --help
```

#### macOS (`.app` bundle)

The executable lives inside the app bundle:

```bash
/Applications/Seti\ Astro\ Suite\ Pro.app/Contents/MacOS/setiastrosuitepro cc --help
```

Tip: you can make a convenience alias:

```bash
alias setiastrosuitepro="/Applications/Seti Astro Suite Pro.app/Contents/MacOS/setiastrosuitepro"
setiastrosuitepro cc --help
```

#### Linux (binary)

If the binary is in your current directory:

```bash
./setiastrosuitepro cc --help
```

Or if it’s installed on your PATH:

```bash
setiastrosuitepro cc --help
```

✅ **Summary:** Frozen builds use:

```bash
setiastrosuitepro cc <command> [options]
```

---

## Running Cosmic Clarity from the CLI

Cosmic Clarity supports **five processing modes**:

* `sharpen` – Sharpen only
* `denoise` – Denoise only
* `both` – Sharpen followed by denoise
* `superres` – AI super-resolution
* `satellite` – Satellite trail removal

---

## How to Invoke Cosmic Clarity

### Method 1 (Recommended): `cosmicclarity` (Python installs only)

```bash
cosmicclarity --help
```

```bash
cosmicclarity sharpen --help
cosmicclarity denoise --help
cosmicclarity both --help
cosmicclarity superres --help
cosmicclarity satellite --help
```

---

### Method 2: via Seti Astro Suite Pro dispatcher (works for Python installs AND frozen apps)

```bash
setiastrosuitepro cc --help
```

This behaves the same as `cosmicclarity`.

Examples:

```bash
setiastrosuitepro cc sharpen --help
setiastrosuitepro cc denoise --help
setiastrosuitepro cc both --help
setiastrosuitepro cc superres --help
setiastrosuitepro cc satellite --help
```

---

### Method 3: Python module (development / venv)

```bash
python -m setiastro.saspro cc --help
```

---

## Common Options (All Commands)

Every Cosmic Clarity command supports:

* `-i`, `--input` – Input image path (required)
* `-o`, `--output` – Output image path (required)
* `--gpu` / `--no-gpu` – Enable or disable GPU acceleration

---

## Sharpen

```bash
cosmicclarity sharpen \
  -i input.tif \
  -o output.tif \
  --gpu \
  --sharpening-mode "Both" \
  --stellar-amount 0.5 \
  --nonstellar-amount 0.5 \
  --nonstellar-psf 3.0 \
  --auto-psf
```

Sharpen options:

* `--sharpening-mode`

  * `Both`
  * `Stellar Only`
  * `Non-Stellar Only`
* `--stellar-amount` (0–1)
* `--nonstellar-amount` (0–1)
* `--nonstellar-psf`
* `--auto-psf` / `--no-auto-psf`
* `--sharpen-channels-separately`

---

## Denoise

```bash
cosmicclarity denoise \
  -i input.tif \
  -o output.tif \
  --gpu \
  --denoise-luma 0.5 \
  --denoise-color 0.5 \
  --denoise-mode full
```

Denoise options:

* `--denoise-luma`
* `--denoise-color`
* `--denoise-mode`

  * `full`
  * `luminance`
* `--separate-channels`

---

## Sharpen + Denoise (Both)

```bash
cosmicclarity both \
  -i input.tif \
  -o output.tif \
  --gpu \
  --sharpening-mode "Both" \
  --stellar-amount 0.5 \
  --nonstellar-amount 0.5 \
  --nonstellar-psf 3.0 \
  --auto-psf \
  --denoise-luma 0.5 \
  --denoise-color 0.5 \
  --denoise-mode full
```

---

## Super Resolution

```bash
cosmicclarity superres \
  -i input.tif \
  -o output.tif \
  --scale 2
```

Options:

* `--scale` (2, 3, or 4)

---

## Satellite Trail Removal

```bash
cosmicclarity satellite \
  -i input.tif \
  -o output.tif \
  --mode full \
  --clip-trail \
  --sensitivity 0.10
```

Options:

* `--mode` (`full` or `luminance`)
* `--clip-trail` / `--no-clip-trail`
* `--sensitivity`

---

## Supported Input / Output Formats

* TIFF (`.tif`, `.tiff`)
* FITS (`.fits`)
* PNG / JPEG (8-bit output)
* XISF

The output format is inferred automatically from the output filename extension.

---

## Notes

* GPU acceleration is used automatically when available
* Progress is printed as `PROGRESS: 0–100%`
* Mono images remain mono after processing
* Headers and WCS metadata are preserved when possible

---
