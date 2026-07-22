<html><body>
<!--StartFragment--><html><head></head><body><h1>Perfect Palette Picker</h1>
<p>The <strong>Perfect Palette Picker (PPP)</strong> in Seti Astro Suite Pro is your "try every narrowband palette in a few seconds" tool. It loads Ha / O III / S II (or OSC splits), auto-stretches if needed, builds a full gallery of palette variants as live thumbnails, and lets you pick, preview, zoom, fine-tune, and finally <strong>push</strong> the one you like into SASpro as a new document.</p>
<p>This page includes the <strong>full Foraxx math</strong> and credits <strong>thecoldestnights</strong> for their write-up of dynamic narrowband combinations, which inspired the version we ship. See their article here:
👉 <a href="https://thecoldestnights.com/2020/06/pixinsight-dynamic-narrowband-combinations-with-pixelmath/">https://thecoldestnights.com/2020/06/pixinsight-dynamic-narrowband-combinations-with-pixelmath/</a></p>
<hr>
<h2>1. What it does</h2>
<ul>
<li>Load <strong>Ha</strong>, <strong>O III</strong>, <strong>S II</strong>, and/or <strong>OSC1 / OSC2</strong>.</li>
<li>Optionally <strong>stretch</strong> the inputs first (so linear data previews nicely).</li>
<li><strong>Synthesize</strong> missing channels from OSC:
<ul>
<li>OSC1 → R≈Ha, (G,B)≈O III</li>
<li>OSC2 → R≈S II, (G,B)≈O III</li>
</ul>
</li>
<li>Build an <strong>18-palette gallery</strong> covering every Ha/O III/S II permutation and bicolor pairing, plus the Realistic blends, the self-switching <strong>Foraxx</strong>, and the new <strong>Dynamic Inverse</strong>.</li>
<li>Let you <strong>click a palette → preview full size → fine-tune Ha/O III/S II levels → push to a new view</strong>.</li>
</ul>
<hr>
<h2>2. Inputs</h2>
<p>Left panel:</p>
<ul>
<li><strong>Load Ha…</strong></li>
<li><strong>Load OIII…</strong></li>
<li><strong>Load SII…</strong></li>
<li><strong>Load OSC1 (Ha/OIII)…</strong></li>
<li><strong>Load OSC2 (SII/OIII)…</strong></li>
</ul>
<p>Each can come <strong>From View</strong> (an open SASpro document) or <strong>From File</strong> (<code>.tif/.fits/.xisf/.png</code> via the legacy loader).</p>
<p>Mono narrowband inputs are forced to mono; OSC inputs are treated as RGB and then split into their pseudo-narrowband channels.</p>
<p>You only need <strong>O III plus at least one of Ha or S II</strong> to build palettes. Where a palette calls for a channel you didn't load, PPP substitutes the one you did (Ha stands in for missing S II and vice versa), so every thumbnail still renders.</p>
<hr>
<h2>3. Linear input toggle</h2>
<p><strong><code>Linear input (apply statistical stretch before build)</code></strong></p>
<p>When ON (default):</p>
<ul>
<li>Each loaded channel gets the SASpro statistical stretch (<code>target_median=0.25</code>) before palette construction.</li>
<li>That makes every thumbnail useful even for <strong>linear</strong> data.</li>
</ul>
<p>When OFF:</p>
<ul>
<li>Your data is used as-is (you handle the stretch yourself).</li>
</ul>
<p>Toggling this rebuilds the stretch cache for all currently loaded channels, so you can flip it after loading without reloading anything.</p>
<hr>
<h2>4. The palette gallery</h2>
<p>Clicking <strong>Create Palettes</strong> renders every palette as a labelled thumbnail in the <strong>Palette Gallery</strong> — a separate, non-modal window that opens alongside PPP. Because it's its own window you can move it to a second monitor, resize it, and leave it open while you work.</p>
<ul>
<li><strong>Show Palette Gallery</strong> (left panel) toggles the window open and closed.</li>
<li>The gallery remembers its <strong>position and size</strong> between sessions, and whether it was open or closed when you last quit.</li>
<li>Clicking any thumbnail selects that palette (its label turns green), builds it at full resolution, and shows it in the main preview.</li>
</ul>
<p>The gallery lays out <strong>18 palettes</strong> in a 3×6 grid.</p>
<h3>4.1 Full permutations (R,G,B)</h3>
<p>All six orderings of the three emission lines:</p>

