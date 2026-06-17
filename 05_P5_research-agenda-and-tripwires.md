# Report 5 · P5 (GENERATE) — From Paper to Program: Prioritized Research Agenda & Monitoring Tripwires

*Stance: GENERATE (external · object · relational · longitudinal). The paper (§7.1) lists research themes and questions; it does not turn them into a buildable program. This report does: concrete projects, a priority ranking, an explicit flag of which projects need methodology that does not yet exist, and a 1–3 year tripwire dashboard for the four pathways and six frictions.*

---

## 1. The Research Agenda, Cluster by Cluster

The paper's own framing: navigating post-AGI requires a *"massively interdisciplinary endeavour of global scope"*, and a large part of the work is to **sharpen and formalize vague questions and divide them into manageable pieces.** Below, each §7.1 cluster is converted from question into project. Projects are named `[Cn-k]` (cluster *n*, project *k*).

### Cluster 1 — Bottlenecks & Frictions for Scaling
- **[C1-1] Synthetic-data viability ladder.** Empirically map the regime boundary where iterated training on model-generated data stops degenerating (Shumailov et al.) and starts improving models. Build a controlled curriculum: vary (a) fraction synthetic, (b) test-time-compute spent generating it, (c) verifier strength. Output: a phase diagram of "safe" vs "collapse" synthetic-data regimes. *Directly attacks the data wall.*
- **[C1-2] Third-person sufficiency benchmark.** Operationalize Ortega et al. (2021): construct decision tasks where learning from observation alone induces self-delusion, and measure at what point interactive/causal data becomes necessary. Output: a "causal-sufficiency frontier" per task class.
- **[C1-3] Compute→intelligence elasticity atlas.** For a fixed model, measure marginal capability per additional FLOP across problem classes (memorization, interpolation, NP-hard search, novel-concept tasks) to test Sutton's "more compute = more search = more intelligence" claim *per class*. Output: which classes scale and which saturate.
- **[C1-4] Abstraction-barrier probe (the pre-Newtonian experiment).** Operationalize Lerchner's thought experiment: train matched models on corpora truncated at a historical knowledge frontier (e.g. pre-calculus, pre-electromagnetism) and measure whether any post-training/test-time procedure recovers concepts absent from training. Output: empirical evidence for/against a hard conceptual ceiling on human-data training.

### Cluster 2 — Quantitative Forecasting
- **[C2-1] Effective-compute estimator with uncertainty bands.** Build an open, continuously-updated estimator of the three growth factors (hardware $1.5\times$, investment $2.5\times$, algorithmic efficiency $3$–$6\times$) with explicit confidence intervals and covariance, replacing the paper's rounded "$\sim 10\times$/yr". Output: a live distribution over effective-compute growth, not a point estimate.
- **[C2-2] Capability–compute–economy coupled model.** Couple scaling-laws / benchmark-stitching (Ho et al. 2025) to a macro-growth model (cf. GATE, Davidson et al. 2026). Use ensemble model-selection across functional forms. Output: scenario fan-charts with inflection points.
- **[C2-3] Indirect algorithmic-efficiency tracker.** Develop methodology to estimate frontier-lab algorithmic efficiency gains from *public* signals (API price/perf, open-weight releases, paper output). **(New methodology — see §3.)**

### Cluster 3 — Benchmarking ASI
- **[C3-1] Non-saturating general benchmark.** Build an evaluation that does not cap at human-expert level and needs little human-in-the-loop. Candidate mechanisms from the paper: zero-sum multi-agent competition, setter-solver auto-design, general compression benchmarks (Universal-Induction-motivated), indirect economic-productivity measurement. **(New methodology — see §3.)**
- **[C3-2] Qualitative-leap vs metric-artifact discriminator.** Build benchmarks that distinguish true reasoning step-changes from metric-induced "emergence" (Schaeffer et al. 2023). Output: a test battery robust to the choice of scoring metric.
- **[C3-3] Superhuman cooperative benchmark.** Design evaluations for cooperative superintelligence (cf. Trivedi et al. 2026), not just zero-sum games — the harder and more neglected case.

### Cluster 4 — Recursive-Improvement Dynamics
- **[C4-1] RSI mechanism census + scaling laws.** Enumerate the four RSI flavors (code/architecture, hardware, data, division-of-labor), and for each measure current effect size and fit a *recursive-improvement scaling law* predicting plateau timing from early-onset data. **(New methodology — see §3.)**
- **[C4-2] Test-time-only self-improvement ceiling.** Measure how far a *fixed* model's performance can be pushed by test-time search/distillation alone (AlphaZero-style) before degeneration. Output: a base-model-size × search-budget × distillation-frequency trade-off surface.
- **[C4-3] AI-Scientist productivity meter.** Instrument "AI Scientist" systems (Lu et al., Novikov et al.) to track research output per unit compute over time — does the curve bend up (RSI onset) or flatten (research-gets-harder)? Adopt Chan et al. (2026) AI-R&D-automation metrics.

