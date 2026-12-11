Replace the luminance channel of an RGB image with luminance taken from another open image — while preserving the RGB image's hue and chroma. The classic astrophotography application is L+RGB processing: build a deep, well-processed mono master (stacked L, extracted L, denoised L, deconvolved L…) and swap it into a colour image whose own luminance is noisier or less resolved without disturbing the colour balance. Also useful for borrowing narrowband detail into an RGB continuum shot, or for pulling in a synthetic L (e.g. from a star-removed deconv) when iterating on colour and detail separately.

## 1. Opening the dialog

The active image window is the **target** — its colour is kept and its luminance is replaced. It must be a 3-channel RGB image; mono or RGBA targets are refused with a message. The dialog then lists every other open image that could serve as the luminance source (mono, or any image whose first channel can be used as L); if nothing qualifies, you're offered the chance to open one, and the dialog opens once it's loaded.

The dialog is a window you can leave open: the preview fills the left side, the settings sit on the right, and nothing touches the target until you click **Apply**. The target is fixed for the life of the dialog (its name is shown at the top of the settings); to recombine into a different image, click that image and open the tool again. The source list follows the images you open and close while the dialog is up, and you can drag an image's tab onto the list to pick it.

A **Preview tab** works as a target too. When the source is the same size as the full image, the same area is cut out of it, so the preview tab is recombined with its own part of the L.

### The preview

