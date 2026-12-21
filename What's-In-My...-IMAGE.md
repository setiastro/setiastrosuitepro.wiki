> **The exploration tool for the science in your image.** Load a plate-solved astronomical image (or let SASpro solve it), search the whole frame or a region you draw, and WIMI asks SIMBAD, the catalogs installed with SASpro, dozens of online catalogs (NED, VizieR, IRSA, MAST, HEASARC and more), your local Gaia library, and a local minor-body catalog to identify every object in the field — galaxies, stars, planetary nebulae, HII regions, asteroids, comets, HST footprints, SDSS spectroscopic redshifts, GLADE+ distances, and the rest. Then the real science starts: a **3D distance model** that places every object in RA/Dec/distance space on the image plane, a **Hertzsprung-Russell diagram** built from Gaia XP synthetic photometry with Curtis 2020 Teff, a **Star Spectra** page that puts each star's cutout beside its Gaia XP spectrum, a **collage** of 128×128 cutouts of every object labeled with its physical properties, and an 11-column results tree beside a card for the selected object with SIMBAD, NED, Telescopius and Aladin links.

> **Three pillars of exploration.** First: **identify what's in your frame** from SIMBAD, SASpro's own catalogs and as many online catalogs as you tick, cross-matched into one row per object. Second: **visualize the geometry** in 3D — see how the foreground stars sit against the background galaxies in your image plane, in light-years. Third: **plot the physics** — a real H-R diagram of every star in your field, built from Gaia XP spectra when they're available (B/V synthesized from Johnson filter curves; Teff from blackbody fits to the XP continuum or the Gaia-native Curtis 2020 BP-RP relation). This isn't a cataloging tool. It's a bridge from your image to the published science.

## 1. The layout

- **Toolbar** (across the top) — Load Image File, Load from View, AutoStretch; zoom in, zoom out, 1:1, fit, and the crosshair toggle (off/thin/gap/rings); **Sky Chart** (draws the sky chart over the image; its arrow picks the layers); **Export** (Save Annotated Image, Push Annotated to View, Save Collage of Objects, Star Spectra Collage, Save Results as CSV, Save Plate Solved Fits, Copy RA/Dec to Clipboard); 3D Distance Model, H-R Diagram, Star Spectra, Legend; Settings and Reset at the right.
- **Sidebar** (left) — the Community Atlas banner, then three tabs. **Search**: Search in (Whole image / Region), the Search button, Deep Search with its ⋯ catalog-list button, the local-Gaia and magnitude-limit options, progress with Stop, the status line, the Display options (Show Object Names, Show Active Object Name, Show Visible Objects Only, Clear Results) and the MAST search under Observations. **Object Types**: the OTYPE filter tree with Toggle All, Save List and Load List. **Minor Bodies**: the asteroid and comet search. Under the tabs: the RA/Dec/orientation readout and the mini-preview with its draggable green viewport box.
- **Catalog list** (opened by ⋯ beside Deep Search) — every catalog Deep Search can ask, grouped, with ready-made sets and, after a search, how many objects each one returned.
- **Center** — the main image preview with Show Annotation Tools and the hidden annotation toolbox under it, and below it the results: the Objects Found count, a filter box, and the results tree with 11 sortable columns.
- **Object card** (right) — the selected object's names, type, magnitude, size, redshift, parallax and distance, the catalogs that found it and its other names, with SIMBAD, NED, Telescopius, Aladin, Copy and Zoom to buttons.

## 2. Loading an image

Two paths in:

- **Load Image File** — standard file dialog. FITS, XISF, TIFF, PNG, JPG all supported.
- **Load from View ▾** — pick any image already open elsewhere in SASpro. The dropdown lists every active document by title; selecting one brings its pixels and metadata into WIMI without a disk round-trip. You can also drag an image's ⧉ tab onto Load from View or onto the main preview.

WIMI looks for a WCS solution in this order: (1) `wcs_header` in the document metadata if a solver has already written one; (2) `original_header` if it contains valid WCS keywords; (3) for XISF files, a reconstructed FITS header built from the `FITSKeywords` and `LinearTransformationMatrix` blocks; (4) finally — auto-solve via the shared plate solver (ASTAP first with any seed data, then Astrometry.net blind). The Force Blind Solve button in Settings always does step 4 regardless.

> **No usable WCS, no science.** SIMBAD queries, markers, measurements, 3D model, H-R diagram, minor-body search — all of it depends on being able to map pixels to sky coordinates. If auto-solve fails, SASpro says so and asks you to solve manually. A header with WCS keywords that fails sanity checks (missing `CTYPE`, SIP coefficients without matching orders, non-numeric values from a bad card parse) gets sanitized where possible or stripped of SIP if the distortion polynomial is inconsistent.

## 3. Defining a search region

Hold Shift and drag in the main preview to draw the search circle; when you let go, the status line shows its center RA/Dec and radius in arcminutes. Shift+drag again to redraw it. Drawing a circle sets **Search in** to **Region**, and Search and Deep Search then look only inside it. With **Whole image**, they ignore the circle and search a radius that reaches from the image center to the corners (so the whole field is covered, including edge objects). The MAST search always uses the circle; the minor-body search has its own **Search scope** (Defined Region or Entire Image) in the Minor Bodies tab.

## 4. Search: SIMBAD and SASpro's catalogs

The **Search** button asks SIMBAD and the catalogs installed with SASpro (OpenNGC, Sharpless, LBN, LDN, Abell, Arp, vdB, Cederblad, RCW, dark nebulae, bright stars and more) at once, and merges their answers into one row per object. The catalogs run in parallel; the progress bar counts them and **Stop** keeps what was found so far.

SIMBAD is asked with one **TAP query** on BASIC joined with its flux table, returning RA, Dec, main\_id, OTYPE, spectral type, parallax, redshift, major/minor axis + position angle and B, V and G magnitudes for every object in the search circle. Only the object types ticked in the Object Types tab are asked for. If the SIMBAD server does not answer, its mirrors are tried; if SIMBAD stays unreachable, the other catalogs still fill the tree and the catalog list marks SIMBAD as failed.

> **Oriented ellipse markers.** For every SIMBAD object with major axis + minor axis + position angle (galdim\_majaxis, galdim\_minaxis, galdim\_angle), WIMI draws a proper oriented ellipse at the sky position angle, converted through the WCS so image rotation, flip and parity are all handled. A circular galaxy stays circular; an edge-on spiral at PA = 42° shows the correct 42° on your image regardless of what your rotator was doing. Objects without PA data fall back to a fixed screen-space circle (6 pixel radius, cosmetic — same visible size no matter how far you zoom in).

