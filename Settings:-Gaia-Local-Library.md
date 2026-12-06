> **Gaia, local.** This dialog is five things in one: a downloader for the full Gaia DR4 XP spectral library (155 million calibrated stellar spectra, G 4 to 17), a downloader for the full Gaia DR4 astrometric catalog (2.0 *billion* stars), a **Blind Solve Index** builder that turns the astrometry you already downloaded into a quad-hash index SASpro can plate-solve against with no coordinates at all, a 3D **Stellar Neighborhood Explorer** that puts every nearby star in its real place in galactic coordinates, and a **Spectrum Viewer** for inspecting individual XP spectra. The spectral and astrometric data power color calibration and plate solving throughout SASpro; the Neighborhood Explorer and the asterism overlay are their own payoff — a tour of what's actually out there within a few hundred parsecs of the Sun.

> **The scale of what you're installing.** The spectral library tops out at 154,675,036 XP spectra across 43 files (118.1 GB at full depth). The astrometric library tops out at 2,000,033,276 stars across 41 files (240.6 GB at full depth). Its Bright tier (22.7 GB) also carries the Neighborhood Explorer's stars — every reliable star within 300 parsecs, and the brighter ones out to 1,000 — so one install covers wide-field plate solving and the 3D view. You do *not* need the full catalog to get value; the Bright tiers alone cover most practical use.

> **Honest about the data's limits.** The astrometry is Gaia DR4, which carries `parallax_error` and Gaia's own `unreliable_astrometry` flag, so the Neighborhood Explorer applies the standard distance-reliability cut — `parallax_over_error > 5` (parallax measured to better than 20%) on stars Gaia does not flag — and reaches 1,000 pc honestly. RUWE stays available as an extra cut: it flags *bad astrometric fits* (unresolved binaries, blends), not distant stars with weak parallax, which is what the parallax-error cut is for. The XP spectra are Gaia DR4 too, from G 4 to G 17. Gaia saturates on the brightest stars: brighter than G ≈ 4 their XP colours come out 0.06–0.7 mag too blue against Hipparcos (in DR3 as in DR4), so the library leaves them out (SASpro carries the DR4 spectra of those 632 stars itself, for display in the Neighborhood Explorer and WIMI; no photometry tool reads them), and the brightest naked-eye stars (Sirius, Vega, Alpha Cen, Procyon…) are missing from the Gaia data entirely. Faint M dwarfs beyond G 17 are missing from the spectra. Where it matters, this dialog says so in-line rather than hiding it.

## 1. The five tabs at a glance

- **Spectrum Library** — bulk Gaia DR4 XP spectra, seven magnitude tiers, 47 MB (Ultra-Bright) up to 59.6 GB (Maximum Depth). Install one tier at a time; the dialog resumes partial downloads automatically. Tiers installed from Gaia DR3 show an **Update** button.
- **Astrometry** — bulk Gaia DR4 gaia\_source astrometry (RA, Dec, proper motion, parallax and its error, RUWE), five magnitude tiers. 22.7 GB (Bright) up to 240.6 GB (full depth). Tiers installed from Gaia DR3 show an **Update** button.
- **Blind Solve Index** — builds the plate-solver's quad index *locally* from the astrometric tiers you already have. Nothing is downloaded here. The Recommended set is under 320 MB and a few minutes of CPU.
- **Neighborhood Explorer** — the 3D view. Reads its stars from the installed astrometric tiers (the Bright tier alone covers 300 pc), or falls back to a hardcoded list of naked-eye stars so you still see *something*. Supports true-color rendering if an XP spectral tier is also installed.
- **Spectrum Viewer** — look up one star's XP spectrum by name (SIMBAD-resolved), RA/Dec, or Gaia source\_id.

The quad index lives in its own folder too, independent of both (it is derived data, not a download, and is cheap to rebuild). Spectral and astrometric libraries live in separate folders (both configurable) because they're independent downloads — you might want all the astrometry for plate solving but only the Ultra-Bright + Bright spectral tiers for color calibration.

## 2. Spectrum Library tab — magnitude tiers

XP spectra are 343-point calibrated flux spectra from 336-1020 nm (2 nm step). Gaia DR4 publishes them as basis-function coefficients (`xp_continuous_mean_spectrum`), calibrated by DPAC; SASpro sampled them onto its grid with GaiaXPy 3.0.0, flux only, so the spectra carry no per-sample errors and the spectrum viewer shows no ±1σ band. Sized by target magnitude range:

- **Ultra-Bright (G 4-8)** — 60,708 spectra, 47 MB. Tens of thousands of bright reference stars. Stars brighter than G 4 are left out: Gaia saturates on them and their XP colours are wrong. SASpro carries their spectra itself (632 stars, 0.6 MB) for the Neighborhood Explorer and WIMI, which only display them. **Recommended minimum install**.
- **Bright (G 8-10)** — 412,810 spectra, 321 MB. Covers most calibration stars reachable from backyard setups. **Recommended**.
- **Medium (G 10-12)** — 2,570,650 spectra, 2.0 GB across 4 files. Dense coverage for wide-field and narrowband imaging. **Recommended**.
- **Faint (G 12-14)** — 13,558,331 spectra, 10.3 GB across 10 files. Deep coverage for long-exposure narrowband.
- **Very Faint (G 14-15)** — 19,754,695 spectra, 15.1 GB across 10 files. Very deep coverage for long-exposure narrowband.
- **Extreme (G 15-16)** — 40,362,045 spectra, 30.8 GB across 7 files. New with DR4: for long focal lengths and large apertures, where a narrow field holds few brighter stars.
- **Maximum Depth (G 16-17)** — 77,955,797 spectra, 59.6 GB across 10 files. New with DR4: the library's faint limit. XP spectra this faint are noisy.

Below G 15 the DR4 files keep the DR3 file names and magnitude ranges, so **Update** swaps each DR3 file for its DR4 namesake.

> **Lookup priority.** Any SASpro tool that needs an XP spectrum tries (1) your installed bulk library, (2) the live download cache (`gaia_xp_cache.sqlite`), (3) the live Gaia archive. The library is first because it's instant; the archive is last because it's slow and needs internet. The practical consequence: install enough of the library that your typical frames hit (1) and never see the latency of (2) or (3).

