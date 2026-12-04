<p align="center"><img src="assets/hero.svg" alt="Conference Review Simulator" width="100%"></p>
<p align="center"><strong>简体中文</strong> &nbsp; | &nbsp; <a href="README.en.md">English</a></p>
<h1 align="center">Conference Review Simulator</h1>

<p align="center"><strong>让论文在正式投稿之前，先经历一轮有证据的模拟评审。</strong></p>
<p align="center">面向 AAAI、ICML、ACL / ARR 的非官方开源科研工具</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Prompts-09-64748B?style=flat-square" alt="9 prompts">
  <img src="https://img.shields.io/badge/Language-ZH%20%2F%20EN-64748B?style=flat-square" alt="Chinese and English">
  <img src="https://img.shields.io/badge/Status-Unofficial-64748B?style=flat-square" alt="Unofficial">
</p>

<p align="center"><a href="#choose-your-conference">选择会议</a> &nbsp; · &nbsp; <a href="examples/DEMO.md">查看虚构案例</a> &nbsp; · &nbsp; <a href="COPY_PROMPTS.md">全部提示词</a> &nbsp; · &nbsp; <a href="docs/venue_sources.md">评分依据</a></p>

---

## Choose your conference

三个会议专属评审逻辑，九套可直接复制的 Prompt。无需安装或 API Key；使用你已有的 AI 工具（模型服务本身可能收费）。

### AAAI

<a href="AAAI.md"><img src="assets/aaai.svg" alt="Open AAAI" width="100%"></a>

检查方法是否成立、基线与消融是否公平，以及创新性是否有充分证据。

[中文完整版](AAAI.md#full-chinese) &nbsp;·&nbsp; [中文精简版](AAAI.md#compact-chinese) &nbsp;·&nbsp; [英文完整版](AAAI.md#full-english) &nbsp;·&nbsp; [RouteSketch](examples/DEMO.md#aaai)


### ICML

<a href="ICML.md"><img src="assets/icml.svg" alt="Open ICML" width="100%"></a>

按贡献类型评估 ML 科学价值、理论假设、统计可靠性及同预算实验。

[中文完整版](ICML.md#full-chinese) &nbsp;·&nbsp; [中文精简版](ICML.md#compact-chinese) &nbsp;·&nbsp; [英文完整版](ICML.md#full-english) &nbsp;·&nbsp; [BudgetBlend](examples/DEMO.md#icml)


### ACL / ARR

<a href="ACL.md"><img src="assets/acl.svg" alt="Open ACL / ARR" width="100%"></a>

检查语言学有效性、语义对照、数据污染、标注质量及可复现性。

[中文完整版](ACL.md#full-chinese) &nbsp;·&nbsp; [中文精简版](ACL.md#compact-chinese) &nbsp;·&nbsp; [英文完整版](ACL.md#full-english) &nbsp;·&nbsp; [LexiSwitch](examples/DEMO.md#acl-arr)

## 从输入到修改

| 01 · 上传 | 02 · 复制 | 03 · 核查 |
| --- | --- | --- |
| 有权使用的论文、补充材料与实验表 | 选择会议和版本，展开 Prompt 并复制 | 逐项核查证据，按 P0 / P1 / P2 迭代 |

## 模拟评审如何工作

| 角色 | 检查重点 |
| --- | --- |
| **R1 · Soundness** | 方法、假设、公式与主张 |
| **R2 · Evidence** | 实验公平性、统计、消融与复现 |
| **R3 · Contribution** | 创新性、相关工作与会议适配 |
| **R4 · Presentation** | 结构、图表、局限与合规 |
| **AC / SPC · Synthesis** | 分歧、关键风险与修改优先级 |

区分 Fatal / Major / Minor issues，不人为制造高分或低分。四个模拟视角并非四位真实独立专家。

## 示例：先看看输出长什么样

> [!NOTE]
> 所有案例均为人工编写的虚构教学演示。题名、数据、意见与分数都是合成内容，不对应真实论文、实验、会议决定或实际 AI 运行。请勿作为科研证据引用。

| Venue | 虚构稿件 | 演示总分（R1–R4） | 核心风险 |
| --- | --- | --- | --- |
| AAAI | [RouteSketch](examples/DEMO.md#aaai) | 6 · 4 · 5 · 6 | 候选顺序混杂 |
| ICML | [BudgetBlend](examples/DEMO.md#icml) | 3 · 2 · 3 · 4 | 计算预算不匹配 |
| ACL / ARR | [LexiSwitch](examples/DEMO.md#acl-arr) | 3.0 · 2.5 · 3.5 · 3.0 | 语义有效性与模板隔离 |

<details>
<summary><strong>展开示例评审片段 · ICML / BudgetBlend</strong></summary>

**Reviewer 2 — Evidence** · 演示评分: **2 / 6**

虚构稿件报告 72.4% 对 70.1% 的准确率差异，但方法训练预算为 120 GPU-hours，基线仅为 80 GPU-hours。因此不能把优势归因于方法本身。

**P0** — 补充同计算预算的对照，报告独立随机种子及不确定性；必要时收窄效率主张。

[查看完整案例](examples/DEMO.md#icml)

</details>

**[查看三个完整虚构案例 →](examples/DEMO.md)**

## 评分校准与资源

| Venue | 总体评分 | 说明 |
| --- | --- | --- |
| AAAI | 1–10 | 原有非官方模拟量表，不代表具体年份官方评分表。 |
| ICML | 1–6 | 结合 ICML 2027 投稿政策，评分参考 2026 公开表单；2027 最终审稿表尚未核实。 |
| ACL / ARR | 1–5 (0.5 steps) | 参考公开 ARR 审稿表，总体评价支持 0.5 分步长；ARR 评审与会议决定不同。 |

不同会议分数不能直接换算，不代表录用概率。 [评分依据](docs/venue_sources.md) · [中文指南](docs/usage_zh.md) · [更新记录](CHANGELOG.md)

> [!IMPORTANT]
> 非官方作者自查工具，仅用于有权使用的稿件。模拟意见不能替代专家评审、不能预测录用，不用于真实审稿。

---

<p align="center"><sub>Conference Review Simulator · <a href="LICENSE">MIT License</a> · <a href="docs/ethics.md">伦理</a> · <a href="docs/limitations.md">局限性</a></sub></p>
