Crop, straighten and rotate an image as a single geometric transform, then re-solve the astrometric calibration so the result stays plate-solved.

## 1. Using the tool

| Control | Effect (and how it feeds the transform) |
|---|---|
| Drag on image | Draws/forms the crop rectangle; handles resize, drag-inside moves, rotation handle sets the angle. |
| Aspect Ratio | Constrains the rectangle to a fixed ratio (reshaped about its centre). **Custom…** (last in the list) asks for your own ratio, for example a print service's 1.4:1: type it as `7:5`, `1.4:1` or just `1.4`. A ratio the list already has selects that entry; a new one is added above Custom… and remembered for next time (one typed ratio is kept). |
| Margins (px) - T/R/B/L | Trims an exact pixel count per edge; the cleanest way to remove a known stacking border. The fields follow the box as you draw or drag it, so you can drag roughly and then type exact values. |
| Margins (checkbox) | Shows each margin's size on the image, between the box and the image edge, while you draw or drag. For a rotated box these are the margins of its upright outline; an amber, negative number means a corner is off the image, and that part of the crop comes out black. |
| Angle | Rotation in degrees baked into the transform; output is axis-aligned to the rotated rectangle. |
| Zoom +/-, 100%, Fit | Preview navigation only. |
| Toggle Autostretch | Screen-only stretch for framing faint data; never written into the result. |
| Apply | Executes the crop and the WCS re-solve. |
| Load Previous Crop | Recalls the last rectangle, position and angle to reuse identical framing. |
| Batch Crop (all open) | Applies the same transform to every open image - meaningful for a registered set that shares framing; each image's own WCS is re-solved independently. |

### Multi-Image Overlap

The **⊞ Multi-Image Overlap** panel composites several open images so you can see their common coverage and choose a crop valid for all of them (mosaics, dithered sets). The composite shows as soon as the panel opens, and closing the panel goes back to the single image. **Blend** sets how contributors combine. It starts at **Min**, which shows only the area every image covers: an empty (black) border in any of them stays black, whichever image is being cropped. **Colorize** tints each so you can see which image covers which region. The composite is a framing aid only — the crop still applies to the real image data, and each image's WCS is re-solved on apply.

> Typical workflow: open your registered set → Multi-Image Overlap, which shows the shared region → draw a crop inside the area that isn't black → Batch Crop, which crops the ticked images.

## 2. Technical details

*The rest of this page documents exactly what the tool computes internally, including how the World Coordinate System (WCS) and its SIP distortion model are preserved.*

### 2.1 The geometry is one projective transform

Everything you set in the dialog — the crop rectangle, the rotation **Angle**, the aspect-ratio constraint and the per-edge pixel **Margins** — collapses into a single 3×3 homography matrix `M` that maps a source pixel to an output pixel in homogeneous coordinates:

```text
[ x' w ]   [ m00 m01 m02 ] [ x ]
[ y' w ] = [ m10 m11 m12 ] [ y ]
[   w  ]   [ m20 m21 m22 ] [ 1 ]

output pixel = ( x'w / w , y'w / w )
```

A pure crop is a translation; rotation adds the usual sine/cosine block; rescale adds a diagonal factor. Representing all of it as one matrix means the WCS update below is identical whether you cropped, rotated, rescaled, or did all three at once — there is no special-case code per operation.

### 2.2 How the WCS is preserved

SASpro does **not** try to algebraically edit the old WCS (shift `CRPIX`, rotate the `CD` matrix, rotate SIP coefficients). That approach is fragile the moment rotation and SIP distortion are combined. Instead the tool **re-fits a brand-new WCS from resampled sky positions**, which is exact up to a measured residual. The algorithm (`wcs_update.py → update_wcs_after_crop`):

### 2.2.1 — Build the original WCS

The source FITS header is parsed with astropy as a TAN or TAN–SIP WCS (`relax=True`). If the header is 3-D (e.g. a `CTYPE3` axis), the axis-3 cards (`CRPIX3`, `CD3_`, `PC3_`, `PV3_`, …) are stripped so the solve is strictly 2-D.

### 2.2.2 — Invert the transform and sample the output

The matrix is inverted, `H = M⁻¹` (output → source), and a dense grid of up to **40×40** points is laid over the *output* image at pixel centres `0.5 … N−0.5`. Each output grid point `(x,y)` is mapped back to a source pixel through the inverse homography, with the perspective divide:

```math
x_{\mathrm{src}}=\frac{H_{00}x+H_{01}y+H_{02}}{H_{20}x+H_{21}y+H_{22}}
```

```math
y_{\mathrm{src}}=\frac{H_{10}x+H_{11}y+H_{12}}{H_{20}x+H_{21}y+H_{22}}
```

### 2.2.3 — Source pixels → true sky

Those source pixels are pushed through the **original** WCS with its full distortion model via `pixel_to_world`. This is the crucial step: the celestial position of every grid point is computed with the original SIP + TAN, so the (output-pixel ↔ RA/Dec) correspondences carry the real distortion, not an approximation of it.

### 2.2.4 — Fit a new forward WCS

astropy's `fit_wcs_from_points` solves a fresh WCS from those correspondences:

- **Projection** `TAN`, reference point placed at the field **centre** (`proj_point='center'`) — so the new `CRVAL`/`CRPIX` are recomputed for the cropped frame, not inherited.
- **SIP order is preserved** from the source: the fit uses `sip_degree = A_ORDER` (default 3 if unreadable). If the source had no SIP, `sip_degree = None` and a clean linear TAN is fit.

The forward SIP convention it fits is the standard Shupe (2005) model: with `u = x − CRPIX1`, `v = y − CRPIX2`, the distortion polynomials are

