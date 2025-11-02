<html><body>
<!--StartFragment--><html><head></head><body><h1>Multi-Frame Deconvolution (MFDeconv) – Seti Astro Suite Implementation</h1>
<p><strong>Status:</strong> Stable core, streaming/tiled variant merged<br>
<strong>Context:</strong> This page documents how our MFDeconv in <strong>Seti Astro Suite / SASpro</strong> evolved from the original “simple RL over many aligned frames” into the current, robust, GPU-aware, SR-aware, and Mac-safe implementation.</p>
<p><strong>Related docs:</strong></p>
<ul>
<li>
<p>📄 <strong>Our whitepaper</strong>: <em>Seti Astro Multi-Frame Deconvolution in the Presence of Outliers and Heterogeneous PSFs</em> – <strong>(put your URL here)</strong><br>
<code>https://www.setiastro.com/docs/mfdeconv-whitepaper</code></p>
</li>
<li>
<p>📄 <strong>Original paper (Sukurdeep et al., 2025)</strong>: <em>Robust Multi-Frame Deconvolution for Seeing-Limited Astrophotography</em> – <strong></strong><br>
<code>https://iopscience.iop.org/article/10.3847/1538-3881/adfb72/pdf</code></p>
</li>
<li>
<p>💻 <strong>SAS / SASpro implementation (repo)</strong> – <strong>(link to your GitHub / internal repo page)</strong><br>
<code>https://github.com/setiastro/setiastrosuitepro</code><br>
(see: <code>pro/mfdeconv.py</code>, <code>pro/star_alignment.py</code>, <code>legacy/image_manager.py</code>, <code>pro/runtime_torch.py</code>)</p>
</li>
</ul>
<hr>
<h2>1. Overview</h2>
<p>Our MFDeconv is designed for <strong>large, aligned astro stacks</strong> (tens to hundreds of frames) where:</p>
<ol>
<li>
<p>Each frame can have a <strong>slightly different PSF</strong> (focus drift, seeing, guiding, filter changes).</p>
</li>
<li>
<p>Some frames contain <strong>impulsive outliers</strong> (planes, satellites, sensor glitches).</p>
</li>
<li>
<p>We want to optionally solve on a <strong>super-resolution (SR) grid</strong> and back-project corrections.</p>
</li>
<li>
<p>We want it to <strong>run on GPU when available</strong> (CUDA / MPS / DirectML) but <strong>not crash Macs</strong>.</p>
</li>
<li>
<p>We want it to <strong>stream</strong> and <strong>tile</strong> so that laptops with 16 GB can still finish the run.</p>
</li>
</ol>
<p>This is basically the pipeline described in <strong>Sukurdeep et al. (2025)</strong>, but:</p>
<ul>
<li>
<p>we <strong>tightened the seeding</strong> (robust median / σ-clipped running mean),</p>
</li>
<li>
<p>we <strong>generalized</strong> to FITS <strong>and</strong> XISF with tile-level reads,</p>
</li>
<li>
<p>we added an <strong>early-stop</strong> based on actual update magnitudes,</p>
</li>
<li>
<p>we added a <strong>GPU → CPU fallback</strong> when the device goes busy mid-run.</p>
</li>
</ul>
<hr>
<h2>2. Background and References</h2>
<ul>
<li>
<p><strong>Sukurdeep et al. (2025)</strong> describe a multi-frame RL-style method where <em>each frame</em> contributes a PSF-weighted correction, and robustness is obtained by <strong>downweighting large residuals</strong> (Huber / Tukey class).<br>
→ Link: <code>https://doi.org/10.xxxx/sukurdeep2025-mfdeconv</code> <em>(placeholder)</em></p>
</li>
<li>
<p><strong>Our whitepaper</strong> rephrases that in Seti Astro terms:</p>
<ul>
<li>
<p>“frame” = calibrated + registered light</p>
</li>
<li>
<p>“PSF” = per-frame PSF measured during alignment or synthesized from FWHM</p>
</li>
<li>
<p>“robustness” = σ-clipped or Huber-weighted residuals</p>
</li>
<li>
<p>“streaming” = read just enough of each frame to update the global estimate<br>
→ Link: <code>https://www.setiastro.com/docs/mfdeconv-whitepaper</code> <em>(placeholder)</em></p>
</li>
</ul>
</li>
<li>
<p><strong>Implementation note</strong>: our code lives in <strong>SASpro</strong> right next to the stacking, star-alignment, and PSF tools so we can reuse:</p>
<ul>
<li>
<p>per-frame PSFs from alignment</p>
</li>
<li>
<p>star masks from SEP</p>
</li>
<li>
<p>variance maps from background estimation</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>3. High-Level Algorithm (what we actually run)</h2>
<ol>
<li>
<p><strong>Scan stack</strong></p>
<ul>
<li>
<p>Find common intersection size across FITS/XISF (<code>_common_hw_from_paths(...)</code>).</p>
</li>
<li>
<p>Prime XISF cache if any XISF present.</p>
</li>
</ul>
</li>
<li>
<p><strong>Build / lift PSFs</strong></p>
<ul>
<li>
<p>Build per-frame PSFs and their adjoints (flipped PSFs).</p>
</li>
<li>
<p>If SR is requested (r &gt; 1): <strong>lift PSFs</strong> to SR grid (solve or naïve upsample), <strong>force odd size</strong>.</p>
</li>
</ul>
</li>
<li>
<p><strong>Seed (robust)</strong></p>
<ul>
<li>
<p>If <code>seed_mode="median"</code> → use <strong>tiled median</strong> over all frames, FITS/XISF-aware, channel-aware.</p>
</li>
<li>
<p>Else → use <strong>σ-clipped bootstrap streaming</strong>: average first B, estimate global MAD, masked-mean, then Welford updates.</p>
</li>
</ul>
</li>
<li>
<p><strong>SR lift (optional)</strong></p>
<ul>
<li>
<p>If r &gt; 1, upsample <strong>seed</strong> to SR grid using sum-preserving upsample.</p>
</li>
</ul>
</li>
<li>
<p><strong>Iterate (RL/MM style)</strong> for <code>iters</code>:</p>
<ul>
<li>
<p>For each batch of frames:</p>
<ul>
<li>
<p>Load frame(s) as CHW (float32), plus <strong>mask</strong> and <strong>variance</strong> if present.</p>
</li>
<li>
<p>Predict with that frame’s PSF <strong>on the SR grid</strong>.</p>
</li>
<li>
<p>Downsample prediction to native if r &gt; 1.</p>
</li>
<li>
<p>Form <strong>residual</strong> = (observed − predicted).</p>
</li>
<li>
<p>Build <strong>robust weight map</strong> = f(residual, mask, variance, huber_delta).</p>
</li>
<li>
<p>Upsample weighted residuals back to SR grid if r &gt; 1.</p>
</li>
<li>
<p>Back-project with <strong>adjoint PSF</strong> → accumulate <strong>num</strong> and <strong>den</strong>.</p>
</li>
</ul>
</li>
<li>
<p>Do multiplicative update<br>
<code>x ← x * clip(num/den, 1/kappa, kappa)</code><br>
and relax:<br>
<code>x ← (1 − α) x + α x_next</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Early stop</strong></p>
<ul>
<li>
<p>Track <strong>EMA</strong> of |update−1| and EMA of relative change.</p>
</li>
<li>
<p>If both small for ≥2 iters and <code>it ≥ min_iters</code> → stop.</p>
</li>
</ul>
</li>
<li>
<p><strong>Save</strong> FITS with full MFDeconv metadata.</p>
</li>
</ol>
<hr>
### 3a. Robustness: Huber, δ (delta), and κ (kappa)