## 5. Object types and search options

The **Object Types** tab holds the OTYPE filter tree: 13 hierarchical categories expand into individual SIMBAD type codes, and only the ticked types are searched and shown. Each category has a swatch color that becomes the marker color on the image:

- **Transient & Explosive** — SN, SNR, GWE, GRB, novae, microlensing
- **High-Energy / X-ray / γ-ray** — X-ray sources, pulsars, BH candidates
- **Radio & Sub-mm** — Radio sources, masers, HI, molecular lines
- **IR / Optical / UV** — Band-defined sources
- **Gravitational Lensing** — Lenses, lensed images, microlens events
- **Stars & Stellar** — All stellar objects: WD, BD, AGB, HB, pre-MS, peculiar
- **Binaries & Variables** — EB, CV, X-ray binaries, Cepheids, RR Lyr, Miras
- **Clusters & Associations** — Open, globular, stellar streams, moving groups
- **Nebulae & ISM** — PN, HII, dark, reflection, molecular clouds, HH objects
- **Galaxies & AGN** — All galaxies and active nuclei: Seyfert, QSO, blazars
- **Large-Scale Structure** — Clusters, groups, superclusters, voids
- **Regions & Clouds** — Composite objects, defined sky regions
- **Errors & Artefacts** — Catalog errors, unknown candidates

Click **Legend** to edit any category color — the swatch and all its markers update immediately. Use **Toggle All** / **Save List…** / **Load List…** to persist your preferred filter sets as JSON files — share them between workstations or with collaborators.

The **Augment search with local Gaia** checkbox (Search tab) adds Gaia stars from your installed astrometric library (DR4 or DR3; see the Gaia Library docs) that the other catalogs don't return. Essential for faint fields where most of what you imaged isn't in SIMBAD. A Gaia star at the position of a star already found merges into that row instead of adding a duplicate. **Limit by magnitude** drops every result fainter than the limit (and any result with no magnitude) without searching again. Local Gaia carries no color photometry (only G + parallax from the astrometric band), so these sources are flagged `GaiaLocal` and skipped by the H-R diagram when color is required.

## 6. Minor Planets & Comets

WIMI ships with a local SQLite catalog of 1.4M+ asteroids and \~4,000 comets. First-run flow, in the **Minor Bodies** tab:

1. Click **Download Catalog** — automatic download from the SetiAstro mirror (\~350 MB). The ▾ menu offers Force Re-download, Install from Local File (for macOS Python builds that hit SSL cert errors), and Open Download Page in Browser.
2. Set **H limits** — absolute magnitude cuts for asteroids and comets. Default: H ≤ 20 for asteroids, H ≤ 15 for comets. Lower limit = more objects, slower search.
3. Set **Max counts** — ceiling on how many of each kind to compute. Even with H limits, you can cap it.
4. (Optional) **Target** — type a designation like "584" or a name like "Semiramis" or "C/2023 A3" to search for that one object specifically. Bypasses the H and count limits.
5. Check **Observation time**. It shows the UTC time the search will use and where it came from, for example "(from DATE-AVG, the middle of the stack)". If the date is wrong or missing, click **Change…** and enter it. A time you set by hand is used until you load another image.
6. (Optional) **Time offset (hours)** — applied to observation time before computing ephemerides. Useful for sub-exposure midpoints or for scanning positions ±1 hour either side of the frame to see if an asteroid is drifting through.
7. Click **Count Objects Brighter Than Limits** to see how many are in the global catalog at your current H settings before you run a search.
8. Set **Search scope** — Defined Region (the Shift+drag circle) or Entire Image.
9. Click **Search Minor Bodies**.

> **Where does the observation time come from?** WIMI reads the image's header. `DATE-AVG`, the middle of a stack, is used as is when present. Otherwise WIMI takes the middle of `DATE-OBS` to `DATE-END`, or `DATE-OBS` (+ optional `TIME-OBS`), then `MJD-OBS`, then the WCS date, then `JD`, moved to mid-exposure by half of `EXPTIME`. Stacked masters from SASpro carry the first sub's `DATE-OBS`, the last sub's `DATE-END` and their midpoint as `DATE-AVG`. Masters made with earlier versions carry the time the stack was made instead, so set their time with **Change…** or restack them. If none are present, it prompts you with a date/time picker and a timezone selector set to UTC (FITS times are UTC). The entered time is converted to UTC and used as the Skyfield reference epoch. Minor-body positions are propagated to that instant from the catalog's orbital elements, so what shows up on your image is where the object actually was when the shutter was open.

Minor-body markers are drawn in the same categorical scheme as everything else. Double-clicking or right-click → Open Website on a minor body asks how to explore it: SASpro's own **Orbit Explorer** (its orbit in 3D, from the local catalog), the **JPL Small-Body Database** page, or the gorgeous 3d-asteroids.space **3D model** page (asteroids and comets go to different URL subpaths; WIMI picks the right one from the catalog kind).

## 7. Deep Search

The **Deep Search** button searches every catalog ticked in the **catalog list**; the **⋯** button beside it opens the list. The catalogs are grouped by kind (deep-sky catalogs, galaxies & quasars, star clusters, nebulae, stars, variable & double stars, supernovae & transients, infrared, X-ray, radio), each with a tooltip saying what it holds and which archive serves it: SIMBAD, NED, VizieR, IRSA, MAST, HEASARC, Gaia, TNS, AAVSO, or SASpro's own installed catalogs. **Set** ticks a ready-made set (Quick, Deep, Galaxies, Nebulae & clusters, Stars, X-ray, gamma & radio, Everything); **Rows per catalog** caps how many rows one catalog may return (star surveys return their brightest stars first). After a search, the number beside each catalog shows how many objects it returned, or whether it failed, timed out or was offline; hover it for details.

Every catalog's answers are cross-matched into one row per object, so a galaxy found by SIMBAD, NED and HyperLEDA is one row whose **Catalogs** column lists all three, with their other names under *Also known as* on the object card. Redshifts, parallaxes and sizes are filled from whichever catalog has them; the results tree shows redshift and parallax in separate columns.

## 8. MAST footprints

The **Search M.A.S.T Database** button (Search tab, under Observations) performs an astroquery cone search inside the Shift+drag circle against the Mikulski Archive for Space Telescopes — HST, JWST, Spitzer, TESS, GALEX, and the rest of the MAST holdings. Returns up to 100 observations, each with target name, instrument, and dataURL. Double-click a MAST row to open the archive portal centered on that observation. Useful for finding every published Hubble image that overlaps your frame before you spend a session on something that was already done at 10× your resolution.

