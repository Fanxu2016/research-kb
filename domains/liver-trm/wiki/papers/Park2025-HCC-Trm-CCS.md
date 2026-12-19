---
doi: 10.1186/s12964-025-02070-w
journal: Cell Communication and Signaling
year: 2025
authors: Park MS, Jo H, Kim H, Kim JY, Park WY, Paik YH, Yoon Y, Kang W, Won HH
article_type: Original
status: 全文精读
ingested: 2026-12-19
tags: [HCC, tumor-trm, scRNA-seq, scTCR-seq, CD69-CD103, CXCL13-CXCR3, Treg, recurrence, liver-cancer, TA-TRM]
integrity: 可用
---
# Molecular landscape of tumor-associated tissue-resident memory T cells in tumor microenvironment of hepatocellular carcinoma

- **引用**: Park MS, et al. Cell Commun Signal. 2025;23:80.
- **原文**: [[raw/papers/Park2025-HCC-Trm-CCS/fulltext.txt]]
- **一句话结论**: HCC中鉴定两个TA-TRM亚群（CD69+ vs CD103+），各有独特转录特征和分化轨迹；CD103+ TA-TRM高克隆多样性+CXCL13-CXCR3与Treg互作仅见于复发样本；核心基因risk score与生存相关。

## 诚信分级：可用
- **外部记录**: PubPeer无评论（2026-12-19检索）；Crossref update-to/updated-by空；CC BY-NC-ND 4.0（OA）；Cell Communication and Signaling；Samsung Medical Center Won/Kang团队。
- **统计规范**: Methods Statistical analysis节明确——Kaplan-Meier生存分析；two-sample t-tests（两组）；one-way ANOVA（多组）；p<0.05；IRB SMC 2019-03-007-020（Samsung Medical Center）；scRNA-seq数据受IRB限制不公开，但TCGA+ICGC-LIRI-JP公开数据验证。
- **覆盖限度**: 图片未筛查（pdftotext提取）；SMC n=5（小样本但GSE140228 n=9验证+TCGA n=286+ICGC n=142 bulk验证）；scRNA-seq原始数据因IRB限制未公开。

## 六问
### 1. 作者想知道什么
HCC TME中TRM的异质性、分子特征、与预后的关联，以及TRM interactions与复发的关系。
### 2. 他们做了什么
SMC 5例HBV-HCC患者scRNA-seq+scTCR-seq（肿瘤+癌旁，CD45+ sorted）；GSE140228（n=9）独立验证；Seurat/SCTransform/Harmony整合分析；CellChat cell-cell interaction；Slingshot trajectory；STARTRAC clonal分析；TCGA（n=286）+ICGC-LIRI-JP（n=142）bulk RNA-seq risk score验证；FACS验证CD8+CD69+CD103+比例；空间转录组（2个公开ST数据集）验证CXCL13-CXCR3。
### 3. 为什么这样做
HCC中TRM研究集中在三类（tumor-suppressive/prognostic/phenotypic），但TRM亚群异质性与复发关系不明。
### 4. 结果显示了什么
- 两个TA-TRM cluster：CD69+ TRM（C5，activation/response功能，IL7R/TNFAIP3/LTB高表达，高cytotoxicity）vs CD103+ TRM（C10，proliferation功能，MKI67/HMGB/TUBA1B高表达，高clonal diversity+transition index）
- SMC与GSE140228高度concordant（core marker genes交叉验证）
- TCGA risk score：两组TA-TRM核心基因high-risk→poor OS/RFS；ICGC-LIRI-JP外部验证一致
- CellChat：CD69+ TRM outgoing signals多（TNF/LIGHT/FLT3/CCL→Treg/TEX/DC/macrophage）；CD103+ TRM→CXCL13-CXCR3 with Treg（仅tumor tissue）
- Trajectory：两条独立路径（CD103+→TEX；CD69+→separate path）
- **复发关联**：复发样本unique clonotype比例低（低diversity）+更多exhausted terminal state；CXCL13-CXCR3（CD103+ TRM↔Treg）仅在复发样本激活；CCL20-CCR6（CD69+ TRM↔CD4+ TEM）仅在非复发样本
- ST验证：CD103+ TRM与Treg在tumor boundary adjacency升高
### 5. 作者如何解读
TA-TRM非单一群体——CD69+与CD103+各有独特分子signature/trajectory/clonal特征；CD103+ TA-TRM通过CXCL13-CXCR3与Treg互作promote免疫逃逸→复发；TA-TRM核心基因可作生存预测marker。
### 6. 下一步应该做什么
- CD103+ TA-TRM→Treg互作的因果关系（阻断CXCL13-CXCR3是否减少复发）
- CD69+ vs CD103+ TA-TRM的抗原特异性差异
- AILD（AIH/PBC）中是否存在类似的CD69+ vs CD103+ Trm功能分化

## 批判
- **优点**: 多数据集交叉验证（SMC+GSE140228+TCGA+ICGC-LIRI-JP）；scRNA+scTCR+ST+bulk multi-omics；CellChat定量cell-cell interaction
- **局限**: SMC n=5（小）；HBV-HCC only（非AILD/HCV/酒精性）；蛋白质验证有限（FACS仅4例）；IRB限制scRNA-seq数据未公开
- **替代解释**: CD103+ TA-TRM的CXCL13-CXCR3互作可能是reactive而非causative（复发肿瘤微环境变化的结果而非原因）

## 概念链接
- [[CD69-CD103]] | [[Trm]] | [[PD-1-Paradox]] | [[CXCR6-CXCL16]] | [[TGF-β-liver-trm]]

## 与我的课题的连接（Lego-brick）
- **B方向**: TA-TRM CD69+ vs CD103+功能分化——AILD中可能存在类似亚群分化（CD69+CD103-病理活化 vs CD69+CD103+ protective/resident）；CXCL13-CXCR3 axis可能在AILD Trm-Treg互作中也活跃
- **E方向**: HCC TME中TRM受microenvironment塑造（tumor vs normal differential enrichment）类比AILD中肝微环境对Trm的空间调控
