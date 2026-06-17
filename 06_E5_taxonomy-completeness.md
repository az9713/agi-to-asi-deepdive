# Report 6 · E5 (EVALUATE·completeness) — What's Missing: Completeness of the Pathways & Frictions Taxonomy

*Probe E5 · stance: evaluate · internal · object · relational · static. The question is not "are the paper's claims true?" but "is its **map of the possibility space** complete and clean?" This is the highest-latent-signal report: its yield is what the authors did not write down.*

---

## 0. Method

A taxonomy can fail two ways. It can be **non-exhaustive** (real options fall outside its cells) or **non-exclusive** (its cells overlap, so a single phenomenon is double-counted and the "four pathways" are not four independent bets). The paper hedges on exclusivity itself — Table 3's caption says pathways "are largely independent of each other, and are likely to occur in parallel." That is an admission that they are *not* mutually exclusive. Below I treat MECE as an ideal to measure against, not a standard the paper claims to meet, and spend most effort on **exhaustiveness**, where the latent signal is richest.

---

## 1. The Four Pathways

> Scaling (compute/models/data) · Algorithmic paradigm shift · Recursive (self-)improvement · ASI via group-agent formation (multi-agent).

### 1.1 Are they mutually exclusive? No — and the paper knows it.

The four pathways are better understood as **four causal mechanisms that feed each other**, not four disjoint routes:

| Overlap | Why the boundary leaks |
|---|---|
| Scaling ↔ Recursive improvement | The paper's own "self-improvement through **data**" (AlphaZero-style distillation, test-time-compute → training data) *is* a way of sustaining the scaling pathway past the data wall. RSI-via-data and scaling are the same flywheel described from two angles. |
| Recursive improvement ↔ Paradigm shift | If AI automates AI research, the thing it most plausibly produces is a **paradigm shift** (new architectures/optimizers). RSI is the *engine*; paradigm shift is its *output*. They are cause and effect, not siblings. |
| Multi-agent ↔ Scaling | "Run millions of AGI instances in collectives" is explicitly justified in §5.1 and §6 as a *consequence of quantitative scaling*. Group agency is what scaling buys once individual models plateau. |
| Multi-agent ↔ Recursive improvement | §5.3 lists "division of labor / specialization" as the fourth flavor of RSI — i.e. multi-agent organization is itself a self-improvement mechanism. |

**Verdict:** the taxonomy is a set of overlapping **lenses on one underlying process** (compute → capability, via four amplification mechanisms), presented as four pathways. This is defensible as exposition but misleading as a basis for independent forecasting: you cannot treat "P(ASI via scaling)" and "P(ASI via multi-agent)" as separable probabilities when the second is largely a sub-case of the first.

### 1.2 Pathways the framework arguably omits