## 3. Astrometry tab — magnitude tiers

Gaia DR4 astrometric data (RA, Dec, pmra, pmdec, parallax, parallax\_error, G-mag, BP−RP, RUWE) across 41 physical files grouped into five user-facing tiers. Each tier also carries a small index of its reliable nearby stars, which is what the 3D explorer reads:

- **Bright (G &lt; 17)** — 156,471,180 stars, 22.7 GB across 4 files. Enough for most wide-field plate solves, and the Neighborhood Explorer's source: `gaia_astro_lt15.sqlite` also holds a copy of the fainter (G ≥ 17) reliable stars within 300 pc, so this tier alone shows the neighborhood complete to 300 pc. **Recommended**.
- **Faint (G 17-18)** — 146,142,322 stars, 18.3 GB across 5 files. Typical narrow-field solves. **Recommended**.
- **Very Faint (G 18-19)** — 271,180,132 stars, 33.6 GB across 10 files.
- **Extreme (G 19-20)** — 495,286,611 stars, 60.4 GB across 10 files.
- **Maximum Depth (G ≥ 20)** — 930,953,031 stars, 105.6 GB across 12 files. Full Gaia depth; the practical faint limit.

> **Separate library folders.** Spectral and astrometric libraries have independent locations (set each via the "Change Location…" button on its tab). A full astrometric install at 240 GB probably wants to live on a different drive than your system drive; the migration dialog has move / copy / switch-pointer options and shows per-file progress.

> **Upgrading from Gaia DR3.** The DR4 files keep the DR3 file names. A tier whose files are still DR3 shows an amber dot and an **Update** button: it downloads each DR4 file next to its DR3 namesake and swaps it in when that file finishes, so the tier keeps working throughout. If another tool still has a file open, the swap happens the next time SASpro starts. The old **Stellar Neighborhood (within 300 pc)** file (DR3) is listed, with Remove only, while it is on disk; the explorer uses it until the Bright tier is DR4, after which it can go.

## 4. Install / Resume / Browse / Remove

Each tier row has four possible actions depending on state:

- **Install** — download all missing files for the tier from the SetiAstro CDN. Multi-file tiers show per-file and per-tier progress bars.
- **Resume** — appears when a tier is partially installed. Skips files already present (verified by size match) and downloads only what's missing. Interrupted downloads are safe to retry; the `.tmp` staging file prevents corrupted partials, and a dropped connection continues from where it stopped instead of starting the file over.
- **Update** — appears when a fully installed tier holds files from an older Gaia release (DR3). Downloads the current release's files and swaps each one in as it finishes; see §3.
- **Browse…** — point SASpro at files you already have (downloaded manually, copied from a backup, shared from another SASpro install). If one file is selected and others for the same tier sit in the same folder, SASpro asks whether to copy them all.
- **Remove** — delete all installed files for a tier. Confirmation dialog shows the exact disk space to be freed. Removes files only; nothing else in the directory is touched.
- **Cancel** — appears during active downloads. The partial `.tmp` is cleaned up; already-completed files stay.

> **Change Location migration.** The "Change Location…" button opens a dialog with three options for what to do with files already installed: **move** them to the new location (recommended — frees space on the old drive), **copy** them (useful for keeping a backup), or **switch pointer** only (leave files behind; they become inaccessible to SASpro until you move them manually). The move/copy uses `shutil.move`/`copy2` so cross-device transfers work, and the migration is cancellable mid-flight with no data loss.

## 5. Blind Solve Index tab — build the quad index locally

This tab is the odd one out: it **downloads nothing**. It builds SASpro's blind plate-solving index out of the astrometric catalogue already sitting on your disk. If you have the **Bright (G &lt; 17)** tier — the Recommended one — you can build every layer that matters, because layers 2–7 need nothing fainter than G ≈ 13.6 and all of that lives in `gaia_astro_lt15.sqlite`.

Blind solving means identifying a field from the star pattern alone: no RA/Dec, no field of view, no hints. SASpro does it by hashing groups of four stars into a geometric code that survives translation, rotation and scale, then looking that code up in a prebuilt table. The full method is documented in the Plate Solver help; this tab is where the table gets made.

### 5.1. Layers, and why there are eight

A quad only helps if it is roughly the size of your field. The index is therefore built as layers, each tied to one angular scale, each solving fields from about 2.5× to 10× its quad size. Spacing is a factor of two, so adjacent layers overlap and a field near a boundary is covered twice. All figures below are measured from real builds:

| Layer | Quad size | Needs stars to | Solves fields | Quads | On disk | Build time |
|---|---|---|---|---|---|---|
| Layer 7 **·rec** | 4.3° | G ≤ 8.0 | 10.7° – 34.1° | 18,308 | 447 KB | seconds |
| Layer 6 **·rec** | 2.1° | G ≤ 8.0 | 5.3° – 17.1° | 42,057 | 1 MB | seconds |
| Layer 5 **·rec** | 1.1° | G ≤ 9.1 | 2.7° – 8.5° | 208,841 | 5 MB | seconds |
| Layer 4 **·rec** | 32′ | G ≤ 10.5 | 1.3° – 4.3° | 754,153 | 18 MB | under a minute |
| Layer 3 **·rec** | 16′ | G ≤ 12.0 | 40′ – 2.1° | 2,738,163 | 65 MB | about a minute |
| Layer 2 **·rec** | 8′ | G ≤ 13.6 | 20′ – 1.1° | 9,653,192 | 230 MB | a few minutes |
| Layer 1 | 4′ | G ≤ 15.4 | 10′ – 32′ | 34,900,003 | 832 MB | about 6 minutes |
| Layer 0 | 2′ | G ≤ 17.4 | 5′ – 16′ | 127,719,163 | 2.97 GB | roughly 30–45 min |

