Separate stars from the background with your choice of engine — SyQon Starless, StarNet, CosmicClarity Dark Star, or RC-Astro's StarXTerminator. The result replaces the view (mask-blended), and you can optionally keep a stars-only image. Linear data is temporarily stretched for the network and un-stretched afterward, so photometry survives.

## 1. Using the tool

Pick an engine from the chooser, configure it, and run. Whatever the engine, the outcome is the same shape: the starless image is blended back through any active mask and applied as a “Stars Removed” step, and — if you ask for it — a stars-only image opens as a new `_stars` document.

Two of the engines also live in their own family's window, and the chooser hands over to it:

- **CosmicClarity Dark Star** is also the **Dark Star (Star Removal)** mode of Cosmic Clarity. Both windows share the same Dark Star settings and run the same code, so the result is the same whichever you start from.
- **StarXTerminator (RC-Astro)** opens the **RC-Astro Tools** window on its StarXTerminator tab (the same window as RC-Astro Tools in the menus, raised if it is already open). It needs RC-Astro's rc-astro program; the first time, SASpro asks you to locate it.

### RC-Astro Tools masks

StarXTerminator, BlurXTerminator and NoiseXTerminator in the separate **RC-Astro Tools** dialog all honour the active mask, which is captured when processing starts. Black protects, white applies the full result, and gray blends the two. Invert the mask to swap protected and processed areas. With StarXTerminator, fully protected areas contribute no stars to the optional stars-only image.

RC-Astro clips input to \[0, 1\]. Protection uses this clipped input, so values outside that range are not preserved.

### SyQon Starless

> SyQon's starless models (Nadir, Axiom V2 / V2.1 / V2.2 / V3, Signal 1.0) are SyQon's own, obtained from SyQon — SASpro integrates them. Use the **Get Starless Model Here…** button to obtain a model, then **Install Downloaded Model…**.

| Control | What it does |
|---|---|
| Processing engine | **SyQon Model (Integrated)** runs the model inside SASpro; **Starless Standalone CLI** drives SyQon's separate executable instead (browse to it). |
| Model variant | Nadir / AxiomV2 / V2.1 / V2.2 / V3. Install, remove, or buy from the buttons. AxiomV2.2 can also use the optional Signal 1.0 model for star-core inpainting. |
| Tile size / Overlap | The image is processed in overlapping tiles; overlap must be smaller than the tile. |
| Apply temporary stretch (+ target median) | Stretch the image for the model and invert afterward (recommended for linear data) — see §2.1. |
| Also create stars-only document | Push the extracted stars as a new `_stars` view. |
| Pad edges / Pad pixels | Reflect-pad the frame before processing to improve edge-star removal, cropped back after. |
| Use AMP / RGB + Per-Channel | Mixed-precision for speed; the per-channel mode runs RGB and per-channel passes and averages them (slower, not available for AxiomV3). |
| Stars-only extraction | **unscreen** or **subtract** (see §2.2). |
| Live tile preview | Show tiles as they complete in a side window (slower; integrated engine only). |

### StarNet

> StarNet is a separate external program (StarNet++ / StarNet2). SASpro runs the executable you point it at (asked for once, then remembered; Settings > Preferences > StarNet executable changes it) and auto-detects the classic vs 2.5+ command style. It may be a wrapper script that sets up a GPU runtime and then runs StarNet: SASpro runs the wrapper, takes the command style from the StarNet program the wrapper names, and runs in that program's folder. The StarNet Progress window's first line says which program ran.

StarNet asks whether the current image is **linear**, with the likely answer preselected (a background near black reads as linear). If yes, SASpro applies the temporary stretch (§2.1) before handing the frame to StarNet and inverts it on the way back; if no, the image is passed through as-is. A progress window streams StarNet's own output, and a stars-only image is produced alongside the starless result.

### CosmicClarity Dark Star

Dark Star runs in-process (its mono AI model must be installed). The same settings appear in Cosmic Clarity's **Dark Star (Star Removal)** mode, where Use GPU stands in for Disable GPU.