This is the little “why is it not blowing up?” section.

Our MFDeconv lets you pick **ρ** (the loss) as either:

* `rho="l2"` → plain least-squares (fast, but very sensitive to bad pixels)
* `rho="huber"` → **Huber** loss (what we recommend)

#### What is Huber?

Huber is a loss that is **quadratic near 0** (like L2) and **linear in the tails** (like L1).
For a residual ( r ):

[
\text{Huber}_\delta(r) =
\begin{cases}
\frac{1}{2} r^2, & |r| \le \delta \
\delta \bigl(|r| - \frac{1}{2}\delta\bigr), & |r| > \delta
\end{cases}
]

* Small residuals → treated like normal L2 → good for detail.
* Big residuals → **downweighted** → good for planes, hot pixels, cosmic rays, bad dither.

From this loss we get a **weight** ( \frac{\psi(r)}{r} ) that we apply to each pixel’s correction. That’s the thing you see in the code as `psi_over_r`.

#### What is δ (delta)?

* **δ** is the **threshold** where we switch from “this is a normal residual” to “this is probably an outlier.”
* In our code you can:

  * set **a fixed** `huber_delta = 0.01` (example), **or**
  * set **auto** by passing **negative** delta (what the code does in the GPU path): it measures the batch RMS/MAD and picks a δ that matches the actual noise of *this* stack.

