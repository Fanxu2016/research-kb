---
doi: 10.1126/sciimmunol.add8454
journal: Science Immunology
year: 2024
authors: Tieu R, Zeng Q, Zhao D, Zhang G, Feizi N, Manandhar P, Williams AL, Popp B, Wood-Trageser MA, Demetris AJ, Tso JY, Johnson AJ, Kane LP, Abou-Daya KI, Shlomchik WD, Oberbarnscheidt MH, Lakkis FG
article_type: Original
status: 全文精读
ingested: 2026-12-19
tags: [liver-trm, Trm-maintenance, cognate-antigen, IL-15, IL-15-transpresentation, DC, CD122, CD215, transplant, chronic-rejection]
integrity: 可用
---
# Tissue-resident memory T cell maintenance during antigen persistence requires both cognate antigen and interleukin-15

- **引用**: Tieu R, et al. Sci Immunol. 2024;8(82):eadd8454.
- **原文**: [[raw/papers/Tieu2024-Trm-Maintenance-SciImmunol/fulltext_bioc.xml]]
- **一句话结论**: 抗原持续存在时Trm维持需cognate antigen + IL-15 transpresentation（非冗余）；DC来源IL-15经CD215 transpresentation至CD122；IL-15R blockade阻止慢性排斥。

## 诚信分级：可用
- **外部记录**: PubPeer无评论（2026-12-19检索）；Crossref update-to/updated-by空；PMID 37083450；Science Immunology（AAAS）；匹兹堡Lakkis/Shlomchik团队。88引。
- **统计规范**: 3 biological replicates/组/实验，重复一次共最多6 replicates（Methods明示）；预定义终点+排除标准（7天内移植死亡=技术失败）；ANOVA+Tukey/Dunn校正、two-tailed unpaired t test、log-rank Mantel-Cox；p值逐个报告；效应量大且方向一致。第二位研究者盲法复核。
- **覆盖限度**: 图片未筛查（XML无图版）；原始流式FCS数据未明示仓库存放。详见 stage2-integrity-supplement.md。

## 六问
### 1. 作者想知道什么
抗原持续存在/慢性炎症时Trm维持需要什么信号（vs急性感染模型抗原清除后Trm维持机制）。
### 2. 他们做了什么
小鼠肾移植模型（F1.OVA→B6，OT-I/P14/OT-3 TCR transgenic）；条件性基因敲除（H-2Kb/CD122/CD215 tamoxifen-inducible）；CD11c-DTR骨髓嵌合体DC清除；anti-CD122抗体阻断（long-term 182天生存）；Nur77-GFP TCR信号报告；multiplex IF + IL-15 mRNA ISH。
### 3. 为什么这样做
急性感染模型中Trm维持机制（IL-15/TGF-β）已建立，但慢性抗原持续+炎症（移植/自身免疫）中Trm维持不明。
### 4. 结果显示了什么
- 移植肾内Trm形成（CD44+CD62L-CD69+CD103+/-KLRG1-CD49a+），持续TCR信号（Nur77-GFP enriched in CD103+ graft T cells）
- 无cognate antigen（F1 vs F1.OVA）→OT-I Trm显著减少（day 56），不因egress（Fig.S2A）
- TCR affinity调变：OT-3（低亲和力）Trm 2-3倍少于OT-I（p=0.02, 0.03）
- cross-presentation/cross-decoration缺失→Trm减少（p=0.02, 0.006）；tamoxifen-inducible H-2Kb删除（day 28-56）→maintenance期Trm减少
- CD11c+DC清除（day 28-42）→Trm OT-I减少（p=0.002）+多克隆CD8/CD4 Trm减少（p<0.0001, p=0.01）
- CD122删除（IL-2Rβ，共享IL-2/IL-15）→Trm减少（p=0.0008）；CD215删除（IL-15Rα，transpresentation特异）→Trm减少+多克隆Trm减少
- CX3CR1-Cre CD215删除（DC特异）→Trm减少~50%（(−1.40±0.58)×10^6 cells）
- anti-CD122 long-term（28-182天）→100%生存 vs isotype（graft failure）；serum creatinine正常；anti-CD25（IL-2）无显著效果→IL-15特异
### 5. 作者如何解读
抗原+IL-15（DC经CD215 transpresentation）在Trm维持中non-redundant；anti-CD122可选择性破坏Trm维持阻止慢性排斥；对自身免疫Trm靶向治疗的启示。
### 6. 下一步应该做什么
- AILD中Trm维持是否同样依赖cognate antigen + IL-15 transpresentation？
- DC来源IL-15在AILD肝微环境中的角色（vs KC/LSEC/B细胞来源）？
- anti-CD122在AILD中的可行性（vs移植排斥）？

## 批判
- **优点**: 条件性敲除设计严谨（tamoxifen-inducible maintenance期特异）、TCR affinity梯度（OT-I/OT-3/P14）、DC清除+IL-15R双重证据、long-term生存实验、预定义终点+盲法
- **局限**: n=3-6/组（移植模型限制）；图片未筛查（XML）；原始流式无仓库存放
- **替代解释**: cognate antigen缺失→Trm减少可能因initial generation不足而非maintenance失败（作者讨论但tamoxifen-inducible实验区分了generation vs maintenance）

## 概念链接
- [[IL-15]] | [[bystander-activation]] | [[Trm]] | [[PD-1-Paradox]]

## 与我的课题的连接（Lego-brick）
- **B方向**: **Trm维持机制核心研究**——cognate antigen + IL-15 transpresentation non-redundant，DC来源IL-15，IL-15R blockade阻止慢性排斥→AILD中IL-15靶点的直接机制支撑。跨器官（肾移植）但对肝Trm IL-15依赖性有强类比。
- **E方向**: DC来源IL-15 transpresentation（CD215-CD122轴）是Trm维持的微环境信号——肝中KC/LSEC/B细胞是否同样transpresent IL-15至Trm？