> **What to build.** The six Recommended layers (7 down to 2) total about **320 MB** and a few minutes of CPU, and cover roughly **20′ to 34°** — everything most imaging rigs produce, from the Bright tier alone. Build those, solve a frame, and only come back for Layers 1 and 0 if you shoot long-focal-length narrow fields. Those two are the only expensive entries in the table, and Layer 0 is the only one that will keep a machine busy for half an hour.

> **A layer you skip is a field size you cannot blind-solve.** The coverage is banded, not cumulative: having Layers 1 and 0 built does *not* help a 2° field, which needs Layer 3 or 4. The Plate Solver dialog shows the covered range directly — "solves fields 20′ to 34° wide" — so you can see at a glance whether your rig is inside it. If your field falls in a gap, the solver silently skips the quad stage and falls back to ASTAP.

### 5.2. Row controls

Each layer row shows a status dot, a checkbox for batch selection, the coverage and cost estimate, and **Build** / **Remove** buttons:

- **Green dot** — built. The row then reports what the file *actually* holds (quad count, star count, size on disk, epoch) read from its header, rather than the estimate, because the estimate is a projection and the header is the truth.
- **Grey dot** — not built, but buildable from your installed catalogue.
- **Red dot** — not buildable: the layer needs stars fainter than your deepest installed tier reaches. The row says which G limit it wants and which you have.
- **Build Selected** — builds every ticked layer in sequence, with per-layer progress. Layers carrying a long-build warning prompt for confirmation first.
- **Cancel** — stops at the next chunk boundary. Layers already finished stay usable.
- **Change Location… / Open Folder** — the index folder is independent of the catalogue folders, and existing layers can be moved with it.

### 5.3. Reader processes

The spin box sets how many parallel reader processes scan the catalogue. Reading the Gaia tables is roughly half the build time, and each worker reduces its own slice before handing anything back, so extra readers cost little memory.

> **Why processes and not threads.** Threads were measured **slower than a single reader** — about 0.3× — because although `sqlite3_step` releases the GIL, building the Python row tuples holds it, and that is where the time goes. Processes sidestep it. Set the box to 1 if your drive is the bottleneck rather than your CPU; the setting is persisted. Parallel readers are disabled in frozen builds, where process spawning is unreliable.

### 5.4. What the builder does

Two phases per layer. **Phase 1** selects index stars: the sky is divided into cells of the layer's quad scale and the brightest few stars per cell are kept, so the index is uniform on the sky rather than clumped toward the galactic plane. Proper motions are propagated to epoch **J2027** — only for the two finest layers, where the few tenths of an arcsecond actually matter against the quad tolerance.

**Phase 2** forms quads: one cKDTree over unit vectors finds each star's neighbours, candidates are projected gnomonically about each quad's own A–B midpoint, and the code is computed, canonicalised and quantised to 16-bit before being written. Codes are quantised at generation rather than after, and freed as the sort proceeds, which is what keeps Layer 0's peak memory near 8 GB instead of 16.

The output is one `.saq` file per layer: a 128-byte header followed by four contiguous arrays (index stars, sorted hash keys, quantised codes, quad references). SASpro memory-maps them, so nothing is read into RAM until a lookup touches it.

> **A stale module hides this tab.** The Gaia dialog catches an import failure from the Blind Solve Index tab and drops the tab rather than refusing to open, so a half-updated install presents as a *missing feature* rather than an error. If the tab is not there, check the console: the dialog logs the exact import that failed.

## 6. The Neighborhood Explorer — 3D view of your own neighborhood

The headline feature. Open the tab, and you're looking at every Gaia DR4 star with a reliable parallax (measured to better than 20%, not flagged by Gaia) inside the current radius, placed in galactic Cartesian coordinates with the Sun at the origin, the galactic plane in XY, and +Z toward the north galactic pole. A grid shows the midplane; three colored axes label the galactic directions; drop-lines fall from each star to the midplane so you can tell at a glance whether a bright point is far above the disk or just far from you.

> **Interaction.** Drag to orbit · scroll to zoom · Ctrl+drag to pan · left-click a star to select · right-click a star for an action menu (view XP spectrum, resolve in SIMBAD, open in browser, wedge-slice from here, copy source\_id). The nearest-star table on the right lists up to 300 stars by distance; clicking a row selects and highlights.

### 6.1. Region controls

- **Region shape** — **Sphere (radius)** keeps everything within *r* of the Sun. **Cube (fills the grid)** uses an axis-aligned box of half-side *r* on each axis, which exactly matches the drawn grid and fills the corners a sphere leaves empty.
- **Radius (pc)** — from 0.5 pc out to 1,000 pc. Within 300 pc the Bright tier alone is complete; beyond that each installed tier adds its own magnitude range, so the faint end of the view follows how deep your library goes. With only the old DR3 neighborhood file, the data stops at 300 pc and the status line says so.
- **Preset buttons** — jump to 3, 10, 25, 50, 100, 300, 1000 pc.
- **Min dist (pc)** — when checked, carves a shell: everything closer than this is excluded. Use it to slice out (say) 200-220 pc and see where a structure actually lives instead of burying it under all the foreground stars.
- **Max RUWE** — astrometric-fit-quality cut, default 1.4. See the honest caveat at the top of this doc: RUWE catches bad fits, not distant stars with weak parallax.
- **Max G mag** — brightness cut on apparent G. Combined with the radius this is how you avoid rendering ten million faint dwarfs when you only care about O/B/A stars.
- **Render cap** — hard limit on how many stars will be fetched, decompressed and uploaded to the GPU. Default 2 million, hard ceiling 15 million. Values above 5 million prompt a one-time confirmation; the current value is persisted across sessions.

### 6.2. Color-by modes

