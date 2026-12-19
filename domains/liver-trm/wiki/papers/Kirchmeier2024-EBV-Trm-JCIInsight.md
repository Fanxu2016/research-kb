---
doi: 10.1172/jci.insight.173489
journal: JCI Insight
year: 2024
authors: Kirchmeier D, Deng Y, Rieble L, Böni M, Läderach F, Schuhmachers P, Valencia-Camargo AD, Murer A, Caduff N, Chatterjee B, Chijioke O, Zens K, Münz C
article_type: Original
status: 全文精读
ingested: 2026-12-19
tags: [EBV, NALT-trm, CD69-CD103, BLIMP1, RUNX3, scRNA-seq, humanized-mouse, CXCR6, CD27, viral-immunity]
integrity: 可用
---
# Epstein-Barr virus infection induces tissue-resident memory T cells in mucosal lymphoid tissues

- **引用**: Kirchmeier D, et al. JCI Insight. 2024;9(20):e173489.
- **原文**: [[raw/papers/Kirchmeier2024-EBV-Trm-JCIInsight/fulltext.txt]]
- **一句话结论**: EBV感染在人源化小鼠NALT（鼻相关淋巴组织，扁桃体等效）诱导CD69+CD103+CD8+ TRM，表达canonical标志（BLIMP1/RUNX3/BHLHE40），但低CD27+低增殖→IM-like感染中无法控制NALT局部病毒载量，全身CD8+ TEM控制血液/脾脏。

## 诚信分级：可用
- **外部记录**: PubPeer无评论（2026-12-19检索）；Crossref update-to/updated-by空；CC BY 4.0（OA）；JCI Insight；University of Zürich Münz团队。
- **统计规范**: Methods Statistics节明确——Prism v9.5.1/8.3；2-way Mann-Whitney U（两组）/Kruskal-Wallis+Dunn's（三组）/paired Wilcoxon signed-rank（配对）；mean±SD或geometric mean+95%CI；p<0.05；动物协议ZH159/2017和ZH041/2020（Zürich兽医局）；IRB New York Presbyterian/University of Zürich；scRNA-seq数据ArrayExpress E-MTAB-13853。
- **覆盖限度**: 图片未筛查（pdftotext提取）；humanized mouse模型固有局限（6周上限）；n=3-6 biological replicates/组。

## 六问
### 1. 作者想知道什么
EBV感染是否在黏膜淋巴组织（NALT/扁桃体）诱导TRM，以及这些TRM在IM-like原发性感染中的功能角色。
### 2. 他们做了什么
人源化NSG/NSG-A2小鼠i.n. EBV（B95-8 Luc-EBV）感染；IVIS活体成像追踪病毒扩散；流式（CD69+CD103+CD8+ TRM + i.v. CD45染色区分血管内外）；scRNA-seq（NALT/blood/spleen/LN CD8+ TEM，10X Genomics 3' v3.1）；TCR-Vβ repertoire分析克隆共享；EBV-specific TCR transgenic T细胞adoptive transfer；CD8/CD103 depletion实验；人扁桃体（EBV+ donor）对比验证。
### 3. 为什么这样做
EBV在扁桃体建立初次感染但TRM在EBV中的生成与功能不明；IM的延迟感染可能影响TRM效率。
### 4. 结果显示了什么
- i.n. EBV选择性在NALT诱导CD69+CD103+ TRM（i.p.不诱导），i.v. CD45-确认血管外定位
- scRNA-seq：NALT T细胞upregulate RUNX3/BHLHE40/PRDM1(PD-1)/CD69，downregulate KLF2/S1PR1——bona fide TRM transcriptome
- TCR-Vβ：NALT与spleen共享top expanded clones→same antigens drive TRM+TEM from common precursor
- 人扁桃体验证：CD69+CD103+ TEM占多数，BLIMP1/CCL5/granzyme B高表达
- **关键功能发现**：NALT TRM低CD27（EBV control关键共刺激分子）+低Ki-67（低增殖）→CD8/CD103 depletion不影响NALT病毒载量，但CD8 depletion增加血液/脾脏病毒载量
- TRM in vitro功能正常（IFNγ/TNFα/CD107a/granzyme B），但in vivo无法控制B cell proliferation
### 5. 作者如何解读
IM-like high inflammatory infection中TRM生成但功能受限（低CD27+低增殖）；TEM（CD27+高增殖）控制全身病毒；炎症程度可能negatively regulate TRM efficiency（low-dose感染中TRM更efficient）。
### 6. 下一步应该做什么
- 长期persistent感染中TRM是否regain功能（6周后setpoint phase）
- TRM低CD27的分子机制——是否EBV主动下调或TRM terminal differentiation inherent
- 肝脏HBV/HCV感染中类似现象（TRM效率受炎症程度调控）

## 批判
- **优点**: scRNA-seq+TCR clonotype+depletion+人体验证多层面；i.v. CD45染色严格区分TRM vs循环T；ArrayExpress数据公开
- **局限**: Humanized mouse模型（人免疫重建不完全）；6周时间限制无法评估persistent phase；SEM/SD混用
- **替代解释**: TRM无法控制NALT病毒载量可能因B cell proliferation too robust（非TRM intrinsic defect）

## 概念链接
- [[Trm]] | [[CD69-CD103]] | [[Hobit-Blimp1-Runx3]] | [[CXCR6-CXCL16]] | [[PD-1-Paradox]]

## 与我的课题的连接（Lego-brick）
- **B方向**: TRM功能受炎症程度调控——AILD急性期高炎症可能类似IM，TRM生成但功能受限；缓解期TRM可能regain功能但持续病理活化
- **E方向**: NALT作为黏膜TRM niche类比肝脏sinusoid作为Trm niche——抗原位置决定TRM生成（i.n. vs i.p. → NALT vs spleen TRM）
