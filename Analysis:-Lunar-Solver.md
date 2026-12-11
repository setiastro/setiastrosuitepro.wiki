Finds where a lunar image sits on the Moon: which part of the surface it shows, its scale, its orientation and whether it is mirrored. It then labels the craters, maria and mountains in view and shows lunar latitude and longitude under the cursor. It works on full discs, on close-ups with no limb in the frame, and on images with no capture date.

> **Original work for SetiAstro Suite Pro** by **Franklin Marek**. A star plate solve matches an image against a star catalogue. The Moon has no catalogue to match, so the Lunar Solver predicts what the Moon looked like at the capture time and matches the image against that prediction. The prediction is rendered from NASA's laser-altimeter terrain, with real shading and cast shadows, and the Moon's measured surface brightness.

> **Workflow**<br> **Open** a lunar image (stacked, sharpened or not) and make it the active view. **Open Lunar Solver** from Analysis → Astrometry. **Check the capture time**: it is read from the image if possible. **Solve**. The labels appear on the preview, the solution is stored with the image, and **Create Annotated Image** opens a labelled copy as a new view.

## Capture time

The capture time sets the libration (which edge of the Moon is tipped toward us) and where the Sun is. It is read, in this order, from:

- the `DATE-OBS` (or `DATE-BEG`) FITS keyword, which is UTC;
- a WinJUPOS-style file name such as `2023-05-01-0129_8`, which is UTC;
- a SharpCap capture folder and file name such as `2023-05-01/Moon/20_29_48_...`. SharpCap names these in **local time**, so the time is converted with this computer's time zone;
- the camera's EXIF capture time (`DateTimeOriginal`). EXIF's plain modification time is deliberately ignored, because it records when the file was last processed, not when it was captured.

The time box is always in **UTC**. An hour or two of error barely matters: the Sun moves about half a degree per hour on the Moon. If you know only the date, enter it with any time. When a full disc does not fit the time entered, the solver reads the Sun angle from the disc's shading, searching a day and a half either side of that time, and solves for the time the lighting shows. The result then says **read from the lighting** and shows the time you entered beside it.

