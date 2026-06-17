# Report 7 · Re2 (RELATE·quant) — Reconciling the Numbers: The Paper's Forecasts vs. the External Literature

**Prompt:** Re2 · stance RELATE · *external · object · quantitative · static*
**Action:** Take the paper's quantitative commitments out of their self-contained frame and check them against the external forecasting literature — Epoch AI, Aschenbrenner, Kokotajlo et al., MacAskill & Moorhouse, Davidson et al., Bloom et al.

> **Provenance caveat.** The paper is dated **June 2026**; my training knowledge runs to ~**January 2026**. The paper's own cited figures are treated here as *primary* (it is the more recent source). My external knowledge is used only as a *cross-check* on the underlying trends, all of which predate the paper. Where I cannot verify a post-cutoff figure I say so explicitly. No web access was used; nothing post-cutoff is invented. Confidence labels: **H** (well-established pre-cutoff), **M** (directionally solid, figure soft), **L** (recollection, treat as indicative).

---

## 1. The paper's quantitative commitments (as stated)

The paper builds its whole "could we cruise past AGI into ASI" case on a small number of growth figures, almost all imported from Epoch AI and adjacent forecasters. Extracted verbatim from §2:

| # | Quantity | Paper's value | Source the paper cites |
|---|----------|---------------|------------------------|
| Q1 | Hardware (compute per \$, "Moore's law"-type) | **~1.5×/yr** (over six decades) | Roser et al. 2023 |
| Q2 | Investment growth in compute hardware | **~2.5×/yr** (last decade) | — |
| Q3 | Largest ML training runs (Q1×Q2) | **~4×/yr** (last decade) | Sevilla & Roldán 2024 |
| Q4 | Algorithmic efficiency (vision, AlexNet-on-ImageNet) | **~3×/yr** (≈2× Moore's rate) | Erdil & Besiroglu 2022; Hernandez & Brown 2020 |
| Q5 | Algorithmic efficiency (modern AI, broader) | **~6×/yr** | Ho et al. 2025 |
| Q6 | **Effective compute** (Q1×Q2×Q4) | **~10×/yr** (1.5·2.5·3 = 11.25, "rounded down" as conservative) | Epoch AI 2023 |
| Q7 | Effective compute by end of decade | **~10,000×** vs. today | derived (10×/yr for ~4 yr) |
| Q8 | Population scaling (instances runnable) | **~25×/yr** | MacAskill & Moorhouse 2025 |
| Q9 | Illustrative instance trajectory | 1,000 → 10,000 (1 yr) → **100 million (5 yr)**; or 1M instances at 100× speed | derived from Q6 |
| Q10 | Researcher-multiplier to sustain Moore's law | **~18×** more researchers vs. 1970s | Bloom et al. 2020 |
| Q11 | High-quality text exhaustion | "later this decade" | Villalobos et al. 2024 |

The paper's central self-characterization (§2, footnote 2): **~10×/yr is deliberately conservative** — "on the lower end of publicly reported estimates, and the actual rate may be higher and may be accelerating."

---

## 2. Reconciliation, quantity by quantity

### Q1 / Q3 / Q6 — Hardware, training-run, and effective compute

| Quantity | Paper | External range (pre-cutoff) | Paper's position | Conf. |
|----------|-------|-----------------------------|------------------|-------|
| Hardware price-performance | 1.5×/yr | GPU/ML-hardware price-performance commonly cited at **~1.3–1.4×/yr** (slower than the historic 1.5× as Dennard scaling ended) | **Slightly optimistic** | M |
| Largest training runs | 4×/yr | Epoch's headline: frontier training compute grows **~4–5×/yr** (often "4.1–4.4×") | **On the money / very slightly low** | H |
| Effective compute | 10×/yr | Epoch's effective-compute framing (physical + algorithmic) lands **~roughly an OOM/yr**; Aschenbrenner's OOM accounting is comparable-to-higher | **Median-to-conservative** | M |

**Verdict on the "conservative" claim:** *Largely justified, with one internal inconsistency.* The 4×/yr training-run figure matches Epoch closely (H). But note the paper's *own* arithmetic tension: it derives 10× using the **3×/yr** algorithmic figure (Q4), yet elsewhere cites Ho et al.'s **6×/yr** (Q5). Using 6× gives **1.5·2.5·6 ≈ 22×/yr**, not 10×. So by the paper's own newer citation, 10×/yr is not merely conservative — it is **~2× below** what its preferred algorithmic estimate implies. The "conservative" label is therefore *defensible and then some*: the headline number is anchored to the older, slower algorithmic rate.

### Q4 / Q5 — Algorithmic efficiency

| Source | Estimate | Notes |
|--------|----------|-------|
| Paper (vision) | 3×/yr | matches Erdil & Besiroglu / Hernandez & Brown (H) |
| Paper (modern, Ho et al. 2025) | 6×/yr | post-cutoff paper; **cannot verify** (L) |
| My knowledge (Ho et al. 2024, *language* models) | effective compute from algorithms **doubling ~every 8 months ≈ ~3×/yr** | the *language*-model figure I recall is ~3×/yr, **not** 6× |

**Tension flagged:** The 6×/yr figure (Q5) is the single number I am least able to corroborate. The pre-cutoff Ho et al. language-model result I recall is ~3×/yr (doubling ≈8 months). A jump to 6×/yr would be a notable upward revision — plausible if it folds in post-training/test-time-scaling gains, but **unverifiable here (L)**. This matters: Q5 is what lets the paper call 10× "conservative."

### Q7 — 10,000× by end of decade
Pure consequence of Q6 (10×/yr × ~4 yr = 10⁴). Arithmetically trivial; inherits all of Q6's uncertainty. Aschenbrenner's "Situational Awareness" reaches a *similar order* (he frames ~**5 OOMs ≈ 10⁵×** from 2023→2027 by stacking compute scale-up + algorithmic efficiency + "unhobbling"). So the paper's 10⁴ is **at or below** Aschenbrenner's headline. **Position: median-to-conservative (M).**

### Q8 — 25×/yr population scaling
Sourced to MacAskill & Moorhouse (post-cutoff, **cannot verify the exact 25× (L)**). Directionally: if effective compute grows 10×/yr and inference cost-per-token falls with algorithmic efficiency, then instances-runnable growing *faster* than raw compute (because per-instance cost drops) is internally coherent. 25×/yr is aggressive but not obviously wrong given the mechanism. **Position: optimistic end, but mechanism-consistent (L).**

### Q9 — Instance trajectories (→100M in 5 yr)
Direct 10×/yr extrapolation off an assumed 1,000-instance base. The *base* (1,000) is illustrative/arbitrary; the *growth* is just Q6. Honest as an illustration, not a forecast. No external figure to reconcile — it's a thought experiment. **N/A.**

### Q10 — Bloom et al., "are ideas getting harder to find"
| Claim | Paper | My knowledge |
|-------|-------|--------------|
| Research productivity per researcher | declines as field matures | **Confirmed** — Bloom et al. 2020 is exactly this; "ideas harder to find" is the paper's thesis (H) |
| ~18× more researchers to sustain Moore's law vs 1970s | 18× | Consistent with my recollection of their semiconductor case study (M) |

This is the paper's **best-grounded friction number** (H/M). Notably the paper then *neutralizes* it by arguing artificial researchers can be 18×'d in "hours to weeks" via compute — a rhetorical move, not a Bloom-derived number.

### Q11 — Data wall (Villalobos et al.)
| Claim | Paper | My knowledge |
|-------|-------|--------------|
| High-quality text exhaustion | "later this decade" | Villalobos et al. "Will we run out of data?" — stock of human text exhausted **~2028, range ~2026–2032** (H) |

**Strong agreement (H).** The paper's vague "later this decade" is squarely inside the external range; if anything the paper *under-commits* relative to the sharper ~2028 central estimate.

---

## 3. Where the paper sits on the optimism spectrum

| Quantity | Conservative ←——————→ Optimistic | Paper's placement |
|----------|-----------------------------------|-------------------|
| Effective compute (10×/yr) | Narayanan "normal tech" ··· **Epoch/paper** ··· Aschenbrenner ··· Kokotajlo | **Median–conservative** |
| Algorithmic efficiency | 3×/yr (paper's headline math) ··· **6×/yr (paper's own citation)** | Headline uses the *low* end |
| Population scaling (25×/yr) | — ··· **paper/M&M** | Optimistic |
| Data wall timing | 2032 ··· **paper "~later this decade"** ··· 2026 | Median |
| Research-gets-harder | Bloom (strong drag) ··· **paper (drag, but AI overwhelms it)** | Paper discounts the drag |

**Net:** On the *input* side (compute, data, algorithmic efficiency) the paper is genuinely **median-to-conservative** and its "conservative" self-label holds — it even leaves its own 6×/yr citation on the table. On the *translation-to-capability* and *population-scaling* side it is **optimistic**, because it assumes the frictions (data wall, research-gets-harder) are surmountable and that instance-scaling buys collective superintelligence. The conservatism is concentrated in the numbers it can source to Epoch; the optimism is concentrated in the inferential leaps those numbers feed.

---

## 4. Divergences across the literature, ranked by timeline impact

1. **Algorithmic-efficiency rate (3× vs 6× vs higher) — HIGHEST impact.** Compounded over a decade, 3×/yr vs 6×/yr is the difference between ~10⁴× and ~10⁷× effective compute. This single disputed exponent dominates the AGI→ASI timeline more than any other quantity. The paper's internal 3×/6× inconsistency sits right on this fault line.

2. **Does effective compute translate *linearly* into capability? — HIGH.** Epoch/scaling-law optimists (and Aschenbrenner) assume continued returns; Bloom-style and "broken scaling laws" (Caballero et al.) pessimists expect diminishing returns. The paper explicitly flags this as the open question and refuses to resolve it — appropriately.

3. **Takeoff *shape* (exponential vs hyperbolic). — HIGH.** Kokotajlo / Davidson / MacAskill-Moorhouse entertain super-exponential (recursive-improvement → singularity). The paper treats hyperbolic growth as *possible but unproven* and leans on S-curve frictions — a **more conservative stance than the fast-takeoff camp**.

4. **Data wall as drag vs blocker — MEDIUM.** Villalobos timing is agreed (~2028); the *consequence* is disputed. The paper sides with "drag, not blocker" (synthetic/simulation/RL data). This is a qualitative bet, not a numeric disagreement.

5. **Research-productivity decline (Bloom) vs AI-automation override — MEDIUM.** Everyone accepts Bloom's empirics; the dispute is whether AI researchers nullify the decline. Davidson et al. model exactly this; the paper asserts it rhetorically.

---

## 5. Bottom line

- The paper's **compute and data numbers are well-anchored** to Epoch/Villalobos and its "conservative" framing on effective compute is **honest, even understated** (it ignores its own 6×/yr citation).
- The numbers I **cannot verify** (post-cutoff) are exactly the ones doing the most aggressive work: **Ho et al.'s 6×/yr (Q5)** and **M&M's 25×/yr population scaling (Q8)**. A skeptic should pressure-test these two first.
- The largest *latent* disagreement with the external literature is not any single figure but the **algorithmic-efficiency exponent**, whose 3×-vs-6× ambiguity the paper carries internally and which swings the end-of-decade effective-compute estimate by **three orders of magnitude**.
- Relative to the fast-takeoff camp (Aschenbrenner, Kokotajlo), the paper is **more conservative on takeoff shape** while being **comparably aggressive on raw compute trajectory** — a coherent "scaling continues, but we won't claim a singularity" position.

*All external figures are pre-cutoff recollections offered as cross-checks; the paper's own June-2026 citations supersede them where they conflict.*
