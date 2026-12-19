---
doi: 10.1172/jci.insight.138970
journal: JCI Insight
year: 2021
authors: Hasan F, Chiu Y, Shaw RM, Wang J, Yee C
article_type: Original
status: 全文精读
ingested: 2026-12-19
tags: [hypoxia, TGF-β, CD69-CD103, HIF1α, human-TRM, in-vitro-differentiation, IL-15, epigenetic, Notch, i-TRM]
integrity: 可用
---
# Hypoxia acts as an environmental cue for the human tissue-resident memory T cell differentiation program

- **引用**: Hasan F, et al. JCI Insight. 2021;6(10):e138970.
- **原文**: [[raw/papers/Hasan2021-Hypoxia-Trm-JCIInsight/fulltext.txt]]
- **一句话结论**: 低氧（2% O₂）+TGF-β1协同诱导人CD8+ T细胞获得TRM表型（CD69+CD103+，>5倍增加）和转录特征（与endogenous skin/lung TRM signature高度相似）；HIF stabilization（FG-4592）部分重现该效应。

## 诚信分级：可用
- **外部记录**: PubPeer无评论（2026-12-19检索）；Crossref update-to/updated-by空；CC BY 4.0（OA）；JCI Insight；UT MD Anderson Cancer Center Yee团队；专利已申报（PCT WO 2020/081987 A1，利益冲突已声明）。
- **统计规范**: Methods Statistics节明确——GraphPad Prism v8；mean±SEM；paired t test+BKY correction（Fig.1A-C）；ratio paired t test（Fig.1D）；2-way ANOVA（Fig.1F）；repeated measures 1-way ANOVA+Tukey/Dunnett's（Fig.6/8）；p<0.05；IRB UT MD Anderson批准；RNA-seq数据EGA EGAS00001005286；GEO accessions GSE61397/GSE83637（external TRM signatures）。
- **覆盖限度**: 图片未筛查（pdftotext提取）；n=2-8 donors/实验（RNA-seq n=2-3）；i-TRM为in vitro模型，未in vivo验证tissue residency。

## 六问
### 1. 作者想知道什么
除了TGF-β，还有哪些微环境信号诱导人CD8+ TRM分化；低氧是否作为TRM inducible cue。
### 2. 他们做了什么
人PBMC naive CD8+CD45RA+CCR7+ T细胞分选→20%/10%/2% O₂ ±TGF-β1培养6天；qPCR（TRM core signature）+流式（CD69/CD103/CD49a/PD-1/CD101/CXCR6）；RNA-seq（batch1: Illumina NextSeq500+TruSeq / batch2: NovaSeq+NEBNext）+PCA/DESeq2/GSEA/IPA/PANTHER GO；HIF PHD inhibitor FG-4592验证HIF依赖性；表型稳定性assay（2%/20% O₂ ±IL-2/IL-15 ±TGF-β1，48/96h）。
### 3. 为什么这样做
TRM研究以小鼠为主，人TRM分化cue不明；barrier组织相对低氧+炎症区域低氧→假设低氧是TRM环境信号。
### 4. 结果显示了什么
- 2% O₂+TGF-β1：CD69+CD103+细胞>5倍增加，表达CD49a/PD-1/CD101（CXCR6转录up但蛋白未检出）
- 低氧+TGF-β1协同效应（非加性）：低氧主诱导CD69，TGF-β1主诱导CD103
- RNA-seq：i-TRM与endogenous人skin/lung TRM signature高度相似（GSEA NES显著）；downregulate S1PR1/KLF2/SELL
- IPA：glycolysis/gluconeogenesis + Notch signaling + HIF-1α/TGF-β pathway + leukocyte extravasation通路enriched
- HIF stabilization（FG-4592）：剂量依赖性增加CD69+CD103+（主要由CD69↑驱动），部分重现低氧效应但CD49a未重现（PHD off-target collagen biosynthesis）
- 表型稳定性：IL-15+hypoxia+TGF-β1维持CD69/CD103/CD49a最佳；IL-2+20% O₂→CD69丢失
- KDM5B/KDM4C/KDM4B/KDM3A（histone demethylases）upregulated→表观遗传重塑参与
- TGF-β1 upregulate HIF1A + downregulate negative regulators（EGLN1/EGLN3/CITED2）→TGF-β potentiate HIF activity
### 5. 作者如何解读
低氧是人TRM分化的环境信号（首次报告）；HIF-mediated + HIF-independent（KDM等2-oxoglutarate依赖氧酶）机制并存；i-TRM可用于adoptive cellular therapy。
### 6. 下一步应该做什么
- In vivo验证低氧→TRM分化（组织低氧区Trm富集是否HIF依赖）
- 肝脏窦状隙低氧微环境（zone 3 ~5-7% O₂）是否塑造肝Trm异质性
- 低氧+TGF-β1+i-TRM的ACT治疗潜力

## 批判
- **优点**: 多O₂浓度梯度（20%/10%/2%）+HIF PHD inhibitor药理学验证+GSEA多数据集交叉验证；利益冲突透明（专利+consultant）
- **局限**: In vitro模型（无tissue residency验证）；RNA-seq n=2-3（小）；CXCR6 protein未检出（转录-蛋白不一致）
- **替代解释**: 低氧效应可能部分由培养条件非生理性高氧（20%）的artifact驱动（作者讨论10% O₂作为生理对照）

## 概念链接
- [[TGF-β-liver-trm]] | [[CD69-CD103]] | [[IL-15]] | [[HIF2α]] | [[Trm]]

## 与我的课题的连接（Lego-brick）
- **E方向**: **核心证据**——低氧作为TRM分化微环境信号，直接支持肝脏氧梯度（zone 1高氧~9-11% vs zone 3低氧~5-7%）塑造Trm空间异质性的假设；TGF-β+低氧协同→肝脏炎症区低氧+KC/LSEC TGF-β→Trm分化条件
- **B方向**: HIF1α通路连接代谢适应与Trm活化——AILD中肝微环境低氧可能promote病理性Trm扩增
