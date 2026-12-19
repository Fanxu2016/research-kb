---
doi: 10.1038/s41467-023-41364-w
journal: Nature Communications
year: 2023
authors: Barros L, Piontkivska D, Figueiredo-Campos P, Fanczal J, Ribeiro SP, Baptista M, Ariotti S, Santos N, Amorim MJ, Silva Pereira C, Veldhoen M, Ferreira C
article_type: Original
status: 全文精读
ingested: 2026-12-19
tags: [lung-trm, Treg, type-1-immunity, type-3-immunity, TGF-β, CD8-Trm, infection-model, cross-organ]
integrity: 可用
---
# CD8+ tissue-resident memory T-cell development depends on infection-matching regulatory T-cell types

- **引用**: Barros L, et al. Nat Commun. 2023;14:5579.
- **原文**: [[raw/papers/Barros2023-Trm-Treg-NatCommun/fulltext.txt]]
- **一句话结论**: CD8+ TRM发育依赖感染类型匹配的Treg亚群（type-1 Treg为核心，type-3 Treg辅助）；type-2 helminth感染不诱导CD8+ TRM；TRM建立后维持原始免疫类型特征。

## 诚信分级：可用
- **外部记录**: PubPeer无评论（2026-12-19检索）；Crossref update-to/updated-by空；CC BY 4.0（OA）；Nature Communications；iMM Lisbon Veldhoen/Ferreira团队。
- **统计规范**: Methods Statistical analysis节明确——Mann-Whitney比较两组，p<0.05；GraphPad Prism 9；N=独立生物学重复，n=总样本数（mice）；mean±SEM；DGAV/Orbea（葡萄牙）伦理批准；source data provided。
- **覆盖限度**: 图片未筛查（pdftotext提取，无图版渲染）；无外部数据集accession（data within paper+supplementary）。

## 六问
### 1. 作者想知道什么
CD8+ TRM是否仅在type-1感染中发育，还是其他感染类型也能诱导TRM，以及TRM发育是否需要感染类型匹配的Treg亚群。
### 2. 他们做了什么
三种肺部感染模型（流感type-1、N. brasiliensis type-2、A. fumigatus type-3）+ Foxp3ΔTbx21（type-1 Treg敲除）和Foxp3ΔRorγt（type-3 Treg敲除）小鼠；CD45.1 CD8+ T细胞adoptive transfer追踪TRM发育；Eimeria vermiformis肠道感染+SFB fecal transplant验证跨器官一致性；Treg共转移rescue实验（±TGFβ1-deficient Treg）；流式（CD69+KLRG1-CD103+ TRM定义）+ TCR-Vβ克隆分析。
### 3. 为什么这样做
前期工作（Ferreira 2020 Nat Immunol）在肠道建立type-1 Treg→TRM轴，但未知该机制是否跨器官、跨感染类型通用。
### 4. 结果显示了什么
- Type-1（流感）：肺部CD8+ TRM robustly established，Foxp3ΔTbx21（type-1 Treg敲除）显著减少TRM
- Type-2（N. brasiliensis）：CD8+ T细胞极少招募至肺部，无de novo TRM生成；CD4+ T rich但CD8 poor
- Type-3（A. fumigatus）：CD8+ TRM established but less robust than type-1；Foxp3ΔRorγt（type-3 Treg敲除）减少TRM；rescue需要type-3 Treg+TGFβ
- Type-1 Treg仍是最重要的（Foxp3ΔRorγt中type-1 Treg完整→steady-state TRM不变）
- TRM建立后维持原始免疫type（type-1→IFNγ，type-3→IL-17+IFNγ mix），不受Treg type影响polarization
### 5. 作者如何解读
CD8+ TRM formation predominantly during type-1 responses；type-1 Treg recruitment is核心；type-3 infections也能诱导但效率低；Treg subsets之间有redundancy；TRM identity maintained after establishment independent of Treg type。
### 6. 下一步应该做什么
- 肝脏中type-1/type-3 Treg对CD8+ TRM发育的贡献（肝脏微环境KC/LSEC来源TGFβ vs DC来源）
- AILD（AIH/PBC）中Treg亚群失衡是否导致病理性TRM扩增

## 批判
- **优点**: 三种感染模型交叉验证、基因敲除+adoptive transfer+rescue多层次、跨器官一致性验证（肺+肠+肝）
- **局限**: SEM而非SD；样本量偏小（N=3-4）；未in vivo label区分循环vs组织T细胞（作者自己承认）
- **替代解释**: type-2感染中CD8 poor recruitment可能非Treg依赖，而是helminth本身抑制CD8（作者引用Actor 1993）

## 概念链接
- [[TGF-β-liver-trm]] | [[Trm]] | [[CD69-CD103]] | [[Hobit-Blimp1-Runx3]]

## 与我的课题的连接（Lego-brick）
- **B方向**: Treg-Trm轴提供AILD中Trm病理扩增的调控视角——AILD中Treg功能缺陷可能解除对Trm扩增的约束
- **E方向**: 不同感染type→不同Treg type→不同TGFβ provision模式，类比肝脏不同微环境（KC vs LSEC vs DC）提供差异化TGFβ信号塑造Trm异质性
