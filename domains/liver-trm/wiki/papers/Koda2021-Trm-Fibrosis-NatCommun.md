---
doi: 10.1038/s41467-021-24734-0
journal: Nature Communications
year: 2021
authors: Koda Y, Teratani T, Chu PS, Hagihara Y, Mikami Y, Harada Y, Tsujikawa H, Miyamoto K, Suzuki T, Taniki N, Sujino T, Sakamoto M, Kanai T, Nakamoto N
article_type: Original
status: 全文精读
ingested: 2026-12-19
tags: [NASH, liver-fibrosis, CD8-Trm, IL-15, CD69, CCR5, FasL-Fas, HSC-apoptosis, scRNA-seq, parabiosis, CXCR3, CXCR6]
integrity: 可用
---
# CD8+ tissue-resident memory T cells promote liver fibrosis resolution by inducing apoptosis of hepatic stellate cells

- **引用**: Koda Y, et al. Nat Commun. 2021;12:4474.
- **原文**: [[raw/papers/Koda2021-Trm-Fibrosis-NatCommun/fulltext.txt]]
- **一句话结论**: NASH恢复期肝CD69+CD103-CD8+ Trm（IL-15维持）通过CCR5招募HSC并经FasL-Fas诱导HSC凋亡促进纤维化消退；人NASH肝CD69+CD8+ Trm丰度与纤维化进展正相关。

## 诚信分级：可用
- **外部记录**: PubPeer无评论（2026-12-19检索）；Crossref update-to/updated-by空；CC BY 4.0（OA）；Nature Communications；Keio University Nakamoto/Kanai团队。
- **统计规范**: Methods明确——mean±SEM；one-way ANOVA+Tukey-Kramer post-hoc（多组比较）；two-sided unpaired Student's t test（两组）；Animal Ethics Committee Keio University批准；IRB No. 20120395/20040034（人NASH样本）；GEO GSE176210（scRNA-seq）；DDBJ DRA012190（scTCR-seq）；"All experiments replicated more than twice"。
- **覆盖限度**: 图片未筛查（pdftotext提取）；人样本IHC仅13例NASH（无定量流式）；小鼠NASH模型（HFHC+MCD diet）非AILD。

## 六问
### 1. 作者想知道什么
NASH纤维化消退的细胞和分子机制——CD8+ T细胞（尤其是Trm）是否参与纤维化resolution。
### 2. 他们做了什么
HFHC diet→ND switch NASH resolution小鼠模型（24wk HFHC→switch ND 2/5/8wk）；MCD diet快速纤维化模型验证；anti-CD8α depletion（resolution期）；scRNA-seq（25,851 CD8+ T cells，ND/HFHC/RES）+scTCR-seq（53,659 cells）；parabiosis（Ly5.1/Ly5.2 RES→blood sharing验证tissue residency）；bulk RNA-seq（sorted ND naïve/HFHC Tem/HFHC Trm/RES Trm）；IL-15 neutralization（anti-IL-15）；CXCR3 blockade；adoptive transfer（RES CD8T→MCD小鼠）；vitamin A-CCR5 siRNA liposomes（HSC-specific CCR5 knockdown）；体外Trm-HSC共培养（cytotoxicity assay）；人NASH肝IHC（13例，CD69+CD8+ Trm vs fibrosis stage）。
### 3. 为什么这样做
NASH纤维化可逆但机制不明；CD8+ T在NASH中既有pathogenic又有protective角色（前期highlighted），resolution期角色未知。
### 4. 结果显示了什么
- RES期CD8+ T细胞持续升高（vs ND），其他细胞亚群恢复正常
- anti-CD8α depletion：阻止纤维化resolution+HSC持续；NK/NKT/DC depletion不影响→CD8特异性
- scRNA-seq：CD44+Sell-S1pr1- Trm（cluster 2/3/6/7/8/9）>60% of RES CD8 T；cluster 3（RES-specific）高表达Gzma/Il2rb
- Parabiosis确认tissue residency（partner细胞在blood中罕见）
- Bulk RNA-seq：RES Trm高表达core TRM genes（CXCR6/Ccl4/Ccl5/Gzma/Fasl），低CD103+低Eomes（CD103-CD69+ Trm为主）
- **IL-15 neutralization**：dramatic reduction Trm→fibrosis resolution inhibited（HSC death↓）；IL-15 gene在HFHC+RES持续upregulate
- CXCR3 blockade：eliminate Trm+Tem→partial inhibit resolution
- **Adoptive transfer**：RES CD8T（富集Trm）→MCD小鼠显著reduce纤维化+HSC death；RES Trm优于HFHC Trm（Gzma高表达）
- **CCR5 axis**：Trm分泌CCL3/4/5→HSC表达CCR5→chemotaxis；HSC-specific CCR5 KD（vitamin A siRNA）阻止Trm-HSC proximity+resolution
- **FasL-Fas apoptosis**：RES Trm经FasL（+Perforin/Granzyme）诱导HSC凋亡；anti-FasL Ab部分阻止resolution；HSC在RES期re-express Fas（phase-dependent susceptibility）
- 人NASH：CD69+CD8+ Trm数量随纤维化stage进展增加（portal area聚集）
### 5. 作者如何解读
CD8+ Trm是NASH纤维化resolution的关键效应细胞：IL-15维持→CCR5招募HSC→FasL-Fas+Gzma诱导HSC凋亡；Trm protective function in resolution（vs pathogenic in progression）。
### 6. 下一步应该做什么
- AILD（AIH/PBC）中Trm是否同样介导HSC凋亡→纤维化resolution
- Trm在NASH progression vs resolution的双面角色机制（什么switch从pathogenic→protective）
- 人NASH Trm的抗原特异性（TCR repertoire → gut-derived vs intrinsic antigen）

## 批判
- **优点**: scRNA+scTCR+parabiosis+adoptive transfer+HSC-specific KD+人体验证多层次；CCR5 chemotaxis in vitro+in vivo双重验证；GEO+DDBJ数据公开
- **局限**: 人样本仅IHC（无流式/功能实验）；HFHC模型小鼠male only；CD103-CD69+ Trm为主（与AIH中CD103+扩增不同→组织/疾病差异）
- **替代解释**: IL-15 neutralization影响Trm也可能影响其他IL-15依赖细胞（NK/IEL）；adoptive transfer中非Trm CD8 T成分可能贡献

## 概念链接
- [[IL-15]] | [[CD69-CD103]] | [[CXCR6-CXCL16]] | [[LSEC-trm]] | [[Trm]]

## 与我的课题的连接（Lego-brick）
- **B方向**: **核心B方向证据**——肝CD8+ Trm直接介导肝损伤修复（HSC凋亡），证明Trm在肝病中可具有protective角色；FasL-Fas+CCR5 axis为Trm effector mechanism in liver；CD103-CD69+ Trm亚群与AIH CD103+ Trm形成对比→Trm heterogeneity across liver diseases
- **E方向**: IL-15维持肝Trm——与Zhong2026（LSEC-IL-15-PI3K-AKT）互补：IL-15来源（LSEC vs KC vs hepatocyte）和下游通路（PI3K-AKT vs JAK-STAT）的context-dependent角色；肝脏微环境CCR5 gradient塑造Trm-HSC空间互作
