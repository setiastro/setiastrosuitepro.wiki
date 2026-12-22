# Welcome to Seti Astro!

Seti Astro Suite Pro represents countless hours of coding, testing, and community feedback, and I'm excited to finally share it in a form that is both more powerful and easier to use than ever before. Whether you're enhancing faint nebulae, chasing exoplanet transits, or just stretching your latest image from a night under the stars, SASpro provides a comprehensive, ever-growing toolkit to bring your astrophotography to life.

The official page for it is [https://www.setiastro.com/seti-astro-suite-pro](https://www.setiastro.com/seti-astro-suite-pro).

## ⚡ Performance & Storage Recommendation (Important)

Seti Astro Suite Pro operates **best and most reliably when all image data and working folders are located on your fastest local drive** — on most systems, this is the **C: drive** (or your primary NVMe/SSD).

**Strongly recommended:**
- Place **all image files** on your fastest internal drive  
- Place **any working folders** (for example: stacking folders, temporary processing directories, caches, or output folders) on the same fast internal drive

**Strongly discouraged:**
- External USB drives  
- Network drives  
- Slower HDDs used as active working directories  

Many SASpro operations (stacking, alignment, rejection, previews, GPU-assisted processing, and large temporary file usage) are **I/O intensive**. External or slow drives can significantly reduce performance, cause stalls, or lead to unexpected behavior.

For best results:
> **Images in → work happens → results out — all on the fastest local drive.**

# About this Wiki

The Seti Astro Pro Wiki is a collection of introductory, intermediate, and in-depth material designed to support both novices and experienced users alike. We strive to present information in a clear, simple, and accessible way to make it easy for you to understand and use.

While our wiki aims to be user-friendly, some sections may involve details or techniques that could seem a bit complex. We acknowledge that certain aspects of astrophotography in general might be challenging due to their technical nature.

Whether you're just starting out or diving into more advanced topics, you'll find helpful resources throughout the wiki. Our goal is to provide you with the information you need to confidently create the best astrophotography images you can using Seti Astro Suite Pro.

We're constantly improving our content and welcome your contributions to the wiki to help enhance the experience for everyone.

<!-- tool-docs-index:start -->

## Tool documentation

Every tool's help page, grouped the way the menus are. The same pages open inside SASpro from the document button in each tool's window, or from **Help > Documentation** (F1).

### Functions

- **Gradient & Background:** [ABE](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-ABE) · [Survey Reference Gradient Correction (SRGC)](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Survey-Reference-Gradient-Correction-%28SRGC%29) · [GraXpert](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-GraXpert) · [Remove Pedestal](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Remove-Pedestal)
- **Color Calibration:** [Background Neutralization](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Background-Neutralization) · [White Balance](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-White-Balance) · [Spectral Flux Color Calibration (SFCC)](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Spectral-Flux-Color-Calibration-%28SFCC%29) · [SSSC (Spectrophotometric Standard Star Calibration)](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-SSSC-%28Spectrophotometric-Standard-Star-Calibration%29) · [Filter & Sensor Curve Manager](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Filter-&-Sensor-Curve-Manager) · [Linear Fit](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Linear-Fit)
- **Color & Saturation:** [Remove Green (SCNR)](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Remove-Green-%28SCNR%29) · [Saturation & Chroma](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Saturation-&-Chroma)
- **Stretching & Tone:** [Statistical Stretch](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Statistical-Stretch) · [Star Stretch](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Star-Stretch) · [Hyperbolic Stretch](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Hyperbolic-Stretch) · [Curves Editor](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Curves-Editor) · [Levels (Histogram Transform)](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Levels-%28Histogram-Transform%29) · [Histogram Viewer](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Histogram-Viewer)
- **Detail & Contrast:** [Convolution & Deconvolution](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Convolution-&-Deconvolution) · [Texture and Clarity](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Texture-and-Clarity) · [WaveScale HDR](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-WaveScale-HDR) · [WaveScale Dark Enhancer](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-WaveScale-Dark-Enhancer) · [CLAHE](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-CLAHE) · [Morphological Operations](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Morphological-Operations)
- **Stars:** [Remove Stars](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Remove-Stars) · [Add Stars](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Add-Stars) · [Halo-B-Gon](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Halo-B-Gon) · [Diffraction Spikes](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Diffraction-Spikes)
- **Channels & Luminance:** [Recombine Luminance](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Recombine-Luminance) · [RGB Combination](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-RGB-Combination) · [Narrowband Channel Extractor (NBExtract)](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Narrowband-Channel-Extractor-%28NBExtract%29)
- **Repair & Retouch:** [Blemish Blaster](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Blemish-Blaster) · [Banding Blaster](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Banding-Blaster) · [Clone Stamp](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Clone-Stamp) · [Cosmetic Correction](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Cosmetic-Correction) · [Crop Tool](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Crop-Tool)
- **Creative & Overlays:** [FX Module](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-FX-Module) · [Signature & Insert](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Signature-&-Insert) · [Pixel Math](https://github.com/setiastro/setiastrosuitepro/wiki/Function:-Pixel-Math)

### Smart Tools

- [R.A.'s Aberration Correction (AI)](https://github.com/setiastro/setiastrosuitepro/wiki/Smart-Tools:-R.A.%27s-Aberration-Correction-%28AI%29)
- [Cosmic Clarity](https://github.com/setiastro/setiastrosuitepro/wiki/Smart-Tools:-Cosmic-Clarity)
- [Cosmic Clarity Satellite Removal](https://github.com/setiastro/setiastrosuitepro/wiki/Smart-Tools:-Cosmic-Clarity-Satellite-Removal)

### Tools

- **Narrowband:** [Narrowband Integration](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Narrowband-Integration) · [Narrowband Normalization](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Narrowband-Normalization) · [NB to RGB Stars](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-NB-to-RGB-Stars) · [Perfect Palette Picker](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Perfect-Palette-Picker) · [Continuum Subtract Utility](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Continuum-Subtract-Utility)
- **Selective Correction:** [Selective Color Correction](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Selective-Color-Correction) · [Selective Luminance Correction](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Selective-Luminance-Correction)
- **Decomposition:** [Frequency Separation](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Frequency-Separation) · [Multiscale Decomposition](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Multiscale-Decomposition)
- **Compositing:** [Image Combine](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Image-Combine) · [HDR Composition](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-HDR-Composition)
- **Visualization:** [3D Projection](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-3D-Projection) · [Nebula Flythrough](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Nebula-Flythrough)
- **Bundles:** [View Bundles](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-View-Bundles) · [Function Bundles](https://github.com/setiastro/setiastrosuitepro/wiki/Tools:-Function-Bundles)

### Geometry

- [Debayer](https://github.com/setiastro/setiastrosuitepro/wiki/Geometry:-Debayer)

### Stacking

- **Stacking:** [Stacking Suite](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stacking-Suite) · [Stacking Suite from the Command Line](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stacking-Suite-from-the-Command-Line) · [Quick Stack](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Quick-Stack) · [Live Stacking](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Live-Stacking) · [Batch Planetary Stacker](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Batch-Planetary-Stacker) · [Planetary Stacker](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Planetary-Stacker)
- **Registration & Alignment:** [Stellar Alignment](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Stellar-Alignment) · [Star Registration](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Star-Registration) · [RGB Align](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-RGB-Align)
- **Mosaics:** [Mosaic Master](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Mosaic-Master) · [Surface Mosaic](https://github.com/setiastro/setiastrosuitepro/wiki/Stacking:-Surface-Mosaic)

### Analysis

- **Astrometry:** [Plate Solver](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Plate-Solver) · [Astrometric Unwarp](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Astrometric-Unwarp) · [Lunar Solver](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Lunar-Solver)
- **Inspection:** [Blink Comparator](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Blink-Comparator) · [Image Compare](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Image-Compare) · [PSF Viewer](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-PSF-Viewer) · [Image Peeker](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Image-Peeker) · [Dither Analysis](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Dither-Analysis)
- **Measurement:** [Magnitude & Surface Brightness Tool](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Magnitude-&-Surface-Brightness-Tool) · [Object SNR Tool](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Object-SNR-Tool) · [GLIMR (Galaxy Isophote Modeler)](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-GLIMR-%28Galaxy-Isophote-Modeler%29)
- **Discovery:** [Variable Stars & Exoplanets](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Variable-Stars-&-Exoplanets) · [Supernova & Asteroid Hunter](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Supernova-&-Asteroid-Hunter)
- **What's In My...:** [What's In My... SKY](https://github.com/setiastro/setiastrosuitepro/wiki/What%27s-In-My...-SKY) · [What's In My... IMAGE](https://github.com/setiastro/setiastrosuitepro/wiki/What%27s-In-My...-IMAGE) · [Finder Chart](https://github.com/setiastro/setiastrosuitepro/wiki/Analysis:-Finder-Chart)

### Masks

- [Mask Creation](https://github.com/setiastro/setiastrosuitepro/wiki/Masks:-Mask-Creation)

### Workflows

- [Workflow Assistant](https://github.com/setiastro/setiastrosuitepro/wiki/Workflows:-Workflow-Assistant)

### Settings

- [Gaia Local Library](https://github.com/setiastro/setiastrosuitepro/wiki/Settings:-Gaia-Local-Library)

### Workspace & General

- [The Image View](https://github.com/setiastro/setiastrosuitepro/wiki/Workspace:-The-Image-View)
- [Layers Dock](https://github.com/setiastro/setiastrosuitepro/wiki/Workspace:-Layers-Dock)

<!-- tool-docs-index:end -->
