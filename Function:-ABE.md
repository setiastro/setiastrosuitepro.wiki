
<h1>Automatic Background Extraction (ABE)</h1>
<blockquote>
<p><strong>Module:</strong> <code>pro/abe.py</code><br>
Polynomial background model (degree 0–6) with optional <strong>RBF</strong> refinement, smart sampling, exclusion polygons, live preview, and mask-aware apply. Works on mono and RGB float images in ([0,1]).</p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>ABE estimates a smooth background (B) (gradients, vignetting, LP glow) and subtracts it while <strong>preserving the global median</strong> of the modeling domain.</p>
<p>Pipeline:</p>
<ol>
<li>
<p><em>(Optional)</em> legacy <strong>pre-stretch</strong> (SASv2 parity).</p>
</li>
<li>
<p><strong>Downsample</strong> working copy for fitting.</p>
</li>
<li>
<p><strong>Smart sampling</strong>: corners, borders, quartiles → gradient-descent to local <strong>dim</strong> patches; avoid bright areas + user <strong>exclusion polygons</strong>.</p>
</li>
<li>
<p><strong>Polynomial fit</strong> (degree (d)) on local medians.</p>
</li>
<li>
<p><strong>Upscale</strong> background, subtract, <strong>re-center to original median</strong>.</p>
</li>
<li>
<p><em>(Optional)</em> <strong>RBF refinement</strong>.</p>
</li>
<li>
<p><em>(Optional)</em> return the <strong>background image</strong>.</p>
</li>
<li>
<p><em>(Optional)</em> legacy <strong>un-stretch</strong> back to source domain.</p>
</li>
</ol>
<hr>
<h2>Model details</h2>
<h3>Polynomial background (per channel)</h3>
<p>Given samples ({(x_i,y_i,z_i)}) where (z_i) is the median of a small patch:</p>
<p>[<br>
\min_{\mathbf{c}} \ \lVert A,\mathbf{c} - \mathbf{z}\rVert_2^2<br>
\qquad\Rightarrow\qquad<br>
\mathbf{c} = \arg\min_{\mathbf{c}} \lVert A\mathbf{c}-\mathbf{z}\rVert_2^2,<br>
]</p>
<p>where (A) is the polynomial basis (up to degree (d)).<br>
Evaluate on the small grid and <strong>Lanczos-4</strong> upscale to full resolution to get (B_{\text{poly}}).</p>
<h3>RBF refinement (optional, per channel)</h3>
<p>Multiquadric RBF with smoothing:</p>
<p>[<br>
\phi(r)=\sqrt{(\varepsilon r)^2+1}, \quad \varepsilon=1,\qquad<br>
B_{\text{rbf}}(\mathbf{x})=\sum_i w_i,\phi!\left(\lVert \mathbf{x}-\mathbf{x}_i\rVert\right).<br>
]</p>
<p>The UI <strong>Smooth</strong> slider maps to the solver’s <code>smooth</code> parameter.</p>
<h3>Median preservation</h3>
<p>Let (m_0=\operatorname{median}(I)) in the modeling domain. After subtracting a background (B):</p>
<p>[<br>
I'=\operatorname{clip}!\big(I - B + (m_0-\operatorname{median}(I-B)),,0,,1\big).<br>
]</p>
<h3>Mask-aware apply</h3>
<p>If a mask (m\in[0,1]) is active:</p>
<p>[<br>
I_{\text{final}} = m,I' + (1-m),I.<br>
]</p>
<hr>
<h2>UI</h2>
<ul>
<li>
<p><strong>Preview</strong> is non-destructive; <strong>Apply</strong> commits with Undo/Redo.</p>
</li>
<li>
<p><strong>Exclusion polygons:</strong> left-click to draw; <strong>left-release</strong> closes; <strong>right-click</strong> ends current polygon; <strong>Clear Exclusions</strong> removes all.</p>
</li>
<li>
<p><strong>Display tools (preview only):</strong> <strong>Autostretch</strong> (Siril-style MAD), <strong>Zoom In/Out</strong> (<strong>Ctrl+Wheel</strong>), <strong>Fit</strong>, <strong>Pan</strong> (Middle-drag or <strong>Ctrl+Left-drag</strong>).</p>
</li>
<li>
<p><strong>Preview background</strong> toggle shows (B) instead of (I').</p>
</li>
</ul>
<hr>
<h2>Parameters</h2>

Control | Purpose | Typical
-- | -- | --
Polynomial degree (d\in[0,6]) | Order of large-scale model; (d=0) ⇒ skip poly (RBF-only). | 2–4
# Samples | Points for fit (with bright-region avoidance + descent). | 100–400
Downsample | Speed vs fidelity for fitting. | 4–8
Patch size (px) | Median window at each sample (reduces star influence). | 11–31
Enable RBF | High-order smooth correction after poly. | On
RBF Smooth (×0.01) | Smoother background with higher value. | 0.30–0.60
Create background doc | Output (B) as a new document. | Optional
Preview background | Show (B) in preview. | Optional


<p><strong>Mono vs RGB:</strong> RGB is fitted per-channel; mono is handled natively (legacy mode briefly expands to RGB for parity then squeezes back).</p>
<hr>
<h2>Recommended workflow</h2>
<ol>
<li>
<p>Add a <strong>mask</strong> if you want to protect bright structures.</p>
</li>
<li>
<p>Start with (d=2), <strong>RBF on</strong>, <strong>Smooth</strong> (0.3!-!0.6), <strong>samples ≈ 200</strong>, <strong>downsample = 4</strong>.</p>
</li>
<li>
<p>Inspect with <strong>Autostretch</strong>. If residual gradients persist: raise <strong>samples</strong>, tweak <strong>Smooth</strong>, try (d=3!-!4), and add polygons.</p>
</li>
<li>
<p>Strong vignetting → raise <strong>degree</strong>; complex LP glow → let <strong>RBF</strong> do more (raise <strong>Smooth</strong>).</p>
</li>
<li>
<p><strong>Apply</strong>; optionally keep the <strong>background</strong> document.</p>
</li>
</ol>
<hr>
<h2>Headless API</h2>
<pre><code class="language-python">from pro.abe import abe_run

corrected, background = abe_run(
    image,                 # float32 mono or RGB in [0,1] (integers normalized)
    degree=2,
    num_samples=200,
    downsample=4,
    patch_size=15,
    use_rbf=True,
    rbf_smooth=0.3,        # 0.30 smoothing
    exclusion_mask=None,   # boolean mask; True = allowed
    return_background=True,
    legacy_prestretch=True
)
</code></pre>
<hr>
<h2>Tips &amp; edge cases</h2>
<ul>
<li>
<p><strong>RBF-only:</strong> set degree (d=0).</p>
</li>
<li>
<p><strong>Over-correction near bright objects:</strong> add polygons, increase <strong>patch size</strong>, lower (d).</p>
</li>
<li>
<p><strong>Color cast after ABE:</strong> run <strong>Background Neutralization</strong>.</p>
</li>
<li>
<p><strong>Seams/banding in (B):</strong> reduce <strong>downsample</strong> or increase <strong>samples</strong>.</p>
</li>
<li>
<p><strong>Performance:</strong> downsample drives speed; RBF is float64 and scales with samples.</p>
</li>
</ul>
<hr></body></html><!--EndFragment-->
</body>
</html>