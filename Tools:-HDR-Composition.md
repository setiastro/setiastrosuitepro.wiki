Build one linear frame from two or more aligned exposures of the same filter. Saturated cores in the long exposure are replaced by the shorter exposures, scaled to the same flux.

> The inputs stay in their own files. Apply writes a new view, **HDR Composition**. That view is still linear and still inside 0–1: when the recovered cores push the peak above 1, the whole frame is divided by that peak, which is a linear scale and so changes no ratio in the image. Autostretch shows the recovered structure. A later stretch (Statistical Stretch, Hyperbolic Stretch, Curves, WaveScale HDR) brings it into the display range for good.

## 1. What you need open

- At least two views of the **same filter**, already registered to each other. Stellar Alignment does that.
- Both mono or both RGB. The same width and height is the normal case. A frame a pixel or two larger is kept only where the pixels still line up; the plate solution moves with that overlap.
- Linear data. A stretched short exposure will not match the long one, and the scale factor will be wrong.

## 2. Which views

The list starts empty. Pick a view in the dropdown and press **Add**. Only the views in the list are combined; other open views are left alone. **Remove** takes the selected row back out. **Refresh** updates the dropdown after you open another image. You can also drag an image's ⧉ tab onto the list (or onto **Add**) to add it, or onto the dropdown to choose it there.

**Order does not matter.** Apply works out which frame is the longest exposure from the frames themselves, by comparing the brightness of stars that are unclipped in both, and composes longest-first whatever order the list is in. The list is re-ordered after Apply to show what it actually used. Header exposure times are read too (`EXPTIME`, `EXPOSURE`, `XPOSURE` and others, including XISF properties) and break a tie between frames the measurement cannot separate. **Sort by exposure**, **Up** and **Down** are still there if you want to see or set the order yourself.

## 3. What Apply does

1. Marks pixels at or above **Binarizing threshold** in any channel as saturated. A pixel clipped in one channel is rebuilt in all of them, so a recovered core keeps the short exposure's colour.
2. Grows that mask by **Mask growth** pixels, then feathers it over **Mask smoothness** pixels. The core of the mask stays fully replaced.
3. Measures `long ≈ scale × short + offset`. The scale is the flux ratio of stars that are unclipped in both frames, each measured against its own local background, so a different sky, gradient or nebula behind the stars does not move it. With too few stars (the Moon, the Sun, a tight crop) it comes from the pixels far above the sky in the short frame. Sky does not have to match beforehand; the offset absorbs a pedestal difference.
4. Writes `scale × short + offset` into the saturated pixels.
5. Repeats with the next shorter frame, only where the previous short frame was clipped too. Recovered pixels above the threshold are kept.

## 4. Controls

### Binarizing threshold

Default 0.800. Lower it when cores clip earlier than that, for example a stack whose stars flatten at 0.6. Raise it only when bright-but-real pixels are being replaced.

A stack does not clip at one level. Each sub is scaled before it is averaged, so cores can flatten anywhere from about 0.7 to 1.0 in the same master. When a core flattens below the threshold, the status line says so and gives a threshold that rebuilds it.

When Apply cannot measure a scale factor, the fix is a **higher** threshold, not a lower one. The scale is measured only on pixels below 90 % of the threshold in both frames, so a lower threshold leaves even fewer of them. The message offers a threshold worked out from the frames (the lowest that leaves enough pixels to measure, and never above the long frame's clip) and retries with it.

### Mask growth

Default 1 px. Increase it when a halo of blooming or a hard ring remains just outside the replaced core.

### Mask smoothness

Default 7 px. This is the width of the blend, not a blur of the picture. The interior of a saturated core is still taken entirely from the short exposure.

### Also open the replacement mask

Writes a second mono view, white where the short exposures contributed. Use it to see whether the threshold caught the cores you care about.

> The status line under the buttons reports the scale and offset per channel, how many stars measured them, and the fraction of pixels replaced. The scale need not equal the exposure ratio: stacking normalizes each master on its own, so a 600 s / 30 s pair can read ×7 rather than ×20. The stars measure what the files actually hold. A scale near 1 on very different exposures means the frames are not linear, not registered, or not the same filter.

> This is not WaveScale HDR. WaveScale HDR compresses the bright range of a single image. HDR Composition merges different exposure times before that stretch.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