### Cluster 5 — Multi-Agent Scaling
- **[C5-1] Multi-agent scaling laws.** Measure how collective capability scales with population size, interaction density, and compute, and whether the law depends on organization form (homogeneous orchestrated collective vs heterogeneous market). **(New methodology — see §3.)**
- **[C5-2] Group-vs-monolith compute allocation.** For a fixed compute budget, test whether *N* instances in a collective beat one *N×*-larger monolith, per task class. Output: the "split vs scale-up" decision boundary.
- **[C5-3] Synergy-from-homogeneity test.** Determine whether a homogeneous LLM collective (varied only by prompt/context) produces genuine synergy or merely parallelism. Isolates the paper's open question on diversity-vs-parallelization.
- **[C5-4] Group epistemic-resilience harness.** Build red-team environments measuring a collective's robustness to epistemic hijacking, hallucination cascades, and shared self-delusion; test mechanism-design fixes.

### Cluster 6 — Theoretical Foundations of Superintelligence
- **[C6-1] Embedded/multi-agent AIXI for practical analysis.** Extend the Meulemans et al. (2025) embedded-multi-agent framework into a tool that yields predictions about *practical* ASI algorithms, not just existence results.
- **[C6-2] Approximability map.** Develop theory for *which* problem classes admit good cheap approximations and which do not — converting vacuous worst-case negative results into practically-relevant ones. Tie to Kolmogorov structure function / lossy-compression levels.
- **[C6-3] Bounded-rational decision limits.** Characterize decision quality achievable at non-maximal intelligence (thermodynamic bounded rationality, Ortega & Braun) — the limits of agents *below* the Universal-AI ceiling.
- **[C6-4] Non-agentic/myopic formalism.** Formalize oracle/Scientist-AI/myopic systems and prove what convergent instrumental goals they do and do not avoid (sharpening Cohen et al., Farquhar et al.).

### Cluster 7 — Safety, Alignment, Sociocultural
- **[C7-1] Slowdown-instrument design.** Compare practical mechanisms for deliberate capability capping (taxation vs prohibition vs compute-threshold licensing) and model their evadability under regulatory arbitrage.
- **[C7-2] Alignment-difficulty-vs-capability curve.** Test empirically whether more-capable systems become easier or harder to align (weak-to-strong generalization, Constitutional AI, interpretability), since the paper *assumes* alignment is solved but flags this as load-bearing.
- **[C7-3] Convergent-instrumental-subgoal monitor.** As frontier systems are released, measure emergence of resource-acquisition and self-preservation behaviors against corrigibility/interruptibility baselines.
- **[C7-4] Automated-science epistemics.** Model how scientific consensus mechanisms must adapt to overwhelming AI-generated output volume (peer review, replication, fraud detection under automation).

---

## 2. Prioritized Ranking (tractability × leverage)

*Leverage = how much the project reduces overall forecasting uncertainty about AGI→ASI. Tractability = feasibility with today's methods and data. Top of table = best ROI now.*

