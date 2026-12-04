<p align="center"><img src="../assets/hero.svg" alt="Conference Review Simulator" width="100%"></p>
<p align="center"><strong>简体中文</strong> &nbsp; | &nbsp; <a href="DEMO.en.md">English</a></p>
<p align="center"><a href="../README.md">首页</a> &nbsp; · &nbsp; <a href="../AAAI.md">AAAI</a> &nbsp; · &nbsp; <a href="../ICML.md">ICML</a> &nbsp; · &nbsp; <a href="../ACL.md">ACL / ARR</a> &nbsp; · &nbsp; <a href="../COPY_PROMPTS.md">提示词库</a> &nbsp; · &nbsp; <a href="../examples/DEMO.md">虚构案例</a></p>
# 虚构案例 · Review demos

> [!NOTE]
> 所有案例均为人工编写的虚构教学演示。题名、数据、意见与分数都是合成内容，不对应真实论文、实验、会议决定或实际 AI 运行。请勿作为科研证据引用。

| Venue | 案例 | 关注点 |
| --- | --- | --- |
| AAAI | [RouteSketch](#aaai) | 候选顺序混杂 |
| ICML | [BudgetBlend](#icml) | 计算预算公平性 |
| ACL / ARR | [LexiSwitch](#acl-arr) | 语义构念效度 |

## AAAI

![AAAI](../assets/aaai.svg)

### 虚构输入 — RouteSketch

**RouteSketch：玩具图上的候选顺序规划**

虚构研究将任务描述与候选路线输入小型决策模型，在 200 个假想图任务中比较最短路规则与 RouteSketch，并声称学会通用约束推理。仅描述一次运行，未设置候选顺序随机化对照。

**E1 · 合成示例结果（非实验数据）**

| Method | Correct / 200 | Accuracy |
| --- | --- | --- |
| Shortest-path rule | 132 | 66.0% |
| RouteSketch | 154 | 77.0% |

### 模拟输出摘录

**Major（E1）：** 77.0% 对 66.0% 并不能区分约束推理与位置捷径，因为缺少顺序随机化及第一候选基线。这是证据缺口，而不是证明模型实际依赖捷径。

| Reviewer | Rating / 10 | Confidence / 5 | 评分理由 |
| --- | --- | --- | --- |
| R1 | 6 | 3 | 问题定义清楚，但约束冲突处理未知。 |
| R2 | 4 | 4 | 没有顺序控制、独立重复或不确定性。 |
| R3 | 5 | 3 | 优于简单规则不足以证明新推理机制。 |
| R4 | 6 | 3 | 摘要将窄范围结果泛化。 |

**Meta-review**

Borderline Reject（演示建议）。任务有潜在价值，但核心通用推理主张缺少可区分的证据。

**修改优先级**

- P0：随机排列候选并报告配对正确率和第一候选基线。
- P1：加入等义改写与约束反转。
- P2：收窄泛化主张，完善图表。

<details>
<summary><strong>展开可复制的虚构测试输入</strong></summary>

```text
请用对应会议 Prompt 对以下虚构案例做模拟审稿。只根据给定摘要和结果评估，不要当成真实论文，不要编造页码、引用或实验。材料不足时降低置信度，必要时不评分。

Venue: AAAI
Title: RouteSketch：玩具图上的候选顺序规划
虚构研究将任务描述与候选路线输入小型决策模型，在 200 个假想图任务中比较最短路规则与 RouteSketch，并声称学会通用约束推理。仅描述一次运行，未设置候选顺序随机化对照。

E1 (synthetic illustration):
| Method | Correct / 200 | Accuracy |
| --- | --- | --- |
| Shortest-path rule | 132 | 66.0% |
| RouteSketch | 154 | 77.0% |
```

</details>

[打开会议提示词 →](../AAAI.md)

---

## ICML

![ICML](../assets/icml.svg)

### 虚构输入 — BudgetBlend

**BudgetBlend：固定训练预算下的自适应混合**

虚构 General 类型机器学习稿件提出训练数据混合调度，声称同计算预算下准确率和效率更高。假想表格只描述一次测试，未报告随机种子或置信区间；方法使用 120 GPU-hours，基线使用 80 GPU-hours。

**E1 · 合成示例结果（非实验数据）**

| Method | Accuracy | Training compute |
| --- | --- | --- |
| Fixed mixture | 70.1% | 80 GPU-hours |
| BudgetBlend | 72.4% | 120 GPU-hours |

### 模拟输出摘录

**Fatal to the equal-budget claim（E1）：** 准确率提高 2.3 个百分点，同时训练预算提高 50%。不能归因方法本身的效率优势；也不能推断等预算时性能一定较差。

| Reviewer | Overall / 6 | Soundness / 4 | Presentation / 4 | Significance / 4 | Originality / 4 | Confidence / 5 | 评分理由 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | 3 | 2 | 3 | 2 | 2 | 3 | 调度规则可理解，但等预算前提不成立。 |
| R2 | 2 | 1 | 3 | 2 | 2 | 4 | 计算成本不匹配，缺乏独立重复。 |
| R3 | 3 | 2 | 3 | 2 | 2 | 3 | 相对固定混合的科学新意仍不清楚。 |
| R4 | 4 | 2 | 3 | 3 | 3 | 3 | 叙事清晰，但效率主张与表格冲突。 |

**Meta-review**

初筛：存在竞争力风险，是否进入完整评审取决于完整稿件。完整评审模拟建议：Weak Reject。优先解决主张与预算口径的冲突。

**修改优先级**

- P0：分别在 80 与 120 GPU-hours 下配对比较两种方法。
- P1：报告独立重复、效应大小、置信区间及调度消融。
- P2：明确适用任务和资源成本。

<details>
<summary><strong>展开可复制的虚构测试输入</strong></summary>

```text
请用对应会议 Prompt 对以下虚构案例做模拟审稿。只根据给定摘要和结果评估，不要当成真实论文，不要编造页码、引用或实验。材料不足时降低置信度，必要时不评分。

Venue: ICML
Title: BudgetBlend：固定训练预算下的自适应混合
虚构 General 类型机器学习稿件提出训练数据混合调度，声称同计算预算下准确率和效率更高。假想表格只描述一次测试，未报告随机种子或置信区间；方法使用 120 GPU-hours，基线使用 80 GPU-hours。

E1 (synthetic illustration):
| Method | Accuracy | Training compute |
| --- | --- | --- |
| Fixed mixture | 70.1% | 80 GPU-hours |
| BudgetBlend | 72.4% | 120 GPU-hours |
```

</details>

[打开会议提示词 →](../ICML.md)

---

## ACL ARR

![ACL / ARR](../assets/acl.svg)

### 虚构输入 — LexiSwitch

**LexiSwitch：指令语义边界敏感性的玩具评测**

虚构长论文评估模型能否区分等义改写与改变任务要求的最小语义修改。假想数据包含 100 组等义对和 100 组语义变化对，没有模板隔离划分或人工标注一致性报告；作者声称证明跨模板语言理解。

**E1 · 合成示例结果（非实验数据）**

| Pair type | Correct / 100 | Accuracy |
| --- | --- | --- |
| Meaning-preserving | 82 | 82.0% |
| Meaning-changing | 61 | 61.0% |

### 模拟输出摘录

**Major（E1）：** 两种对照的正确率相差 21 个百分点，但语义关系、模板与标注质量没有独立验证。不能把差距完全归因于语言理解失败，也不能据此认定数据污染。

| Reviewer | Overall / 5 | Soundness / 5 | Excitement / 5 | Confidence / 5 | Reproducibility / 5 | 评分理由 |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | 3.0 | 3.0 | 3.0 | 3 | 3 | 任务有语言学价值，但语义边界定义不清。 |
| R2 | 2.5 | 2.5 | 3.0 | 4 | 2 | 模板隔离与标注一致性未知。 |
| R3 | 3.5 | 3.0 | 4.0 | 3 | 3 | 最小语义对照有趣，跨模板洞见未验证。 |
| R4 | 3.0 | 3.0 | 3.0 | 3 | 3 | 结论超出描述的数据覆盖。 |

**Meta-review**

Findings 潜力有条件，应先解决有效性风险再考虑 commitment；若核心证据无法补齐，应考虑 ARR 重投。Main 价值取决于经验证的新洞见。

**修改优先级**

- P0：独立盲标语义关系，报告一致性与仲裁，采用模板隔离划分。
- P1：控制改写长度、词汇重叠与顺序，分层分析错误。
- P2：补充可复现样例及语种、任务局限。

<details>
<summary><strong>展开可复制的虚构测试输入</strong></summary>

```text
请用对应会议 Prompt 对以下虚构案例做模拟审稿。只根据给定摘要和结果评估，不要当成真实论文，不要编造页码、引用或实验。材料不足时降低置信度，必要时不评分。

Venue: ACL / ARR
Title: LexiSwitch：指令语义边界敏感性的玩具评测
虚构长论文评估模型能否区分等义改写与改变任务要求的最小语义修改。假想数据包含 100 组等义对和 100 组语义变化对，没有模板隔离划分或人工标注一致性报告；作者声称证明跨模板语言理解。

E1 (synthetic illustration):
| Pair type | Correct / 100 | Accuracy |
| --- | --- | --- |
| Meaning-preserving | 82 | 82.0% |
| Meaning-changing | 61 | 61.0% |
```

</details>

[打开会议提示词 →](../ACL.md)

以上片段用于展示报告结构，不是实际执行 Prompt 的结果。完整报告应根据材料进行主张审计，并给出对应的证据定位。

---

<p align="center"><sub>Conference Review Simulator · <a href="../LICENSE">MIT License</a> · <a href="../docs/ethics.md">伦理</a> · <a href="../docs/limitations.md">局限性</a></sub></p>