| Control | What it does |
|---|---|
| AI Model | **AI4** (the free models) or **AI5 (Cosmic Clarity 5)**, the newer Dark Star models, sold separately and unlocked with a licence key ([Cosmic Clarity §1.1](https://github.com/setiastro/setiastrosuitepro/wiki/Smart-Tools:-Cosmic-Clarity#11-cosmic-clarity-5--the-ai5-models)). The choice is shared with Cosmic Clarity. AI5 tiles and pads the image by itself, so Chunk Size, Overlap, Edge Padding and GPU Compatibility Mode are hidden while it is chosen. |
| Star Removal Mode | **unscreen** or **additive** — how the stars-only image is computed (§2.2; additive is the subtract formula). The starless result is the same either way. |
| Processing Path | **Mono AI per channel**, **Hybrid Luma + Color** (best balance), or **Color AI only**. |
| Chunk Size / Overlap (%) | Tile size (power of two) and the overlap fraction between chunks. Chunk Size defaults to 1024 (512 with DirectML, which runs 256 px tiles at most); larger tiles leave fewer seams, and the batch shrinks above 512 so GPU memory stays about the same. |
| Edge Padding | Reflected border added before processing to reduce edge artefacts, cropped back after. |
| Disable GPU / GPU Compatibility Mode | Fall back to CPU, or use a more conservative GPU path. |
| Show Extracted Stars | Also push the stars-only image. |

Both config dialogs carry a **grip** (bottom-left) to mint a Remove-Stars shortcut with the current engine and settings, or drop on an image to run headlessly.

## 2. Technical details

*The networks themselves belong to each engine; what SASpro contributes around them is an invertible stretch so linear data is handled correctly, and the maths that turns a starless frame into a clean stars-only layer.*

### 2.1 Invertible stretch round-trip

Star-removal networks are trained on *stretched* (non-linear) data, so linear input is temporarily taken through a midtones transfer before the network and brought back afterward. Per channel, after subtracting the black point `s`, the forward transfer is the PixInsight MTF:

```math
x'=\mathrm{clip}\!\left(\frac{x-s}{h-s},\,0,\,1\right)\,,\qquad y=\frac{(m-1)\,x'}{(2m-1)\,x'-m}
```

The midtone `m` is solved so the channel median `M` lands on the target (0.25) — the same analytic placement Statistical Stretch uses:

```math
m=\frac{M\,(T-1)}{(2T-1)\,M-T}\qquad(T=0.25)
```

Crucially the transfer has an **exact algebraic inverse**, so the stretch fully round-trips and the returned starless image is mapped back to the original linear domain with photometry intact:

```math
x'=\frac{\left((s+h)\,m-s\right)y-s\,m+s}{(2m-1)\,y-m+1}
```

*Because the stretch is applied per channel with its own black point and inverted exactly, star colour and linear flux relationships are preserved — the network only ever sees a well-exposed image, but the committed result is linear.*

### 2.2 Stars-only extraction

Given the original and the starless result, the stars-only layer is recovered one of two ways. **Subtract** is the straight difference:

```math
\mathrm{stars}=\mathrm{clip}(\mathrm{orig}-\mathrm{starless},\,0,\,1)
```

**Unscreen** instead inverts the screen blend — the model that stars sit *over* the background rather than adding to it:

```math
\mathrm{screen}(A,B)=1-(1-A)(1-B)\;\Rightarrow\;\mathrm{stars}=1-\frac{1-\mathrm{orig}}{1-\mathrm{starless}}
```

Unscreen is usually cleaner around bright cores (it doesn't leave dark halos where a star saturated), which is why it's the default for both SyQon and Dark Star.

It also returns each star at its own brightness. Subtract takes away whatever the starless image holds under a star, so the same star comes back dimmer, and tinted, wherever the nebula behind it is bright:

![Stars-only image by Subtract and by Unscreen, on a test scene of identical stars over a nebula that gets brighter to the right](https://raw.githubusercontent.com/setiastro/setiastrosuitepro/dev/src/setiastro/saspro/docs/darkstar_unscreen_vs_subtract.png)

*Every star in this test scene is identical (peak 0.80). Subtract returns them at 0.78 on the dark side down to 0.43 on the bright side; unscreen returns all of them at 0.80. The starless image is the same either way.*

### 2.3 Tiling, padding & masking

- Large frames are processed in overlapping tiles (tile size + overlap); optional reflect-padding adds a border before processing and is cropped off afterward, so stars at the very edge are removed cleanly.
- The starless result is blended back against the original through any active mask, so only masked regions change:
  ```math
  \mathrm{out}=\mathrm{starless}\cdot m+\mathrm{orig}\cdot(1-m)
  ```
- A mono source is processed as RGB internally and collapsed back to a single channel on output; the stars-only document follows the same mono/colour shape as the source.
- Dark Star's networks take their channel-attention average over a local 256 px window, the size of their training crops (halved at each level of the network), not over the whole tile. Without it each 512 px tile followed its own statistics, which showed as square blocks and seams through bright cores. This is TLC, the Test-time Local Converter of Chu et al., "Improving Image Restoration by Revisiting Global Information Aggregation" (ECCV 2022); the weights are unchanged.

### 2.4 Notes

- StarNet and the SyQon Standalone CLI are external programs; SyQon's models are obtained from SyQon. Dark Star runs in-process but needs its mono AI model installed. Each engine's own stretch/processing happens inside it; SASpro's MTF round-trip wraps the engines that expect stretched input.
- Every engine records a replayable `remove_stars` preset (tool + its settings) for the workflow and grip/headless paths.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
