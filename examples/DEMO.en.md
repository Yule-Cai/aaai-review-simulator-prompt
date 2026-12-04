<p align="center"><img src="../assets/hero.svg" alt="Conference Review Simulator" width="100%"></p>
<p align="center"><a href="DEMO.md">简体中文</a> &nbsp; | &nbsp; <strong>English</strong></p>
<p align="center"><a href="../README.en.md">Home</a> &nbsp; · &nbsp; <a href="../AAAI.en.md">AAAI</a> &nbsp; · &nbsp; <a href="../ICML.en.md">ICML</a> &nbsp; · &nbsp; <a href="../ACL.en.md">ACL / ARR</a> &nbsp; · &nbsp; <a href="../COPY_PROMPTS.en.md">Prompt library</a> &nbsp; · &nbsp; <a href="../examples/DEMO.en.md">Fictional demos</a></p>
# Fictional cases · Review demos

> [!NOTE]
> All cases are authored fictional teaching illustrations. Titles, data, reviews and scores are synthetic, not real papers, experiments, conference decisions or actual AI runs. Do not cite them as scientific evidence.

| Venue | Case | Focus |
| --- | --- | --- |
| AAAI | [RouteSketch](#aaai) | Candidate-order confound |
| ICML | [BudgetBlend](#icml) | Compute-budget fairness |
| ACL / ARR | [LexiSwitch](#acl-arr) | Semantic construct validity |

## AAAI

![AAAI](../assets/aaai.svg)

### Fictional input — RouteSketch

**RouteSketch: Candidate-Ordered Planning in Toy Graphs**

A fictional study feeds task descriptions and candidate routes into a small decision model. It compares a shortest-path rule with RouteSketch on 200 invented graph tasks and claims general constraint reasoning. Only one run is described, without candidate-order randomization.

**E1 · Synthetic illustrative results (not experimental data)**

| Method | Correct / 200 | Accuracy |
| --- | --- | --- |
| Shortest-path rule | 132 | 66.0% |
| RouteSketch | 154 | 77.0% |

### Illustrative output excerpt

**Major (E1):** 77.0% versus 66.0% cannot distinguish constraint reasoning from positional shortcuts without randomized order and a first-candidate baseline. This is an evidence gap, not proof of shortcut use.

| Reviewer | Rating / 10 | Confidence / 5 | Rationale |
| --- | --- | --- | --- |
| R1 | 6 | 3 | Clear formulation; conflict handling is unspecified. |
| R2 | 4 | 4 | No order control, independent repeats or uncertainty. |
| R3 | 5 | 3 | Improvement over a simple rule does not establish a new reasoning mechanism. |
| R4 | 6 | 3 | The abstract overgeneralizes narrow results. |

**Meta-review**

Borderline Reject (illustration). The task may be useful, but its central reasoning claim lacks discriminating evidence.

**Revision priorities**

- P0: Randomize candidates; report paired accuracy and first-candidate baseline.
- P1: Add paraphrases and constraint reversals.
- P2: Narrow generalization claims and improve figures.

<details>
<summary><strong>Expand copy-ready fictional test input</strong></summary>

```text
Use the venue prompt to assess this fictional teaching case. Review only the abstract and table; do not treat it as a real paper or invent pages, citations or experiments. Lower confidence or withhold ratings when evidence is insufficient.

Venue: AAAI
Title: RouteSketch: Candidate-Ordered Planning in Toy Graphs
A fictional study feeds task descriptions and candidate routes into a small decision model. It compares a shortest-path rule with RouteSketch on 200 invented graph tasks and claims general constraint reasoning. Only one run is described, without candidate-order randomization.

E1 (synthetic illustration):
| Method | Correct / 200 | Accuracy |
| --- | --- | --- |
| Shortest-path rule | 132 | 66.0% |
| RouteSketch | 154 | 77.0% |
```

</details>

[Open conference prompts →](../AAAI.en.md)

---

## ICML

![ICML](../assets/icml.svg)

### Fictional input — BudgetBlend

**BudgetBlend: Adaptive Mixing under a Fixed Training Budget**

A fictional General-type ML submission proposes an adaptive training-data mixing schedule, claiming higher accuracy and efficiency at equal compute. Its imagined table describes one test, without seeds or uncertainty. The method uses 120 GPU-hours; the baseline uses 80.

**E1 · Synthetic illustrative results (not experimental data)**

| Method | Accuracy | Training compute |
| --- | --- | --- |
| Fixed mixture | 70.1% | 80 GPU-hours |
| BudgetBlend | 72.4% | 120 GPU-hours |

### Illustrative output excerpt

**Fatal to the equal-budget claim (E1):** Accuracy rises 2.3 percentage points while compute rises 50%. This cannot establish an efficiency advantage or prove worse equal-budget performance.

| Reviewer | Overall / 6 | Soundness / 4 | Presentation / 4 | Significance / 4 | Originality / 4 | Confidence / 5 | Rationale |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | 3 | 2 | 3 | 2 | 2 | 3 | Understandable schedule, but equal-budget premise fails. |
| R2 | 2 | 1 | 3 | 2 | 2 | 4 | Unmatched compute and no independent repeats. |
| R3 | 3 | 2 | 3 | 2 | 2 | 3 | Scientific novelty over fixed mixing remains unclear. |
| R4 | 4 | 2 | 3 | 3 | 3 | 3 | Clear narrative, but the efficiency claim conflicts with the table. |

**Meta-review**

Initial screen: competitiveness risk; full review depends on complete evidence. Full-review illustration: Weak Reject. Resolve the direct claim/budget conflict first.

**Revision priorities**

- P0: Compare both methods at 80 and 120 GPU-hours.
- P1: Report independent repeats, effect sizes, intervals and schedule ablations.
- P2: Clarify task coverage and resource cost.

<details>
<summary><strong>Expand copy-ready fictional test input</strong></summary>

```text
Use the venue prompt to assess this fictional teaching case. Review only the abstract and table; do not treat it as a real paper or invent pages, citations or experiments. Lower confidence or withhold ratings when evidence is insufficient.

Venue: ICML
Title: BudgetBlend: Adaptive Mixing under a Fixed Training Budget
A fictional General-type ML submission proposes an adaptive training-data mixing schedule, claiming higher accuracy and efficiency at equal compute. Its imagined table describes one test, without seeds or uncertainty. The method uses 120 GPU-hours; the baseline uses 80.

E1 (synthetic illustration):
| Method | Accuracy | Training compute |
| --- | --- | --- |
| Fixed mixture | 70.1% | 80 GPU-hours |
| BudgetBlend | 72.4% | 120 GPU-hours |
```

</details>

[Open conference prompts →](../ICML.en.md)

---

## ACL ARR

![ACL / ARR](../assets/acl.svg)

### Fictional input — LexiSwitch

**LexiSwitch: A Toy Benchmark for Instruction Boundary Sensitivity**

A fictional long paper examines whether models distinguish paraphrases from minimal meaning changes. The imagined data contain 100 paraphrase pairs and 100 meaning-changing pairs without a template-disjoint split or human agreement report. The authors claim cross-template language understanding.

**E1 · Synthetic illustrative results (not experimental data)**

| Pair type | Correct / 100 | Accuracy |
| --- | --- | --- |
| Meaning-preserving | 82 | 82.0% |
| Meaning-changing | 61 | 61.0% |

### Illustrative output excerpt

**Major (E1):** Accuracy differs by 21 points, but pair semantics, templates and annotation quality lack independent validation. The gap cannot be attributed solely to language understanding failures, nor does it establish contamination.

| Reviewer | Overall / 5 | Soundness / 5 | Excitement / 5 | Confidence / 5 | Reproducibility / 5 | Rationale |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | 3.0 | 3.0 | 3.0 | 3 | 3 | Potential linguistic value; unclear semantic boundaries. |
| R2 | 2.5 | 2.5 | 3.0 | 4 | 2 | Template isolation and annotation agreement are unknown. |
| R3 | 3.5 | 3.0 | 4.0 | 3 | 3 | Interesting minimal contrasts; cross-template insight unverified. |
| R4 | 3.0 | 3.0 | 3.0 | 3 | 3 | Conclusions exceed described coverage. |

**Meta-review**

Conditional Findings potential; resolve validity risks before commitment, or consider ARR resubmission if central evidence remains missing. Main potential depends on verified insights.

**Revision priorities**

- P0: Blind-annotate semantics; report agreement/adjudication and template-disjoint splits.
- P1: Control edit length, lexical overlap and order; analyze stratified errors.
- P2: Provide reproducible examples and language/task limitations.

<details>
<summary><strong>Expand copy-ready fictional test input</strong></summary>

```text
Use the venue prompt to assess this fictional teaching case. Review only the abstract and table; do not treat it as a real paper or invent pages, citations or experiments. Lower confidence or withhold ratings when evidence is insufficient.

Venue: ACL / ARR
Title: LexiSwitch: A Toy Benchmark for Instruction Boundary Sensitivity
A fictional long paper examines whether models distinguish paraphrases from minimal meaning changes. The imagined data contain 100 paraphrase pairs and 100 meaning-changing pairs without a template-disjoint split or human agreement report. The authors claim cross-template language understanding.

E1 (synthetic illustration):
| Pair type | Correct / 100 | Accuracy |
| --- | --- | --- |
| Meaning-preserving | 82 | 82.0% |
| Meaning-changing | 61 | 61.0% |
```

</details>

[Open conference prompts →](../ACL.en.md)

These excerpts demonstrate report structure, not results of executing a prompt. A complete report should audit claims and identify evidence appropriate to the materials.

---

<p align="center"><sub>Conference Review Simulator · <a href="../LICENSE">MIT License</a> · <a href="../docs/ethics.md">Ethics</a> · <a href="../docs/limitations.md">Limitations</a></sub></p>
