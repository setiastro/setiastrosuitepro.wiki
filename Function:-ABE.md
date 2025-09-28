<html><body>
<hr>
<h1>Automatic Background Extraction (ABE)</h1>
<p>Polynomial background modeling with optional RBF refinement, smart sampling, exclusion polygons, non-destructive preview, and mask-aware apply. Works with mono or RGB float images in ([0,1]).</p>
<hr>
<h2>What ABE Does</h2>
<ul>
<li>
<p>Estimates a smooth background (B) (gradients, vignetting, LP glow).</p>
</li>
<li>
<p>Subtracts (B) while <strong>preserving the global median</strong> of the working domain.</p>
</li>
<li>
<p>Optionally refines with <strong>RBF</strong> for complex/curvy gradients.</p>
</li>
<li>
<p>Respects <strong>user exclusion polygons</strong> and <strong>active masks</strong>.</p>
</li>
</ul>
<hr>
<h2>Workflow (at a glance)</h2>
<ol>
<li>
<p><em>(Optional)</em> Legacy <strong>pre-stretch</strong> for SASv2 parity.</p>
</li>
<li>
<p><strong>Downsample</strong> a working copy for fitting.</p>
</li>
<li>
<p><strong>Smart sampling</strong> (corners, borders, quartiles) → gradient-descent to <strong>dim</strong> patches; avoid bright regions; honor <strong>exclusions</strong>.</p>
</li>
<li>
<p><strong>Polynomial fit</strong> (degree (d)) on patch medians.</p>
</li>
<li>
<p><strong>Upscale</strong>, subtract, <strong>re-center to original median</strong>.</p>
</li>
<li>
<p><em>(Optional)</em> <strong>RBF refinement</strong>; re-center again.</p>
</li>
<li>
<p><em>(Optional)</em> Produce a <strong>background</strong> document.</p>
</li>
<li>
<p><em>(Optional)</em> Legacy <strong>un-stretch</strong> back to source domain.</p>
</li>
</ol>
<hr>
<h2>Mathematics</h2>
<h3>1) Polynomial background (per channel)</h3>
<p>We fit a 2-D polynomial of degree (d) to sample patch medians by least squares:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="bold">c</mi><mo>=</mo><mi>arg</mi><mo>⁡</mo><munder><mrow><mi>min</mi><mo>⁡</mo></mrow><mi mathvariant="bold">c</mi></munder><msubsup><mrow><mo fence="true">∥</mo><mi>A</mi><mtext> </mtext><mi mathvariant="bold">c</mi><mo>−</mo><mi mathvariant="bold">z</mi><mo fence="true">∥</mo></mrow><mn>2</mn><mn>2</mn></msubsup></mrow><annotation encoding="application/x-tex">\mathbf{c}
=
\arg\min_{\mathbf{c}}
\left\| A\,\mathbf{c} - \mathbf{z} \right\|_2^2
</annotation></semantics></math></span>
<p>Evaluate on the downsampled grid to get (B_{\text{poly}}^{\downarrow}), then upscale (Lanczos-4) to full resolution (B_{\text{poly}}).</p>
<hr>
<h3>2) RBF refinement (optional, per channel)</h3>
<p>Multiquadric RBF with (\varepsilon=1) and smoothing (s):</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>ϕ</mi><mo stretchy="false">(</mo><mi>r</mi><mo stretchy="false">)</mo><mo>=</mo><msqrt><mrow><mo stretchy="false">(</mo><mi>ε</mi><mi>r</mi><msup><mo stretchy="false">)</mo><mn>2</mn></msup><mo>+</mo><mn>1</mn></mrow></msqrt><mo separator="true">,</mo><mspace width="2em"></mspace><msub><mi>B</mi><mtext>rbf</mtext></msub><mo stretchy="false">(</mo><mi mathvariant="bold">x</mi><mo stretchy="false">)</mo><mo>=</mo><munder><mo>∑</mo><mi>i</mi></munder><msub><mi>w</mi><mi>i</mi></msub><mtext>  </mtext><mi>ϕ</mi><mtext> ⁣</mtext><mo fence="false" stretchy="true" minsize="1.2em" maxsize="1.2em">(</mo><mo stretchy="false">∥</mo><mi mathvariant="bold">x</mi><mo>−</mo><msub><mi mathvariant="bold">x</mi><mi>i</mi></msub><mo stretchy="false">∥</mo><mo fence="false" stretchy="true" minsize="1.2em" maxsize="1.2em">)</mo></mrow><annotation encoding="application/x-tex">\phi(r) = \sqrt{(\varepsilon r)^2 + 1}, \qquad
B_{\text{rbf}}(\mathbf{x})
=
\sum_{i} w_i\;
\phi\!\big(\lVert \mathbf{x} - \mathbf{x}_i \rVert\big)
</annotation></semantics></math></span>
<hr>
<h3>3) Median preservation (after any subtraction)</h3>
<p>Let (m_0=\operatorname{median}(I)) in the modeling domain. After subtracting a background (B):</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msup><mi>I</mi><mo mathvariant="normal" lspace="0em" rspace="0em">′</mo></msup><mtext>  </mtext><mo>=</mo><mtext>  </mtext><mi mathvariant="normal">clip</mi><mo>⁡</mo><mtext> ⁣</mtext><mo fence="false" stretchy="true" minsize="1.8em" maxsize="1.8em">(</mo><mi>I</mi><mo>−</mo><mi>B</mi><mo>+</mo><mo fence="false" stretchy="true" minsize="1.2em" maxsize="1.2em">[</mo><msub><mi>m</mi><mn>0</mn></msub><mo>−</mo><mi mathvariant="normal">median</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>I</mi><mo>−</mo><mi>B</mi><mo stretchy="false">)</mo><mo fence="false" stretchy="true" minsize="1.2em" maxsize="1.2em">]</mo><mo separator="true">,</mo><mtext>  </mtext><mn>0</mn><mo separator="true">,</mo><mtext>  </mtext><mn>1</mn><mo fence="false" stretchy="true" minsize="1.8em" maxsize="1.8em">)</mo></mrow><annotation encoding="application/x-tex">I' \;=\; \operatorname{clip}\!\Big(
I - B + \big[m_0 - \operatorname{median}(I - B)\big],\; 0,\; 1
\Big)
</annotation></semantics></math></span>
<hr>
<h3>4) Mask-aware apply (if a mask (m\in[0,1]) is active)</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>I</mi><mtext>final</mtext></msub><mtext>  </mtext><mo>=</mo><mtext>  </mtext><mi>m</mi><mtext> </mtext><msup><mi>I</mi><mo mathvariant="normal" lspace="0em" rspace="0em">′</mo></msup><mo>+</mo><mo stretchy="false">(</mo><mn>1</mn><mo>−</mo><mi>m</mi><mo stretchy="false">)</mo><mtext> </mtext><mi>I</mi></mrow><annotation encoding="application/x-tex">I_{\text{final}} \;=\; m\,I' + (1-m)\,I
</annotation></semantics></math></span>
<hr>
<h2>UI &amp; Preview</h2>
<ul>
<li>
<p><strong>Preview</strong> is non-destructive; <strong>Apply</strong> commits a history step (Undo/Redo).</p>
</li>
<li>
<p><strong>Exclusion polygons:</strong> left-click to add points → left-release closes; right-click cancels current polygon; <strong>Clear Exclusions</strong> removes all.</p>
</li>
<li>
<p><strong>Preview navigation:</strong> <strong>Autostretch</strong> toggle (Siril-style MAD), <strong>Zoom In/Out</strong> (Ctrl+Wheel), <strong>Fit to Preview</strong>, <strong>Pan</strong> (Middle-drag or Ctrl+Left-drag).</p>
</li>
</ul>
<hr>
<h2>Parameters</h2>