- **Absolute G (luminosity)** — default. Computes M<sub>G</sub> = G - 5·log<sub>10</sub>(d) + 5 and maps the 5th-95th percentile to a blue-white-orange ramp: blue-white = luminous, orange = dim. Not exactly temperature (a luminous red giant and a hot blue dwarf can share an absolute magnitude), but it reads like a stellar HR-diagram slice through the field.
- **Apparent G** — maps the raw G magnitude. Shows what the sky looks like, not what the stars *are*.
- **Distance** — maps dist\_pc. Nearest = blue-white, farthest = orange. Useful for seeing structure along the line of sight.
- **XP Spectrum (true colour)** — the real color each star emits, computed by integrating its actual XP spectrum against the CIE 1931 color matching functions and transforming to sRGB. Stars without an XP spectrum render as dim neutral grey so you can see *which* stars Gaia characterized and which it didn't. Gaia stars brighter than G 4 are coloured from DR4 spectra that come with SASpro (their colours run a little blue, see the Spectrum Library tab); the rest need at least one spectral tier installed. Capped at 20,000 spectra per load (the brightest ones are prioritized).

> **Why true color is slow.** The XP library's `synth_phot` table is empty (not populated by the bulk builder), and the explorer doesn't colour from `bp_rp` (NULL in DR3 files, filled in DR4), so there's no shortcut: SASpro integrates the actual 343-point spectrum against the color matching functions on demand, which costs a `zlib.decompress` plus three dot products per star. Fine for thousands, impossible for millions. The 20k cap keeps the mode usable; results are cached by source\_id so re-entering the mode or reloading the same radius doesn't re-integrate. Hardcoded bright stars already carry a color from B-V and are served instantly.

### 6.3. Depth cues

