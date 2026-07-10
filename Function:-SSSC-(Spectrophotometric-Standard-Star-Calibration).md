<html><body>
<!--StartFragment--><html><head></head><body><h1>Function: Spectrophotometric Standard Star Calibration (SSSC)</h1>
<p><strong>No-QE-curve color calibration.</strong> SSSC calibrates the color of your image using the stars already in it — compared against real measured spectra from the Gaia space mission — <strong>without ever asking you for a sensor QE curve</strong>.</p>
<p>Traditional tools (SPCC-style) need you to pick your camera's quantum efficiency curve from a list. The problem: those curves are marketing material. They're measured at room temperature on a bare sensor die, and they know nothing about your AR coating, your telescope's mirrors, your flattener, or your sky. SSSC flips the problem around: instead of <em>assuming</em> your system's response, it <strong>solves for it</strong> from your own data. The only curves you supply are your <strong>filter curves</strong> — the one thing manufacturers actually measure well.</p>
<p>This is the same calibration philosophy the Gaia mission uses internally to calibrate nearly two billion stars — pointed at <em>your</em> camera instead.</p>
<p>📄 <strong><a href="https://www.setiastro.com/s/Spectrophotometric-Standard-Star-Calibration.pdf">SSSC White Paper (PDF)</a></strong> — full technical details, mathematical derivations, and references.</p>

<p>Code: <code><a href="https://raw.githubusercontent.com/setiastro/setiastrosuitepro/refs/heads/main/src/setiastro/saspro/sssc.py">sssc.py</a></code></p>
<hr>
<h2>The core idea</h2>
<p>For every calibrator star, Gaia has measured a real spectrum (~330–1050 nm). SSSC pushes those spectra through your filter curves and asks:</p>
<blockquote>
<p>"What system response R(λ) best explains the difference between what Gaia says this star emits and what my camera actually recorded?"</p>
</blockquote>
<p>The model for each star and channel:</p>
<pre><code class="language-math">measured_c = k_c \times \int flux_{star}(\lambda) \cdot T_{filter}(\lambda) \cdot R(\lambda)\, d\lambda
</code></pre>
<p><strong>R(λ)</strong> — the effective system response — absorbs <em>everything</em> a QE datasheet can't tell you: true sensor QE at operating temperature, AR coating, mirror/lens throughput, flattener transmission, and atmospheric extinction that night. It's solved, not assumed.</p>
<hr>
<h2>The bootstrap stages</h2>
<p>How detailed a solution you get depends on how many calibrator stars your field has, and how much color variety they span (hot blue stars pin down the blue edge of each filter; cool red stars pin down the red edge). SSSC picks the best stage automatically:</p>

Stage | Requires | What it solves | Roughly equivalent to
-- | -- | -- | --
Stage 1 | 5+ stars | Scalar gains k_R, k_G, k_B | Traditional scalar SPCC white balance
Stage 2 | 50+ stars | Color-dependent gain within each band | Polynomial SPCC — but with no QE assumption
Stage 3 | 200+ stars, B−V span ≥ 1.5 | The full R(λ) shape per channel | Nothing else does this
Stage 4 | Future (Gaia DR4 + multi-night data) | Hardware vs. atmosphere separated | Your rig's actual measured QE curve