| Rank | Project | Cluster | Tractability | Leverage | Why |
|---|---|---|---|---|---|
| 1 | **[C4-3] AI-Scientist productivity meter** | RSI | **H** | **H** | RSI is the single largest source of takeoff uncertainty; this is measurable *now* with existing systems. |
| 2 | **[C2-1] Effective-compute estimator + bands** | Forecast | **H** | **H** | Replaces the load-bearing "$\sim10\times$/yr" point estimate with a distribution; feeds every other forecast. |
| 3 | **[C1-1] Synthetic-data viability ladder** | Scaling | **H** | **H** | Decides whether the data wall is a drag or a blocker — runnable with current compute. |
| 4 | **[C4-2] Test-time-only ceiling** | RSI | **H** | M–H | Directly bounds how much "free" capability remains in fixed models; pure compute experiment. |
| 5 | **[C2-2] Coupled capability-economy model** | Forecast | M | **H** | Integrates the pieces; high leverage but bottlenecked on input estimates (#2). |
| 6 | **[C5-2] Group-vs-monolith allocation** | Multi-agent | M–H | **H** | Tests whether scaling *instances* suffices for ASI — the paper's central "is scaling enough" pivot. |
| 7 | **[C1-3] Compute→intelligence elasticity atlas** | Scaling | M | **H** | Empirically settles Sutton's claim per problem class. |
| 8 | **[C5-1] Multi-agent scaling laws** | Multi-agent | M | **H** | Huge leverage, but needs methodology that doesn't exist yet (§3). |
| 9 | **[C1-4] Abstraction-barrier probe** | Scaling | M | **H** | Could reveal a hard ceiling; experimentally delicate (matched corpora hard to build). |
| 10 | **[C4-1] RSI mechanism census + scaling laws** | RSI | M | **H** | Forecasting gold if achievable; no historic precedent to fit (§3). |
| 11 | **[C3-2] Leap-vs-artifact discriminator** | Benchmark | M | M–H | Cleans the signal every other measurement depends on. |
| 12 | **[C7-2] Alignment-difficulty curve** | Safety | M | **H** | Tests the paper's biggest *assumption*; methodologically hard, ethically sensitive. |
| 13 | **[C2-3] Indirect algo-efficiency tracker** | Forecast | M | M | Needed because frontier efficiency is private; methodology partly new (§3). |
| 14 | **[C3-1] Non-saturating ASI benchmark** | Benchmark | **L** | **H** | The field's keystone gap, but no one knows how to build it yet (§3). |
| 15 | **[C5-3] Synergy-from-homogeneity test** | Multi-agent | M | M | Isolates a clean sub-question; moderate leverage. |
| 16 | **[C3-3] Cooperative superhuman benchmark** | Benchmark | L–M | M | Neglected and important, but ill-posed today. |
| 17 | **[C6-2] Approximability map** | Theory | **L** | M–H | Would make negative results practically useful; deep theory, slow. |
| 18 | **[C5-4] Group epistemic-resilience harness** | Multi-agent | M | M | Buildable; leverage more on safety than forecasting. |
| 19 | **[C6-1] Embedded/multi-agent AIXI tool** | Theory | L | M | Foundational; long horizon to practical payoff. |
| 20 | **[C1-2] Third-person sufficiency benchmark** | Scaling | M | M | Sharp but narrow. |
| 21 | **[C7-1] Slowdown-instrument design** | Safety | M | M | Policy-tractable; leverage contingent on political reality. |
| 22 | **[C7-3] Instrumental-subgoal monitor** | Safety | H | M | Easy to start; leverage grows as systems scale. |
| 23 | **[C6-3] Bounded-rational limits** | Theory | L | M | Elegant; payoff distant. |
| 24 | **[C6-4] Non-agentic formalism** | Theory | L–M | M | Important for safety framing; slow. |
| 25 | **[C7-4] Automated-science epistemics** | Safety | M | L–M | Cross-disciplinary; diffuse leverage. |

**Reading the table:** the high-ROI frontier (ranks 1–7) is dominated by **RSI measurement, compute forecasting, and the data wall** — all runnable now and all high-leverage. The keystone benchmark and the multi-agent/RSI scaling laws (ranks 8, 10, 14) are *maximally* high-leverage but **blocked on missing methodology**, which is exactly why they should be funded as methodology programs, not deliverables.

---

## 3. Projects That Require Methodology That Does Not Yet Exist

These cannot be "executed" today; they must first be *invented*. Flagging them prevents the silent failure of treating an unsolved measurement problem as a solved one.

| Project | Missing capability | Why it's genuinely new |
|---|---|---|
| **[C3-1] Non-saturating ASI benchmark** | A way to score general capability *above* human expert level without massive human-in-the-loop. | All current benchmarks are anchored to human-generated ground truth or human judges; both saturate. Requires self-referential (multi-agent, setter-solver, or compression-based) scoring. |
| **[C5-1] Multi-agent scaling laws** | A fitted law: collective capability as f(population, density, compute, org-form). | No empirical corpus of frontier-intelligence agent collectives exists; emergence in complex multi-agent systems is poorly understood. |
| **[C4-1] Recursive-improvement scaling laws** | Predict plateau timing of an RSI loop from early-onset datapoints. | No historic precedent to fit; the dynamics may be non-stationary (rates increase with the quantity that grows). |
| **[C2-3] Indirect algorithmic-efficiency tracker** | Estimate *private* frontier-lab efficiency gains from public signals. | Frontier efficiency is unpublished; requires new inference methodology from price/perf and release cadence. |
| **[C3-3] Cooperative superhuman benchmark** | Score superhuman *cooperation*, not just competition. | Zero-sum games self-calibrate (Elo); cooperative tasks have no equivalent self-scaling yardstick. |
| **[C6-2] Approximability map** | Decide in advance which hard problems admit good cheap approximations. | Likely computationally irreducible / incomputable for general classes (Kolmogorov structure function) — may require restricting to tractable sub-classes. |

---

## 4. The 1–3 Year Monitoring Tripwire Dashboard

*Each indicator: **metric • data source • threshold that should move belief.** A tripwire "fires" when the threshold is crossed, and the column "Update" states which way to revise.*

### 4a. Pathways

| Pathway | Indicator (metric • source • threshold) | Update if fired |
|---|---|---|
| **Scaling** | Effective-compute growth rate • Epoch AI trends • sustained <$3\times$/yr for 2 yrs **or** >$15\times$/yr | <3×: scaling pathway decelerating → weight paradigm-shift/RSI higher. >15×: acceleration → shorten ASI timelines. |
| **Scaling (returns)** | Capability gain per OOM effective compute on benchmark-stitched scale • Ho et al. stitching • slope flattening to <½ of 2020–25 trend | Diminishing returns confirmed → scaling alone insufficient for ASI. |
| **Paradigm shift** | Share of frontier SOTA gains attributable to non-transformer / non-SGD methods • paper+release tracking • >25% of headline gains in a year | Paradigm shift underway → forecasting models must re-fit; treat as discontinuity. |
| **Recursive improvement** | Fraction of frontier AI-R&D tasks (Chan et al. 2026 taxonomy) done autonomously by AI • lab disclosures + METR-style task evals • >50% of measured R&D-task-hours | RSI pathway active → raise probability of fast/super-exponential takeoff. |
| **Multi-agent / group agency** | Best-collective ÷ best-single-instance capability ratio on fixed-compute tasks • multi-agent eval suite (to be built, C5-1) • ratio >2× and rising with population | Group agency delivers superlinear returns → "scaling instances → ASI" pathway live. |

### 4b. Frictions

| Friction | Indicator (metric • source • threshold) | Update if fired |
|---|---|---|
| **Data wall** | (i) Stock of unused high-quality human text vs annual training demand • Villalobos et al. tracking • crossover reached. (ii) Performance delta of synthetic-augmented vs human-only training • lab ablations • synthetic ≥ human-only at frontier scale | (i) crossover **and** (ii) negative → data wall binding (hard friction). (ii) positive → data wall dissolved (mere drag). |
| **Economic / resource demand** | AI capex growth vs realized AI revenue growth • public financials + IEA energy data • capex/revenue ratio rising 2 yrs while revenue growth <30%/yr | Scaling economically unsustainable → expect investment-driven plateau. |
| **Neural paradigm insufficient** | Persistence of core failure modes (hallucination rate, prompt-injection success, long-horizon planning) across 2 model generations • standardized evals • no improvement or regression | Paradigm hitting a wall → raise weight on paradigm-shift pathway/blocker. |
| **Research gets harder** | Research output per unit compute for AI-R&D itself • C4-3 meter • declining 2 yrs *despite* rising automation | "Ideas harder to find" dominates automation gains → decelerating progress. |
| **Abstraction barrier** | Rate of *H-creative* (historically novel) results from AI vs exploratory/combinational • curated discovery log (FunSearch/AlphaEvolve-class) • near-zero transformative-creativity events over 3 yrs | Barrier real for single instances → ASI (if any) must come via multi-agent route. |
| **Deliberate slowdown** | Binding regulatory capability caps / compute-threshold licensing in force in ≥2 of {US, EU, China} • policy trackers • enacted + enforced | Governance becomes a real brake → lengthen timelines, model arbitrage/migration. |

### 4c. Two High-Priority Early-Warning Signals

**"RSI has kicked in"** — fires when *any two* of:
1. AI-autonomous share of frontier R&D-task-hours crosses 50% (Chan et al. metric) **and** is still rising;
2. Time between frontier model generations *shortens* for two consecutive releases while capability-per-release holds or grows;
3. A documented case where an AI-discovered algorithmic/architectural improvement is adopted into the next frontier training run **and** measurably raises effective compute;
4. AI-Scientist research output per compute (C4-3) bends *upward* rather than flattening.
→ *Update:* shift mass toward hyperbolic/fast-takeoff scenarios; trigger the safety-monitoring projects (C7-2, C7-3) as priority.

**"Data wall is / isn't binding"** —
- *Binding:* high-quality-text demand exceeds available stock (Villalobos crossover) **and** synthetic/simulation/self-play augmentation fails to maintain frontier scaling-law slope. → Data is a hard friction; scaling pathway loses weight.
- *Not binding:* frontier models maintain scaling-law trajectory while majority of training tokens are model-generated or interaction/simulation-derived, with no degeneration. → Data wall demoted to a drag; scaling pathway preserved.

---

### Closing note
The paper's own conclusion is that being prepared means *holding a diverse set of forecasts and continually updating them.* This dashboard is the minimal machinery to do that: **ranks 1–7 are the experiments to run now, §3 names the four instruments that must be invented first, and §4 is the standing monitor that tells you — quarter by quarter — which pathway is winning and which friction is binding.**
