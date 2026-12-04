<p align="center">
  <img src="assets/hero.svg" alt="Conference Review Simulator — Review your paper before you submit" width="100%">
</p>

<h1 align="center">Conference Review Simulator</h1>

<p align="center">
  <strong>Review your paper before you submit.</strong><br>
  面向 AAAI、ICML 与 ACL/ARR 的开源论文投稿前模拟审稿工具
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Prompts-09-64748B?style=flat-square" alt="9 prompts">
  <img src="https://img.shields.io/badge/Language-ZH%20%2F%20EN-64748B?style=flat-square" alt="Chinese and English">
</p>

<p align="center">
  <a href="#choose-your-conference">Get started</a> &nbsp;·&nbsp;
  <a href="COPY_PROMPTS.md">All prompts</a> &nbsp;·&nbsp;
  <a href="docs/usage_zh.md">中文指南</a> &nbsp;·&nbsp;
  <a href="docs/venue_sources.md">References</a>
</p>

---

## Choose your conference

每个会议使用独立评审逻辑。进入对应 Markdown 页面，展开提示词后点击代码块右上角即可复制。

### 01 / AAAI

<a href="AAAI.md"><img src="assets/aaai.svg" alt="Open AAAI prompt library" width="100%"></a>

通用人工智能：技术正确性、实验质量、创新性与相关工作。

[中文完整版](AAAI.md#full-chinese) &nbsp;·&nbsp; [中文精简版](AAAI.md#compact-chinese) &nbsp;·&nbsp; [英文完整版](AAAI.md#full-english) &nbsp;·&nbsp; [**进入会议主页 →**](AAAI.md)

### 02 / ICML

<a href="ICML.md"><img src="assets/icml.svg" alt="Open ICML prompt library" width="100%"></a>

机器学习：按贡献类型评估科学价值、理论与实验，区分初筛和完整评审。

[中文完整版](ICML.md#full-chinese) &nbsp;·&nbsp; [中文精简版](ICML.md#compact-chinese) &nbsp;·&nbsp; [英文完整版](ICML.md#full-english) &nbsp;·&nbsp; [**进入会议主页 →**](ICML.md)

### 03 / ACL / ARR

<a href="ACL.md"><img src="assets/acl.svg" alt="Open ACL / ARR prompt library" width="100%"></a>

自然语言处理：语言学有效性、数据与评测可靠性，以及 Main / Findings / 重投建议。

[中文完整版](ACL.md#full-chinese) &nbsp;·&nbsp; [中文精简版](ACL.md#compact-chinese) &nbsp;·&nbsp; [英文完整版](ACL.md#full-english) &nbsp;·&nbsp; [**进入会议主页 →**](ACL.md)

## How it works

| 01 · Upload | 02 · Copy | 03 · Review |
|---|---|---|
| 上传有权使用的论文 PDF、LaTeX 或补充材料 | 按投稿会议选择 Prompt，复制到 AI 对话 | 核查证据，处理 P0/P1/P2 问题，再迭代 |

无需安装，无需 API Key。使用你已有的 AI 工具即可；模型本身的使用费用由相应服务决定。

## One paper. Four perspectives.

| Reviewer | What to inspect |
|---|---|
| **R1 · Soundness** | 方法、假设、公式与核心主张 |
| **R2 · Evidence** | 实验公平性、统计、消融与复现 |
| **R3 · Contribution** | 创新性、相关工作与会议适配 |
| **R4 · Presentation** | 结构、图表、局限与合规 |
| **AC / SPC · Synthesis** | 综合分歧、关键风险与修改优先级 |

模拟报告区分 Fatal、Major 与 Minor issues，并提供分数依据和修订建议。不人为制造低分或高分。

## Calibration

| Venue | Overall score | Reference |
|---|---|---|
| AAAI | 1–10 | 原有非官方模拟量表 |
| ICML | 1–6 | 2026 审稿表参考，结合 2027 投稿政策 |
| ACL / ARR | 1–5 (0.5 steps) | ARR 公开审稿表 |

<sub>Policy snapshot: 2026-12-04. ICML 2027 最终评审表尚未核实。不同会议的分数不可直接换算。详见 <a href="docs/venue_sources.md">评分依据</a>。</sub>

## Resources

[全部九套 Prompt](COPY_PROMPTS.md) · [中文使用指南](docs/usage_zh.md) · [输入示例](examples/example_input.md) · [更新记录](CHANGELOG.md)

> [!IMPORTANT]
> 本项目完全非官方，不隶属于 AAAI、ICML、ACL 或 ARR。仅用于作者投稿前自查与科研训练；不能替代专家审稿，也不能预测真实录用结果。请勿上传无权使用的保密稿件。

<p align="center"><sub>Open source under the <a href="LICENSE">MIT License</a> · <a href="docs/ethics.md">Ethics</a> · <a href="docs/limitations.md">Limitations</a></sub></p>
