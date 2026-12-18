---
doi: 10.1073/pnas.2323052121
journal: Proceedings of the National Academy of Sciences
year: 2024
authors: Kalinoski HM, Daoud AR, Rusinkevich V, Jurčová I, Talor MV, Welsh RA, Hughes D, Zemanová K, Stříž I, Hooper JE, Kautzner J, Peichl P, Melenovský V, Won T, Čiháková D
article_type: Original
status: 全文精读
ingested: 2026-12-19
tags: [cardiac-Trm, myocarditis, ICI-myocarditis, PD-1, CD69, CXCR6, myosin, IL-15, pericardial, cross-organ-analogy]
integrity: 可用
note: 题名为心肌炎Trm非肝Trm，建议移出深读清单B/E方向（详见stage2-supplement.md），本页作为跨器官类比保留
---
# Injury-induced myosin-specific tissue-resident memory T cells drive immune checkpoint inhibitor myocarditis

- **引用**: Kalinoski HM, et al. PNAS. 2024;121(42):e2323052121.
- **原文**: [[raw/papers/Kalinoski2024-Cardiac-Trm-Myocarditis-PNAS/fulltext_bioc.xml]]
- **一句话结论**: 心脏损伤后自反应myosin-specific Trm（CD69+PD-1+CXCR6+）募集至心包；IL-15维持；Trm高表达PD-1使αPD-1激活致ICI-myocarditis（"二次打击"模型）。

## 诚信分级：可用
- **外部记录**: PubPeer无评论（2026-12-19检索）；Crossref update-to/updated-by空；PMID 39378095；CC BY-NC-ND；PNAS（高影响力）；Johns Hopkins Čiháková团队+IKEM（捷克）。47引。
- **统计规范**: Methods Statistical Analysis节明确——mean±SD；paired t test/Welch t test/Brown-Forsythe and Welch ANOVA/Kruskal-Wallis/Wilcoxon signed-rank/RM one-way ANOVA（Geisser-Greenhouse）/simple linear regression，按数据类型匹配；组织学评分0-5级两位盲法研究者独立评分；公开数据集GSE142564。
- **覆盖限度**: 图片未筛查（XML无图版）；human pericardial snRNA-seq原始数据无accession；pool设计（n=3-4 each from 4-5 pooled mice）降低个体变异检出力。详见 stage2-integrity-supplement.md。

## 与子方向 B/E 相关性复核

- **研究对象**：**心脏**Trm（cardiac MyHC-specific），非肝脏Trm。
- **与B（AILD Trm信号）相关性**：间接。IL-15维持心包Trm + PD-1+Trm病理活化 + "二次打击"模型可类比肝Trm，但**无任何肝/肝疾病数据**。
- **与E（微环境约束）相关性**：极间接。心包巨噬细胞产IL-15维持Trm可类比肝KC/LSEC-IL-15，但无肝微环境数据。
- **建议**：移出深读清单B/E方向（22→21篇）。本页作为"Trm病理活化跨器官类比"参考条目保留，不占精读名额。

## 六问
### 1. 作者想知道什么
心脏Trm是否存在、心脏损伤后如何变化、是否驱动ICI-myocarditis。
### 2. 他们做了什么
naive A/J小鼠心脏Trm表征（flow/RT-qPCR/scRNA-seq reanalysis GSE142564）；mEAM（modified experimental autoimmune myocarditis）+ I/R injury模型→Trm募集；two-hit ICI-myocarditis模型（mEAM→recovery→αPD-1）；human pericardial fluid（DCM n + iCMP n，PBMC配对）flow + snRNA-seq。
### 3. 为什么这样做
ICI-myocarditis发病机制不明，心脏Trm是否为致病细胞未知。
### 4. 结果显示了什么
- naive心脏有CD69+PD-1+CXCR6+ Trm（CD103 not differentially expressed）；autoreactive MyHC T cells部分为resident
- 心脏Trm转录distinct：Runx3 up, S1pr5 low/nondetectable, FABP3/4/Pmp2 up, IL-2Rβ(CD122) up
- mEAM后8wk：CD4+/CD8+ Trm显著增加，MyHC T cells获CD69+PD-1+表型；aging也增加Trm
- Trm积聚于心外膜/心房（IHC: CD3/PD-1/Runx3/CXCR6+）
- two-hit模型：mEAM+αPD-1 vs αPD-1 alone→心肌炎更严重（atrial 62.5% vs 20%, ventricular 67.3% vs 0%）
- human pericardial fluid：CD69+PD-1+ Trm predominant（PBMC中absent）；pericardial macrophages产IL-15（linear regression IL-15 vs CD3+）
### 5. 作者如何解读
心脏损伤后自反应MyHC Trm募集至心包，高表达PD-1→αPD-1激活致ICI-myocarditis；既往心脏损伤为风险因素。
### 6. 下一步应该做什么
- 肝脏中是否存在类似的心脏"自反应Trm + PD-1 checkpoint"机制？
- AILD中αPD-1/免疫检查点抑制剂是否触发肝Trm病理活化（ICI-hepatitis类比ICI-myocarditis）？

## 概念链接
- [[PD-1-Paradox]] | [[IL-15]] | [[Trm]] | [[bystander-activation]]

## 与我的课题的连接（Lego-brick）
- **跨器官类比（非直接证据）**: Trm病理活化的"二次打击"模型（损伤→Trm募集→checkpoint激活→病理）可移植到肝AILD；IL-15维持Trm + PD-1+Trm活化可类比肝Trm。但无肝数据，仅作类比参考。
