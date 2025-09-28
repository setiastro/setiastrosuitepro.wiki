<html><body>
<!--StartFragment--><html><head></head><body><h1>Automatic Background Extraction (ABE)</h1>
<blockquote>
<p><strong>Module:</strong> <code>pro/abe.py</code><br>
<strong>Scope:</strong> Polynomial background modeling with optional RBF refinement, smart sampling, live preview with exclusion polygons, mono/RGB. Works non-destructively; <strong>Apply</strong> commits with Undo/Redo and can optionally create a “background” document.</p>
</blockquote>
<hr>
<h2>What ABE does</h2>
<p>ABE estimates the large-scale background (gradients, vignetting, LP glow) and subtracts it from the image while <strong>preserving the global median</strong> (so overall brightness stays comparable).</p>
<p>Pipeline:</p>
<ol>
<li>
<p><em>(Optional)</em> <strong>Legacy pre-stretch</strong> to match SASv2 modeling domain.</p>
</li>
<li>
<p><strong>Downsample</strong> a working copy for fast fitting.</p>
</li>
<li>
<p><strong>Smart sampling:</strong> corners, borders, and quartiles → walk samples via a small <strong>gradient descent to a dim spot</strong> (avoids stars/nebulae) and excludes bright regions + user polygons.</p>
</li>
<li>
<p><strong>Polynomial fit</strong> (degree 0–6) on medians from small patches around each sample.</p>
</li>
<li>
<p><strong>Upscale</strong> polynomial background and subtract; <strong>re-center</strong> to original median.</p>
</li>
<li>
<p><em>(Optional)</em> <strong>RBF refinement</strong> (multiquadric) on the polynomial-corrected image.</p>
</li>
<li>
<p><em>(Optional)</em> <strong>Return background</strong> image alongside the corrected result.</p>
</li>
<li>
<p><em>(Optional)</em> <strong>Legacy un-stretch</strong> back to the source domain; keep mono/RGB shape.</p>
</li>
</ol>
<hr>
<h2>Model details (math)</h2>
<h3>1) Polynomial model (per channel)</h3>
<p>Given sample coordinates ((x_i, y_i)) and local median (z_i), build a polynomial basis (A) up to <code>degree</code> (d) and solve least squares:</p>
<p>[<br>
\min_{\mathbf{c}} \ \lVert A,\mathbf{c} - \mathbf{z} \rVert_2^2<br>
\quad\Rightarrow\quad<br>
\mathbf{c} = \operatorname*{arg,min}_{\mathbf{c}} \lVert A\mathbf{c}-\mathbf{z}\rVert_2^2<br>
]</p>
<p>Evaluate the background on the small grid and <strong>Lanczos-4</strong> upscale to full resolution.</p>
<h3>2) RBF refinement (per channel, optional)</h3>
<p>Multiquadric RBF with smoothing:</p>
<p>[<br>
\phi(r) = \sqrt{(\varepsilon r)^2 + 1}, \qquad<br>
B(\mathbf{x}) = \sum_i w_i,\phi!\left(\left|\mathbf{x} - \mathbf{x}_i\right|\right),<br>
]</p>
<p>with (\varepsilon=1) and a user <strong>Smooth</strong> parameter mapped to the solver’s <code>smooth</code>.</p>
<h3>3) Median preservation</h3>
<p>After subtracting each background estimate (B), we re-center to the <strong>original</strong> modeling-domain median (m_0):</p>
<p>[<br>
I' = \operatorname{clip}\big(I - B + (m_0 - \operatorname{median}(I - B)),,0,,1\big).<br>
]</p>
<h3>4) Mask blending (when a mask is active)</h3>
<p>Applying ABE respects the active mask (m \in [0,1]):</p>
<p>[<br>
I_{\text{final}} = m\cdot I' + (1-m)\cdot I_{\text{src}}.<br>
]</p>
<hr>
<h2>UI at a glance</h2>
<ul>
<li>
<p><strong>Preview</strong> is non-destructive; use <strong>Apply</strong> to commit.</p>
</li>
<li>
<p><strong>Exclusion polygons:</strong> left-click to draw; <strong>left-release</strong> to close; <strong>right-click</strong> to finish current poly. <strong>Clear Exclusions</strong> removes all.</p>
</li>
<li>
<p><strong>Display tools (preview only):</strong></p>
<ul>
<li>
<p><strong>Autostretch</strong> toggle (Siril-style MAD stretch).</p>
</li>
<li>
<p><strong>Zoom in/out</strong> (buttons or <strong>Ctrl+Wheel</strong>), <strong>Fit</strong> to viewport.</p>
</li>
<li>
<p><strong>Pan</strong> by middle-drag or <strong>Ctrl+Left-drag</strong>.</p>
</li>
</ul>
</li>
<li>
<p><strong>Show background</strong>: toggle to preview the modeled background instead of the corrected image.</p>
</li>
</ul>
<hr>
<h2>Parameters</h2>

Control | What it does | Typical values
-- | -- | --
Polynomial degree (0–6) | Order of the large-scale model. 0 disables polynomial (RBF-only). | 2–4
# sample points | How many points to collect across the frame (corners, borders, quartiles). Uses bright-region avoidance + local descent. | 100–400
Downsample factor | Speed vs fidelity for fitting. Larger → faster, coarser. | 4–8
Patch size (px) | Median window around each sample to reduce star contamination. | 11–31
Enable RBF refinement | Adds smooth high-order correction after polynomial. | On (default)
RBF Smooth (×0.01) | Smoothing passed to RBF solver; higher → smoother background. | 0.10–1.00
Create background document | Saves the estimated background as a new doc. | Optional
Preview background | Toggles preview between corrected image and background. | Optional