```math
f(u,v)=\sum A_{pq}\,u^{p}v^{q}\,,\qquad g(u,v)=\sum B_{pq}\,u^{p}v^{q}\qquad(p+q\leq A\_ORDER)
```

which are applied and projected as

```math
(\xi,\eta)=\mathrm{CD}\cdot(u+f(u,v),\;v+g(u,v))
```

followed by a TAN deprojection about `(CRVAL1, CRVAL2)` to give `(RA, Dec)`.

### 2.2.5 — Reconstruct the inverse SIP (AP/BP)

`fit_wcs_from_points` only fits the forward terms `A/B`, not the inverse `AP/BP` used for sky→pixel. SASpro rebuilds the inverse on the same grid. For each sample it asks the new forward solution where the sky point lands, `(x_fwd, y_fwd) = world_to_pixel(sky)`, and forms CRPIX-relative residuals:

```text
u_obs = x - CRPIX1          v_obs = y - CRPIX2      (target grid)
u_fwd = x_fwd - CRPIX1      v_fwd = y_fwd - CRPIX2   (forward prediction)
du = u_obs - u_fwd          dv = v_obs - v_fwd       (what AP/BP must add back)
```

It then least-squares-fits two 2-D polynomials up to the SIP order to those residuals, `AP(u_fwd, v_fwd) ≈ du` and `BP(·) ≈ dv`, via a monomial design matrix and `numpy.linalg.lstsq`. Non-negligible coefficients (`|c| > 1e-30`) are written as `AP_p_q` / `BP_p_q` with matching `AP_ORDER`/`BP_ORDER`, so pixel↔sky round-trips stay accurate in both directions.

### 2.2.6 — Clean header rewrite

The new cards are written into a copy of the original header only after **every** old WCS keyword is stripped — `CTYPEn, CUNITn, CDELTn, CRPIXn, CRVALn, CROTAn, PCi_j, CDi_j, PVi_m, PSi_m, A_p_q, B_p_q, AP_p_q, BP_p_q` with their `_ORDER` / `_DMAX` cards, and `LONPOLE, LATPOLE, RADESYS, EQUINOX, WCSAXES, MJDREF`. This guarantees no stale distortion term or old rotation angle from the pre-crop solution can survive alongside the new one. Keywords are matched by their whole shape, so other cards that only start with the same letters, such as PixInsight's `PSF*` signal estimates, are kept. `NAXIS1/2` are set to the output size, and the live `wcs` object plus `wcs_header` in the document metadata are replaced so downstream RA/Dec read-outs use the new solution immediately.

### 2.3 Fit quality

After fitting, the grid is round-tripped (new pixel → sky) and compared to the true sky positions from step 2.2.3. The angular separations give an RMS and the 50th/95th percentiles, in arc-seconds, recorded in the document's `__wcs_debug__` summary along with before/after `CRVAL`, `CRPIX`, pixel scale and rotation. Pixel scale and field rotation are read back from the CD matrix as:

```math
\mathrm{scale}_x=3600\,\sqrt{\mathrm{CD}_{11}^{2}+\mathrm{CD}_{21}^{2}}\quad[\mathrm{arcsec/px}]
```

```math
\theta=\mathrm{atan2}(-\mathrm{CD}_{21},\;\mathrm{CD}_{11})\quad[\deg]
```

*A well-behaved crop/rotate typically round-trips to well under the pixel scale; large residuals indicate the source solution was marginal or the header could not be coerced to 2-D.*

### 2.4 Pixel size, binning and Bayer cards

These cards describe the pixels, so they are updated after every crop, flip, rotation, rescale, bin, upsample and Cosmic Clarity Super Resolution, whether or not the image is plate-solved (`wcs_update.py → geometry_keywords_after_transform`). The size of one output pixel is read from the same matrix `M`:

- `XPIXSZ` / `YPIXSZ` (and the XISF `Instrument:Sensor:XPixelSize`) are the pixel as it is, binning included, and scale with it: a bin-2 frame upscaled 2× goes from 4.63 µm to 2.315 µm.
- `XBINNING` / `YBINNING` (also `CCDXBIN`, `XBIN`, `Instrument:Camera:XBinning`) are divided by the same factor and rounded to a whole number, never below 1.
- `PIXSIZE1` / `PIXSIZE2` are the camera's native pixel; they change only as needed to keep native size × binning equal to the new pixel.
- `PIXSCALE`, `SCALE`, `SECPIX`, `SECPIX1`, `SECPIX2` (arc-seconds per pixel) scale with the pixel. `FOCALLEN` describes the optics and never changes.
- A 90° rotation swaps each X / Y pair.
- On a single-channel image, a flip, 90° rotation or crop moves which colour sits at pixel (0, 0), so `BAYERPAT` is recomputed (any `XBAYROFF` / `YBAYROFF` are folded in and set to 0). A rescale or a rotation by any other angle leaves no colour mosaic, so the Bayer cards are removed. Colour images keep `BAYERPAT` unchanged.

When any of these change, a `HISTORY` line names the step and the cards it updated.

### 2.5 Limitations

- No source WCS → no WCS to refit; the pixel cards in 2.4 are still updated.
- The new solution is a fit, accurate to the residual in 2.3 — not a symbolic copy of the old coefficients. For normal plate scales this is sub-pixel.
- 3-D headers are solved as their 2-D celestial sub-space; non-celestial axis-3 metadata is dropped from the WCS.
- Inverse-SIP reconstruction is best-effort: if it fails it is skipped (non-fatal) and only the forward solution is written.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