| Candidate | Distinct pathway, or absorbed? | Argument |
|---|---|---|
| **(a) Human–AI hybrid / BCI augmentation** | **Genuinely distinct — and absent.** | Every one of the four pathways keeps the human *outside* the system. A hybrid route — where superhuman cognition emerges from tightly-coupled human+AI dyads (Neuralink-class BCI, or even high-bandwidth tool-augmented experts) — reaches ASI-level *collective* capability without any single artifact being ASI. The paper's own §3 footnote on the "embodiment factor" and Lawrence's bandwidth argument practically invite this, yet it is never made a pathway. **For:** it is the one route that changes *who* the intelligent agent is. **Against:** the paper's ASI definition is about *artificial* general superintelligence; a hybrid is arguably out of scope by definition. But that is a scoping choice, not an exhaustiveness argument — and it conveniently sidesteps the most likely *near-term* superhuman system. |
| **(b) Substrate breakthrough (neuromorphic / analog / quantum / biological)** | **Folded into "paradigm shift" — under-served.** | §5.2 mentions spiking neurons, neuromorphic and analog hardware *in passing* as examples of paradigm shifts. But a substrate breakthrough is categorically different from an *algorithmic* paradigm shift: it changes the **cost curve and physical limits** (Landauer, Bremermann) rather than the algorithm. Bundling "new math" and "new physics of computation" into one cell hides that they have different bottlenecks, different actors (chip fabs vs. ML labs), and different timelines. **For distinctness:** an analog/thermodynamic-computing breakthrough could move the §4 fundamental-limit table itself. **Against:** the paper treats hardware improvement as a *scaling* input (effective-compute growth), so substrate gains are arguably already counted twice — once in scaling, once in paradigm shift. That double-home is itself evidence the taxonomy is not clean. |
| **(c) Embodiment / robotics + real-world data flywheel** | **Distinct — conspicuously bracketed.** | Footnote 1 explicitly puts robotics "beyond the scope of this report." But embodiment is not merely an interface detail: it is a *data-generation pathway* that directly attacks the abstraction barrier (§5.5) and the data wall, by grounding concept discovery in physical interaction. The paper's own abstraction-barrier discussion concludes ASI "may require... active, grounded interaction with the physical environment" — which is an **embodiment pathway in all but name**, contradicting the footnote that excludes it. **Strong candidate for a genuine fifth pathway.** |
| **(d) Capability via tool/instrument ecosystem** | **Mostly absorbed into paradigm-shift/scaffolding.** | The claim that capability could come from an expanding ecosystem of external engines (solvers, simulators, verified tools) rather than from model intelligence is touched in §5.2 (tool use) and echoes Drexler's "Comprehensive AI Services," which the paper cites under multi-agent. **Against distinctness:** it is plausibly a *form* of multi-agent/market organization. **For:** it relocates intelligence from the agent to the *environment+tools*, which none of the four pathways centers. A weak candidate — best treated as a cross-cut. |
| **(e) Economic / institutional bootstrapping** | **Present as a friction input, absent as a pathway.** | The paper models economics as a *constraint* (resource-demand friction) but not as a *driver*. Yet a plausible route to ASI is institutional: AI deployment → economic returns → capital → compute → capability, with firms/markets as the optimizing substrate (Danzig's "markets as AI"). This is close to multi-agent but operates at the level of *human institutions wielding AI*, not AI agents alone. Weak as a standalone pathway, strong as a missing **feedback loop** the report under-weights. |

**Most defensible additions:** (c) embodiment and (a) hybrid are genuinely outside the four cells; the paper *excludes them by scope* rather than by argument, and in (c)'s case its own abstraction-barrier section smuggles embodiment back in. That is the cleanest exhaustiveness gap in the pathways taxonomy.

---

## 2. The Six Frictions

> Data wall · Economic & natural-resource demand · Neural paradigm insufficient · Research gets harder · Abstraction barrier · Deliberate slowdown.

These are more nearly exhaustive than the pathways, but they share a **systematic bias**: every friction is a *supply-side* limit on capability production (data, money, algorithms, ideas, concepts, permission). The taxonomy is blind to **demand-side, internal-quality, and adversarial** frictions — bottlenecks that don't stop you from *building* a more capable system but stop that system from being *usable, trustworthy, or measurable*.

| Candidate omitted friction | Slot into Table 4, or distinct? | Argument |
|---|---|---|
| **Coordination / alignment failure as a *capability* bottleneck** | **Distinct — and explicitly bracketed (§7.1.7).** | The paper *assumes alignment is solved* "to a sufficient degree" so it can focus on trajectories — then notes in the same breath that "alignment difficulties may act... as a direct bottleneck to capability development itself, as unsafe or uncontrollable systems cannot be well utilized for automated research or deployment." That sentence concedes the omission. An unalignable system can be built and still be unusable for RSI — which would gate the single most explosive pathway. **This is the highest-impact missing friction**, and it is missing by deliberate assumption, not oversight. |
| **Verification / evaluation bottleneck** | **Distinct.** | §6 admits "we currently do not have benchmarks to assess general superhuman performance." If you cannot *measure* capability past human level, you cannot hill-climb toward it, cannot reward-shape it, and cannot tell whether RSI is working. The paper treats this as an *open research problem* (benchmarking ASI) but **not as a friction in Table 4** — yet it is a hard gate on every pathway that relies on feedback. Belongs in the table. |
| **Reliability / compounding error in long agentic chains** | **Distinct — and under-recognized.** | Multi-agent and RSI pathways both assume long autonomous chains of action. If per-step error compounds (p^n reliability), there is a horizon past which collectives degrade rather than improve. The paper mentions decision-making fragility under "neural paradigm insufficient" but does not treat *compounding unreliability at scale* as its own friction on the multi-agent pathway specifically. |
| **Security / adversarial dynamics** | **Distinct.** | Model theft, weight exfiltration, training-data poisoning, prompt-injection at population scale, and inter-agent sabotage are capability *and* deployment frictions. The paper notes prompt-injection vulnerability under the neural-paradigm bullet but never as a scaling/multi-agent friction. A poisoned data flywheel or a compromised RSI loop is a first-class bottleneck. |
| **Energy / grid build-out & interconnect latency** | **Partly present — not first-class.** | §5.5 mentions memory bandwidth, interconnect bottlenecks, and energy/environmental footprint *inside* the economic-resource friction. Arguably correct to bundle. **But** grid build-out has a different timescale (permitting, physical construction — years) and different actors than capital availability, and may bind even when money does not. Worth promoting to its own line, or at least flagged as the *rate-limiting* sub-component of the resource friction. |
| **Thermodynamic / Landauer hard floor** | **Belongs in §4 (limits), not Table 4.** | This is correctly placed as a *fundamental limit* (Table 2) rather than a *friction*. Not a real omission — but the paper could note that the Landauer floor turns "energy" from a soft economic friction into a *hard* one at extreme scale. |
| **Talent / organizational absorption** | **Weakly distinct.** | Pre-automation, human research throughput and org dysfunction gate progress (cf. Bloom et al. "research gets harder"). Largely absorbed into "research gets harder," so not a strong addition. |
| **Legal / liability / insurance** | **Absorbed into "deliberate slowdown."** | Liability regimes and uninsurability are mechanisms *of* deliberate/emergent slowdown; the paper's §5.5 governance discussion covers this. Not a distinct omission, though it could be named as the *market-driven* (vs. state-driven) face of slowdown. |

**Verdict on frictions:** the most consequential gaps are **(i) alignment-as-capability-gate** (bracketed by assumption) and **(ii) the verification/measurement gate** (demoted to an open question). Both are *epistemic/internal* frictions; the taxonomy's supply-side framing structurally cannot see them.

---

## 3. The Friction × Pathway Matrix

The paper discusses each friction's impact "on each pathway" in prose (per the Section 1 instructions) but never draws the full matrix. Reconstructing it exposes **under-argued cells**:

| | Scaling | Paradigm shift | Recursive improvement | Multi-agent |
|---|---|---|---|---|
| Data wall | **heavily argued** | partial | argued (data-RSI counter) | thin |
| Resource demand | **heavily argued** | thin | argued | **thin** |
| Neural paradigm insufficient | argued | by definition | thin | thin |
| Research gets harder | thin | partial | **heavily argued** | thin |
| Abstraction barrier | partial | partial | partial | argued (collective workaround) |
| Deliberate slowdown | argued | thin | argued | thin |

Two patterns fall out:
- **The multi-agent pathway (§5.4) is the least scrutinized for frictions.** It gets the most optimistic treatment (emergent superintelligence, "multi-agent scaling laws") and the least friction analysis — yet it is the pathway most exposed to the *missing* frictions (coordination failure, compounding unreliability, adversarial dynamics, alignment-of-collectives). This is the taxonomy's largest blind spot: **its most speculative pathway is paired with its thinnest friction coverage.**
- **The "research gets harder" friction is argued almost exclusively against RSI** and barely against scaling or multi-agent, even though it applies generally.

---

## 4. Conclusion — The Three Most Consequential Omissions

1. **Alignment/controllability as a capability bottleneck.** Removed by explicit assumption (§7.1.7), then half-readmitted in the same paragraph. Its absence lets the report present RSI and multi-agent pathways as capability stories cleanly separable from safety — when the most likely real-world gate on autonomous self-improvement is precisely "we can't trust it to run unsupervised." **Blind spot:** the report's optimism about smooth AGI→ASI transition is partly an artifact of having assumed away the friction most likely to stop it.

2. **The measurement/verification gate.** Demoted to an open research question rather than a friction. But "you cannot improve what you cannot measure past human level" is a hard limiter on every feedback-driven pathway. **Blind spot:** the report's forecasting program (its central recommendation) depends on the very benchmarking capability it admits does not yet exist — a circularity it does not confront.

3. **The embodiment / grounded-concept-discovery pathway.** Excluded by footnote, then resurrected as the *solution* to the abstraction barrier in §5.5. **Blind spot:** the report cannot decide whether physical grounding is out of scope or load-bearing, and the inconsistency hides what may be the only route past its own deepest friction.

**What the omissions share:** all three live on the **epistemic/internal/grounding** axis — alignment (can we trust it?), verification (can we measure it?), embodiment (can it learn beyond us?). The paper's taxonomy is exhaustive on the **supply side** (inputs to capability) and systematically thin on the **trust-and-grounding side**. That is the signature of a document optimized to map *how capability could be produced*, written by an institution that has chosen — explicitly — to treat *whether it can be trusted and grounded* as someone else's chapter.
