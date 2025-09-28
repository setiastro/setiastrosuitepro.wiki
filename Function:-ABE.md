<html><body>
<!--StartFragment--><html><head></head><body><p>Absolutely — here’s the <strong>ABE</strong> wiki page rewritten in Markdown using <strong>fenced <code>```math</code> blocks</strong> so equations render cleanly on GitHub.</p>
<hr>
<h1>Automatic Background Extraction (ABE)</h1>
<blockquote>
<p><strong>Module:</strong> <code>pro/abe.py</code><br>
Polynomial background model (degree 0–6) with optional <strong>RBF</strong> refinement, smart sampling, exclusion polygons, non-destructive preview, and mask-aware apply. Works on mono and RGB float images in ([0,1]).</p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>ABE estimates a smooth background (B) (gradients, vignetting, LP glow) and subtracts it while <strong>preserving the global median</strong> of the modeling domain.</p>
<p><strong>Pipeline</strong></p>
<ol>
<li>
<p><em>(Optional)</em> legacy <strong>pre-stretch</strong> (SASv2 parity).</p>
</li>
<li>
<p><strong>Downsample</strong> a working copy for fitting.</p>
</li>
<li>
<p><strong>Smart sampling</strong>: corners, borders, quartiles → gradient-descent to <strong>dim</strong> patches; avoid bright regions and respect user <strong>exclusion polygons</strong>.</p>
</li>
<li>
<p><strong>Polynomial fit</strong> (degree (d)) on patch medians.</p>
</li>
<li>
<p><strong>Upscale background</strong>, subtract, <strong>re-center to original median</strong>.</p>
</li>
<li>
<p><em>(Optional)</em> <strong>RBF refinement</strong>.</p>
</li>
<li>
<p><em>(Optional)</em> return the <strong>background</strong> image.</p>
</li>
<li>
<p><em>(Optional)</em> legacy <strong>un-stretch</strong> back to source domain.</p>
</li>
</ol>
<hr>
<h2>Mathematics</h2>
<h3>Polynomial background (per channel)</h3>
<p>We fit coefficients (\mathbf{c}) of a 2-D polynomial basis (degree (d)) by least squares on sample patch medians:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="bold">c</mi><mtext>  </mtext><mo>=</mo><mtext>  </mtext><mi>arg</mi><mo>⁡</mo><munder><mrow><mi>min</mi><mo>⁡</mo></mrow><mi mathvariant="bold">c</mi></munder><mtext>  </mtext><mi mathvariant="normal">∥</mi><mi>A</mi><mi mathvariant="bold">c</mi><mo>−</mo><mi mathvariant="bold">z</mi><msubsup><mi mathvariant="normal">∥</mi><mn>2</mn><mn>2</mn></msubsup></mrow><annotation encoding="application/x-tex">\mathbf{c}
\;=\;
\arg\min_{\mathbf{c}}
\;\|A\mathbf{c}-\mathbf{z}\|_2^2
</annotation></semantics></math></span>
<p>Evaluate on the downsampled grid to get (B_{\text{poly}}^{\downarrow}), then upscale (Lanczos-4) → full-res (B_{\text{poly}}).</p>
<hr>
<h3>RBF refinement (optional, per channel)</h3>
<p>We refine large-scale structure with a multiquadric RBF:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>ϕ</mi><mo stretchy="false">(</mo><mi>r</mi><mo stretchy="false">)</mo><mo>=</mo><msqrt><mrow><mo stretchy="false">(</mo><mi>ε</mi><mi>r</mi><msup><mo stretchy="false">)</mo><mn>2</mn></msup><mo>+</mo><mn>1</mn></mrow></msqrt><mo separator="true">,</mo><mspace width="1em"></mspace><mi>ε</mi><mo>=</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">\phi(r) = \sqrt{(\varepsilon r)^2 + 1}, \quad \varepsilon = 1
</annotation></semantics></math></span>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>B</mi><mtext>rbf</mtext></msub><mo stretchy="false">(</mo><mi mathvariant="bold">x</mi><mo stretchy="false">)</mo><mo>=</mo><munder><mo>∑</mo><mi>i</mi></munder><msub><mi>w</mi><mi>i</mi></msub><mtext>  </mtext><mi>ϕ</mi><mtext> ⁣</mtext><mrow><mo fence="true">(</mo><mo stretchy="false">∥</mo><mi mathvariant="bold">x</mi><mo>−</mo><msub><mi mathvariant="bold">x</mi><mi>i</mi></msub><mo stretchy="false">∥</mo><mo fence="true">)</mo></mrow></mrow><annotation encoding="application/x-tex">B_{\text{rbf}}(\mathbf{x})
=
\sum_{i} w_i\;
\phi\!\left(\lVert \mathbf{x} - \mathbf{x}_i \rVert\right)
</annotation></semantics></math></span>
<p>The UI <strong>Smooth</strong> slider maps to the solver’s <code>smooth</code> parameter.</p>
<hr>
<h3>Median preservation</h3>
<p>Let (m_0=\operatorname{median}(I)) in the modeling domain. After subtracting (B):</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msup><mi>I</mi><mo mathvariant="normal" lspace="0em" rspace="0em">′</mo></msup><mtext>  </mtext><mo>=</mo><mtext>  </mtext><mi mathvariant="normal">clip</mi><mo>⁡</mo><mtext> ⁣</mtext><mo fence="false" stretchy="true" minsize="1.8em" maxsize="1.8em">(</mo><mi>I</mi><mo>−</mo><mi>B</mi><mo>+</mo><mo fence="false" stretchy="true" minsize="1.2em" maxsize="1.2em">[</mo><msub><mi>m</mi><mn>0</mn></msub><mo>−</mo><mi mathvariant="normal">median</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>I</mi><mo>−</mo><mi>B</mi><mo stretchy="false">)</mo><mo fence="false" stretchy="true" minsize="1.2em" maxsize="1.2em">]</mo><mo separator="true">,</mo><mtext> </mtext><mn>0</mn><mo separator="true">,</mo><mtext> </mtext><mn>1</mn><mo fence="false" stretchy="true" minsize="1.8em" maxsize="1.8em">)</mo></mrow><annotation encoding="application/x-tex">I' \;=\; \operatorname{clip}\!\Big(
I - B + \big[m_0 - \operatorname{median}(I - B)\big],\, 0,\, 1
\Big)
</annotation></semantics></math></span>
<hr>
<h3>Mask-aware apply (when a mask (m\in[0,1]) is active)</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>I</mi><mtext>final</mtext></msub><mtext>  </mtext><mo>=</mo><mtext>  </mtext><mi>m</mi><mtext> </mtext><msup><mi>I</mi><mo mathvariant="normal" lspace="0em" rspace="0em">′</mo></msup><mo>+</mo><mo stretchy="false">(</mo><mn>1</mn><mo>−</mo><mi>m</mi><mo stretchy="false">)</mo><mtext> </mtext><mi>I</mi></mrow><annotation encoding="application/x-tex">I_{\text{final}} \;=\; m\,I' + (1-m)\,I
</annotation></semantics></math></span>
<hr>
<h2>UI &amp; Preview</h2>
<ul>
<li>
<p><strong>Preview</strong> is non-destructive; <strong>Apply</strong> commits a history step (Undo/Redo).</p>
</li>
<li>
<p><strong>Exclusion polygons:</strong><br>
Left-click to add points → left-release closes polygon. Right-click ends the current polygon. <strong>Clear Exclusions</strong> removes all.</p>
</li>
<li>
<p><strong>Display tools (preview only):</strong><br>
<strong>Autostretch</strong> (Siril-style MAD), <strong>Zoom In/Out</strong> (<strong>Ctrl+Wheel</strong>), <strong>Fit to Preview</strong>, <strong>Pan</strong> (Middle-drag or <strong>Ctrl+Left-drag</strong>).</p>
</li>
</ul>
<hr>
<h2>Parameters</h2>

Control | Purpose | Typical
-- | -- | --
Polynomial degree (d\in[0,6]) | Order of large-scale model; (d=0) ⇒ skip poly (RBF-only). | 2–4
# Samples | Points for fit (bright-region avoidance + descent to dim). | 100–400
Downsample | Speed vs fidelity for fitting. | 4–8
Patch size (px) | Median window at each sample (reduces star influence). | 11–31
Enable RBF | High-order smooth correction after poly. | On
RBF Smooth (×0.01) | Larger = smoother (B_{\text{rbf}}). | 0.30–0.60
Create background doc | Also output (B) as a separate document. | Optional
Preview background | Show (B) instead of (I'). | Optional


<p><strong>Mono vs RGB:</strong> RGB is fitted per-channel; mono is handled natively (legacy mode briefly expands to RGB for parity, then squeezes back).</p>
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
<p>Inspect with <strong>Autostretch</strong>. If residual gradients remain: raise <strong>samples</strong>, adjust <strong>Smooth</strong>, try (d=3!-!4), and add polygons.</p>
</li>
<li>
<p>Strong vignetting → increase <strong>degree</strong>; complex LP glow → rely more on <strong>RBF</strong> (raise <strong>Smooth</strong>).</p>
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
<h3>Tips &amp; edge cases</h3>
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
<hr>
<blockquote>
<p><strong>Note for the wiki:</strong> GitHub renders math with <code>$…$</code>, <code>$$…$$</code>, <strong>or</strong> fenced ```math blocks. The fenced form used above is the most reliable on GitHub Wikis.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>