Palette | R | G | B
-- | -- | -- | --
SHO | S II | Ha | O III
HSO | Ha | S II | O III
HOS | Ha | O III | S II
OSH | O III | S II | Ha
OHS | O III | Ha | S II
SOH | S II | O III | Ha


<h3>4.3 Realistic blends</h3>
<p><strong>Realistic1</strong></p>
<pre><code class="language-text">R = (Ha + SII)/2       (or just Ha if SII is missing)
G = 0.3*Ha + 0.7*OIII
B = 0.9*OIII + 0.1*Ha
</code></pre>
<p>Soft, Ha-forward reds with O III-forward greens/blues.</p>
<p><strong>Realistic2</strong></p>
<pre><code class="language-text">R = 0.7*Ha + 0.3*SII
G = 0.3*SII + 0.7*OIII
B = OIII
</code></pre>
<p>Still narrowband-like, but less "pure SHO."</p>
<h3>4.4 Dynamic palettes</h3>
<ul>
<li><strong>Foraxx</strong> — the dynamic narrowband combination (see §6). It now <strong>switches automatically</strong> between a bicolor (Ha + O III) and tricolor (Ha + O III + S II) form depending on what you actually loaded — there's no separate bicolor option to pick.</li>
<li><strong>Dynamic Inverse</strong> — a new SASpro palette that uses the <em>absence</em> of one line to weight another (see §7).</li>
</ul>
<hr>
<h2>5. Selecting, previewing, and pushing</h2>
<ol>
<li>Load your channels.</li>
<li>Click <strong>Create Palettes</strong> to populate the gallery.</li>
<li>Click a palette thumbnail — it renders full-size in the main preview.</li>
<li>Zoom and pan the preview: mouse wheel (or Ctrl+wheel) zooms at the cursor, click-drag pans, and the zoom toolbar has in / out / fit.</li>
<li>Click <strong>Push Final to New View</strong>.</li>
</ol>
<p>Pushing opens the <strong>Adjust Palette Intensities</strong> dialog first: independent Ha / O III / S II intensity sliders (0–200%) with a live, debounced preview. Adjust to taste, then <strong>Accept</strong> to send the result into SASpro as a new document (or <strong>Reset</strong> / <strong>Discard</strong>). If no DocManager is available, PPP falls back to opening the result in a standalone viewer so you never lose the image.</p>
<hr>
<h2>6. The Foraxx math</h2>
<p>The version PPP ships follows the same idea as the Foraxx / dynamic NB approach documented by <strong>thecoldestnights</strong>:</p>
<blockquote>
<p><strong>Let O III drive the blend</strong> between Ha and S II for the red channel, use a <strong>non-linear Ha–O III mix</strong> for green, and keep O III as blue.</p>
</blockquote>
<h3>6.1 Symbols</h3>
<ul>
<li><code>H</code> = Ha, <code>O</code> = O III, <code>S</code> = S II — all normalized to <code>[0,1]</code>, computed in float32.</li>
<li>The signature non-linear weight is the gate <code>gate(x) = x^(1 - x)</code>.</li>
</ul>
<h3>6.2 The gate</h3>
<p><code>gate(x) = x^(1 - x)</code> on <code>[0,1]</code>:</p>
<ul>
<li>For <code>x ≈ 0</code> → <code>gate → 0</code> → favor the <strong>second</strong> term of a blend.</li>
<li>For <code>x ≈ 1</code> → <code>gate → 1</code> → favor the <strong>first</strong> term.</li>
<li>For intermediate <code>x</code> → a smooth, curved transition rather than a linear fade.</li>
</ul>
<p>Because every Foraxx channel is a convex blend <code>gate·A + (1-gate)·B</code> of two <code>[0,1]</code> inputs with a <code>[0,1]</code> weight, the output is <strong>always in <code>[0,1]</code></strong> — no clipping artifacts.</p>
<h3>6.3 Tricolor Foraxx (Ha + O III + S II)</h3>
<pre><code class="language-text">Wr = gate(O)          # O III steers the red blend
R  = Wr*S + (1 - Wr)*H