<p><strong>Mono vs RGB:</strong> ABE operates per-channel for RGB; mono is handled natively (internally expanded to RGB in legacy mode for parity, then squeezed back).</p>
<hr>
<h2>Workflow recommendations</h2>
<ol>
<li>
<p><strong>Mask first</strong> if needed (protect bright nebula/galaxy cores).</p>
</li>
<li>
<p>Start with <strong>deg=2</strong> / <strong>RBF on</strong>, <strong>Smooth=0.30–0.60</strong>, <strong>samples≈200</strong>, <strong>downsample=4</strong>.</p>
</li>
<li>
<p>Inspect with <strong>Autostretch</strong> on. If residual gradients remain:</p>
<ul>
<li>
<p>Increase <strong>samples</strong>,</p>
</li>
<li>
<p>Slightly raise <strong>Smooth</strong>,</p>
</li>
<li>
<p>Try <strong>deg=3–4</strong>,</p>
</li>
<li>
<p>Add/adjust <strong>exclusion polygons</strong>.</p>
</li>
</ul>
</li>
<li>
<p>For strong vignetting, use a <strong>higher polynomial degree</strong>; for complex LP glow, let <strong>RBF</strong> do more work (raise Smooth).</p>
</li>
<li>
<p>When satisfied, <strong>Apply</strong>. Optionally keep the <strong>background</strong> document for auditing or for <strong>difference</strong> checks.</p>
</li>
</ol>
<hr>
<h2>Performance tips</h2>
<ul>
<li>
<p><strong>Downsample</strong> dominates speed; <code>ds=4–8</code> is usually a sweet spot.</p>
</li>
<li>
<p><strong>RBF</strong> is float64 internally; larger images and high sample counts scale up CPU/GPU load.</p>
</li>
<li>
<p>Draw <strong>exclusion polygons</strong> over bright structures to improve sample quality.</p>
</li>
<li>
<p>Degree <strong>0</strong> (RBF-only) can be effective on scenes where a global polynomial is misleading.</p>
</li>
</ul>
<hr>
<h2>Edge cases &amp; notes</h2>
<ul>
<li>
<p><strong>Legacy parity:</strong> enabling legacy pre-/un-stretch reproduces SASv2 tone domain exactly before/after modeling.</p>
</li>
<li>
<p><strong>Mono input:</strong> output remains mono unless you opt to create a background document (it will match mono/RGB shape).</p>
</li>
<li>
<p><strong>Masked apply:</strong> ABE respects the active mask via (m\cdot I' + (1-m)\cdot I).</p>
</li>
<li>
<p><strong>Clipping:</strong> All intermediate and final images are kept in ([0,1]) float.</p>
</li>
<li>
<p><strong>Degree 0:</strong> Skips polynomial fit; runs <strong>RBF only</strong> (often useful on mosaics).</p>
</li>
</ul>
<hr>
<h2>API usage (headless)</h2>
<pre><code class="language-python">from pro.abe import abe_run

# image: float32 mono or RGB in [0,1] (integers OK; they are normalized internally)
corrected, background = abe_run(
    image,
    degree=2,
    num_samples=200,
    downsample=4,
    patch_size=15,
    use_rbf=True,
    rbf_smooth=0.3,       # 0.30 smoothing
    exclusion_mask=None,  # boolean mask (True = allowed)
    return_background=True,
    legacy_prestretch=True
)
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<ul>
<li>
<p><strong>Residual color cast after ABE:</strong> run <strong>Background Neutralization</strong>; or enable <strong>RBF</strong> with a slightly larger Smooth.</p>
</li>
<li>
<p><strong>Over-correction near bright objects:</strong> add <strong>exclusion polygons</strong>; increase <strong>patch size</strong>; reduce polynomial degree.</p>
</li>
<li>
<p><strong>Banding or seams in background doc:</strong> lower <strong>downsample</strong> (e.g., 4→2) or increase <strong>samples</strong>.</p>
</li>
<li>
<p><strong>Noise emphasized:</strong> ABE doesn’t denoise; follow with a light <strong>Denoise</strong> (e.g., Cosmic Clarity) if needed.</p>
</li>
</ul>
<hr>
<h2>Shortcuts &amp; interactions</h2>
<ul>
<li>
<p><strong>Ctrl + Mouse Wheel:</strong> zoom preview.</p>
</li>
<li>
<p><strong>Middle-drag / Ctrl+Left-drag:</strong> pan.</p>
</li>
<li>
<p><strong>Right-click:</strong> finish current polygon; <strong>Left-release</strong> closes it.</p>
</li>
<li>
<p><strong>Fit:</strong> scales to viewport; recenters.</p>
</li>
</ul>
<hr>
<h2>Change log (high-level)</h2>
<ul>
<li>
<p>SASv2 → SASpro port with: <strong>smart sampling</strong>, <strong>RBF refinement</strong>, <strong>polygon exclusions</strong>, <strong>median preservation</strong>, <strong>preview autostretch</strong>, <strong>zoom/pan</strong>, <strong>background doc</strong>, and <strong>mask-aware apply</strong>.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>