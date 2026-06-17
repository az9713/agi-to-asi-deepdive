# Report 2 · P2 (DECOMPOSE) — Decomposing the Engine of Change: Compute Compounding & Growth Regimes

*Prompt P2 · stance: DECOMPOSE · internal · object-level · quantitative · dynamic.*
*Scope note: this report decomposes how the paper's numbers are built and propagate, and the growth dynamics they imply. Whether the figures are **true** is a separate report (E3); here the question is purely **structural** — how the engine is assembled and how it runs forward.*

---

## 1. The three-factor decomposition of effective-compute growth

The paper's central quantitative object is **effective compute** and its annual multiplicative growth rate `r`. Effective compute grows because three independent factors each grow exponentially and **compound multiplicatively**:

| Factor | What it measures | Annual rate | Source (as cited) |
|---|---|---|---|
| **Hardware** | compute per dollar ("Moore's law" & related), 6-decade trend | **~1.5×/yr** | Roser et al. 2023 |
| **Investment** | $ spent on compute hardware, last decade | **~2.5×/yr** | Epoch AI 2024 |
| **Algorithmic efficiency** | inverse FLOPs to hit a fixed performance threshold | **~3×/yr** (≈2× Moore's rate; AlexNet-on-ImageNet) | Erdil & Besiroglu 2022; Hernandez & Brown 2020 |

### The arithmetic

The first two factors are the *physical* compute supply. Multiplied:

```
hardware × investment = 1.5 × 2.5 = 3.75 ≈ 4×/yr
```

— which is exactly the paper's independently-stated figure for **physical compute on the largest training runs** (~4×/yr, Sevilla & Roldán 2024). This is a useful internal consistency check: the 4× "training-run compute" number *is* the product of the hardware and investment factors, not a fourth independent estimate.

Algorithmic efficiency then multiplies *on top*, because it acts "as if hardware fleets were grown":

```
physical × algorithmic = 4 × 3 = 12×/yr  →  rounded to ~10×/yr  (effective compute)
```

Equivalently, the paper's footnote computes all three at once:

```
1.5 × 2.5 × 3 = 11.25  →  rounded DOWN to ~10×/yr  (deliberately conservative)
```

So `r ≈ 10×/yr` — **one order of magnitude per year** (Epoch AI 2023; Aschenbrenner 2024).

### The compounding-uncertainty caveat (flagged explicitly)

The paper stresses that each factor carries "considerable uncertainty" (least for Moore's law), and that *uncertainty compounds along with the factors*. Two consequences it draws:

- **`10×` is the low end.** Ho et al. (2025) put algorithmic efficiency at **~6×/yr** (not 3×), which alone would lift `r` from ~10× to ~**20×/yr**. Eth & Davidson (2025) and MacAskill & Moorhouse (2025) argue the aggregate is higher still, and possibly **accelerating** (i.e. `r` itself rising — see §4).
- The product is a point estimate over a wide, multiplicatively-compounding distribution: "it could be significantly larger or smaller." A modest upward revision of any single factor swings the aggregate hard (the elasticity of `r` to each factor is 1).

---

## 2. Forward propagation: from a growth rate to instance & timeline claims

Effective compute is modelled as a clean exponential:

```
E(t) = E₀ · rᵗ ,   r ≈ 10/yr ,   t in years
```

Everything downstream is this curve read off at different horizons.

**Decade horizon.** "Until at least the end of this decade" the paper reads off:

```
E(≈4 yr)/E₀ = 10⁴ = 10,000×  compared to today
```

i.e. ~4 years of `10×/yr` ≈ a **10,000× effective-compute** expansion (credited to Gigawatt-scale infrastructure + Ho et al. 2025 efficiency trends).

**Instance proliferation.** The paper's headline scaling thought-experiment assumes base-model capability *plateaus at AGI* but `r` continues, so the extra compute buys **more / faster instances** rather than smarter ones:

```
t = 0:   1,000 instances        (AGI initially expensive)
t = 1yr: 1,000 × 10  = 10,000
t = 5yr: 1,000 × 10⁵ = 100,000,000  (100 million instances)
   — or equivalently 1,000,000 instances each running 100× faster
```

The propagation is purely `instances(t) = instances₀ · rᵗ`: the same `r` that grew compute now grows the *population* and/or *speed* of fixed-capability agents. This is the quantitative backbone of the "scaling alone may reach ASI" pathway (§5.1) — superhuman *collectives* of human-level agents.

**Population-scaling cross-estimate.** MacAskill & Moorhouse (2025) give an even steeper **~25×/yr** for AI "population scaling" — higher than `r` because it folds in falling per-instance cost on top of raw compute growth. The paper cites this as evidence the instance-count curve may be *steeper* than the effective-compute curve.

> **Structural reading:** there is really only **one** exponential in the model (`r`). The 10,000× decade figure, the 100M-instance figure, and the 25×/yr population figure are the *same curve* sampled at different horizons or with cost-decline folded in — not independent forecasts. This is why the paper's quantitative story is internally tight but rests on a single load-bearing parameter.

---

## 3. The load-bearing unknown: the compute → capability coupling

`r` describes growth of the **input** (compute). The paper is careful that the **output** (capability) is governed by a *separate, unmeasured* transfer function. Let capability `C` relate to effective compute `E` by some coupling:

```
C ∝ f(E)
```

The paper enumerates three regimes for `f`, which decide whether exponential *input* yields slow, matched, or explosive *capability*:

1. **Diminishing returns** — `f` sub-linear (need exponentially more `E` for linear `C`). Progress is **slow** despite exponential compute.
2. **Proportional** — `C` grows ∝ `E`. Capability inherits the **exponential**.
3. **Super-linear (empirically observed, recent past)** — the International AI Safety Report (Bengio et al. 2025c) finds accelerated benchmark performance + saturation ⇒ capabilities grew **super-linearly w.r.t. time** recently. Kaplan et al. (2020) scaling laws: a super-linear phase **followed by a plateau** (so regime is *local*, not permanent; Caballero et al. 2023 show simple scaling laws can break).

The decisive move: **even if `f` saturates for individual models** (base-model plateau), the §2 instance argument routes around it — more/faster/longer-"thinking" instances keep aggregate capability rising. "Mere" quantitative scaling can thus produce what *looks* like qualitative advance, blurring the line between the two.

---

## 4. Three growth regimes, precisely distinguished

The paper invokes three distinct dynamical forms. The difference is entirely in how the **growth rate** behaves over time:

| Regime | Defining property | Rate behavior | Mathematical signature | Trigger in the paper |
|---|---|---|---|---|
| **Exponential** | constant multiplicative factor | `r` **constant** | `E(t)=E₀rᵗ`; `dE/dt ∝ E` | effective compute growing at a steady ~10×/yr |
| **Hyperbolic / super-exponential** | growth rate *rises with the quantity* | `r = r(E)`, **increasing** | `dE/dt ∝ E^(1+ε)` → **blows up in finite time** (a *true* singularity) | recursive self-improvement: AI speeds AI R&D → faster/more/better AI → … (Solomonoff 1985 → Good 1965 → Kurzweil 2005/2024; basis of intelligence-explosion scenarios) |
| **S-curve (logistic)** | exponential, then frictions bend it down | `r` rises then **falls to ~0** | `dE/dt ∝ E(1−E/K)`; saturates at carrying capacity `K` | "natural finite systems" — frictions/boundary conditions (data wall, energy, economics, research-gets-harder) kick in *before* the singularity |

Key clarifications the paper makes:
- **Only hyperbolic growth yields an actual singularity** (infinite value in finite time). "Singularity" is nonetheless used loosely in the literature for *any* fast take-off, even (super-)exponential ones that never become infinite (footnote 3).
- Sustained hyperbolic growth is "a strong assumption" (Thorstad 2024). The empirical default for finite physical systems is the **S-curve** — the open question is *where the bend is*, which for AI-automating-AI "has only just begun" and is unknown.
- The regimes are **nested**: hyperbolic looks exponential early; the S-curve looks exponential before its inflection. They are only distinguishable by whether `r` is constant, rising, or falling — which is exactly what the paper says we must *measure and track*.

---

## 5. Racing rates & tipping points

The paper frames forecasting as **two exponentials racing**:

```
net trajectory  ~  (accelerating forces)  vs  (decelerating forces)
```

| Accelerating (push `r` up / hyperbolic) | Decelerating (bend toward S-curve) |
|---|---|
| recursive self-improvement (AI → AI R&D) | "ideas get harder to find" — Bloom et al. 2020: constant progress needs *exponentially rising* inputs (Moore's law now needs ~18× the researchers of the 1970s) |
| algorithmic-efficiency gains (3–6×/yr) | data wall; energy / capital / rare-earth limits |
| falling per-instance cost (→ 25×/yr population) | physical-experiment latency, complexity-theoretic limits |

The paper's decisive observation: **the long-run outcome is set by the *difference* between the two growth rates, not their levels** — and both rates can themselves change with scale (decelerators intensify as resources strain; accelerators intensify after R&D breakthroughs). This is why the onset phase is so hard to read: early on, both curves look similar.

**Tipping points / threshold quantities that decide the winner:**
1. **Does `r` itself grow?** If recursive improvement makes `dr/dt > 0`, the system crosses from exponential into **hyperbolic** → finite-time blow-up. This is the single binary that separates "fast take-off" from "fast-but-bounded."
2. **The coupling exponent in `f` (§3).** Sub-linear ⇒ slow even with exponential compute; ≥ linear ⇒ capability inherits the explosion.
3. **Where the S-curve inflects** — i.e. *when* frictions bind. The paper makes this the core empirical-monitoring target: track quantitative indicators of AI-R&D automation and recursive improvement to locate the bend early.

---

## 6. Sensitivity pass — what breaks if a number is off by ~2×

**Most sensitive — the recursive-improvement coupling (`dr/dt`).** This is nearly binary and dominates everything. If `r` is *constant* → exponential, bounded, predictable timing. If `r` *rises with capability* → hyperbolic → finite-time singularity. A "2× error" here isn't a 2× output change; it flips the **qualitative regime** (§4). Highest leverage, least measured.

**Second — the capability-coupling `f` (§3).** Whether `C ∝ E` (proportional) or `C ∝ log E` (diminishing) is the difference between exponential capability growth and a near-stall, *holding compute growth fixed*. A 2× change in the effective exponent reorders the whole "is scaling enough?" conclusion.

**Third — the compute growth rate `r` (10× vs 5× vs 20×).** Because it compounds, a 2× error looks alarming, but it mostly moves **timing, not outcome**:

```
5-yr expansion at 10×/yr:  10⁵  = 100,000×
5-yr expansion at  5×/yr:   5⁵  ≈   3,125×   (≈32× lower)
5-yr expansion at 20×/yr:  20⁵  ≈ 3.2 million× (≈32× higher)
```

A 2× error in `r` is a ~30× swing in the 5-year multiplier — large, but every case still delivers "enough instances to run vast AGI collectives." It changes *when*, not *whether*. (In log-time, a constant-factor error in `r` is just a horizontal shift.)

**Robust regardless of ±2× perturbations:**
- **Effective compute will expand by many orders of magnitude this decade.** The input side is the *steady, well-measured, 6-decade-trend* part; only its slope is in question, not its direction.
- **Enough fixed-capability instances will become available to form large collectives** — the §2 instance argument survives any plausible `r`, because even 5×/yr clears thousands→millions over a few years.

**Fragile (depends on the unmeasured couplings, not on `r`):**
- *What capability* that compute yields (governed by `f`).
- *Whether* the transition is explosive vs. smooth (governed by `dr/dt` / recursive improvement).

> **Net structural finding:** the model is exponential-in-one-parameter on the **input** side (robust, well-anchored) and *agnostic* on the two **transfer functions** that actually decide the outcome (`f` and `dr/dt`). The paper's quantitative confidence is concentrated where the data is (compute supply); its genuine uncertainty is concentrated in the two couplings it cannot yet measure — which is precisely why it reframes them as open research/monitoring questions rather than forecasts.
