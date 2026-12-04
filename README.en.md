<p align="center"><img src="assets/hero.svg" alt="Conference Review Simulator" width="100%"></p>
<p align="center"><a href="README.md">简体中文</a> &nbsp; | &nbsp; <strong>English</strong></p>
<h1 align="center">Conference Review Simulator</h1>

<p align="center"><strong>Give your paper an evidence-grounded simulated review before submission.</strong></p>
<p align="center">Unofficial open-source research toolkit for AAAI, ICML and ACL / ARR</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Prompts-09-64748B?style=flat-square" alt="9 prompts">
  <img src="https://img.shields.io/badge/Language-ZH%20%2F%20EN-64748B?style=flat-square" alt="Chinese and English">
  <img src="https://img.shields.io/badge/Status-Unofficial-64748B?style=flat-square" alt="Unofficial">
</p>

<p align="center"><a href="#choose-your-conference">Get started</a> &nbsp; · &nbsp; <a href="examples/DEMO.en.md">Explore fictional demos</a> &nbsp; · &nbsp; <a href="COPY_PROMPTS.en.md">All prompts</a> &nbsp; · &nbsp; <a href="docs/venue_sources.md">References</a></p>

---

## Choose your conference

Three venue-specific review workflows and nine copy-ready prompts. No installation or API key required; use your existing AI tool (provider fees may apply).

### AAAI

<a href="AAAI.en.md"><img src="assets/aaai.svg" alt="Open AAAI" width="100%"></a>

Assess method validity, baseline and ablation fairness, and evidence for novelty.

[Full English](AAAI.en.md#full-english) &nbsp;·&nbsp; [Full Chinese](AAAI.en.md#full-chinese) &nbsp;·&nbsp; [Compact Chinese](AAAI.en.md#compact-chinese) &nbsp;·&nbsp; [RouteSketch](examples/DEMO.en.md#aaai)


### ICML

<a href="ICML.en.md"><img src="assets/icml.svg" alt="Open ICML" width="100%"></a>

Evaluate scientific contribution, assumptions, statistical evidence and matched-budget comparisons.

[Full English](ICML.en.md#full-english) &nbsp;·&nbsp; [Full Chinese](ICML.en.md#full-chinese) &nbsp;·&nbsp; [Compact Chinese](ICML.en.md#compact-chinese) &nbsp;·&nbsp; [BudgetBlend](examples/DEMO.en.md#icml)


### ACL / ARR

<a href="ACL.en.md"><img src="assets/acl.svg" alt="Open ACL / ARR" width="100%"></a>

Audit linguistic validity, semantic controls, contamination, annotation and reproducibility.

[Full English](ACL.en.md#full-english) &nbsp;·&nbsp; [Full Chinese](ACL.en.md#full-chinese) &nbsp;·&nbsp; [Compact Chinese](ACL.en.md#compact-chinese) &nbsp;·&nbsp; [LexiSwitch](examples/DEMO.en.md#acl-arr)

## From manuscript to revision

| 01 · Upload | 02 · Copy | 03 · Verify |
| --- | --- | --- |
| Authorized manuscript and supplement | Choose venue and version; expand and copy | Verify evidence; revise in P0 / P1 / P2 order |

## How simulated review works

| Perspective | Focus |
| --- | --- |
| **R1 · Soundness** | Methods, assumptions, equations and claims |
| **R2 · Evidence** | Fair comparisons, statistics, ablations and reproducibility |
| **R3 · Contribution** | Novelty, prior work and venue fit |
| **R4 · Presentation** | Structure, figures, limitations and compliance |
| **AC / SPC · Synthesis** | Disagreement, material risks and revision priorities |

Separate Fatal / Major / Minor issues without manufacturing high or low scores. Four simulated perspectives are not four independent human experts.

## Preview the output

> [!NOTE]
> All cases are authored fictional teaching illustrations. Titles, data, reviews and scores are synthetic, not real papers, experiments, conference decisions or actual AI runs. Do not cite them as scientific evidence.

| Venue | Fictional manuscript | Illustrative overall scores (R1–R4) | Central risk |
| --- | --- | --- | --- |
| AAAI | [RouteSketch](examples/DEMO.en.md#aaai) | 6 · 4 · 5 · 6 | Candidate-order confound |
| ICML | [BudgetBlend](examples/DEMO.en.md#icml) | 3 · 2 · 3 · 4 | Unmatched compute budgets |
| ACL / ARR | [LexiSwitch](examples/DEMO.en.md#acl-arr) | 3.0 · 2.5 · 3.5 · 3.0 | Semantic validity and template isolation |

<details>
<summary><strong>Expand sample review excerpt · ICML / BudgetBlend</strong></summary>

**Reviewer 2 — Evidence** · Illustrative rating: **2 / 6**

The fictional manuscript reports 72.4% versus 70.1% accuracy, but allocates 120 GPU-hours to its method and only 80 to the baseline. The gain cannot be attributed to the method alone.

**P0** — Add matched-compute comparisons and independent seeds with uncertainty; narrow the efficiency claim if needed.

[Read the complete case](examples/DEMO.en.md#icml)

</details>

**[Explore all three fictional cases →](examples/DEMO.en.md)**

## Calibration and resources

| Venue | Overall | Reference |
| --- | --- | --- |
| AAAI | 1–10 | Historical unofficial calibration, not a verified year-specific official form. |
| ICML | 1–6 | Uses the 2026 public form alongside 2027 submission policies; the final 2027 form has not been verified. |
| ACL / ARR | 1–5 (0.5 steps) | References the public ARR form; overall assessment uses half-point increments. ARR review is distinct from venue decisions. |

Scores are not directly comparable or acceptance probabilities. [Venue references](docs/venue_sources.md) · [Chinese guide](docs/usage_zh.md) · [Changelog](CHANGELOG.md)

> [!IMPORTANT]
> Unofficial author-side self-assessment of authorized manuscripts only. Simulated reviews cannot replace expert judgment, predict acceptance, or serve as actual peer reviews.

---

<p align="center"><sub>Conference Review Simulator · <a href="LICENSE">MIT License</a> · <a href="docs/ethics.md">Ethics</a> · <a href="docs/limitations.md">Limitations</a></sub></p>