Every change to the source, the profile or a slider updates the preview once you pause (the sliders are debounced, so dragging one doesn't queue a stack of renders). The work runs off the main window's thread, so SASpro stays responsive while it renders.

- **After / Before / Split / Side by side** — the same compare bar as the other preview tools. **Hold to compare** (or hold **Space**) peeks at the original; in Split mode drag the divider in the image.
- **Zoom** — mouse wheel zooms about the cursor, drag pans, and the buttons give Zoom Out, Zoom In, **1:1** and **Fit** (Fit keeps the image fitted as you resize the window).
- **Whole frame + zoomed detail** — the full frame is rendered from a copy at most 1600 px on its long side. When you zoom in past that copy, the visible area is recomputed at screen resolution, and at **1:1** or closer at full resolution, so chrominance NR and noise look exactly as they will after Apply.
- **Auto-stretch preview** — a display-only stretch, measured once on the target and used for both Before and After, so the comparison shows only what the recombine changes. It's switched on automatically when the target looks linear and off when it is already stretched. Apply never stretches anything.
- **Mask** — when the target has an active mask, the preview blends through it exactly as Apply will: white areas take the recombine, black areas keep the original. Applying, removing or inverting the mask while the dialog is open updates the preview.

## 2. Luminance source

Dropdown of candidate source windows. The dialog auto-selects the first mono image if one is open; otherwise it defaults to the first eligible RGB. For RGB sources, SASpro computes a luminance plane on the fly using the weighting profile you pick below — so pointing the source at another colour image is a legitimate workflow, not a mistake.

## 3. Luminance weighting profile

The profile controls how R, G, B are weighted when SASpro either *computes* Y from an RGB source, or *reconstructs* Y from the target in order to compute the per-pixel scale that replaces it. Both operations need to agree on what “luminance” means, so this one setting drives both ends.

### Standard profiles

| Entry | Weights (R, G, B) | Use for |
|---|---|---|
| Rec.709 (default) | (0.2126, 0.7152, 0.0722) | Broadband RGB, modern monitors, generic astrophoto work. Safe fallback. |
| Rec.601 | (0.2990, 0.5870, 0.1140) | Legacy sRGB video, scans of older material. |
| Rec.2020 | (0.2627, 0.6780, 0.0593) | Wide-gamut HDR targets. |
| Equal RGB | (⅓, ⅓, ⅓) | When the three channels really do carry equal information content (unusual). |
| Max (Narrowband mappings) | per-pixel channel max | HOO, SHO and other narrowband palettes where each channel is a distinct emission line and “brightness” is whichever line is strongest at that pixel. |
| Median RGB | per-pixel channel median | Robust-against-outlier variant; blocks single-channel artefacts (cosmic hits, star-core clipping in one filter) from dominating Y. |
| Unequal noise (SNR) | ∝ 1/σ<sub>c</sub>² | Weighted by inverse channel variance, so the quietest channel contributes most. See § 8.4. |

### Sensor profiles

The dropdown groups a library of per-sensor luminance weights below the standard entries, with disabled header rows acting as section dividers. The sensors are organised:

- **Sensors / Sony Modern BSI** — IMX571 (ASI2600/QHY268), IMX533, IMX455 (ASI6200/QHY600), IMX294, IMX183, IMX178, IMX224.
- **Sensors / Sony STARVIS 2** — IMX585, IMX662, IMX678/715. NIR-optimised — red is noticeably heavier (\~0.343) than the Rec.709 red (0.2126), reflecting the extended red/NIR response.
- **Sensors / Panasonic** — MN34230 (ASI1600/QHY163).
- **Sensors / Canon** — modern (60D/6D/R-series) and legacy (Digic 2/3 era) profiles.
- **Sensors / Nikon** — modern (Expeed 4+) profile.
- **Sensors / Smart Telescopes** — ZWO Seestar S50 (IMX462) and S30.

Each entry carries a tooltip (hover to read) describing what the sensor is best for — e.g. “Gold standard APS-C. Excellent balance for broadband” for the IMX571, or “NIR optimised. Excellent for H-Alpha/Narrowband” for the IMX585. Canon/Nikon aren't auto-detected (modern vs legacy depends on model, not make).

### Auto-selection

When the dialog opens, and whenever you change the source dropdown, SASpro picks a profile automatically along this cascade:

- **1. Source metadata** — if the source document was itself produced by SASpro's L-extraction (Extract Luminance is a button, not a dialog) it carries a `luma_method` key naming the exact profile used; that key is reused here.
- **2. Legacy source metadata** — older extracted-L docs stored the sensor *name* under `luma_profile` with `luma_method` collapsed to `rec709`. SASpro reverse-looks-up the display name to recover the correct profile key.
- **3. Target metadata** — FITS/XISF `INSTRUME`, `CAMERA` or `CAMNAME` is scanned for known sensor substrings (`imx571`, `asi2600`, `seestar s50`, …) and the matching profile is picked.
- **4. Global default** — whatever profile you last confirmed in this dialog is remembered on the main window as `self.luma_method` and reused.
- **5. Rec.709** — final fallback.

Once you manually pick a profile from the dropdown (as opposed to accepting the auto-selection), SASpro stops re-selecting on subsequent source-combo changes — your choice sticks for the rest of the dialog's lifetime. Clicking Apply persists that choice as the new global default.

## 4. Blend strength

Slider + spin box, 0.00–1.00, default 1.00. Linear mix between the untouched target and the recombined result:

```math
\mathrm{out} \;=\; (1-b)\,\mathrm{rgb}_{\mathrm{target}} \;+\; b\,\mathrm{recombined}
```

At 1.00 the new L replaces the old entirely; at 0.70 you keep 30% of the original luminance structure, useful if the new L is sharper but noisier and you want a softer substitution. Dropping below \~0.5 is rarely what you want; use the Advanced sliders instead to protect specific tonal regions.

## 5. Advanced controls

Collapsed the first time; click the **▶ Advanced** button to expand (the dialog remembers whether you left it open). All four sliders operate before the final result is written, in the order Saturation → Chrominance NR → Recombine.

### Saturation boost

−1.00 to +3.00, default 0.00. HSV-space saturation multiplier, applied to the *target RGB* before luminance is swapped. Because the boost happens pre-recombine, it changes colour richness but cannot distort the new luminance SASpro is about to place (see § 8.5 for why).

- **0.00** — no change (identity).
- **Positive** — multiplies S by (1+a). 0.3 is a gentle lift; 1.0 doubles saturation; 3.0 is close to full clipping and only useful on very weakly-coloured data.
- **Negative** — desaturates. −1.0 is pure monochrome.

### Chrominance noise reduction (σ, px)

0.0 to 20.0 px, step 0.1, default 0.0. Converts the target to YCbCr, Gaussian-blurs only the Cb and Cr channels, converts back. Luminance structure is untouched. The role is exactly PixInsight's chrominance NR slider: suppress colour mottling in low-SNR regions without softening fine detail. Typical range is 0.5–3.0 px; heavier values are good for very noisy OSC data at the price of a subtle colour-wash look.

### Noise-floor pedestal

0.000 to 0.500, step 0.005, default 0.050. Protects deep shadows from hue skew during the per-pixel scale that recombine performs. Without it, pixels whose RGB luminance is near zero are divided by a near-zero denominator and the scale factor can swing wildly — amplifying whatever faint colour cast those pixels happened to have. The pedestal lifts both target RGB and new L by the same amount before the scale, then subtracts it off at the end; the operation is exactly identity-preserving when the new L equals the target's own L (see § 8.6).

- **0.000** — pure linear scaling. Fine when the image is well above zero everywhere.
- **0.050** (default) — the right compromise for most data.
- **0.100–0.200** — stronger shadow protection for data with a true black. Mildly flattens contrast in the deepest pixels.

### Highlight soft-knee

0.00 to 1.00, default 0.00. Compresses large upward scale factors so that highlights don't blow out when the new L is substantially brighter than the target's own L. See § 8.6 for the compression curve — above k ≈ 0.3 the knee becomes visible; most work is fine at 0.00.

## 6. Apply / Reset / Close

**Apply** persists the chosen profile as the new default, runs the recombine on the full-resolution target (the same function the headless command uses) and closes the dialog. The resulting edit shows up in Undo History as “Recombine Luminance”; the log records source title, target title, profile, and all four Advanced values. **Reset** puts every slider back to its default and re-picks the profile for the chosen source; the source, the Advanced fold and the preview settings stay as they are. **Close** discards every slider state — nothing is persisted except through Apply.

Apply also records its settings, so **Replay Last Action** and the replay history can run the same recombine again (on the full image behind a Preview tab, for example).

### Masks

An active mask on the target limits the recombine to the mask's white areas: the result is `original·(1−M) + recombined·M`, the same blend every SASpro tool uses. Grey areas get a partial recombine. This applies to Apply, to shortcuts and to scripts alike, and the log line says “through the active mask” when one was used.

### The grip: shortcuts and headless runs

The small icon at the bottom left of the dialog is a grip. Drag it onto the empty canvas to make a shortcut with the dialog's current settings, including the luminance source by name. Double-click that shortcut to open the dialog with those settings; drop it on a colour image to apply them straight away, without the dialog. A plain Recombine Luminance shortcut with no settings still opens the dialog when dropped on an image.

A shortcut names its source, so the image it names must be open when you drop it. If it isn't, SASpro says so and changes nothing; it never substitutes another image's luminance.

The settings a shortcut or script can carry:

- `source_title` — the luminance image's name (its window name or file name). Without it, the first open mono image is used, else the first other one.
- `method` — the weighting profile key, e.g. `rec709`, `max` or `sensor:Sony IMX571 (ASI2600/QHY268)`.
- `blend`, `soft_knee`, `pedestal`, `saturation_boost`, `chrominance_nr_sigma` — the sliders, with the dialog's defaults (1.0, 0.0, 0.05, 0.0, 0.0).

## 7. Companion: Extract Luminance (button, no dialog)

There's no dialog for the extract side — a toolbar button on the main window pulls luminance out of the active RGB image into a new mono document, using the global `self.luma_method` as its profile. The resulting document carries `luma_method` and (for sensor profiles) `luma_profile` in its metadata, which is what lets this dialog's auto-selection cascade recover the right profile when you later use that mono as a recombine source. In other words: extract with the sensor-matched profile, do your work on the L document, feed it back here, and the dialog finds the right weights without you having to think about it.

## 8. Technical details

*All processing on float32 \[0, 1\]. The target RGB is passed through two optional colour-only passes, then recombined with the new L. No per-image renormalisation.*

### 8.1 Pipeline order

Inside `apply_recombine_to_doc`:

```text
rgb_target  ─▶  saturation boost  ─▶  chrominance NR  ─▶  recombine(., new_L)  ─▶  mask blend  ─▶  out
```

Both pre-passes act on colour-space representations that leave luminance invariant, so they can't change the Y value SASpro is about to overwrite. New L is independently computed from the source document (passed through if mono, computed by `compute_luminance` if RGB). The mask blend runs only when the target has an active mask, and blends against the original target (before the saturation and chrominance passes), with the mask nearest-resized to the image.

### 8.2 Saturation boost (HSV path)

The target RGB is converted to HSV via OpenCV (`cv2.cvtColor(., COLOR_RGB2BGR)` then `COLOR_BGR2HSV`), the S channel is scaled, and the image is converted back the same way:

```math
S' \;=\; \mathrm{clip}\!\left(S\,(1 + a),\;0,\;1\right)
```

Hue and Value are untouched, so the operation is luminance-preserving in the HSV sense. OpenCV uses linear floats for the HSV conversion when passed a float32 image, so no 8-bit round-trip is involved.

### 8.3 Chrominance NR (YCbCr Gaussian path)

Transform the target to BT.601 YCbCr with Cb and Cr biased to \[0, 1\] by adding 0.5:

```math
Y = 0.299R + 0.587G + 0.114B
```

```math
C_b = -0.16875\,R - 0.33126\,G + 0.5\,B + 0.5
```

```math
C_r = 0.5\,R - 0.41869\,G - 0.08131\,B + 0.5
```

Gaussian-blur Cb and Cr only (kernel size `⌈6σ⌉`, forced odd), then re-centre them and invert the matrix:

```math
R = Y + 1.402\,C_r^{s}
```

```math
G = Y - 0.34414\,C_b^{s} - 0.71414\,C_r^{s}
```

```math
B = Y + 1.772\,C_b^{s}
```

with `Cbs = Cb − 0.5` and likewise for Cr. Y is bit-for-bit preserved through the round-trip; only the colour components are smoothed. Result clipped to \[0, 1\].

### 8.4 Luminance computation (`compute_luminance`)

When the source is RGB, Y is computed per the selected profile:

- **Weighted profiles** (Rec.709/601/2020 and every sensor entry) — dot product with the profile's weight vector:
  ```math
  Y \;=\; w_R\,R + w_G\,G + w_B\,B
  ```
  Weight vectors from the standard profiles are already sum-normalised; sensor profiles are respected as declared. If a caller passes custom weights with `normalize_weights = False`, their absolute sum is kept (allowing deliberate scaling).
- **Equal** — simple mean of RGB.
- **Max** — per-pixel channel maximum.
- **Median** — per-pixel channel median.
- **SNR (Unequal noise)** — inverse-variance weighted:
  ```math
  w_i \;=\; \frac{1/\sigma_i^{2}}{\sum_{j} 1/\sigma_j^{2}}
  ```
  with per-channel σ estimated by MAD on a 4× down-sampled view of the source:
  ```math
  \sigma_i \;=\; 1.4826 \cdot \mathrm{MAD}(c_i)
  ```
  which is robust against stars and bright features. The quietest channel ends up dominating Y, which can give an exceptionally clean luminance from very asymmetric SNR data (classic narrowband-Hα + weaker OIII/SII palettes).

Mono source documents skip all of this — their single plane is used directly as L.

### 8.5 Why pre-passes preserve the new luminance

Saturation boost is HSV-space scaling of S only, leaving H and V unchanged — so by construction the HSV Value doesn't move. The Y used by recombine is a weighted RGB sum, which isn't HSV Value, but in HSV scaling of S only, the only operation that mixes RGB is the `HSV → RGB` inverse; across that inverse the colour variation stays within a constant-Value hyperplane, so Y excursions are small and — crucially — they're part of the *target's* Y, not the *new* L. The chrominance NR path leaves Y bit-exact. So when SASpro computes `Y = w·RGBpre` to build the scale factor, it's reading the target's post-pre-pass luminance, and the *replacement* L is unaffected by either pre-pass.

### 8.6 Linear-scale recombine with pedestal lift

The core recombine, with pedestal `p`, replacement luminance `L`, and weight vector `w`:

```math
\mathbf{rgb}_p \;=\; \frac{\mathbf{rgb} + p}{1 + p}\,,\qquad L_p \;=\; \frac{L + p}{1 + p}
```

Both target and new L are lifted by the same affine map so black sits at `p/(1+p)` instead of 0. Compute Y and the per-pixel scale:

```math
Y_p \;=\; w_R R_p + w_G G_p + w_B B_p\,,\qquad s \;=\; \frac{L_p}{Y_p + \varepsilon}
```

with `ε = 10−6`. Apply the scale to every channel of the lifted target and invert the pedestal:

```math
\mathbf{out}_p \;=\; s\,\mathbf{rgb}_p\,,\qquad \mathbf{out} \;=\; \mathbf{out}_p\,(1+p) \;-\; p
```

Clipped to \[0, 1\] and finally blended against the untouched target by the global blend slider.

#### Round-trip identity

If the new L equals the target's own luminance (`L = Y`, i.e. you fed back the extracted L of the target itself), then `Lp = Yp`, so `s = 1`, and:

```math
L = Y \;\Rightarrow\; s = 1 \;\Rightarrow\; \mathbf{out} = \mathbf{rgb}
```

bit-equal to the input (modulo the `ε`). The pedestal lift doesn't break this because the same lift and inverse are applied symmetrically to RGB and L.

#### Why linear scaling preserves hue

The per-pixel scale `s` is one scalar applied uniformly to R, G and B. In linear light, chromaticity depends only on the *ratios* of R:G:B, and multiplying all three by the same factor leaves those ratios unchanged. So the recombined pixel has exactly the same hue as the original — only its brightness is modulated to match the new L. This is why doing recombine in linear space, rather than in Lab or HSL, is the right choice for photometric data.

#### Highlight soft-knee

When enabled (`k > 0`), the raw scale `s` is passed through the compression curve:

```math
s' \;=\; \frac{s}{1 + k\,(s - 1)}
```

which fixes `s'(1) = 1`, so scales at or below 1 (the common case of lowering brightness) are untouched, and asymptotes to `1/k` for very large `s`. Setting `k = 0` recovers plain linear scaling.

### 8.7 Sensor profile library

Each sensor entry is a declared triple `(wR, wG, wB)` measured against the sensor's spectral response. A few representative values:

| Sensor | w<sub>R</sub> | w<sub>G</sub> | w<sub>B</sub> | Note |
|---|---|---|---|---|
| Rec.709 (reference) | 0.2126 | 0.7152 | 0.0722 | Standard broadcast luma |
| IMX571 (ASI2600) | 0.2944 | 0.5021 | 0.2035 | Modern BSI, APS-C |
| IMX455 (ASI6200) | 0.2987 | 0.5001 | 0.2013 | Full-frame reference |
| IMX585 (STARVIS 2) | 0.3431 | 0.4822 | 0.1747 | NIR-extended; red carries more weight |
| IMX224 (ASI224) | 0.3402 | 0.4765 | 0.1833 | Classic planetary; high red response |
| Seestar S50 (IMX462) | 0.3333 | 0.4866 | 0.1801 | Smart-telescope OSC |

Notice how the STARVIS 2 and classic planetary profiles push noticeably more weight onto R compared to Rec.709 — using Rec.709 on an IMX585 undercounts real red signal in the computed Y, and that error then propagates into every subsequent scale factor. The sensor profiles make this correct automatically.

### 8.8 Metadata handshake with Extract Luminance

When Extract Luminance writes a mono document, its metadata gets:

- `luma_method` — the canonical LUMA\_PROFILES key used (e.g. `sensor:Sony IMX571 (ASI2600/QHY268)`, or `rec709` for standard profiles). This is the durable profile identity: later re-resolution with `resolve_luma_profile_weights()` recovers the exact weight vector.
- `luma_profile` — the sensor's display name (for sensor keys only). Redundant with the key for current writers, but kept because older extracted-L docs stored only this and `find_sensor_profile_key_by_display_name` uses it to recover the key.
- `luma_weights` — the actual weight vector as a 3-list, present whenever weights were used. Lets code downstream that doesn't want to re-import LUMA\_PROFILES still read the numbers.

Recombine's auto-selection cascade reads them in that order; the same metadata survives into the recombined target as part of its Undo-History entry.

> **Credits.** OpenCV's HSV conversion and Gaussian blur, NumPy's tensordot and MAD-based variance estimation, and the BT.601 YCbCr matrices are standard primitives used here. The sensor profile library with its per-camera weight vectors, the five-step metadata auto-selection cascade, the pedestal-lift round-trip, the pre-recombine saturation + chrominance NR pipeline (and the proof that they can't contaminate the replacement luminance), and the whole dialog's behaviour are SASpro's own design.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
