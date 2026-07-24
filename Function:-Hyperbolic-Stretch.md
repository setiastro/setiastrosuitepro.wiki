# Function: Hyperbolic Stretch

Interactive hyperbolic tone-mapping with a live histogram and transfer-curve
display. Two distinct stretch families are available — SASpro's **Universal
Hyperbolic Stretch** and the **Generalised Hyperbolic Stretch** of Mike
Cranfield and David Payne — alongside ArcSinh, Logarithmic, Exponential and
Power-of-Inverted-Pixels modes. Works on **K (luma)** or individual **R/G/B**
channels, with live preview, zoom/pan, masking support, and one-click apply.

---

## The histogram / curve panel

The panel on the left plots the **exact transfer curve** that will be applied —
not an approximation of it. Whatever shape you see is what lands on the pixels.

* **Faint fill** — the histogram of the image as it is now.
* **Solid fill** — the histogram as it will be after the stretch.
* **Coloured line** — the transfer curve for the active channel.
* **Dashed diagonal** — identity, for reference.
* **Dashed verticals** — SP, and for GHS also LP / HP / BP.
* **Dotted verticals** — the pixel value under the cursor, updated as you move
  over the preview.

**Zoom and pan.** Linear data puts essentially the entire histogram inside the
first couple of percent of the range, where it is useless to look at. Mouse
wheel over the panel zooms the x axis around the cursor; the `+` / `-` buttons
zoom around the centre; `1:1` returns to the full range; the scrollbar beneath
pans once you're zoomed in. The visible range is printed in the lower-left
corner.

**Log** rescales the histogram bars logarithmically. This is a display setting
only and never touches image data.

**Clip readout** below the panel reports the percentage of pixels the current
curve would drive to pure black or pure white.

**Setting the pivot.** Double-click or Ctrl+Click anywhere on the histogram —
or on the image preview — to place the symmetry point there. The SP slider and
spinbox stay in sync either way.

---

# Universal Hyperbolic Stretch

SASpro's own hyperbolic family. Its defining property is that $`\alpha`$ acts
directly on the local slope at the symmetry point — you set how hard the curve
bends exactly where you placed the pivot, and $`\beta`$ decides how that bend is
split between shadows and highlights.

## The curve (math)

**Base hyperbolic form (left half):**

```math
H_{\alpha,\beta}(u)=\frac{u^{\alpha}}{u^{\alpha}+\beta\,(1-u)^{\alpha}},
\qquad u\in[0,1],\ \alpha>0,\ \beta>0
```

**Mirrored form (right half):** replace $`\beta`$ with $`\beta^{-1}`$:

```math
\tilde{H}_{\alpha,\beta}(u)=\frac{u^{\alpha}}{u^{\alpha}+\beta^{-1}\,(1-u)^{\alpha}}
```

Let the **pivot** be $`u_* \in (0,1)`$. We remap the domain so that the left
half $`[0,\tfrac12]`$ spans $`[0,u_*]`$ and the right half $`[\tfrac12,1]`$
spans $`[u_*,1]`$:

```math
u_p(u)=
\begin{cases}
2\,u_*\,u, & u\le \tfrac12 \\
u_*+2(1-u_*)\left(u-\tfrac12\right), & u>\tfrac12
\end{cases}
```

We also scale the outputs so the curve passes smoothly through the pivot.
Define the mid-values $`m_L=H_{\alpha,\beta}(\tfrac12)`$ and
$`m_R=\tilde{H}_{\alpha,\beta}(\tfrac12)`$. The **piecewise curve** before
protection and $`\gamma`$ is:

```math
v_p(u)=
\begin{cases}
\dfrac{u_*}{\max(m_L,\varepsilon)}\,H_{\alpha,\beta}(u), & u\le \tfrac12 \\[10pt]
u_*+\dfrac{1-u_*}{\max(1-m_R,\varepsilon)}\left(\tilde{H}_{\alpha,\beta}(u)-m_R\right), & u>\tfrac12
\end{cases}
```

with $`\varepsilon>0`$.

**LP/HP protection** blends toward identity on each side of the pivot, with
$`0\le \mathrm{LP},\mathrm{HP}\le 1`$:

```math
v_{p,\mathrm{prot}}(u)=
\begin{cases}
(1-\mathrm{LP})\,v_p(u)+\mathrm{LP}\,u_p(u), & u_p(u)\le u_* \\
(1-\mathrm{HP})\,v_p(u)+\mathrm{HP}\,u_p(u), & u_p(u)\ge u_*
\end{cases}
```

**$`\gamma`$ lift** (power-law in output):

```math
f(u)=\Big(\mathrm{clip}\big(v_{p,\mathrm{prot}}(u),0,1\big)\Big)^{1/\gamma},
\qquad \gamma>0
```

Finally, the curve is **monotonicized** (non-decreasing) and LUT-applied to the
chosen channel.

## Controls

* **α, β:** shape and balance of the hyperbolic roll-off (both > 0)
* **γ:** output power-law lift
* **LP / HP:** protection (blend-back) for **L**ow (left of pivot) / **H**igh
  (right of pivot)
* **SP:** the pivot $`u_*`$

Lower **β** favors shadows; higher **β** favors highlights around the pivot.

