---

# Seti Astro Suite Pro — Command Line Interface (CLI)

Seti Astro Suite Pro includes a full **command-line interface (CLI)** for running Cosmic Clarity tools without launching the GUI.

This is ideal for:

* Batch processing
* Automation
* Headless workflows

---

## Available CLI Entry Points

When installed via `pip` or Poetry, the following commands are available.

### Main Application

```
setiastrosuitepro
```

* Launches the GUI by default
* Can also dispatch to CLI tools

### Cosmic Clarity CLI

```
cosmicclarity
```

* Direct access to Cosmic Clarity processing
* Recommended for scripting and automation

### Utility Commands

```
saspro-export-requirements
saspro-write-build-info
saspro-prime-matplotlib-cache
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

### Method 1 (Recommended): `cosmicclarity`

```
cosmicclarity --help
```

```
cosmicclarity sharpen --help
cosmicclarity denoise --help
cosmicclarity both --help
cosmicclarity superres --help
cosmicclarity satellite --help
```

---

### Method 2: via Seti Astro Suite Pro dispatcher

```
setiastrosuitepro cc --help
```

This behaves exactly the same as `cosmicclarity`.

---

### Method 3: Python module (development / venv)

```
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

```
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

```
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

```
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

```
cosmicclarity superres \
  -i input.tif \
  -o output.tif \
  --scale 2
```

Options:

* `--scale` (2, 3, or 4)

---

## Satellite Trail Removal

```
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


