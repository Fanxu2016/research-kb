# 操作日志

## 入库记录

### 2026-12-16 — Kaur et al. 2019, Cells 8(10):1277
- **DOI**: 10.3390/cells8101277
- **PMC**: PMC6830073
- **操作**: 全文入库精读
  - raw 文件归位：`raw/papers/kaur2019.txt` → `raw/papers/Kaur2019-RUNX1-NASH/fulltext.txt`（cp，原文保留未修改）
  - metadata：`raw/papers/Kaur2019-RUNX1-NASH/metadata.md`（作者名单按给定名单，DOI/期刊/年份以 DOI 注册信息为准）
  - 文献页：`wiki/papers/Kaur2019-RUNX1-NASH.md`（六问 + 逐图拆解 + 批判清单完整）
  - 概念页更新（5 个已有页追加证据条目）：
    - **RUNX1**：+12 条 Kaur2019 证据；新增证据链标注（人关联→体外→小鼠因果）；关系网络和分歧更新
    - **LSEC**：+2 条 Kaur2019 证据；关系网络和分歧更新
    - **NASH**：+4 条 Kaur2019 证据；关系网络更新
    - **免疫细胞浸润**：+3 条 Kaur2019 证据；关系网络更新
    - **ICAM1-VCAM1**：+4 条 Kaur2019 证据；关系网络和分歧更新
  - 概念页新建（3 个）：CCL2, TGF-β, VEGF
  - index.md 更新；概念页间双向 wikilink
- **提取质量**: 正文+图注完整；Section 3.4 第 4 段（Figure 4C/4D 对应正文）因单行超长截断于"flow cytometry for PECAM1 and VCAM1 (F..."处；References 列表为空（XML 未提取）；Supplementary Tables（S1-S6）数值未在文本中呈现。
- **精读工具**: scientific-paper-reader-pro skill，parse_paper_structure.py 结构扫描已完成。
- **与 Tripathi2021 的关系**: 本篇（Kaur2019）是人 NASH 关联 + 体外机制（证据等级：关联 + 体外功能验证），Tripathi2021 是小鼠体内敲低因果（证据等级：体内干预）。在 RUNX1 概念页明确标注证据链递进：人关联（Kaur2019）→ 体外机制（Kaur2019）→ 小鼠体内因果（Tripathi2021）。两篇不一致点（HSC 中 RUNX1 角色）并列保留。

### 2026-12-16 — Tripathi et al. 2021, Int J Mol Sci 22(16):8489
- **DOI**: 10.3390/ijms22168489
- **PMC**: PMC8395158
- **操作**: 全文入库精读
  - raw 文件归位：`raw/papers/runx1.txt` → `raw/papers/Tripathi2021-RUNX1-LSEC-NASH/fulltext.txt`（cp，原文保留未修改）
  - metadata：`raw/papers/Tripathi2021-RUNX1-LSEC-NASH/metadata.md`
  - 文献页：`wiki/papers/Tripathi2021-RUNX1-LSEC-NASH.md`（六问 + 逐图拆解 + 批判清单完整）
  - 概念页（8 个新建）：RUNX1, LSEC, NASH, VEGFR3, ICAM1-VCAM1, 免疫细胞浸润, MCD模型, immunonano-lipocarrier
  - index.md 更新；概念页间双向 wikilink
- **提取质量**: 正文+图注完整；Discussion 尾段截断（"The immunonano-lipocarriers matrix also..."后缺失）；References/Abbreviations/Supplementary 章节为空；Table 1/Table 2 数值未在文本中呈现。
- **精读工具**: scientific-paper-reader-pro skill，parse_paper_structure.py 结构扫描已完成。

## 待确认

### 概念合并候选
- 暂无。两篇文献概念页均无重复候选。VEGF 概念页与 VEGFR3 概念页是不同实体（配体 vs 受体），不合并。

### 数据缺口待补
- **Kaur2019**: Section 3.4 截断段（Figure 4C/4D 正文）需查原文 PDF 补全。
- **Kaur2019**: References 完整列表需查原文 PDF 补全。
- **Kaur2019**: Supplementary Tables S1-S6 数值（队列特征、DEGs 统计值、抗体列表等）需查原文 PDF 补全。
- **Tripathi2021**: Table 1（ALT/albumin/triglyceride/cholesterol 数值）和 Table 2（药学工程参数）需查原文 PDF 补全。
- **Tripathi2021**: Discussion 尾段（"The immunonano-lipocarriers matrix also..."之后）需查原文 PDF 补全。
- **Tripathi2021**: References 完整列表需查原文 PDF 补全。