Control | Purpose | Typical
-- | -- | --
Polynomial degree (d\in[0,6]) | Order of large-scale model; (d=0) = skip poly (RBF-only). | 2–4
# Samples | Count of fit points (dim-patch medians with bright-region avoidance). | 100–400
Downsample | Speed vs fidelity for fitting. | 4–8
Patch size (px) | Median window per sample (reduces star influence). | 11–31
Enable RBF | High-order smooth correction after polynomial. | On
RBF Smooth (×0.01) | Larger ⇒ smoother (B_{\text{rbf}}). | 0.30–0.60
Create background doc | Also output (B) as a separate document. | Optional
Preview background | Show (B) instead of (I'). | Optional


<p><strong>Mono vs RGB:</strong> RGB is modeled <strong>per-channel</strong>; mono is handled natively. (Legacy parity briefly expands mono to RGB internally, then squeezes back.)</p>
<hr>
<h2>Practical Tips</h2>
<ul>
<li>
<p><strong>RBF-only:</strong> set degree (d=0).</p>
</li>
<li>
<p><strong>Over-correction near bright structures:</strong> add polygons, increase patch size, or lower (d).</p>
</li>
<li>
<p><strong>Residual color cast after ABE:</strong> run <strong>Background Neutralization</strong>.</p>
</li>
<li>
<p><strong>Seams/banding in (B):</strong> reduce <strong>Downsample</strong> or increase <strong>Samples</strong>.</p>
</li>
<li>
<p><strong>Performance:</strong> fitting cost scales with <strong>Samples</strong>; RBF is float64 and benefits from downsample.</p>
</li>
</ul>
<hr>
<h2>Preview Display Aids (for linear data)</h2>
<ul>
<li>
<p><strong>Display Stretch</strong> (preview-only autostretch) — helps evaluate background removal without altering data.</p>
</li>
<li>
<p><strong>Zoom In / Zoom Out / Fit to Preview</strong> — verify corners, borders, and large-scale gradients.</p>
</li>
<li>
<p><strong>Pan</strong> — inspect specific features after subtraction.</p>
</li>
</ul>
<hr>
<p><em>Note:</em> GitHub renders math with <code>$…$</code>, <code>$$…$$</code>, <strong>or</strong> fenced ```math blocks. The fenced form used above is the most reliable on GitHub Wikis.</p></body></html><!--EndFragment-->
</body>
</html>