# Functions Menu

Below is a quick-reference for every item under **Functions**—what it does, typical use, and notable behaviors. Items marked “dialog” open a tool window; others run immediately.

---

## Inspection & Prep

* **Histogram…** *(dialog)*
  View histogram and basic stats for the **active image**. Use to gauge clipping, balance, and stretch progress.

* **Crop…** *(dialog)*
  Interactive **crop/rotate** with on-canvas handles. Confirms to apply to the active document.

* **Remove Pedestal**
  Subtracts the **per-channel minimum** to remove black-level offsets.

  * Shortcut: **Ctrl+P**
  * Tooltip behavior: Click = apply to active view; **Alt+Drag** the action onto a view = headless apply.

---

## Tone & Stretch

* **Statistical Stretch…** *(dialog)*
  Auto stretch driven by **median / standard deviation**; good first reveal from linear.

* **Star Stretch…** *(dialog)*
  **Arcsinh**-based stretch tuned for star preservation; options for **SCNR** (green removal) and **color boost**.

* **Curves Editor…** *(dialog)*
  Curves for brightness/channels; interactive control over contrast and color balance.

* **Hyperbolic Stretch…** *(dialog)*
  Generalized hyperbolic stretch (α/β/γ, **LP/HP**, **pivot**) for precise control from linear to non-linear.

---

## Background & Color

* **ABE… (Automatic Background Extraction)** *(dialog)*
  Builds a background model from samples; removes gradients.

* **Remove Gradient (GraXpert)…** *(dialog/integration)*
  Calls **GraXpert** on the active image to perform background extraction.

* **Background Neutralization…** *(dialog)*
  Neutralize color cast in the background using a sampled region.

* **White Balance…** *(dialog)*
  Star-based, manual, or auto white balance options.

* **Spectral Flux Color Calibration (SFCC)…** *(dialog)*
  Photometry-informed calibration (Pickles library + filters + sensor QE).

* **Remove Green…** *(dialog)*
  **SCNR-style** green suppression to tame chroma casts.

---

## Matching & Convolution

* **Linear Fit…** *(dialog)*
  Matches levels between images (choose reference/target).

  * Shortcut: **Ctrl+L**

* **Convolution / Deconvolution…** *(dialog)*
  Blur/sharpen with PSF controls (radius, aspect, rotation, strength); includes deconvolution modes.

---

## Channels & Luminance

* **Extract Luminance**
  Creates a **new mono document** from **Rec.709** luminance of the active RGB image.

* **Recombine Luminance…** *(dialog)*
  Replace the active image’s luminance from another view (L-RGB workflow).

* **RGB Extract**
  Splits RGB into **three mono documents** (R, G, B).

* **RGB Combination…** *(dialog)*
  Combine three mono images into an **RGB** result.

---

## Detail, Structure & Local Contrast

* **WaveScale HDR…** *(dialog)*
  Wave-scale HDR with **luminance-masked starlet**; compress highlights while protecting stars.

* **WaveScale Dark Enhancer…** *(dialog)*
  Enhances faint/dark structures using **wavelet-guided masking**.

* **CLAHE…** *(dialog)*
  **Contrast Limited Adaptive Histogram Equalization** for local contrast boosts without over-amplifying noise.

* **Morphological Operations…** *(dialog)*
  **Erode / Dilate / Open / Close** with tunable kernels—useful for star profile tweaks and structural cleanup.

---

## Stars

* **Remove Stars…** *(dialog/integration)*
  Run star-removal on the active image (produces a **starless** result and/or stars-only layer depending on tool).

* **Add Stars…** *(dialog)*
  Blend a **starless** view with a **stars-only** view to reunite stars with tuned opacity/color.

* **Halo-B-Gon…** *(dialog)*
  Targeted **star-halo reduction** to clean color fringes/halos.

---

## Cosmetic, Math & Retouch

* **Blemish Blaster…** *(dialog)*
  Interactive retouching on the active view (heal/clone-style cleanup for artifacts).

* **Pixel Math…** *(dialog)*
  Evaluate expressions referencing **open view names** (flexible per-pixel math & compositing).

* **Signature / Insert…** *(dialog)*
  Add **signatures/overlays** (watermarks, labels) and **bake** them into the active image.

---

### General Notes

* All tools act on the **active document/view** unless the dialog offers multi-view selection.
* Items labeled “dialog” open a configuration window; **Apply/OK** will record a history step (**Undo/Redo** supported).
* Several actions (e.g., pedestal) support **headless drag-and-drop** from the shortcuts canvas onto a specific view to apply directly.