---

# Generalised Hyperbolic Stretch (Cranfield/Payne)

A different family, and not a reparameterisation of the one above. Rather than
setting slope at the pivot, GHS sets a **total stretch amount** and then a
**concentration** parameter deciding how tightly that stretch gathers around
the symmetry point. Instead of blending back toward identity, it protects
shadows and highlights by continuing the curve as a **straight tangent line**
beyond LP and HP — the stretch simply stops applying there.

In practice this makes GHS strong at the specific job it was designed for:
lifting faint signal a long way without pulling read noise up with it, and
without flattening stellar cores.

## The curve (math)

Everything is measured outward from the symmetry point. Write
$`t=\lvert x-\mathrm{SP}\rvert`$, and let $`D`$ be the stretch amount and $`b`$
the local stretch intensity. The kernel integral is:

```math
g(t)=
\begin{cases}
1-\left(1+D\,b\,t\right)^{-1/b}, & b>0 \quad \text{(hyperbolic)} \\[6pt]
1-e^{-Dt}, & b=0 \quad \text{(exponential)} \\[6pt]
\ln\left(1+Dt\right), & b=-1 \quad \text{(logarithmic)} \\[6pt]
\dfrac{\left(1+DBt\right)^{(B-1)/B}-1}{B-1}, \quad B=-b, & b<0
\end{cases}
```

$`g`$ is increasing with $`g(0)=0`$, so the transform is its **odd extension**
about the pivot:

```math
G(x)=\mathrm{sgn}\left(x-\mathrm{SP}\right)\,g\!\left(\lvert x-\mathrm{SP}\rvert\right)
```

**Shadow and highlight protection** replace $`G`$ with its own tangent line
outside $`[\mathrm{LP},\mathrm{HP}]`$:

```math
G(x)=
\begin{cases}
-g(\mathrm{SP}-\mathrm{LP})+g'(\mathrm{SP}-\mathrm{LP})\,(x-\mathrm{LP}), & x<\mathrm{LP} \\[4pt]
\ \ \ g(\mathrm{HP}-\mathrm{SP})+g'(\mathrm{HP}-\mathrm{SP})\,(x-\mathrm{HP}), & x>\mathrm{HP}
\end{cases}
```

The **black point** is applied first, before anything else:

```math
x \leftarrow \max\left(0,\ \frac{x-\mathrm{BP}}{1-\mathrm{BP}}\right)
```

and the result is finally rescaled so the endpoints are pinned:

```math
f(x)=\frac{G(x)-G(0)}{G(1)-G(0)}
```

SASpro's **γ** control is applied after this, consistently with the other
stretch modes.

## Controls

* **D:** stretch factor, entered as $`\ln(D+1)`$ so the slider stays useful
  across its whole travel. 0 is identity.
* **b:** local stretch intensity. Large positive values concentrate the stretch
  tightly around SP; 0 gives the exponential form; −1 gives the logarithmic
  form; negative values spread the stretch more broadly.
* **SP:** symmetry point — the brightness the stretch is centred on. For linear
  narrowband data this normally sits very close to the sky background.
* **LP / HP:** shadow and highlight **protection points**. Below LP and above
  HP the curve runs straight. Note these are *points in [0,1]*, unlike the
  LP/HP blend weights used by the Universal mode, which is why they get their
  own sliders.
* **BP:** black point, subtracted before the stretch.

## Typical workflow for linear data

1. Zoom the histogram in on the first few percent of the range.
2. Double-click just to the right of the background peak to set **SP** there.
3. Raise **D** until the faint signal is where you want it.
4. Raise **b** to concentrate the stretch nearer SP, or lower it to spread the
   effect wider.
5. Set **LP** just below the background peak so noise below it stays linear.
6. Watch the clip readout — you generally want both numbers at zero.
7. **Apply**, then repeat with a gentler pass if needed.

---

## Shared behaviour

* **Channel:** `K (Brightness)`, `R`, `G`, `B`
* **Preview:** Zoom In/Out, Fit to Preview, pan with click-drag, Ctrl+Wheel to
  zoom.
* **Masking:** if a mask is active, the result is blended as
  $`m\cdot\mathrm{out}+(1-m)\cdot\mathrm{src}`$.
* **History:** a step is recorded with all parameters, the channel, and mask
  info, so it can be replayed or dragged to the canvas as a preset.
* **Presets:** drag the grip in the lower-left of the dialog onto the canvas to
  create a shortcut carrying these exact settings, including which function is
  selected. Drop it on an image to apply headlessly.

Presets saved before the Universal/Generalised split are read as **Universal
Hyperbolic Stretch** and upgraded in place the first time they run.

---

## Credits

The **Generalised Hyperbolic Stretch** method and the mathematics underlying it
are the work of **Mike Cranfield** and **David Payne**. SASpro's implementation
was written independently from their published formulation; the concept and the
equations are theirs, and the mode is offered here with thanks and full credit.

The authors' reference implementation and its licence terms are documented at
<https://ghsastro.co.uk/information/>. It is distributed under the GNU General
Public License version 3, as is SASpro.

The **Universal Hyperbolic Stretch** is SASpro's own formulation and is
unrelated to GHS beyond both being hyperbolic families.