<p>Every stage that runs reports its residual RMS on the same scale, so the diagnostics show you exactly how much each stage improved things.</p>
<p><strong>Stage 3 gets smarter over time.</strong> Each run on the same filter+camera combination is saved and seeds the next run. The R(λ) solution refines with every session — calibration accuracy accumulates.</p>
<p><strong>The Stage 4 endgame:</strong> once enough multi-night data at different airmasses exists, the stable hardware part of R(λ) gets separated from the changing atmospheric part and locked in permanently. From then on, every calibration runs at Stage 2 speed with Stage 3+ accuracy — using your empirically measured QE curve instead of a datasheet guess. And it self-maintains: mirror aging, sensor drift, or a filter swap shows up as drift in the curve.</p>
<hr>
<h2>Parameters (UI)</h2>
<h3>Step 1: Fetch Stars &amp; Spectra</h3>
<p>Detects stars in your (plate-solved) image and gathers reference data for them:</p>
<ul>
<li>Matches detections against the <strong>local Gaia DR3 library</strong> (stars with XP spectra become primary calibrators)</li>
<li>Queries <strong>SIMBAD</strong> for spectral types and magnitudes</li>
<li>Falls back to <strong>Pickles templates</strong> for stars without a Gaia spectrum</li>
</ul>
<p>After Step 1 you'll see a spectral type histogram and a pie chart showing where your calibrators came from.</p>
<h3>Filters</h3>
<ul>
<li><strong>R / G / B Filter</strong>: your channel filter curves. For OSC, use the matching Bayer curves.</li>
<li><strong>LP/Cut 1 &amp; 2</strong>: any light-pollution or cut filters in the light path. These multiply into all three channels.</li>
<li><strong>White Reference</strong>: the reference SED (G2V solar is the usual choice).</li>
</ul>
<h3>Camera / Rig label</h3>
<p>Free-text label (e.g. <code>IMX492 · EdgeHD f/7</code>). This separates the saved R(λ) history per sensor/optical train, so solutions from different rigs sharing a filter set don't mix. Leave blank if you only have one setup.</p>
<h3>Step 2: Run SSSC Calibration</h3>
<ul>
<li><strong>BG Neutralize</strong>: optional background neutralization before/after calibration.</li>
<li><strong>Star σ</strong>: SEP star detection threshold. Default 15. Lower it for sparse fields if you need more calibrators.</li>
</ul>
<h3>Advanced</h3>
<ul>
<li><strong>R(λ) ctrl pts</strong>: resolution of the Stage 3 response curve.
<ul>
<li><strong>8</strong> — default, good for 200–600 stars</li>
<li><strong>12</strong> — finer, ~600+ stars</li>
<li><strong>16</strong> — high resolution, ~1000+ stars</li>
<li>More points on too few stars fits noise, not your system. Leave at 8 unless you have a dense field.</li>
</ul>
</li>
<li><strong>Max stars</strong>: photometry cap (default 500). Stars are chosen brightest-first, Gaia-spectrum stars prioritized. Dim stars add noise, not accuracy.</li>
</ul>
<h3>Clear History</h3>
<p>Deletes all saved R(λ) solutions for the current filter+camera combination. The next run starts fresh. Use this if you changed something in the optical train and want to rebuild the solution from scratch.</p>
<hr>
<h2>Diagnostics panels</h2>
<p>After Step 2 you get a four-panel report:</p>
<ol>
<li><strong>Solved R(λ) per channel</strong> — your system's actual measured response inside each filter passband (Stage 3), with the filter curves shaded behind it. This is the plot that replaces the QE datasheet.</li>
<li><strong>Residuals before/after</strong> — the calibrator stars collapsing onto the zero line after correction.</li>
<li><strong>Calibration Quality by Stage</strong> — the RMS waterfall. Shows each stage's residual, the improvement it contributed, and (for stages you haven't reached) how many more stars you'd need.</li>
<li><strong>B−V coverage</strong> — the color spread of your calibrators, i.e. whether the field supports Stage 3.</li>
</ol>
<hr>
<h2>Workflow</h2>
<ol>
<li><strong>Plate solve</strong> the image first (SSSC needs a WCS to match stars).</li>
<li>Open SSSC and run <strong>Step 1: Fetch Stars &amp; Spectra</strong>.</li>
<li>Set your <strong>R/G/B filters</strong>, any <strong>LP/cut filters</strong>, and your <strong>Camera/Rig label</strong>.</li>
<li>Run <strong>Step 2: Run SSSC Calibration</strong>.</li>
<li>Check the diagnostics — especially the stage waterfall and the B−V coverage.</li>
<li><strong>Run it again on other images from the same rig.</strong> Each run refines R(λ) and seeds the next. This is the whole point — the solution gets better the more you use it.</li>
</ol>
<p>Apply commits to the active document with full undo, and the calibration details (stage, star count, gains, RMS, session ID) are written into the document metadata.</p>
<hr>
<h2>Notes &amp; tips</h2>
<ul>
<li><strong>You do not need a QE curve. Ever.</strong> If you've been agonizing over which QE curve in a list "matches" your camera — that entire problem is gone.</li>
<li><strong>More runs = better calibration.</strong> Unlike other tools where every image is a fresh start, SSSC accumulates. Same filters + same rig label = shared, refining solution.</li>
<li><strong>Wide-field images are Stage 3 gold.</strong> A 0.5–2° field typically has 200–600 Gaia XP calibrators — plenty. Narrow fields may land at Stage 2, which already matches or beats QE-based calibration.</li>
<li><strong>OSC users:</strong> the green Bayer filter has a sneaky secondary red leak. SSSC handles this automatically (half-power passband clip on green) — no action needed, just know it's accounted for.</li>
<li><strong>Weird fields</strong> (carbon stars, extreme colors) are guarded against: the Stage 2 fit validates itself and degrades gracefully rather than blowing up.</li>
<li><strong>Changed your optical train?</strong> Update the Camera/Rig label (starts a new history) or hit Clear History for the current one.</li>
<li><strong>Gaia DR4</strong> will roughly triple the calibrator count per field — fields stuck at Stage 2 will reach Stage 3, and Stage 4 (permanent measured hardware curve) becomes possible. SSSC is already built for that migration.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>