T  = H * O
Wg = gate(T)
G  = Wg*H + (1 - Wg)*O

B  = O
</code></pre>
<p>Cleanly:</p>
<ul>
<li><strong>Red</strong> fades between S II and Ha according to O III.</li>
<li><strong>Green</strong> is a non-linear Ha↔O III mix, strongest where both are present.</li>
<li><strong>Blue</strong> is O III.</li>
</ul>
<h3>6.4 Bicolor Foraxx (Ha + O III only)</h3>
<p>When no real S II is loaded, Foraxx automatically uses the two-channel form so you still get that curvy Foraxx green:</p>
<pre><code class="language-text">R = H
B = O
T = H * O
W = gate(T)
G = W*H + (1 - W)*O
</code></pre>
<h3>6.5 How the switch is decided</h3>
<p>Foraxx checks whether S II was <strong>actually loaded</strong> — not whether S II happens to be non-empty after substitution. If you loaded Ha + O III, you get bicolor Foraxx; if you loaded all three, you get tricolor. (Note that "present" means <em>loaded</em>, so a blank or junk S II frame will still route you to the tricolor path.)</p>
<hr>
<h2>7. Dynamic Inverse</h2>
<p><strong>Dynamic Inverse</strong> extends the Foraxx idea of cross-dependency — where one channel's math depends on <em>another</em> line — by weighting channels using the <strong>absence</strong> of a line rather than only its presence. As with Foraxx, every channel is a convex blend of <code>[0,1]</code> values with a <code>[0,1]</code> weight, so results stay in gamut.</p>
<pre><code class="language-text"># S, O, H below are the three loaded lines routed into the roles used by the blend
tO = 1 - O
R  = tO*H + (1 - tO)*S     # one line fills O III voids, the other fills O III-rich zones

tH = gate(1 - H)
G  = (1 - tH)*H + tH*O     # O III fills the gaps where the gating line is absent

B  = tH*O + (1 - tH)*(0.5*O)   # O III, biased into the gated line's empty regions
</code></pre>
<p>The result: emission structures that occupy <em>different</em> lines get pushed toward <em>different</em> hues, because each channel is steered by where another line <strong>isn't</strong>. On typical tri-band data this reads as stronger spatial separation between the Ha, O III, and S II structures than a straight permutation gives.</p>
<hr>
<h2>8. Shout-out</h2>
<blockquote>
<p>This whole dynamic NB / Foraxx-style approach is thanks to people like <strong>thecoldestnights</strong>, who documented the idea and the PixelMath structure so clearly here:
<a href="https://thecoldestnights.com/2020/06/pixinsight-dynamic-narrowband-combinations-with-pixelmath/">https://thecoldestnights.com/2020/06/pixinsight-dynamic-narrowband-combinations-with-pixelmath/</a>
Perfect Palette Picker bakes that workflow into a GUI, adds OSC synthesis, auto-stretch, zoom/pan, a popout gallery, per-line intensity tuning, and one-click "push to view."</p>
</blockquote>
<hr>
<h2>9. Quick workflow recap</h2>
<ol>
<li>Load your channels (Ha / O III / S II, or OSC1 / OSC2).</li>
<li>Leave <strong>Linear input</strong> on for linear data; turn it off if you've already stretched.</li>
<li>Click <strong>Create Palettes</strong>.</li>
<li>Browse the <strong>Palette Gallery</strong> — drag it to a second monitor if you like.</li>
<li>Click a palette to preview it full-size; zoom and pan to inspect.</li>
<li><strong>Push Final to New View</strong>, fine-tune the Ha / O III / S II sliders, and <strong>Accept</strong>.</li>
<li>Your chosen palette lands in SASpro as a new document — ready for curves, star work, and signatures.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>