**Smaller δ → more aggressive rejection.**
**Bigger δ → more forgiving.**

So:

* If you have **a lot** of impulsive junk → **smaller δ** (or keep auto, it will track it).
* If your data is **very clean** and you want it to behave like classic RL → **bigger δ** or even `rho="l2"`.

#### What is κ (kappa) in our update?

After we build the usual RL/MM ratio

[
\text{ratio} = \frac{\text{num}}{\text{den} + \varepsilon}
]

we **do not** trust it blindly. We clip it:

```text
upd = clip(ratio, 1/κ, κ)
x   = x * upd
```

* **κ > 1** limits how much a **single iteration** can brighten/darken any pixel.
* Typical values: **2.0** (our default), sometimes **1.5** if you want it really calm.

**Lower κ → safer, slower, fewer artifacts, but more iterations.**
**Higher κ → more aggressive, faster local contrast recovery, but easier to ring/blow out.**

This is **independent** of Huber. Huber says “how much do I trust this *pixel*’s residual?”
κ says “how much do I let *any* pixel change this iteration?”

#### How do these interact?

* **Big residual + Huber** → residual gets downweighted → less influence → stable.
* **Big residual + L2** → residual stays big → can dominate → unstable unless κ is low.
* **Auto-delta Huber + κ≈2** → good general-purpose setting for real astro stacks.

#### Practical tuning (for the wiki)

* **Noisy, widefield, satellites**

  * `rho="huber"`
  * `huber_delta = -2.5` *(auto from MAD, 2.5×)*
  * `kappa = 1.8`
    → very safe.

* **Good data, want faster convergence**

  * `rho="huber"`
  * `huber_delta = -3.5` *(more forgiving)*
  * `kappa = 2.0 – 2.5`
    → sharper per-iter.

* **Lab / synthetic / no outliers**

  * `rho="l2"`
  * `kappa = 2.5`
    → classic RL feel.

That’s it — drop this right under §3 in the wiki.