## 9. The results tree

11-column sortable tree:

1. **RA** / **Dec** — object position in decimal degrees
2. **Name** — primary identifier from the best catalog that found it (SIMBAD main\_id, NGC/IC, catalog designation, Gaia source\_id, minor-body designation)
3. **Diameter** — angular size in arcminutes (galaxies, nebulae) or `N/A` for stars
4. **Type** — short OTYPE code
5. **Long Type** — human description from the SIMBAD lookup table
6. **Redshift (z)** — spectroscopic z where known, blank otherwise
7. **Parallax (mas)** — Gaia or SIMBAD parallax where known
8. **Distance** — adaptive unit (ly / kly / Mly / Gly / AU for minor bodies)
9. **Mag** — V magnitude for stars, B as fallback
10. **Catalogs** — every catalog that found the object

Click any column header to sort. Click a row to highlight that object's marker in green on the image and show it on the object card. Arrow keys walk through the tree with the main preview staying in sync. Type in the **filter box** above the tree to show only rows whose name, other names, type or catalog contain the text. Ctrl+click (Cmd+click on a Mac) or Shift+click selects several rows; the Delete key removes them.

## 10. The right-click context menu (results tree)

Right-click any object (in the tree or on the image) for the full action set:

- **Open Website** (the same as double-clicking the row or the marker) — launches the catalog-appropriate detail page: SIMBAD basic for SIMBAD hits, NED for NED hits, a NED cone search for VizieR hits, TNS for transients, AAVSO VSX for variable stars, the NASA Exoplanet Archive for planet hosts, MAST portal for MAST hits, SIMBAD coord-cone for local Gaia stars (which have no reverse index in SIMBAD), and SIMBAD by name (or a 20″ cone for positional names) for the other catalogs. Minor bodies ask how to explore them (see section 6).
- **Zoom to Object** — resets to 1:1, pads the scene so edge objects can center, and centers on the pixel.
- **Copy RA/Dec** (on the image) — the object's position to the clipboard.
- **Copy Object Information** — RA, Dec, name, diameter, type to clipboard.
- **View Gaia XP Spectrum** — opens the Gaia spectral viewer with the nearest XP source (3″ cone). Stars brighter than G 4 work without any library: their Gaia DR4 spectra come with SASpro (display only; their colours run too blue for photometry, so the H-R diagram keeps SIMBAD's colours for them). Fainter stars need an installed Gaia XP library band.
- **Delete Object** (on the image) — removes this object from results and the marker from the image. Doesn't touch the catalog. In the tree, select rows and press Delete.

## 11. Navigation & the mini-preview

The mini-preview at the bottom-left renders the whole scene (image + markers + annotations) and overlays a green rectangle showing the current main-view viewport. Drag inside the mini-preview to scroll the main view; the green box follows. Zoom controls in the toolbar: zoom in, zoom out, 1:1, fit to preview. Scrolling the wheel on the main preview also zooms, and dragging on empty image space pans.

> **The crosshair toggle button** cycles four modes: **off** → **thin** (white single-pixel full cross) → **gap** (yellow with gap in center + center dot) → **rings** (concentric circles at 30/60/100 px + thin crosshairs). Useful for aligning annotations, placing a text label on a specific object, or centering an object before pushing to a dedicated finder-chart tool.

## 12. AutoStretch

Toggle button in the toolbar. Applies `stretch_mono_image` (for grayscale) or `stretch_color_image` (for RGB) with target median 0.25 and no black clipping — the same stretch used by SASpro's AutoStretch tool across other dialogs. The *original* image data is cached when you turn it on, so turning AutoStretch off restores exactly what you loaded. Loading another image shows it unstretched, with AutoStretch off. View state (zoom, pan) is preserved across the toggle — the markers and viewport stay put while the image brightness swaps underneath.

## 13. 3D Distance Model

The headline exploration feature. Opens a Plotly interactive 3D scatter in your browser where every object with a known distance is placed in RA/Dec/distance space, with your image rendered flat as an underlying plane at the near end of the Z axis. The settings dialog offers:

- **Image plane style** — Mesh RGB Scatter (small colored dots at each pixel, blends into black background) or Smooth Grayscale Image Plane (a true surface with the mean luminance mapped to a grayscale colorscale). Mesh gives you true color at the cost of a less photographic look.
- **Resolution** — downsample the plane to N × N pixels. 500 is a good default; bump it to 1000 for a crisp image at the cost of a 4× larger HTML file.
- **Z-axis range** — Default (0 to data max), Min-Max (data range only), or Custom (hard-code limits).
- **Z-axis scale** — Logarithmic (default — spans foreground stars at tens of ly through background galaxies at Gly) or Linear.
- **Reverse Z** — Flip so distance increases downward instead of upward.
- **Object color** — Image-Based (5-pixel patch average from the image at the object's pixel, so a red galaxy looks red), Legend Color (categorical from the OTYPE map), or Solid Custom.
- **Z-Axis Height** — aspect ratio for the vertical axis (0.1 to 10, default 0.5). Below 1 compresses the Z dimension; above 1 stretches it.
- **Show Connector Lines** — thin gray lines from each object down to the image plane, so you can see which object is at what sky position.

> **What this actually shows.** The foreground stars (parallax-measured, usually a few pc to a few kpc) cluster near the image plane. The background galaxies (redshift-measured, Mpc to Gpc) float far above or below depending on the scale choice. With log Z and the default aspect ratio, you can rotate the model and *see* the empty volume between your Milky Way foreground and the Hubble flow — the thing that's really there, that a flat image completely hides. Clicking any object in the 3D view opens its SIMBAD page. The right sidebar lists every object as a clickable link.

Minor bodies are omitted from the 3D model (their AU-scale distances don't make sense on a ly axis). Objects where both parallax and redshift are unavailable are also skipped — the Z position would be undefined.

## 14. H-R Diagram

A real Hertzsprung-Russell diagram of the stars in your field. The settings dialog has the most options of any WIMI dialog because the diagram is sensitive to photometric and Teff choices:

- **Use Gaia XP synthetic photometry** — when checked (default), B and V magnitudes are synthesized from Gaia XP spectra via Johnson B/V filter curves rather than taken from SIMBAD. Consistent photometry, typically 3× more stars on the diagram. Requires the Gaia XP library to be installed.
- **Teff estimation** — Blackbody fit to XP spectrum (best, requires XP) or Ballesteros B-V formula (classic). The blackbody fit is a Planck curve least-squares against the XP continuum in 4000–8000 Å, which handles cool M dwarfs and reddened stars better than the color-only relations.
- **Star color mode** — Realistic (blackbody temperature → sRGB via the Tanner Helland approximation), Spectral class (O/B/A/F/G/K/M color coded), or Solid Custom. Realistic looks closest to what you'd see; spectral class makes the main sequence clearly structured.
- **Flag spectral outliers** — stars where the XP blackbody Teff and the color-derived Teff disagree by more than a factor of 2 (carbon stars, emission-line stars, peculiar atmospheres) are drawn as open triangles instead of filled dots so they stand out.
- **Background** — the standard HR diagram reference image (so the main sequence, giants, white dwarfs are visible as background structure) or solid black.
- **Axis range** — Default (−0.3 to 2.25 in B-V, −9 to 19 in M\_V, matching the reference image) or Custom. Auto-extend widens the window if your field has stars outside the default range (brown-dwarf territory).
- **Include Sun** — adds a gold star at B-V = 0.66, M\_V = 4.8 for reference.
- **3D CMD options** — also open a 3D color-magnitude diagram (B-V, M\_V, distance) in a second browser tab, and add an **Open 3D CMD** button to the H-R page that reopens it (the 3D page is written beside the H-R page as `<name>_cmd3d.html`). Distance axis in parsecs or light-years, linear or log, auto range or custom.

> **What the H-R diagram tells you.** Every dot is a star in your field with usable photometry and parallax. The main sequence runs diagonally from top-left (hot blue stars) to bottom-right (cool red dwarfs). Giants branch up and to the right. White dwarfs sit alone in the bottom-left. For a globular cluster field, you'll see the main-sequence turnoff that encodes the cluster's age. For a nearby open cluster, you'll see tight sequences at the cluster distance. For a random extragalactic field, mostly foreground main-sequence stars with scatter. The **rejected sources** panel below the diagram lists stars dropped because their synthesized color was bluer than any real star — usually blends, bad photometry, or reddening errors you'd want to investigate before trusting them.

The 3D CMD view adds the distance dimension. Faint reference planes at round distances help orient. Rotate it to see cluster membership — a true cluster shows as a tight 2D sheet in B-V/M\_V at a single Z, while field stars scatter in distance.

## 15. Star Spectra

**Star Spectra** (toolbar, or **Export → Star Spectra Collage…**) puts each star's cutout from your image beside its Gaia XP spectrum, on a page in your web browser: how the star looks in your data, next to the light Gaia measured from it between 336 and 1020 nm. It needs a plate-solved image and an installed Gaia XP library band (see the Gaia Library docs); the stars brighter than G 4 that come with SASpro are included too. Where **View Gaia XP Spectrum** (section 10) shows one star, Star Spectra shows the whole field at once.

The dialog asks which stars, and how many:

- **Stars** — *Stars in the search results*: the stars Search or Deep Search named that have an XP spectrum (run a search first). *Brightest Gaia XP stars in the image*: every library star inside the frame, brightest first; the ones the search found still carry their names. The library holds stars down to about G 17 (G 15 in a Gaia DR3 library).
- **At most** — 1 to 500 stars (100 by default). The brightest are kept when there are more.

Click **Open Page**. Both choices are remembered. If none of the search results has a spectrum (a field of faint galaxies, say), WIMI offers to show the brightest stars instead.

### The page

- **Cards** — one per star, numbered by brightness: the 128×128 cutout with a crosshair, its spectrum beside it (peak = 1), a colour swatch, the name, and a line with G, the catalog spectral type, the temperature and the distance when they are known. Hover a name to see the star's other names.
- **Sort** — Brightness, Temperature (hottest first), Colour (B−V), Distance, Name, or Position in the image (top to bottom in six bands, left to right within each). **Search names** keeps only stars whose name, other names, Gaia source ID, spectral type or object type contain the text; press `/` to jump to it.
- **Size** sets the card size; **Zoom** magnifies the middle of each cutout up to 4× for small stars. **Lines** marks Hβ, \[O III\], Hα, \[S II\] and the Ca II triplet on every spectrum; **Crosshairs** shows or hides the cutout crosshairs.
- **Map** — the whole image with each star's number on it. Hover a card to find its star on the map, or hover a number to find its card; click a number to scroll to the card, double-click it to open the star.
- **One star, full size** — click a card. The spectrum is drawn in physical flux (W m⁻² nm⁻¹) with its error band; hover it to read the flux at any wavelength. Beside it: the Gaia source, other names, the SIMBAD object type and catalog spectral type, G, then V, B−V and V−R synthesized from the XP spectrum, the estimated temperature and class, parallax and distance, RA/Dec, the position in the image, the wavelength where the spectrum peaks, how far the search result lay from the Gaia star, and an **Open in SIMBAD** link. The arrow keys step through the stars in the current order and search; Esc closes.
- **Compare** — ☆ on a card (or **Pin for Compare** in the full-size view) pins a star; **Compare (n)** overlays the pinned spectra in different colours, scaled *Peak = 1*, *1 at 550 nm*, or as *Flux*. Click a name in the legend to unpin it; **Clear** unpins them all.
- **Save JPG / Save PNG** — the collage exactly as shown: the same order, search, size, zoom, lines and crosshairs, with the map when it is shown. **Save Page** saves the page itself as one self-contained HTML file. It needs no network and no SASpro, so it can be mailed or archived.

> **The cutouts are the image as WIMI shows it.** Turn on AutoStretch before opening the page if the image is linear, or the stars will be dark. The page opens from a temporary file, so use **Save Page** to keep it. The swatch beside each name is the colour the XP spectrum has to the eye (CIE 1931, sRGB, brightness removed), for comparing with the star's colour in your image.

> **Reading the spectra.** Hot stars peak in the blue and fall toward the red; cool stars rise into the red and near-infrared, and the coolest show broad molecular dips. Hβ and Hα absorption is strongest in A stars, and the Ca II triplet near 850 nm stands out in cool stars. XP spectra are low resolution (sampled every 2 nm, with a resolving power of only about 30 to 100), so lines show as broad shallow dips, never sharp lines. Temperatures are estimates from the colour with no reddening correction, so a reddened star reads cooler than it is; above about 12,000 K the colour stops changing, so hotter stars show as "> 12,000 K". See 22.17 for how stars are matched and the numbers derived.

## 16. Save Collage of Objects

**Export → Save Collage of Objects…** writes a grid of 128×128 pixel cutouts, one per object, each labeled with your choice of: Name, RA, Dec, Short Type, Long Type, Redshift, Parallax, Distance. Checkboxes let you pick which fields to show, and the vertical spacing between patches is computed from the field count so text never overlaps. Rendered by PIL as a PNG/JPEG/TIFF ready for publication, a talk, or just a personal keepsake of "look what's in this frame".

## 17. Annotations

Click **Show Annotation Tools** (under the image) to reveal the annotation toolbox: Draw Ellipse, Freehand (Lasso), Draw Rectangle, Draw Arrow, Place Celestial Compass, Add Text, plus Select Color, Select Font, Undo, Clear Annotations, and Delete Selected Items (which removes the selected result rows, not drawings).

> **Modifier keys drive annotation input** (Cmd and Option instead of Ctrl and Alt on a Mac). Pick a tool, then Ctrl+drag to draw an ellipse, rectangle, arrow (its head is where you let go) or freehand line, or Ctrl+click to place text or the compass. Alt+drag measures a celestial distance: press at one point, let go at the other, and WIMI draws a green dashed line with a label showing the angular distance in degrees:arcminutes:arcseconds. Shift+drag still draws the search circle. Drag on empty space to pan.

The **Celestial Compass** tool places a red N arrow and blue E arrow at the clicked point, computed from the WCS CD matrix determinant for parity and `CROTA2` or an inferred value for orientation. A WCS sanity check verifies the arrows actually point north and east by probing 3 pixels along each arrow and checking which direction Dec/RA actually increase — if the inferred direction is wrong (which happens with unusual CD matrix combinations), the arrow is flipped automatically. So the compass is correct even when the orientation value in the header is misleading.

**Export → Push Annotated to View** sends the fully annotated image back into SASpro's document system as a new view, so you can save it in any supported format, apply further processing, or push to a project. **Export → Save Annotated Image…** writes a PNG/JPEG/TIFF file directly (full or cropped to current viewport). Both exclude the search circle from the output.

## 18. Save Plate Solved FITS

**Export → Save Plate Solved Fits…** writes a FITS file with the current WCS header merged into the original. Choose 8-bit, 16-bit, or 32-bit float. Color is preserved in the correct (plane, y, x) axis order. This is the fastest way to turn a loaded JPEG with a successful blind solve into a FITS that other astronomy software can consume.

## 19. Community Atlas banner

Right after a successful WCS load, WIMI fetches the Seti Astro Community Atlas footprint catalog in the background. If any published image overlaps your field, a green banner appears in the left panel: "🌌 N community images overlap this field". Click **View in Sky Atlas →** to open the atlas at your image's center RA/Dec. Context before you publish: see who else has imaged this region, at what depth, and whether your frame adds something new.

## 20. Workflow recipes

> **First light on a new target.** Load the image. Wait for auto-solve to finish (status line). Leave Search in on Whole image, or Shift+drag a circle around your main subject. Pick a reasonable OTYPE filter set in the Object Types tab (defaults are fine). Click Search. The tree populates with everything in your frame. Click the brightest unknown to read its card, or double-click it to open its SIMBAD page.

> **Faint-star science field.** Install the Gaia astrometric library band in Settings. In WIMI's Search tab, tick "Augment search with local Gaia". Click Search. The tree now includes thousands of Gaia sources below the SIMBAD depth, with parallax and G magnitude. Perfect for making an H-R diagram of a sparse open cluster or for computing proper-motion-aware astrometry.

> **Asteroid hunt tonight.** Download the minor-body catalog if you haven't. Set asteroid H ≤ 18 (bright enough to actually detect at amateur apertures). Set max asteroids 50,000. Load tonight's frame — DATE-OBS gets read automatically. Click Search Minor Bodies with scope "Entire Image". Every known asteroid at your epoch pops onto the image at its ephemeris position. Compare to the actual pixels — anything suspicious that doesn't have a marker is a candidate.

> **Make a real H-R diagram.** Install at least the Gaia XP G ≤ 15 band in Settings. Load a cluster image. Shift+drag a tight circle around the cluster. Click Search with Augment search with local Gaia ticked. Click H-R Diagram. Pick "Blackbody fit to XP spectrum" for Teff, "Realistic" for colors. Open the HTML — the main sequence of your cluster appears as a tight band, usually offset vertically from the reference HR image by the cluster distance modulus. The 3D CMD view shows the cluster as a sheet in distance space.

> **See your stars' spectra.** Install a Gaia XP library band. Load the image and turn on AutoStretch. Click Search. Click Star Spectra, keep "Stars in the search results", and click Open Page. Sort by Temperature to run from the hottest stars to the coolest, tick Lines to see the Balmer lines, and pin a hot, a Sun-like and a cool star for Compare. Save JPG for a one-image summary of the stars in your frame, or Save Page to keep the whole explorable page.

> **Scientific collage for a paper.** Search, then Deep Search the field. Enable Show Object Names. Export → Save Annotated Image (Full). Export → Save Collage of Objects with Name + Distance + Type + Redshift. Export → Save Results as CSV. You now have four publication-ready artifacts: the annotated image, the collage, the data table, and the WCS-stamped FITS. Add a 3D Distance Model HTML as supplementary material.

> **Extragalactic field redshift check.** Load the image. Shift+drag a wide region (or search the whole image). Open the catalog list with ⋯, pick the Galaxies set, and click Deep Search. Sort the tree by Redshift (z) column descending. Every object with a spectroscopic z shows up at the top. The 3D Distance Model will then span cosmological distances — ideal for a wide-field "deep look" write-up.

> **Minor-body time-series check.** Load the frame. Set a small positive Time offset (hours), say +1. Search Minor Bodies. Note the asteroid positions. Change the offset to −1 and search again. The marker shifts show the direction of orbital motion for each — useful for confirming a candidate detection by predicting where it should be in your next frame.

> **Already published?** Watch the Community Atlas banner after plate solve. If it says "3 community images overlap this field", open the atlas and look — maybe someone's covered this same region at your telescope's depth and you can learn from their approach. Also click Search M.A.S.T Database to see if HST or JWST has covered it (and at what wavelength) before planning a long integration.

## 21. Credits

> Written by Franklin Marek as part of [SetiAstro Suite](https://setiastro.com).<br><br> **Catalogs & databases.** Simbad astronomical database and VizieR catalogs operated by the Centre de Données astronomiques de Strasbourg ([CDS](https://cds.unistra.fr)). TAP queries follow the Simbad4 and VizieR protocols. Among the catalogs Deep Search can ask (each one's tooltip in the catalog list says what it is and which archive serves it): 2MRS (Huchra et al. 2012), 6dFGS (Jones et al. 2009), SDSS, GLADE+ (Dálya et al. 2022), HyperLEDA (Makarov et al. 2014), 2MASS (Skrutskie et al. 2006), Gaia (Gaia Collaboration), Pan-STARRS DR1 (Chambers et al. 2016), and NED, IRSA and HEASARC services. MAST cone search via the [Mikulski Archive for Space Telescopes](https://mast.stsci.edu) operated by STScI.<br><br> **Minor bodies.** Orbital elements from the Minor Planet Center. Ephemeris propagation via **Skyfield** (B. Rhodes). Local SQLite catalog format and update pipeline developed for SASpro.<br><br> **Gaia synthetic photometry.** Johnson B/V filter curves after Bessell (1990), tabulated on a 1-Å grid. Gaia BP/RP effective passbands from the Gaia DR3 revised calibration. Color→Teff via Curtis et al. (2020) for Gaia BP-RP and Ballesteros (2012) for Johnson B-V. Blackbody fit uses standard Planck optics constants and a bounded scalar minimizer. Blackbody-color conversion follows the Tanner Helland sRGB approximation.<br><br> **Star Spectra.** Spectra from ESA/Gaia/DPAC, Gaia XP sampled spectra (DR4, or DR3 in a library installed earlier). Spectrum colours from the CIE 1931 colour-matching functions. The page is plain HTML and canvas with no outside libraries.<br><br> **Image & astronomy stack.** **astropy** (Astropy Collaboration et al.), **astroquery**, **reproject**, **SEP** (Barbary 2016, Bertin & Arnouts 1996), **photutils**, **scikit-image**, **numpy**, **scipy**, **OpenCV**, **pandas**. 3D plots via **Plotly**. Collage rendering via **Pillow**. Qt rendering via **PyQt6** with a custom `MarkerLayer` graphics item for scalable marker rendering.<br><br> **Reference image.** The default H-R diagram background is the public-domain ESO ESA/Richard Powell schematic. The Seti Astro Community Atlas is maintained at `setiastro-atlas` on Backblaze B2.

## Technical details

### 22.1. Comoving distance (ΛCDM cosmology)

For every object with a redshift z, WIMI computes a comoving distance via numerical integration of the Friedmann equation. Standard cosmology constants: H₀ = 69.6 km/s/Mpc, Ω\_M = 0.286, Ω\_Λ = 0.714, Ω\_R from the radiation density, Ω\_K the curvature closure:

```math
\Omega_R = 4.165 \times 10^{-5} / (H_0/100)^2
```

```math
\Omega_K = 1 - \Omega_M - \Omega_\Lambda - \Omega_R
```

```math
a_z = 1/(1+z)
```

The dimensionless Hubble parameter at scale factor a:

```math
\dot{a} = \sqrt{\Omega_K + \Omega_M/a + \Omega_R/a^2 + \Omega_\Lambda a^2}
```

And the comoving radial distance by direct trapezoidal integration (n = 1000 intervals):

```math
D_{\mathrm{CMR}} = \frac{c}{H_0} \int_{a_z}^{1} \frac{da}{a \cdot \dot{a}(a)}
```

Final conversion from Mpc to Gly via the factor 3.262 × 10⁻³. Negative z (blueshift from peculiar motion) returns None — comoving distance isn't meaningful there, so these objects omit the distance column rather than fold the sign away with abs().

### 22.2. Parallax to distance and absolute magnitude

Standard astrometric distance from parallax ϖ in milliarcseconds, converted to parsecs and then to light-years:

```math
d_{\mathrm{pc}} = 1000 / \varpi_{\mathrm{mas}}
```

```math
d_{\mathrm{ly}} = d_{\mathrm{pc}} \cdot 3.2616
```

Absolute magnitude from apparent magnitude m and distance:

```math
M = m - 5(\log_{10} d_{\mathrm{pc}} - 1)
```

Used for the H-R diagram vertical axis. Vmag comes from the catalog where available (SIMBAD) or falls back to Gaia G as approximate V. WIMI never uses the Gaia G from an XP source as its V — only catalog V — because XP-synthesized B and V come from the spectrum consistently and mixing them with catalog G would introduce zero-point offsets.

### 22.3. WCS orientation and parity

Image rotation is extracted from the CD matrix:

```math
\theta = \mathrm{atan2}(-\mathrm{CD}_{1,2},\, \mathrm{CD}_{1,1})
```

with fallback to the PC matrix + CDELT if CD is absent. Parity (whether the image is flipped) is determined by the sign of the CD determinant:

```math
\mathrm{det}(\mathrm{CD}) = \mathrm{CD}_{1,1}\mathrm{CD}_{2,2} - \mathrm{CD}_{1,2}\mathrm{CD}_{2,1}
```

SASpro holds images top-down (first row at the top), so a positive determinant is normal parity: the sky as your eyes see it. A negative determinant is a mirror image, as through a star diagonal. The Plate Solver reports parity the same way. The Compass tool uses both values to point its arrows correctly, with a WCS probe fallback that moves 3 pixels along each candidate arrow direction and checks whether Dec actually increases (for North) or RA actually increases (for East). If the inferred direction is wrong, the arrow is flipped — the compass is always right regardless of what the header says.

Pixel scale is the mean of the two WCS pixel-plane scale factors:

```math
\mathrm{pixscale} = \overline{|\mathrm{CD}|} \cdot 3600\ \mathrm{arcsec/px}
```

computed from `astropy.wcs.utils.proj_plane_pixel_scales`, with a CD-matrix magnitude fallback.

### 22.4. WCS header sanitization

Headers written by other tools (and especially headers that survived a round-trip through text pickling) sometimes have numeric values stored as strings, SIP orders missing their partner, or stray `=` characters leaked from bad card parsing. WIMI's `_sanitize_wcs_header` normalizes the header by: coercing `NAXIS`, `A_ORDER`, `B_ORDER`, `AP_ORDER`, `BP_ORDER` to integers; coercing CD, PC, CDELT, CRVAL, CRPIX, CROTA, EQUINOX, EPOCH, LONPOLE, LATPOLE to floats; mirroring `A_ORDER` to `B_ORDER` if only one is present; dropping all SIP coefficients (and the `-SIP` suffix from CTYPE) if the SIP polynomial orders are still inconsistent after mirroring. The result is a header that `astropy.wcs.WCS` can always load, even when distortion is quietly turned off because it was malformed.

### 22.5. The SIMBAD query

WIMI asks SIMBAD's TAP service with one ADQL query that joins BASIC with the flux table:

- `SELECT TOP n b.main_id, b.ra, b.dec, b.otype, b.sp_type, b.plx_value, b.rvz_redshift, b.galdim_majaxis, b.galdim_minaxis, b.galdim_angle, f.B, f.V, f.G FROM basic AS b LEFT JOIN allfluxes AS f ON f.oidref = b.oid WHERE CONTAINS(POINT('ICRS', b.ra, b.dec), CIRCLE('ICRS', ra, dec, radius)) = 1`, plus `AND b.otype IN (...)` with the ticked object types. *n* is the catalog list's Rows per catalog.

The magnitude shown is V, else G, else B. A row with a positive parallax keeps the parallax and drops the redshift; without one, the redshift is kept. That is why a Vega-like star carries a parallax, spectral type and B/V in the tree while a Virgo cluster galaxy carries a redshift and angular size. The query goes to the current SIMBAD server and then its mirrors until one answers.

### 22.6. Cross-matching the catalogs

Search and Deep Search merge every catalog's answers into one row per object. Catalogs are taken one at a time, best first (SIMBAD, OpenNGC, ...): the first gives a row its name and values, later ones fill what it lacks and add their names to the row's other names and Catalogs column. Two answers are the same object when they share an identifier (OpenNGC cross-IDs, HyperLEDA alternate names, NED and SIMBAD main IDs, ...) and lie within a few arcminutes, or when their positions agree within what both catalogs' positions allow (plus a tenth of the size for two extended objects of one kind) and their kinds are compatible: a foreground star never swallows the galaxy behind it, while an X-ray or radio source joins the object it sits on. A catalog never lists one object twice, so each catalog is matched only against the rows before it, with one KD-tree per catalog.

### 22.7. Local Gaia augment

With "Augment search with local Gaia" ticked, WIMI pulls every Gaia source in a bounding box around the search circle (dec-aware RA span) from the local astrometric library, keeps those inside the circle, brightest first up to Rows per catalog, and hands them to the cross-match (22.6) as one more catalog, after SIMBAD and the installed catalogs. A Gaia star at the position of a star already found merges into that row; the rest are added as `GaiaLocal` rows with parallax, G mag, and derived absolute G where parallax > 0.1 mas.

### 22.8. Minor-body ephemerides via Skyfield

The minor-body SQLite catalog contains orbital elements for \~1.4M asteroids and \~4,000 comets. For each candidate, WIMI's `MinorBodyCatalog.compute_positions_astropy` propagates its elements to the observation JD and returns topocentric RA/Dec. Then a cone test against the search center + radius keeps only those in the frame. The time offset from the UI is applied as a `timedelta` before conversion to JD, so a user-tweaked midpoint propagates to all computed positions. A background-threaded worker (`MinorBodySearchWorker`) runs the whole computation off the UI thread with a progress dialog.

### 22.9. Gaia XP synthetic photometry

Johnson B and V from an XP flux spectrum uses the ratio of filter integrals — the multiplicative zero-point cancels, so only an empirical constant anchors the color to the Johnson system:

```math
\langle f \rangle_T = \frac{\int f(\lambda) T(\lambda)\, d\lambda}{\int T(\lambda)\, d\lambda}
```

```math
B-V = -2.5 \log_{10}\left( \frac{\int f(\lambda) T_B(\lambda)\, d\lambda}{\int f(\lambda) T_V(\lambda)\, d\lambda} \right) + 0.09
```

The filter curves are tabulated Bessell (1990) coarsely sampled, interpolated onto a 1-Å grid spanning 3000–11000 Å. The +0.09 mag Vega offset anchors B-V to the Johnson scale (a flat spectrum reads B-V ≈ 0.09 against Bessell's curves). Trapezoidal integration via `np.trapz`. XP flux below zero (edge noise) is clamped to zero before integration.

Gaia BP-RP follows the same procedure with Gaia-native BP/RP effective passbands and a different anchoring offset:

```math
BP-RP = -2.5 \log_{10}(f_{BP}/f_{RP}) + 0.05
```

BP-RP is preferred when available because Curtis 2020 is calibrated against it. B-V is kept as a fallback for catalog stars without XP.

### 22.10. Color-to-Teff relations

Two independent relations, each clamped to its calibrated domain so values outside return None:

**Curtis et al. (2020)** — 7th-order polynomial in Gaia (BP-RP)₀, valid 0.55 &lt; BP-RP &lt; 3.20 (Teff from 3070 to 6470 K, \~50 K precision):

```math
T_{\mathrm{eff}} = \sum_{i=0}^{7} c_i \cdot (BP-RP)^i
```

Coefficients (ascending): −416.585, 39780.0, −84190.5, 85203.9, −48225.9, 15598.5, −2694.76, 192.865. Calibrated on dereddened BP-RP — WIMI feeds observed BP-RP so Teff is biased cool for reddened fields; no extinction handling yet.

**Ballesteros (2012)** — Johnson B-V to Teff, used when no BP-RP is available:

```math
T_{\mathrm{eff}} = 4600 \left( \frac{1}{0.92(B-V) + 1.7} + \frac{1}{0.92(B-V) + 0.62} \right)
```

Has a pole near B-V ≈ −0.674 that inflates Teff to garbage. Clamp: −0.50 ≤ B-V ≤ 2.00, and Teff ceiling 60,000 K (hotter than any real O/WR star). Outside those bounds the function returns None and the star is dropped rather than plotted with a nonsense temperature.

### 22.11. Blackbody Planck fit

The best Teff estimator is a direct Planck fit to the XP continuum (restricted to 4000–8000 Å to avoid XP edge noise):

```math
B_\lambda(T) = \frac{2hc^2}{\lambda^5} \cdot \frac{1}{\exp(hc/\lambda k T) - 1}
```

Both the measured flux and the model Planck are normalized to their maximum before comparison (so the fit is scale-independent), then:

```math
T_{\mathrm{BB}} = \arg\min_T \sum_\lambda \left( f(\lambda) - B_\lambda(T) \right)^2
```

First a coarse grid search over T ∈ \[2500, 50000\] K in 500 K steps finds the broad minimum, then `scipy.optimize.minimize_scalar` refines within ±2000 K of that. Handles cool M dwarfs much better than color relations because the Wien peak sits inside the fitted window.

**Outlier flagging**: if the blackbody Teff and the color Teff disagree by more than a factor of 2, the star is marked as an outlier. Carbon stars (with strong C₂ Swan bands pulling the Planck fit cooler than the color suggests), emission-line stars, and peculiar atmospheres all trigger this:

```math
\mathrm{outlier\ if}\ T_{\mathrm{BB}} / T_{B-V} < 0.5\ \mathrm{or}\ > 2.0
```

### 22.12. HR radius iso-lines

The gray dashed curves on the H-R diagram at R = 0.01, 0.1, 1, 10, 100, 1000 R\_⊙ come from Stefan-Boltzmann:

```math
L = R^2 \cdot (T/T_\odot)^4
```

```math
M_V = 4.83 - 2.5 \log_{10} L
```

with M\_V,⊙ = 4.83 as the Sun's absolute magnitude and T\_⊙ = 5772 K. These let you read a star's size directly from the diagram: a star on the R = 10 R\_⊙ line is 10× the solar radius regardless of where it sits along the main sequence or giant branch.

### 22.13. Spectral class from Teff; Tanner Helland sRGB

Spectral class assignment is the classical O/B/A/F/G/K/M split by Teff: O ≥ 30,000 K, B ≥ 10,000 K, A ≥ 7,500 K, F ≥ 6,000 K, G ≥ 5,200 K, K ≥ 3,700 K, M below. Each class gets a distinctive color (blue-white for O/B through orange-red for M) used in "Spectral class" color mode. "Realistic" color mode uses the Tanner Helland piecewise-approximation blackbody-to-sRGB formulas: Red is 255 for T ≤ 6600 K and drops as a power of (T−60) above; Green ramps logarithmically through G/K temperatures; Blue is 0 for T ≤ 1900 K, logarithmic from 1900 to 6600 K, and 255 above. Clamped to \[0, 255\] and emitted as a CSS `rgb()` string.

### 22.14. The MarkerLayer

Rather than adding thousands of individual QGraphicsItems to the scene (which collapses pan performance), WIMI uses a single `MarkerLayer` item that bakes every marker into one paint call. Internals:

- **Grid index** — markers are bucketed into 64×64 pixel cells. `paint()` only iterates cells whose bounding rect intersects the exposed region, so a zoomed-in view with 10,000 markers only processes the \~50 visible per frame.
- **Screen-space radius** — markers draw at a fixed screen size (6 px) by converting back from the view's current scale:

```math
r_{\mathrm{scene}} = r_{\mathrm{screen}} / s_{\mathrm{view}}
```

So a star marker looks the same size whether you're at 1:1 or zoomed in 10×.

- **Oriented ellipses** for objects with major axis + minor axis + PA. The PA is a sky angle in degrees (N → E) which has to be mapped to image space. WIMI probes the WCS: starts at the object pixel, moves one semi-major axis along the sky in the PA direction, converts the result back to pixel space, and takes the `atan2` of the pixel offset. That handles rotation, flip, and parity in one shot:

```math
\Delta\alpha \cos\delta = a \sin(\mathrm{PA}),\quad \Delta\delta = a \cos(\mathrm{PA})
```

The resulting (Δα, Δδ) is converted to pixels through `wcs.world_to_pixel`, and the pixel-space angle of that offset is the ellipse's image rotation.

- **DeviceCoordinateCache** for the paint result — Qt caches the rasterized layer at the current zoom, so pure pans don't repaint, only re-blit.
- **Selection highlight** — the selected object draws in green instead of its category color. Changing the selection calls `update()` rather than re-adding items, so it's instant.

### 22.15. Haversine angular distance

The Alt+drag measurement tool computes angular distance between two sky points via the haversine formula, which is numerically stable for small separations where the law-of-cosines form loses precision:

```math
a = \sin^2(\Delta\delta/2) + \cos\delta_1 \cos\delta_2 \sin^2(\Delta\alpha/2)
```

```math
c = 2 \cdot \mathrm{atan2}(\sqrt{a},\, \sqrt{1-a})
```

Result in degrees, formatted as D° MM' SS.ss″ for the label on the measurement line.

### 22.16. Community Atlas footprint test

Same algorithm as WIMS (see that doc for details). The atlas `catalog.json` is fetched in a background thread (3 retries, 8 s timeout each). Each entry's footprint is tested for containment of the image center via four-corner bounding box with RA wraparound at 0°/360° handled by checking whether the corner span exceeds 180°. The banner shows the count of overlapping footprints and provides a one-click link to the atlas centered on the image coordinates.

### 22.17. Star Spectra: matching and the numbers

**Which stars.** WIMI reads every XP library source in boxes covering the frame and keeps those whose position falls inside the image through the WCS, brightest first by G.

**Names.** Each search result names the library star nearest to it (one KD-tree query on unit vectors), so two stars 2″ apart cannot both take the same SIMBAD name. The match must lie within 3″ for a star, because SIMBAD's J2000 positions and Gaia's 2016 epoch differ by the star's proper motion, or within 1″ for anything else (a galaxy nucleus or quasar that Gaia measured itself). A star result whose catalog V differs from the V synthesized from the XP spectrum by more than 1.5 mag is dropped: it is a fainter neighbour that the library lacks, not this star. Names from SIMBAD and the catalogs come before WIMI's own local-Gaia rows; a star nothing named is shown by its Gaia source ID.

**Photometry and temperature.** B, V and R come from the same Landolt-calibrated Johnson-Kron-Cousins synthesis as the Magnitude tool (its section 9.5), with the colour terms of the library's Gaia release. That is not the Bessell-curve B−V the H-R diagram uses (22.9). Teff is Ballesteros (22.10) on that B−V, shown as "≈". It is printed as "> 12,000 K" above 12,000 K, where B−V barely changes with temperature, and the class follows 22.13.

**Colour swatch.** The XP spectrum is integrated against the CIE 1931 colour-matching functions to XYZ, divided by Y so only the chromaticity is left, converted to linear sRGB, scaled so its largest channel is 1, then gamma-encoded.

**The page.** One HTML file holding everything: each star's 128×128 cutout as a JPEG, the spectra at 2 nm from 336 to 1020 nm scaled to integers, and a map of the image at most 1600 px on its long side. Save JPG and Save PNG draw the collage onto one canvas; browsers cap a canvas, so a collage larger than 30,000 px on a side or 150 megapixels is scaled down to fit.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
