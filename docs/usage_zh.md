# 使用说明（中文）

[中文首页](../README.md) · [English home](../README.en.md) · [虚构案例](../examples/DEMO.md) · [English demos](../examples/DEMO.en.md)

首页、会议工作台、提示词库与案例库均可切换中英文。

## 按会议选择

| 会议 | 中文完整版 | 中文精简版 | 英文完整版 |
|---|---|---|---|
| AAAI | [Full](../prompts/aaai_review_full_zh.md) | [Compact](../prompts/aaai_review_compact_zh.md) | [English](../prompts/aaai_review_full_en.md) |
| ICML | [Full](../prompts/icml_review_full_zh.md) | [Compact](../prompts/icml_review_compact_zh.md) | [English](../prompts/icml_review_full_en.md) |
| ACL/ARR | [Full](../prompts/acl_review_full_zh.md) | [Compact](../prompts/acl_review_compact_zh.md) | [English](../prompts/acl_review_full_en.md) |

ICML 请提供 contribution type；ACL 请提供 ARR cycle、long/short 与是否重投。不同会议分数不可直接换算，均不是录用概率。核对 [官方依据](venue_sources.md)。

## 适用场景

这个 prompt 适合以下情况：

- AAAI / IJCAI / NeurIPS / ICLR / ACL / EMNLP / ICRA / IROS 等 AI / CS 论文投稿前自查。
- 论文已经有完整摘要、方法、实验和结论。
- 作者想知道当前版本更像 4 分、5 分、6 分还是 7 分论文。
- 作者需要一周内优先修改计划。

## 推荐流程

1. 上传论文 PDF 或 LaTeX 源码。
2. 上传补充材料、实验表格、appendix 或 rebuttal 草稿。
3. 按投稿会议粘贴对应完整版 Prompt。
4. 要求模型：

```text
请严格按照这个 prompt 评审我上传的论文，不要给虚高分。
```

5. 得到报告后，优先处理：
   - P0 fatal issues
   - Reviewer 2 missing experiments
   - Reviewer 3 novelty / related work gaps
   - Title / abstract / main paper mismatch

## 快速模式

如果只想快速判断能不能投，使用：

```text
prompts/aaai_review_compact_zh.md
```

## Related Work 检查建议

如果模型不能联网或你没有提供完整参考文献，prompt 会要求它不要编造具体论文标题。  
如果你希望它真正检查漏引，请同时提供：

- 当前 reference list；
- 你认为最接近的 5–10 篇论文；
- 或开启网络搜索。

## 如何解释分数（以下是原 AAAI 模拟量表）

- 7+：有 reviewer 明确支持接收，但仍可能被其他 reviewer 拉低。
- 6：有竞争力但缺陷明显，取决于其他 reviewer 是否认可贡献。
- 5：略低于接收线，通常需要补强实验、创新性定位或写作结构。
- 4：论文完整但达不到 AAAI Main Track 标准。
- 3 或以下：存在结构性硬伤。

ICML：1–6 总分，5 为 Accept，4/3 为弱接收/弱拒绝。ACL/ARR：1–5 总体评价，4 为 Conference、3 为 Findings、2 为建议下一轮重投；另有独立 Soundness 和 Excitement。均需结合证据和理由解释。

## 常见误用

不要把输出当成真实录用概率。  
不要根据一次模型评审就决定投稿或放弃。  
不要让模型编造“某 reviewer 会怎么想”。  
不要用它替代真实导师、合作者或领域专家的判断。

## 直接复制 Prompt

项目名称：Conference Review Simulator。推荐直接打开 [AAAI](../AAAI.md)、[ICML](../ICML.md)、[ACL/ARR](../ACL.md) 专属 Markdown 页面，点击展开后使用 GitHub 代码块右上角的复制图标。README 是简洁导航页，COPY_PROMPTS 与三个会议专属页内嵌完整提示词。

现在有三种复制方式：

1. 在 `README.md` 的会议入口选择版本，进入专属页展开并复制代码块。
2. 打开 `COPY_PROMPTS.md`，里面把所有 prompt 都放成了可复制代码块。
3. 打开 `docs/index.html`，使用网页按钮 **Copy Prompt**。本地双击可以用；上传 GitHub 后也可以通过 GitHub Pages 发布。