- **Point size** slider — scales apparent brightness → pixel size. Brighter stars render bigger (log-scaled, 5th-95th percentile normalization so a few bright outliers don't flatten the curve). Default base = 4 pixels.
- **Drop lines** — a vertical segment from each star down to the galactic midplane (z = 0), fading from the star's own color at the top to invisible at the plane. Without them a 3D scatter is genuinely ambiguous: a star high on screen could be above the plane or just distant. Capped at 20,000 stars (the nearest ones, where depth ambiguity matters most).
- **Galactic axes** — red (toward galactic centre, l = 0°), green (direction the Sun is moving in its orbit, l = 90°), blue (galactic north, +Z). A fourth, yellow axis labeled "Sun's N pole" shows the *Sun's rotation axis* as a tilt — not a direction of motion, not perpendicular to the galactic plane; it's offset from the galactic Z by the Sun's obliquity.
- **Scale ticks** — label each grid ring with its distance from the Sun in parsecs. Grid spacing is one fifth of the current radius; ticks appear on +X and +Y so at least one axis is always edge-on-readable.

### 6.4. The wedge slice

Right-click any star and pick **Wedge slice from here…** to open a popup that lets you cut an angular cone through the field centered on that star's galactic direction. You pick two half-angles — "along plane" (how far the wedge opens in galactic longitude, left/right along the disk) and "north-south" (how far it opens in galactic latitude, above/below the disk) — and the wedge stays active across radius and cut changes until you click **Clear Wedge**.

This is how you isolate a moving group, a stream, or anything else elongated along a direction without rotating the camera to look edge-on. Combine with a shell (Min dist + Radius) and you can slice a thin wedge-of-a-shell: say, a 20°-wide cone through 100-150 pc. The direction locks on the *star's* galactic position, so if you later change the radius the wedge still points the same way; only Clear Wedge removes it.

### 6.5. Selection and SIMBAD

Left-click a star in the view (or a row in the nearest-star table): a cyan highlight marker appears and the info panel shows source\_id, distance in parsecs and light-years, G mag, absolute M<sub>G</sub>, RUWE, RA/Dec, and galactic XYZ. For hardcoded bright stars the panel instead shows the SIMBAD identifier, spectral type, B-V-derived T<sub>eff</sub>, and flags "weak parallax" when the Hipparcos SNR is below 5.

**Resolve in SIMBAD** does a cone search (20″ then 60″, to accommodate Gaia-J2016 vs SIMBAD-J2000 proper motion); for hardcoded stars it uses the direct identifier. **Open in browser** opens the SIMBAD web page (sim-coo for Gaia sources — their id often won't resolve directly in SIMBAD since most faint neighborhood dwarfs are uncatalogued; sim-id for named stars).

## 7. The Asterism Explorer — constellations in true 3D

Pick a constellation from the **Asterism** dropdown and the Gaia layer hides itself for a tour of what the familiar shape actually looks like in three dimensions. Nine asterisms ship:

- **Orion** — Betelgeuse / Bellatrix / the Belt / Rigel / Saiph / Meissa. Alnilam at \~600 pc is the far belt star; the rest of the figure sits at 77-380 pc.
- **Big Dipper** — Dubhe and Alkaid are the group's bookends and sit at 37.7 and 31.9 pc; the inner five are a Hipparcos-confirmed moving group at \~25 pc. The handle genuinely bends in 3D.
- **Leo** — the Sickle plus the body and tail. Regulus (24 pc) and Denebola (11 pc) are the near anchors; Eta Leo at \~550 pc is a distant supergiant hiding in plain sight.
- **Scorpius** — Antares and the stinger. Two foreground surprises: Epsilon Sco (20 pc) and Eta Sco (22 pc) sit far in front of the \~150-180 pc main figure.
- **Cygnus (Northern Cross)** — the depth champion. Gienah at 22 pc is a nearby wingtip; Sadr at \~560 pc is the distant chest. The cross is a nearby corner on a distant body.
- **Boötes (the Kite)** — Arcturus and Muphrid (both \~11 pc) sit nearly on top of you; the rest of the kite floats at 26-68 pc. The bottom apex of the kite is practically in your lap.
- **Taurus** — Aldebaran (20 pc) is a line-of-sight impostor floating in front of the Hyades V at 47 pc. The horns stretch out to 130 pc at Zeta Tau.
- **Cassiopeia (the W)** — Caph (17 pc) is near; Gamma Cas (168 pc) sits behind. The zigzag skews hard in depth.
- **Summer Triangle** — the single hardest depth-shock. Vega (7.68 pc), Altair (5.13 pc), Deneb (\~433 pc). Three "equal-looking" first-magnitude stars spanning almost 85× in depth.

> **Earth View.** Click the **Earth View** button and the camera snaps to the Sun looking toward the asterism's centroid. The 3D lines collapse into exactly the flat pattern you see from Earth. Then drag to orbit and watch the stars pull apart in depth — the pattern breaks, usually dramatically, and you see the real geometry. This is the whole point of the tool: a working demonstration that constellations are an accident of our viewing angle, not structures.

> **Distances are honest about where they aren't precise.** RA/Dec are rock-solid (sky positions don't move at this precision). Nearby star distances are from Hipparcos/Gaia parallaxes and good to a few percent. Distant OB-star distances (Orion's belt especially, Deneb) are contested in the literature by factors of 2× and are flagged "approx" in the source. The whole point of the demo is the depth *spread*, not three-sig-fig ranges. Published values for Alnilam alone vary from 400 to 900 pc depending on the method.

While an asterism is active the Gaia layer is paused and radius/cut changes don't affect the view — the asterism owns the camera. Pick "— none —" from the dropdown to clear and return to the Gaia neighborhood.

## 8. The Spectrum Viewer tab

One star at a time, three search modes:

- **Star Name (SIMBAD)** — type a name, SIMBAD resolves it to RA/Dec and, through its IDS column, a Gaia DR3 source\_id. With DR3 files installed, that id is served instantly if your library has it; otherwise (always with the DR4 library) SASpro does a positional cone search with progressively larger radii (default → 30″ → 120″ → 600″) to catch proper motion between SIMBAD's J2000 positions and Gaia's epoch (J2017.5 for DR4).
- **RA / Dec** — decimal degrees plus a search radius in arcseconds, finds the nearest star in the library.
- **Gaia source\_id** — direct lookup. Fastest if you already know the ID.

The matplotlib plot shows BP (336-680 nm, blue fill) and RP (640-1020 nm, red fill) with a shaded flux-error band if present. The info panel below gives source\_id, RA/Dec, G mag, and the peak-wavelength / flux range summary.

The Neighborhood Explorer's right-click **View XP Spectrum** option opens a non-modal popup version of this viewer, so you can keep the 3D view's camera where it is and open several spectra side by side for comparison.

## 9. Workflow recipes

> **Minimum useful install (color calibration + the explorer).** Spectrum Library → install **Ultra-Bright** (47 MB) and **Bright** (321 MB). Astrometry → install **Bright (G &lt; 17)** (22.7 GB). Total: \~23 GB. You now have offline color calibration for every reasonably bright reference star and the full 3D explorer with true-color mode. Good starting point before you commit to the big tiers.

> **Full color calibration setup.** Spectrum Library → install **Ultra-Bright** + **Bright** + **Medium** (2.3 GB). Covers calibration stars down to G 12, which is dense enough for most wide-field and narrowband work. Add **Faint** (10.3 GB) if you're doing long-exposure narrowband where the medium tier runs out of reference stars, and **Extreme** / **Maximum Depth** only for long focal lengths on narrow fields.

> **Full plate-solving setup.** Astrometry → install **Bright (G &lt; 17)** (22.7 GB). Covers most wide-field solves and enables the explorer. Add **Faint (G 17-18)** (18.3 GB) if you do narrow-field solves below 1° FOV. Then go to **Blind Solve Index** and build the Recommended layers (\~320 MB, a few minutes) — that is what lets SASpro solve a frame with no RA/Dec at all, and it also makes ordinary seeded solves faster by collapsing the search grid to a single correct attempt.

> **Blind solving from scratch.** Astrometry → install **Bright (G &lt; 17)**. Blind Solve Index → leave the Recommended boxes ticked and press **Build Selected**. Six layers, about 320 MB, a few minutes. Now open any image with no WCS at all in the Plate Solver and press Start: the quad index identifies the field from the star pattern, hands the position to the Gaia solver, and you get a full SIP solution in seconds. Add Layer 1 and Layer 0 later only if you shoot fields under 20′.

> **Explore the ten nearest stars.** Neighborhood Explorer → set radius to 5 pc, color by **XP Spectrum (true colour)**, click **Reset View**. Alpha Centauri, Sirius, Procyon, and friends sit around the Sun; most are hardcoded naked-eye stars (Gaia saturates on them), so they get real colors from B-V and the panel shows SIMBAD identifier + spectral type. Right-click any to open its SIMBAD page.

> **The Hyades edge-on.** Pick Taurus from the asterism dropdown, click **Earth View**, then orbit. You'll see Aldebaran break away from the Hyades V (it's a 20 pc foreground star, not a cluster member) and the Hyades themselves resolve into a compact clump at 47 pc, with the horns stretching back to 130 pc. This is the clearest demonstration of a constellation that is mostly real geometry with one impostor.

> **Orion in true 3D.** Pick Orion from the dropdown and Earth View. The flat hourglass collapses. Now orbit: Alnilam leaps backward to \~600 pc, Bellatrix stays near at 77 pc, and Betelgeuse hangs around 168 pc. The belt is not a line, the asterism is not a plane. Press Reset View to see the Gaia neighborhood again.

> **Slice a shell: what's actually at 200-220 pc?** Set radius 220, check Min dist and set 200, color by Distance. You see only stars in a 20-parsec-thick shell. Combined with the Scorpius-Centaurus OB association region (galactic longitude \~290-350°), this is how you expose a specific moving group without the near-field haze. The wedge slice (next recipe) narrows it further.

> **The wedge trick.** Click a star you suspect is in a stream or association, right-click, **Wedge slice from here…**, pick a narrow along-plane half-angle (10-15°) and a tight north-south half-angle (5-10°). The field reduces to a cone of galactic directions centered on that star. Combine with a shell cut (above) and you have a parsec-thick, degree-wide slice through the local field — enough to see whether its neighbors share its distance and velocity direction.

## 10. Credits and citation

> Written by Franklin Marek as part of [SetiAstro Suite](https://setiastro.com). Data from the ESA **Gaia** mission ([gea.esac.esa.int/archive](https://gea.esac.esa.int/archive/)), calibrated by DPAC: XP spectra from **Gaia DR4** `xp_continuous_mean_spectrum`, sampled with **GaiaXPy** 3.0.0 (doi:10.5281/zenodo.24749625), and astrometry from **Gaia DR4** `gaia_source` (Gaia Collaboration, 2026, *Gaia Data Release 4: Summary of the contents and survey properties*, A&A Gaia DR4 special issue); libraries installed before DR4 are Gaia DR3 (Gaia Collaboration, Vallenari et al., 2023, A&A 674, A1; XP from `xp_sampled_mean_spectrum`); the mission is Gaia Collaboration, Prusti et al., 2016, A&A 595, A1. Credit: ESA/Gaia/DPAC. CIE 1931 color matching functions via the Wyman, Sloan & Shirley (2013, JCGT) analytical multi-lobe Gaussian fits. Hardcoded naked-eye star table draws distances from **Hipparcos** and **Gaia** parallaxes (via SIMBAD) and derives sRGB from B-V photometry through the same CIE integrator. ICRS → galactic frame transforms via **astropy.coordinates**. The blind-solve quad index implements the four-star geometric hash and Bayesian log-odds verification of **Lang, Hogg, Mierle, Blanton & Roweis (2010, AJ 139, 1782)**, built locally from the Gaia tiers above rather than downloaded. 3D rendering via **pyqtgraph.opengl** and **PyOpenGL**. If you publish science using data served through this dialog, cite the Gaia release it came from directly (DR4, or DR3 for files installed earlier) and GaiaXPy for DR4 spectra, and acknowledge DPAC's calibration pipeline.

## Technical details

### 10.1. Data layer — bulk + cache + archive

Every XP spectrum lookup goes through a three-tier priority chain:

1. Local bulk library (`GaiaBulkLibrary`) — one `sqlite3` connection per installed tier file, opened with `PRAGMA query_only = ON`. Primary-key lookup on `source_id`.
2. Live download cache (`GaiaSpectraDB` at `gaia_xp_cache.sqlite`) — populated by the on-demand downloader as fallback hits accumulate.
3. Live Gaia archive — only hit when neither local source has the id.

Spectra are stored as zlib-compressed 343-element `float32` arrays:

```math
\lambda \in [336, 1020]\ \mathrm{nm},\quad \Delta\lambda = 2\ \mathrm{nm}
```

plus an optional per-point flux error array. The decompressed flux maps onto the shared `WL_GRID` at load time.

### 10.2. The .saq quad index format

Each built layer is one file: a 128-byte header (magic, format version, layer index, quad-scale bounds, cell size, bin count, code range, tolerance, G limit, epoch, star and quad counts, and the four array offsets) followed by four contiguous arrays — index stars as packed u32/i32 RA/Dec, sorted u32 hash keys, u16×4 quantised codes, and u32×2 quad references. Everything is memory-mapped, so opening a 3 GB layer costs nothing and a lookup pages in only the bins it touches.

Codes are quantised to 16 bits at generation time rather than stored as float64 and converted later. That is a 4× saving on the largest array, and it is what keeps Layer 0's peak build memory near 8 GB instead of 16.

### 10.3. Dec-zone + RA composite index (why no R-tree)

SQLite's R-Tree extension isn't compiled into every platform's shipped SQLite — especially in frozen builds — so SASpro avoids it. Instead the astrometric builder assigns each star a **declination zone**:

```math
z = \lfloor (\delta + 90^\circ) / h_z \rfloor
```

where h<sub>z</sub> is the zone height in degrees (stored in the file's metadata, typically 1°), and builds a composite index on `(dec_zone, ra)`. Bounding-box queries then scan only the relevant zone-slabs and the relevant RA range inside each. The exact dec filter is applied in Python at the end to tighten the coarse zone bounds. RA wraparound at 0/360° is handled by splitting the query into two ranges when ra\_lo > ra\_hi.

### 10.4. Row-count hardcoding

Every `GroupDef` carries an exact `n_items` known from the build (60,708 for Ultra-Bright; 930,953,031 for Maximum Depth). The UI reads this directly instead of running `COUNT(*)` on multi-GB `WITHOUT ROWID` tables, which is minutes of pointless disk churn to rediscover a known number. The library objects still expose `get_group_status()` for external callers — but with a header warning that it's slow on the deep tiers.

### 10.5. Sphere vs cube with the dist\_pc index (DR3 extract)

This and §10.6 are the old DR3 neighborhood extract's query path; DR4 tiers are in §10.19. The extract has a `dist_pc` index. The sphere query is a trivial range scan on it:

```math
d_{\mathrm{pc}} \leq r
```

The cube query is the interesting one. Three separate `BETWEEN` clauses on `x_pc`, `y_pc`, `z_pc` couldn't use the `dist_pc` index, forcing a full-table scan of \~14M rows. Trick: a cube of half-side e is contained in the sphere of radius e√3 (the cube's circumradius):

```math
R_{\mathrm{sph}}(e) = e\sqrt{3}
```

So the cube query is written as all four predicates together:

```math
|x_{\mathrm{pc}}|, |y_{\mathrm{pc}}|, |z_{\mathrm{pc}}| \leq e,\quad d_{\mathrm{pc}} \leq e\sqrt{3}
```

The dist\_pc clause prunes with the index before the per-axis test runs, turning a full-table scan into an index-range scan plus a cheap filter. Shell queries (Min dist checked) add a floor:

```math
r_{\min} \leq d_{\mathrm{pc}} \leq r_{\max}
```

which also rides the dist\_pc index.

### 10.6. The wedge query

Angular wedges are expressed purely in galactic Cartesian coordinates — no SQL trigonometry (not guaranteed in a frozen SQLite's math extensions). Given a direction (ℓ<sub>0</sub>, b<sub>0</sub>) and half-widths (Δℓ, Δb), the latitude band becomes a z-over-dist bound:

```math
\sin(b_{\min}) \leq z_{\mathrm{pc}} / d_{\mathrm{pc}} \leq \sin(b_{\max})
```

and the longitude band uses a dot product against the direction unit vector, with the "within Δℓ" condition expressed as a sign plus a cosine inequality:

```math
x_{\mathrm{pc}} \cos\ell_0 + y_{\mathrm{pc}} \sin\ell_0 \geq 0
```

```math
(x_{\mathrm{pc}} \cos\ell_0 + y_{\mathrm{pc}} \sin\ell_0)^2 \geq (x_{\mathrm{pc}}^2 + y_{\mathrm{pc}}^2) \cos^2(\Delta\ell)
```

Both ride the `dist_pc` index because they coexist with the sphere/shell/cube predicates. The longitude test is skipped entirely at Δℓ ≥ 90° ("no longitude limit").

### 10.7. True color — XP spectrum to sRGB

For each star with an XP spectrum, SASpro integrates the flux against the CIE 1931 color matching functions (via the Wyman-Sloan-Shirley analytical fits — multi-lobe piecewise Gaussians, \~1% accurate, no lookup table):

```math
X = \int_{336}^{1020} f(\lambda)\, \bar{x}(\lambda)\, d\lambda
```

```math
Y = \int_{336}^{1020} f(\lambda)\, \bar{y}(\lambda)\, d\lambda
```

```math
Z = \int_{336}^{1020} f(\lambda)\, \bar{z}(\lambda)\, d\lambda
```

Luminance is normalized out — chromaticity only, because point size already encodes apparent brightness:

```math
(x, y, z) = (X, Y, Z) / Y
```

Then the standard D65-adapted linear sRGB transform:

```math
\mathbf{c}_{\mathrm{lin}} = \mathbf{M}_{\mathrm{D65}} \cdot (X, Y, Z)^\top
```

with the sRGB transfer function applied in two cases:

```math
c_{\mathrm{sRGB}} = 12.92\, c_{\mathrm{lin}} \quad \mathrm{if}\ c_{\mathrm{lin}} \leq 0.0031308
```

```math
c_{\mathrm{sRGB}} = 1.055\, c_{\mathrm{lin}}^{1/2.4} - 0.055 \quad \mathrm{otherwise}
```

Out-of-gamut negative values (common for very hot blue stars) are clipped to zero. Verified against blackbody spectra: 2500 K → deep orange, 5772 K (Sun) → near-white, 10000 K → blue, with the B/R ratio strictly increasing in temperature. Trapezoidal integration via `np.trapezoid` with a fallback to `np.trapz` for pre-NumPy-2.0 installs.

### 10.8. Distance from parallax

Classic inversion:

```math
d_{\mathrm{pc}} = 1000 / \varpi_{\mathrm{mas}}
```

Only sources with ϖ > 0 are kept at build time. Absolute magnitude from the distance modulus:

```math
M_G = G - 5 \log_{10}(d_{\mathrm{pc}}) + 5
```

used for the "Absolute G (luminosity)" color mode. Both values are stored precomputed in the DR3 neighborhood extract so neither per-star arithmetic nor a `LOG10` extension is needed at query time; for DR4 tiers they are computed in numpy at load.

### 10.9. Color ramps

For the non-true-color modes (absmag, appmag, dist), SASpro computes a per-star scalar v, finds its 5th and 95th percentiles over the loaded sample, and maps:

```math
t = \mathrm{clip}((v - P_5) / (P_{95} - P_5),\; 0,\; 1)
```

then applies a two-segment ramp: t = 0 → blue-white (luminous), t = 0.5 → warm cream, t = 1 → orange-red (dim). Percentile normalization keeps a few outliers from flattening the entire ramp. Non-finite values (unknown G) sit at t = 0.5.

### 10.10. Point sizes

Brighter stars render bigger. Normalize G by the 2nd-98th percentile:

```math
t_G = \mathrm{clip}((G - P_2(G)) / (P_{98}(G) - P_2(G)),\; 0,\; 1)
```

and apply a linear curve where t = 0 (brightest) gets a size multiplier of 2.6 and t = 1 (faintest) gets 0.5:

```math
s = s_{\mathrm{base}} \cdot (2.6 - 2.1\, t_G)
```

with a minimum of 1.2 pixels so faint stars don't disappear sub-pixel. The slider sets s\_base (default 4 px).

### 10.11. 3D picking via projected screen position

pyqtgraph has no built-in 3D picking, so SASpro does it directly. Transform every displayed point through the current MVP matrix:

```math
\mathbf{c}_{\mathrm{clip}} = \mathbf{M}_{\mathrm{proj}} \cdot \mathbf{M}_{\mathrm{view}} \cdot (x, y, z, 1)^\top
```

Divide by w to get normalized device coordinates:

```math
(x_{\mathrm{ndc}}, y_{\mathrm{ndc}}) = (c_x / c_w, c_y / c_w)
```

Map to screen pixels (note the y-axis flip — NDC +Y is up, screen +Y is down):

```math
(x_s, y_s) = \left(\frac{1}{2}(x_{\mathrm{ndc}} + 1) \cdot W,\; \frac{1}{2}(1 - y_{\mathrm{ndc}}) \cdot H\right)
```

The point with the smallest screen distance to the click wins, with a 12-pixel tolerance and a w > 0 "in front of the camera" filter. Click vs. drag is distinguished by cursor travel: &lt; 4 pixels = click, more = orbit drag. Right-clicks that pass the click test open the context menu; left-clicks emit `pointPicked`. Cheap enough at these point counts to avoid a dedicated color-picking render pass.

### 10.12. Projection matrix across pyqtgraph versions

pyqtgraph 0.13.x's `projectionMatrix()` takes no required arguments; 0.14.0 requires both `region` and `viewport`. Calling the 0.13 form on 0.14 raises `TypeError`; the reverse works but with a region derived from the viewport. SASpro tries the 0.14 signature first, falls back to 0.13 on `TypeError`, and logs anything else — a prior bare `except` here silently returned None, which meant every click did nothing on 0.14.

### 10.13. Asterism 3D placement

Each hardcoded asterism star carries ICRS RA, Dec, and distance in parsecs. Conversion to galactic Cartesian uses astropy's frame transforms, matching the frame the neighborhood extract and the hardcoded naked-eye star table already use. The equivalent closed form (what astropy's transform produces to within precession/nutation corrections):

```math
x = d \cos(b) \cos(\ell)
```

```math
y = d \cos(b) \sin(\ell)
```

```math
z = d \sin(b)
```

where (ℓ, b) are the galactic coordinates derived from the ICRS (α, δ) by astropy's rotation. Results are cached per-asterism so switching between constellations is instant on the second visit.

### 10.14. Earth View camera math

The Earth View button for asterisms places the camera at the Sun and points it at the asterism's centroid c, so the 3D lines collapse to the familiar sky projection. From centroid position c = (c<sub>x</sub>, c<sub>y</sub>, c<sub>z</sub>) and r = \|c\|:

```math
\mathrm{azimuth} = \mathrm{atan2}(-c_y, -c_x)
```

```math
\mathrm{elevation} = \arcsin(-c_z / r)
```

(the negatives come from the convention that pyqtgraph's azimuth/elevation describe the camera's look-from direction, not look-at). Distance is set to r so the near plane sits at the Sun. Orbit from there makes the depth structure obvious.

### 10.15. Hardcoded naked-eye stars

Gaia saturates below G ≈ 3, which excludes the brightest \~800 naked-eye stars entirely. SASpro ships a hardcoded table built from Hipparcos / Gaia parallaxes (via SIMBAD cross-match) with per-star SIMBAD identifier, V mag, spectral type, B-V-derived T<sub>eff</sub>, pre-computed galactic XYZ, pre-computed sRGB (from the same CIE integrator as the XP mode, applied to a B-V-indexed stellar spectrum), and a `plx_ok` flag (false when the Hipparcos parallax SNR is &lt; 5). Their source\_ids are *negative* as a sentinel — any accidental Gaia lookup fails loudly instead of silently hitting the wrong star. They're folded into every neighborhood load that includes them in its radius. Gaia DR4 does measure about 30 of them (V 1.8–2.6: Alkaid, Polaris, Mizar, Arneb…), all within the explorer's 1 kpc reach, so a Gaia row within 30″ and 1 mag of a listed star is dropped and the star shows once, under its name. 30″ covers proper motion between the table's J2000 positions and Gaia's epoch; Mizar B, 16″ from Mizar but 1.7 mag fainter, stays.

### 10.16. Lazy GL initialization and the dialog-flicker tradeoff

Constructing a `QOpenGLWidget` inside an already-visible top-level window makes Qt destroy and recreate that window's native handle. The GL view here is deliberately built in the Neighborhood Explorer tab's `showEvent`, not in the dialog's constructor. The consequence: the *first* visit to the Neighborhood Explorer tab shows a brief flicker of this dialog as its native window is rebuilt. The alternative — building the GL view at construction time — would push that flicker to SASpro's main window, which is much worse. A one-off flicker of a modal dialog is the right place to pay the cost. Subsequent visits do nothing (an idempotent `_gl_ready` flag guards against re-entry if `showEvent` is pumped during construction).

### 10.17. Non-blocking downloads and migration

Every download, every file migration, and the neighborhood load itself run on dedicated `QThread` workers. The main dialog signals through them; a `cancel` flag lets any in-flight operation stop at the next chunk boundary. The dialog's `closeEvent` cancels all workers and `wait()`s for them to settle (2-second timeout) before the dialog actually closes, so a user who hits Close during a 50-GB download gets clean file-system state (partial `.tmp` cleaned up, no orphan handles).

### 10.18. DR4 wishlist — what's being worked around

Items that needed a Gaia DR4 re-fetch. Both libraries are now DR4:

- **`parallax_error`** — **resolved by the DR4 astrometry**: the explorer applies `parallax_over_error > 5` plus Gaia's `unreliable_astrometry = 0` and reaches 1 kpc. The RUWE + 300 pc guard remains only for the old DR3 neighborhood file.
- **`bp_rp`** — **filled in DR4** (astrometric tiers and XP sources), but the explorer doesn't colour from it yet; it would give every astrometric source a real color even without an XP spectrum. Currently stars with no XP spectrum render grey in true-color mode.
- **`synth_phot`** table empty — the schema exists but was never populated by the bulk builder. If populated at build time, true color would become three real reads instead of a `zlib.decompress` plus three CIE integrals per star.
- **XP magnitude limits** — **extended by the DR4 spectral library** to G 17 (DR3: G 2.2 to 15), with two new tiers. Stars brighter than G 4 are left out on purpose: Gaia saturates, and their XP colours run 0.06–0.7 mag too blue against Hipparcos in both releases. Their 632 DR4 spectra ship with SASpro instead, for display only (Neighborhood Explorer colours and spectra, WIMI's spectrum viewer and Star Spectra).

Everything above is a *feature* of the data, documented honestly in the UI rather than fixed in post-processing. The DR4 astrometric rebuild is what let the explorer reach 1 kpc *honestly*, not just *optimistically*, and the DR4 spectral library reaches G 17.

### 10.19. The explorer on DR4 tiers

There is no separate neighborhood file in DR4. Every tier carries a covering partial index, `idx_stars_near`, on its reliable nearby stars (`parallax >= 1 AND parallax > 5 * parallax_error AND unreliable_astrometry = 0`, i.e. within 1 kpc). Queries repeat that WHERE text verbatim (it is stored in each tier's metadata), because SQLite uses a partial index only when the query implies its condition.

A region load reads every installed tier nearest-first (`ORDER BY parallax DESC`) and merges the streams, stopping once the render cap's worth of stars lies inside the distance every stream has passed — so a capped load returns exactly the nearest N stars without reading the rest. A wedge adds a conservative ICRS RA/Dec box to the SQL; the exact galactic test runs in numpy.

One planner trap: the radius adds a second lower bound on `parallax`, and Python's SQLite (built without STAT4) ranged the index from the partial index's own 1.0 instead. Wrapping the radius bound in `likelihood(parallax >= ?, 0.001)` tells the planner it is the selective one; a 100 pc load went from 17 s to 0.6 s.

`gaia_astro_lt15.sqlite` also carries `near_faint`: the G ≥ 17 reliable stars within 300 pc, copied from the fainter tiers. It is read only for the magnitude ranges whose own tier is not installed, so nothing appears twice whatever subset of tiers you have.

---

*This page mirrors the in-app help for this tool: the document button in its window, or **Help > Documentation** (F1).*