> **No date?** Check **Date unknown**. The solver then needs no Sun angle at all. After band-pass filtering, a photo of the Moon is a mix of three fixed maps (the albedo times each component of the surface's tilt), and the mix itself is the Sun's direction. With a limb in frame, every rotation, both mirror states and a grid of librations are compared around the limb at once; otherwise surface features suggest placements. Each candidate is scored by how much of the photo the three maps explain, and the libration and Sun angle come out of the winning fit. The result reports the libration, the Sun's colongitude and the phase. The colongitude is measured well when the field shows the terminator; otherwise it is marked approximate. The very first blind solve also builds a search index (about 15 MB, kept with the reference maps), which adds about half a minute once. A **crescent** cannot be solved without a date: nearly all it shows is the limb and the terminator, which this search leaves out, and the limb is where the unknown libration moves the surface most. Enter the date instead; for a full disc any time on that date will do.

## Observing site

The Moon is close enough that where you stand on Earth shifts its libration by up to about 1°. The site is taken from What's In My Sky the first time and can be edited here; longitude is east-positive. Without a site the Earth's centre is used, and the fit corrects the libration when the image shows that it is off (most visibly near the limb).

## Image scale

Fields smaller than about 200 km hold too few surface features for the feature search to find them. With the image's scale known (arcseconds per pixel), the solver instead tries every rotation and both mirror states at every position on the near side and keeps the placement the Sun-free maps explain best. The scale is read from the image's FITS header when it has one (a WCS, a pixel-scale keyword, or the pixel size and focal length), otherwise it is taken from your last solve: uncheck **Image scale** if this image came from a different telescope or camera. The scale is only used when the ordinary search fails, so a wrong value costs time, never a wrong answer. This search takes about half a minute. Fields under about 140 km are too small even for it and are not searched this way.

## How it solves

- **Full disc** (the limb's centre is inside the frame): the lit limb is fitted with a circle, ignoring the terminator. Rotation and mirroring are then found by correlating the image with the predicted Moon around that circle. A crescent shows too little surface for that, so its rotation comes from the direction its lit side faces, tried in both mirror states. The patch matching then runs at twice the image's scale, because a thin crescent only holds small patches.
- **Close-up**: the image is located on the predicted Moon by feature matching, trying both mirror states and several scales.
- **No date**: candidate placements come from the limb (rotation, mirror and libration searched together by Fourier transforms) and from surface features. Each is scored by the fraction of the photo the three Sun-free maps explain, then polished in position, rotation, scale and libration.
- **Refinement** (always): hundreds to thousands of small patches are matched against the prediction. A perspective model of the Moon, including LOLA terrain heights, is then fitted to them. The model's parameters are the disc centre, radius, rotation, mirror and a libration correction.

A result is accepted only when it clearly beats the mirrored and next-best placements, uses at least 40 surface matches, and fits tightly. An undated result must also explain at least 20 % of the photo, and two and a half times more than any other placement. Otherwise the solver says it failed and changes nothing. It never returns a placement it isn't sure of.

## Results

| Field | Meaning |
|---|---|
| Fit | Number of surface matches and their RMS residual in pixels. Under about 1 px is typical. |
| Confidence | How much of the band-passed photo the Moon's albedo and slope maps explain at this placement, under the best-fitting Sun. 50–90 % is typical for a sharp image. After an undated solve, the runner-up is the best other placement the search found, usually a few percent. |
| Scale | Arcseconds per pixel (dated solves) and kilometres per pixel at the centre of the disc. |
| Lunar north | Direction of the Moon's north pole in the image, clockwise from up. |
| Mirrored | Yes when the image is a mirror image of the sky, for example from a star diagonal. |
| Libration | The point on the Moon directly facing you (sub-Earth point). |
| Sun | Colongitude and the sub-solar point. After a blind solve of a field far from the terminator it is marked approximate. |
| Phase | Waxing or waning, crescent, quarter or gibbous, the fraction of the disc lit, and the phase angle (Sun–Moon–observer). |
| Frame centre | Selenographic latitude and longitude at the centre of the image. |
| Solved for | The capture time used. When the lighting did not match the time entered, this is the time the lighting shows, to about an hour, followed by the time entered. |

The solution is stored with the image as `LUN*` header keywords (centre, radius, rotation, mirror, observer distance, the body-to-sky matrix and the Sun vector). Saving keeps them: in the header of a FITS file, and in the metadata SASpro embeds in TIFF, PNG, JPEG and XISF files, so reopening the file brings the solution back (WebP files keep no metadata). Other tools, such as 3D Projection's lunar relief, reuse it without solving again. SASpro's own geometry tools carry it along: flips, 90° and free rotations, rescaling, canvas resizing and crops (rotated ones too) move the solution with the pixels, and Undo restores the old one. A keystone (perspective) crop cannot be followed and removes it; so does resizing the image in another program. Solve again after either.

## Labels and coordinates

Names come from the IAU's approved lunar nomenclature: 1,615 named craters, the maria, mountains, valleys and rilles, and 7,064 lettered craters such as Copernicus A. Crater rims are drawn as they really appear, foreshortened toward the limb; **Crater circles** in the right column hides them and keeps the names. **Smallest feature** sets how wide a feature must be in the image to get a label. Rilles, ridges and crater chains are off by default, because their listed size is their length and they crowd a full-disc view. Lettered craters and features on the unlit side are off by default too. The preview also skips craters smaller than about 9 screen pixels, and any label that would overlap a bigger feature's label. The annotated image also skips overlapping labels, but has no screen-size limit beyond **Smallest feature**. Move the mouse over the preview to read latitude, longitude and the name of the feature under the cursor.

**Spacecraft landing sites** are marked with a pink target and the mission's name and year: the Apollo, Surveyor, Luna and Lunokhod, Chang'e, Chandrayaan-3, SLIM, Intuitive Machines and Blue Ghost landers. Hover over one for the country and kind of mission. Positions are measured from Lunar Reconnaissance Orbiter images, to within tens of metres, except Luna 9 and Luna 13, which have never been found from orbit: theirs are the positions announced at the time and may be tens of kilometres off.

## Measuring distances

Press **Measure** under the preview and drag across the image, for example from one rim of a crater to the other. Or hold **Shift** and drag at any time. Every drag adds another ruler, so you can measure several features at once. Each ruler shows its distance along the Moon's surface. The line under the preview describes the ruler under the mouse, or the last one you touched (drawn brightest): its length in pixels and the latitude and longitude of both ends. Drag an end of a ruler to adjust it, or its line to move it whole. Holding Shift always starts a new ruler, even from the end of another. Right-click a ruler for **Copy the measurement** and **Delete this ruler**; the menu also has **Copy all measurements** (one line per ruler) and **Clear all rulers**. Rulers stay put while you zoom and pan, so you can zoom in to place each end precisely. **Create Annotated Image** draws the rulers into the copy with their lengths, and the Lunar Solver window stays on your image with the rulers still in place, so you can adjust them and make another copy.

The distance is the great-circle distance between the two points of the surface that the ends of the ruler sit on, so foreshortening is taken into account. Multiplying pixels by the km/px in the results is right only at the centre of the disc. On Copernicus, about 30° from the centre of the disc in a 2025 close-up, the flat scale reads 85 km, while the ruler reads 96.1 km, the IAU diameter. Points are placed on the 1737.4 km sphere, so the height of a crater rim is not included; it matters only very close to the limb. Before a solve, the ruler measures in pixels.

**Height profile.** Press **Profile** next to Measure to see a cross-section of the terrain under the ruler: the ruler under the mouse, or the last one you touched. Its ends are lettered **A** and **B** on the image, and a panel at the bottom right of the preview plots the height (km, LOLA) against the distance along the surface from A to B, filled in the same colours as the Elevation overlay. The lowest and highest points are marked with their heights, the line under the panel gives how far apart they are (a crater's depth from rim to floor, or a mountain's height above its plain), and the corner states how much the heights are stretched to fit the panel. The panel follows the ruler while you drag it. With heights worked out, the line under the preview also gives the height at both ends of the ruler and its lowest and highest point, and right-clicking a ruler offers **Copy the height profile (CSV)**: distance, height, latitude and longitude every few pixels, ready for a spreadsheet. **Create Annotated Image** letters the first four rulers A–B, C–D and so on, and draws a profile panel for each. The heights come from the same terrain as the Elevation overlay, which does not have to be switched on.

## Maria

Three checkboxes in the right column, under Create Annotated Image, control the outlines; all three are on by default. **Crater circles** draws the rim of each labelled crater in yellow; turn it off to keep the names without the circles. Beside it, **Maria borders** outlines the lunar maria in blue, and below them **Tint the maria blue** fills the maria with a light blue, so you can see where the dark lava plains end and the highlands begin. The borders and the tint work independently. Both come from the LROC global map of the maria (Nelson et al., 2014), traced on Lunar Reconnaissance Orbiter Camera mosaics and colour ratios at 1:200,000 to 1:500,000 scale; SASpro ships it simplified to about 0.3 km. Maria that touch, such as Mare Imbrium and Oceanus Procellarum, are merged into one region. Gaps in the tint are highland islands and crater ejecta inside a mare, such as the bright ejecta around Copernicus. The dark volcanic ash near Rima Bode is not mare lava and stays clear, even though it is darker than the maria around it. The map covers 65°N to 65°S, which takes in every mare on the near side.

Only the sunlit part is tinted and outlined unless **Label the unlit side too** is checked. The tint stops at the terminator of a smooth sphere, so within a degree or two of it, where the low Sun leaves the plains nearly black, it can still cover dark ground. After an undated solve whose Sun direction is only approximate, the whole visible disc is tinted. **Create Annotated Image** follows all three checkboxes.

## Elevation

Check **Elevation** (right column, under Create Annotated Image) to colour the Moon by height and draw contour lines, so you can read how high or deep a feature is. The heights are NASA's LOLA terrain, in kilometres above the 1737.4 km reference sphere, the datum LOLA uses: maria lie around −1 to −2.5 km, crater floors lower, highlands and rims higher. Each pixel gets the height of the exact point of the surface it sees, found the same way 3D Projection's lunar relief finds it, so near the limb the colours sit on the right side of a mountain. A full disc uses the 1.9 km global terrain; close-ups use the 0.47 km detailed terrain of their area, downloaded the first time (about 12 MB per 4° band of latitude) and kept. The heights are worked out in the background, in a few seconds.

- **Colour** sets how strongly the colours cover the image, from purple (lowest) through blue, green and yellow to red and white (highest). The image's own shading shows through, so craters and ridges stay visible. At 0 only the contour lines are drawn. The colours span the image's own range of heights (the lowest and highest 1 % left out, so one deep pit does not wash out the rest), shown in the scale at the bottom left.
- **Contour lines** join points of equal height. **Auto** spaces them about a dozen to the image's range of heights, and wider apart where steep slopes would crowd them (a full disc gets 1 km lines, a close-up 250 m). Every fourth or fifth line is bold and labelled with its height in km; when there are only a few lines, every line is labelled. The lines follow the terrain smoothed by about 1 km, so a contour at a mare's own level does not trace every metre of noise.
- Move the mouse over the preview to read the **height** under the cursor in the line below it.

**Create Annotated Image** draws the colours, the contour lines with their labels and the colour scale into the copy, at the image's full resolution.

## Reference data

On first use the solver downloads about 50 MB once:

- the **LOLA LDEM\_16** global terrain model (NASA LRO Lunar Orbiter Laser Altimeter, PDS Geosciences Node), 16 pixels per degree, about 1.9 km per pixel;
- the **Clementine UVVIS 750 nm** albedo mosaic (USGS Astrogeology map server), same resolution.

The IAU feature names (USGS Gazetteer of Planetary Nomenclature) and the LROC map of the maria ship with SASpro.

**Detailed maps.** A small, sharp field (finer than about 1.2 km per pixel) that cannot be confirmed on the 1.9 km maps is matched again on maps of its own area at 64 pixels per degree, about 0.47 km per pixel: **LOLA LDEM\_64** terrain and the same Clementine albedo. Each area is downloaded the first time a solve needs it (about 12 MB for a 4° band of latitude) and kept, so nothing is fetched twice. To solve small fields without an internet connection, for example at a dark site, press **Download for Offline Use** in the **Detailed maps** box at the bottom right while you are online: it fetches the whole near side, about 690 MB. Cancel at any time; what has been downloaded is kept and the button continues from there.

> **Limits.** The everyday reference maps resolve about 2 km and the detailed maps about 0.5 km. Very small, very high-magnification fields with little structure may not solve, and neither may a stretch of featureless mare. Earthshine-lit night sides are not modelled.

## Credits

> **Lunar Solver** is original SASpro work by **Franklin Marek**: the ephemeris-driven reference renderer (LOLA relief, Clementine albedo, lunar-Lambert shading and cast shadows), the perspective Moon model with terrain heights and libration correction, the limb, feature and patch matching, the lighting-independent search for undated images, and the IAU label overlay. It builds on published work: <br><br> **Shading under unknown lighting:**
>
> - **Every lighting is a mix of three maps** — Shashua, A. (1997). “On photometric issues in 3D visual recognition from a single 2D image.” *International Journal of Computer Vision* 21(1–2), 99–122. Without shadows, any image of a matte surface is a linear combination of its albedo-scaled surface-normal components. The undated search scores placements with that combination, and the fitted combination is the Sun's direction.
> - Belhumeur, P. N. & Kriegman, D. J. (1998). “What is the set of images of an object under all possible illumination conditions?” *International Journal of Computer Vision* 28(3), 245–260.
> - Woodham, R. J. (1980). “Photometric method for determining surface orientation from multiple images.” *Optical Engineering* 19(1), 139–144 (photometric stereo).
>
> **Lunar photometry:**
>
> - **Lunar-Lambert function** — McEwen, A. S. (1991). “Photometric functions for photoclinometry and other applications.” *Icarus* 92(2), 298–311. Used to shade the reference renders.
>
> **Data:**
>
> - NASA LRO Lunar Orbiter Laser Altimeter, LDEM\_16 and LDEM\_64 global terrain models (PDS Geosciences Node).
> - Clementine UVVIS 750 nm albedo mosaic (USGS Astrogeology), at 16 and 64 pixels per degree.
> - IAU Gazetteer of Planetary Nomenclature (IAU WGPSN / USGS).
> - **Maria** — Nelson, D. M., Koeber, S. D., Daud, K., Robinson, M. S., Watters, T. R., Banks, M. E. & Williams, N. R. (2014). “Mapping lunar maria extents and lobate scarps using LROC image products.” *45th Lunar and Planetary Science Conference*, abstract 2861. The LROC global mare boundaries (NASA PDS, LRO Camera team, Arizona State University), merged where maria touch and simplified to 0.3 km.
> - **Landing sites** — Wagner, R. V. et al. (2017). “Coordinates of anthropogenic features on the Moon.” *Icarus* 283, 92–103, and later Lunar Reconnaissance Orbiter Camera (LROC) releases for Chang'e 4, 5 and 6, Chandrayaan-3, SLIM, IM-1, IM-2 and Blue Ghost. Luna 9 and Luna 13: positions as announced (NASA NSSDCA).

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