<h2>4. Key Additions vs “older normal” MFDeconv</h2>
<h3>4.1 Robust seeding (two paths)</h3>
<ul>
<li>
<p><strong>Tiled median</strong> (<code>_seed_median_streaming(...)</code>):</p>
<ul>
<li>
<p>Reads tiles <code>(256×256)</code> over <strong>all</strong> frames</p>
</li>
<li>
<p>Works on <strong>luma</strong> or <strong>per-channel</strong></p>
</li>
<li>
<p>Can offload the per-tile median to torch on GPU</p>
</li>
<li>
<p>Uses FITS/XISF tile readers</p>
</li>
</ul>
</li>
<li>
<p><strong>Bootstrap + σ-clipped Welford</strong> (<code>_seed_bootstrap_streaming(...)</code>):</p>
<ul>
<li>
<p>Average first B frames</p>
</li>
<li>
<p>Estimate <strong>global MAD</strong> → build mask</p>
</li>
<li>
<p>Masked mean over B</p>
</li>
<li>
<p>Then Welford μ–σ updates with σ-clip on the rest</p>
</li>
</ul>
</li>
</ul>
<p><strong>Why:</strong> planes/sats/hot columns in <em>early</em> frames used to poison the seed. This fixes it.</p>
<hr>
<h3>4.2 Memory / streaming model</h3>
<p>We introduced a generic helper:</p>
<pre><code class="language-python">_mem_model(
    grid_hw=(H, W),
    r=sr_factor,
    ksize=psf_size,
    channels=C,
    mem_target_mb=mem_budget,
    prefer_tiles=False,
)
</code></pre>
<p>This picks:</p>
<ul>
<li>
<p><strong>batch_frames</strong> (how many frames to process per iter)</p>
</li>
<li>
<p><strong>tiles</strong> (HxW) + <strong>halo</strong> size</p>
</li>
</ul>
<p>When <code>low_mem=True</code>:</p>
<ul>
<li>
<p>disable CPU→GPU prefetch</p>
</li>
<li>
<p>clamp LRU cache to 2</p>
</li>
<li>
<p>use bigger SEP tiles for varmaps</p>
</li>
<li>
<p>shrink star-mask canvas</p>
</li>
</ul>
<p>👉 This is purely to <strong>bound peak memory</strong> on 16 GB Macs and lower-tier Windows laptops.</p>
<hr>
<h3>4.3 MPS-safe grouped convolution</h3>
<p>On Apple Silicon we can’t rely on the “1 big grouped conv with G=B*C” trick. So we added the guarded version:</p>
<ul>
<li>
<p><strong>CUDA / CPU</strong>: run <strong>one</strong> grouped conv</p>
</li>
<li>
<p><strong>MPS</strong>: loop per-sample, per-channel → slower but correct → no random crashes</p>
</li>
</ul>
<p>This is the part that fixes “it works on Windows (CUDA) but not on Mac.”</p>
<hr>
<h3>4.4 GPU → CPU fallback</h3>
<p>If, during an iteration, we hit:</p>
<ul>
<li>
<p>CUDA OOM that can’t be fixed by halving batch, <strong>or</strong></p>
</li>
<li>
<p>CUDA “device busy / unavailable” type error,</p>
</li>
</ul>
<p>then we:</p>
<ol>
<li>
<p>Switch <strong>this iteration</strong> to CPU,</p>
</li>
<li>
<p>Recompute accumulators in NumPy,</p>
</li>
<li>
<p>From that point on, keep running on CPU.</p>
</li>
</ol>
<p>That way the user doesn’t lose a 30-minute run because Windows decided to hiccup the GPU.</p>
<hr>
<h3>4.5 SR-coherent loop</h3>
<p>Old “quick” SR paths just upscaled at the end.<br>
<strong>Current</strong> path:</p>
<ol>
<li>
<p>PSFs are <strong>lifted</strong> to SR</p>
</li>
<li>
<p>Predictions are made on <strong>SR</strong></p>
</li>
<li>
<p>Residuals are formed on <strong>native</strong></p>
</li>
<li>
<p>Adjoint is done on <strong>SR</strong></p>
</li>
<li>
<p>Final image is <strong>already</strong> SR sized</p>
</li>
</ol>
<p>So SR isn’t cosmetic — it’s in the actual deconvolution math.</p>
<hr>
<h2>5. Math Sketch (Seti Astro wording)</h2>
<p>Let:</p>
<ul>
<li>
<p>( x ) = current SR estimate (C×H×W)</p>
</li>
<li>
<p>( y_i ) = i-th observed frame (C×h×w)</p>
</li>
<li>
<p>( H_i ) = forward operator = (PSF conv on SR) + (downsample if SR&gt;1)</p>
</li>
<li>
<p>( H_i^\top ) = adjoint = (upsample if SR&gt;1) + (PSFᵀ conv on SR)</p>
</li>
<li>
<p>( w_i ) = robust weight map (includes mask &amp; variance)</p>
</li>
</ul>
<p>Then per iter we do:</p>
<ol>
<li>
<p><strong>Forward:</strong><br>
[<br>
\hat y_i = H_i x<br>
]</p>
</li>
<li>
<p><strong>Residual:</strong><br>
[<br>
r_i = y_i - \hat y_i<br>
]</p>
</li>
<li>
<p><strong>Robust weight (Huber):</strong><br>
[<br>
w_i = \frac{\psi(r_i)}{r_i} \cdot m_i \cdot \frac{1}{\sigma_i^2 + \varepsilon}<br>
]<br>
where ( m_i ) is the mask (0…1) and ( \sigma_i^2 ) is the variance map.</p>
</li>
<li>
<p><strong>Backproject:</strong><br>
[<br>
\text{num} \mathrel{+}= H_i^\top ( w_i \odot y_i )<br>
]<br>
[<br>
\text{den} \mathrel{+}= H_i^\top ( w_i \odot \hat y_i )<br>
]</p>
</li>
<li>
<p><strong>Multiplicative update:</strong><br>
[<br>
x \leftarrow x \cdot \text{clip}\left(\frac{\text{num}}{\text{den} + \varepsilon}, \frac{1}{\kappa}, \kappa \right)<br>
]</p>
</li>
<li>
<p><strong>Relax:</strong><br>
[<br>
x \leftarrow (1-\alpha) x_{\text{old}} + \alpha x<br>
]</p>
</li>
</ol>
<p>This is the same structure as Sukurdeep et al., except:</p>
<ul>
<li>
<p>we explicitly model masks,</p>
</li>
<li>
<p>we explicitly model per-frame variances,</p>
</li>
<li>
<p>we allow SR in both forward and adjoint.</p>
</li>
</ul>
<hr>
<h2>6. File I/O specifics (FITS / XISF)</h2>
<ul>
<li>
<p>We support:</p>
<ul>
<li>
<p>2-D FITS → interpreted as mono</p>
</li>
<li>
<p>3-D FITS (CHW or HWC) → we detect channel axis</p>
</li>
<li>
<p>XISF → we go through <code>_xisf_cached_array(...)</code> and slice tiles</p>
</li>
</ul>
</li>
<li>
<p>Tile readers:</p>
<ul>
<li>
<p><code>_read_tile_fits(...)</code> – FITS-only, memmaped</p>
</li>
<li>
<p><code>_read_tile_fits_any(...)</code> – FITS or XISF, figure out axis order, return HW / CHW / HWC</p>
</li>
<li>
<p><code>_infer_channels_from_tile(...)</code> – reads a 1×1 tile to decide C=1 or 3</p>
</li>
</ul>
</li>
</ul>
<p><strong>Why this is here:</strong> this is what makes the <strong>tiled median seed</strong> possible.</p>
<hr>
<h2>7. Headers we write</h2>
<p>When MFDeconv finishes, we write a FITS with at least:</p>
<ul>
<li>
<p><code>MFDECONV = T</code></p>
</li>
<li>
<p><code>MF_COLOR = 'luma' | 'rgb' | ...</code></p>
</li>
<li>
<p><code>MF_RHO   = 'huber' | 'l2'</code></p>
</li>
<li>
<p><code>MF_HDEL  = &lt;float&gt;</code> (Huber delta; &lt;0 means “auto from RMS”)</p>
</li>
<li>
<p><code>MF_MASK  = T/F</code> (auto star masks used)</p>
</li>
<li>
<p><code>MF_VAR   = T/F</code> (auto variance maps used)</p>
</li>
<li>
<p><code>MF_SR    = &lt;int&gt;</code> (super-resolution factor, 1 = native)</p>
</li>
<li>
<p><code>MF_SRSIG = &lt;float&gt;</code> (if SR&gt;1)</p>
</li>
<li>
<p><code>MF_SRIT  = &lt;int&gt;</code>  (if SR&gt;1)</p>
</li>
<li>
<p><code>MF_ITMAX = &lt;int&gt;</code> (requested iters)</p>
</li>
<li>
<p><code>MF_ITERS = &lt;int&gt;</code> (actual iters used, post early-stop)</p>
</li>
<li>
<p><code>MF_ESTOP = T/F</code>   (early stop triggered)</p>
</li>
</ul>
<p>This is so <strong>SAS</strong> can later show “how was this built?” in the UI.</p>
<hr>
<h2>8. Where this lives in Seti Astro Suite</h2>
<ul>
<li>
<p><strong>Core logic</strong> (what you pasted):</p>
<ul>
<li>
<p><code>pro/mfdeconv.py</code> (or your current name)</p>
</li>
<li>
<p>possibly split helpers in <code>legacy/image_manager.py</code> for FITS/XISF</p>
</li>
</ul>
</li>
<li>
<p><strong>Upstream producers</strong> (what feeds it):</p>
<ul>
<li>
<p><code>pro/star_alignment.py</code> → PSFs, transforms</p>
</li>
<li>
<p><code>pro/stacking_suite.py</code> → calibrated + registered frames</p>
</li>
<li>
<p><code>pro/runtime_torch.py</code> → uniform torch import on Windows/macOS/Linux</p>
</li>
</ul>
</li>
<li>
<p><strong>Downstream consumers</strong> (what reads the result):</p>
<ul>
<li>
<p>main doc manager (<code>pro/doc_manager.py</code>)</p>
</li>
<li>
<p>image viewers (Qt) – show the MFDeconv FITS</p>
</li>
<li>
<p>future: drizzle / SR inspect</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>9. How it maps to the papers</h2>

