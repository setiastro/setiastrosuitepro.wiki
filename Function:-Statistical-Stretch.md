# Function: Statistical Stretch

Analytic, **target-median** stretch. Models tone mapping with the midtones-transfer curve and solves it **in closed form** to move the image median from the current value (T) to a chosen target (T') (both in ((0,1))). Works on mono and RGB float data in ([0,1]).

---

## Tone curve & closed-form solution

**Midtones-transfer family**

```math
f_a(x) = \frac{3^{a}\,x}{\left(3^{a}-1\right)x + 1}, \qquad x\in[0,1].
```

Here (a) is a real-valued “amount” that analytically continues the effect of applying the midtones operator (a) times.

**Solve for (a) that maps median (T \rightarrow T')**

```math
a \;=\; \frac{\log\!\Big(\dfrac{T'}{1-T'} \cdot \dfrac{1-T}{T}\Big)}{\log 3},
\qquad T,T'\in(0,1).
```

(Then the image is mapped by (x \mapsto f_a(x)). This is **not** arcsinh; it is a closed-form midtones transfer aimed precisely at a target median.)

---

## Parameters (UI)

* **Target median** ((T')): desired median after stretching.
* **Linked channels** (RGB only):

  * **On:** compute one (a) from the global median and apply to all channels (preserves color balance).
  * **Off:** compute/apply per channel (can correct color skew but may shift balance).
* **Normalize to ([0,1]):** optional post-stretch rescale so min/max land in ([0,1]).
* **Curves boost:** optional gentle S-curve after the analytic stretch.

  * **Strength:** (s\in[0,1]) controls contrast lift around mid-tones.

---

## Mask-aware apply

If a mask (m\in[0,1]) is active, the result is blended:

```math
I_{\text{final}} \;=\; m \cdot I_{\text{stretched}} \;+\; (1-m)\cdot I_{\text{source}}.
```

---

## Workflow

1. Pick **Target median** (common starts: 0.20–0.35).
2. Choose **Linked** vs **Unlinked** (RGB).
3. Optionally enable **Normalize** and/or **Curves boost**.
4. **Preview** and adjust; **Apply** commits (with undo).

---

## Preview & Navigation (non-destructive)

* **Zoom In/Out**, **100%**, **Fit**.
* **Ctrl+Wheel** to zoom at cursor; **drag** to pan.
* Preview shows the stretched image only; the source is untouched until **Apply**.

---

## Notes & tips

* Because (f_a) is monotone and compresses highlights smoothly, it’s star-friendly compared to aggressive global curves.
* For RGB stacks with color imbalance, try **Unlinked** first to equalize medians, then a small **Curves boost**.
* If subsequent tools expect linear range, keep **Normalize** off; otherwise enable it to keep outputs in ([0,1]).