Paper / Doc | What we took | What we added
-- | -- | --
Sukurdeep et al. (2025) | Per-frame PSF, robust residual weighting, adjoint back-projection | SR-coherent loop, per-frame variance maps, SAS FITS/XISF realities
Our MFDeconv Whitepaper | SAS-specific terms (light, PSF from alignment, SEP masks), streaming/tiled story | GPU→CPU fallback, MPS-safe grouped conv, early-stop heuristics
SAS Implementation | all of the above | I/O adapters, QProgress feedback, per-iter saves, QSettings-friendly options


<hr>
<h2>10. Changelog (short)</h2>
<ul>
<li>
<p><strong>2025-03</strong> – integrated low-mem branch (tiled median, smaller SEP tiles, LRU clamp)</p>
</li>
<li>
<p><strong>2025-03</strong> – added MPS-safe grouped conv (fixes mac)</p>
</li>
<li>
<p><strong>2025-03</strong> – added GPU→CPU fallback (keeps run alive)</p>
</li>
<li>
<p><strong>2025-03</strong> – unified SR path (PSF, forward, adjoint all on SR grid)</p>
</li>
<li>
<p><strong>2025-04</strong> – documented in this wiki</p>
</li>
</ul>
<hr>
<h2>11. Links </h2>
<ul>
<li>
<p>Whitepaper (Seti Astro):<br>
<code>https://www.setiastro.com/docs/mfdeconv-whitepaper</code></p>
</li>
<li>
<p>Sukurdeep et al. 2025 (original):<br>
<code>https://iopscience.iop.org/article/10.3847/1538-3881/adfb72/pdf</code></p>
</li>
<li>
<p>SAS / SASpro implementation:<br>
<code>https://github.com/setiastro/setiastrosuitepro/tree/main/pro</code><br>
(look for <code>mfdeconv</code>, <code>runtime_torch</code>, and FITS/XISF helpers)</p>
</li>
</ul>
<hr>
<p>If you drop this into the wiki as-is, just replace the three placeholder links above with the real ones and it’ll read clean.</p></body></html><!--EndFragment-->
</body>
</html>