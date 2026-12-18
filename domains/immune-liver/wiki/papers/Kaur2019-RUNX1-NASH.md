---
doi: 10.3390/cells8101277
journal: Cells
year: 2019
authors: Kaur S, Rawal P, Siddiqui H, Rohilla S, Sharma S, Tripathi DM, Baweja S, Hassan M, Vlaic S, Guthke R, Thomas M, Dayoub R, Bihari C, Sarin SK, Weiss TS
article_type: Primary Research
status: 精读
ingested: 2026-12-16
tags: [RUNX1, NASH, NAFLD, LSEC, HUVEC, 血管生成, CCL2, VCAM1, PECAM1, VEGF, TGF-β, 人肝组织, palmitic-acid]
---

# Increased Expression of RUNX1 in Liver Correlates with NASH Activity Score in Patients with Non-Alcoholic Steatohepatitis (NASH)

- **引用**: Kaur S et al. Cells. 2019;8(10):1277. doi:10.3390/cells8101277
- **原文**: [[domains/immune-liver/raw/papers/Kaur2019-RUNX1-NASH/metadata]]
- **一句话结论**: 在人 NASH 肝组织中，RUNX1 mRNA 和蛋白表达显著升高，与 NASH 活动度评分（NAS）、炎症分级和纤维化评分正相关；体外实验表明脂肪变性肝细胞释放的 VEGF 和 TGF-β 诱导内皮细胞 RUNX1 表达，RUNX1 进而上调黏附分子（VCAM1、PECAM1）和趋化因子 CCL2 并增强血管生成能力。

## 六问

### 1. 作者想知道什么（研究动机）

NASH 作为 NAFLD 的炎症亚型可进展为肝硬化和 HCC，但发病机制不清。已有研究注意到 NASH 中血管生成因子（尤其 VEGF）上调，但调控血管生成与炎症交汇的转录层面机制不明。作者聚焦 **RUNX1**——一个已知调控造血和血管生成的转录因子——想知道：**RUNX1 在人 NASH 肝组织中的表达是否升高？是否与疾病严重程度相关？其上游诱导信号和下游效应分子是什么？RUNX1 是否同时调控内皮细胞的促炎和促血管生成表型？**

这是一个从人组织关联观察到体外机制验证的研究设计，填补了 RUNX1 在 NASH 内皮细胞中角色的空白。

### 2. 他们做了什么（研究方法）

**人肝组织队列**:
- 德国 Regensburg 队列：正常人肝（n=33）、单纯脂肪变性（n=46）、NASH（n=43），用于 qRT-PCR。其中子集（每组 n=7）先做 mRNA 微阵列筛选 DEGs。
- 印度 ILBS 队列：NASH 肝活检（n=16）+ 对照肝组织（n=10），用于 IHC。

**主要检测**:
- 微阵列 → GO 富集（angiogenesis）→ 17 个 DEGs 选出 → TaqMan qRT-PCR 验证（扩大队列）；HPRT 内参。
- IHC：RUNX1 蛋白，评分 1–4 级（核阳性细胞计数）。
- 相关性分析：RUNX1 mRNA 与 NAS、脂肪变性分级、炎症分级、纤维化评分的 Pearson 相关。

**体外模型**:
- Huh7 细胞或小鼠原代肝细胞用 200 µM 棕榈酸（PA）/ BSA 处理 48 h → 收集条件培养基（CM）。
- HUVEC 或小鼠 LSEC 用 CM 孵育 24 h → 检测基因表达。
- CM 中 VEGF / PDGF-BB / TGF-β 蛋白水平（ELISA，pg/mL）。
- HUVEC 直接用 10 ng/mL VEGF 或 TGF-β 处理 24 h → RUNX1 表达。
- VEGF 阻断抗体实验：CM + anti-VEGF → RUNX1 表达。

**RUNX1 功能实验**:
- 敲低：RUNX1 siRNA（50 nmol/mL×10^6 cells），lipofectamine 2000，48 h，>50% 敲低效率。
- 过表达：pRUNX1（pcDNA3.1+/C-(K)-DYK, RUNX1b），2 μg/L×10^6 cells，>4 倍过表达。
- 下游读出：qRT-PCR（VEGFR1, PRKCE, PI3KCA, VCAM1, PECAM1, CCL2 等）；流式（PECAM1, VCAM1 蛋白）；CCL2 ELISA；Matrigel 管腔形成实验（branch points, tube length）。

**统计**: Mann-Whitney U / Student's unpaired t-test（两组）；Kruskal-Wallis（多组人样本）；Pearson 相关；Shapiro-Wilk 正态检验；p<0.05 显著；mean±SD，至少三重复。

### 3. 为什么这样做（领域背景）

- **NASH 缺乏有效靶向治疗**：生活方式干预和非特异性药物效果有限，需新靶点。
- **血管生成-炎症交汇**：NASH 进展伴随肝血管架构改变，促血管生成因子（VEGF 等）上调，但调控这一交汇的转录因子不明。
- **RUNX1 的已知角色**：调控造血和血管生成，缺陷导致血管生成障碍和造血干细胞缺失；在糖尿病视网膜病变血管内皮中上调（Lam et al.）；在 HSC 中调控 TIMP1 和 HSC 激活（ref [14,26]）。但其在 NASH 内皮中的角色未被研究。
- **人组织 → 体外机制的设计逻辑**：先在人队列中确认 RUNX1 与 NASH 严重程度的相关性，再用体外模型（PA-Huh7 CM → HUVEC/LSEC）拆解上游诱导信号（VEGF/TGF-β）和下游效应（黏附分子、CCL2、血管生成），最后用敲低/过表达验证因果方向。
- **HUVEC 作为内皮模型**：人脐静脉内皮细胞是研究内皮功能的经典体外模型；同时用小鼠 LSEC 验证关键结论的可迁移性。
- **PA-Huh7 CM 模型**：用棕榈酸处理肝癌细胞模拟脂肪变性肝细胞，收集 CM 作用于内皮细胞，模拟脂毒性肝脏微环境中肝细胞-内皮细胞的旁分泌信号。

### 4. 结果显示了什么（图表与数据）

> 以下为 Results 节数据事实，不含作者解读。

**3.1 RUNX1 是 NAFLD 中差异表达的血管生成相关转录因子（Table 1, Suppl. Table S5/S6）**
- 微阵列筛选 17 个血管生成 GO-term 相关 DEGs，qRT-PCR 在扩大队列中验证。
- RUNX1 在 NASH 组（SH）显著差异表达（vs 正常 N 和 vs 脂肪变性 S）。
- RUNX1 已知靶基因 CCL2、NOS3（eNOS）、PI3KCA、PRKCE 也差异表达。
- 经典血管生成基因 VEGFA、VEGFR1、VEGFR2 在三组间无显著差异（Suppl. Table S6）。

**3.2 RUNX1 表达与 NAFLD 严重程度正相关（Figure 1, Figure 2）**
- RUNX1 mRNA 与 NAS 正相关（Figure 1A）、与脂肪变性分级正相关（Figure 1B）、与炎症分级正相关（Figure 1C）。
- Figure 1D：RUNX1 mRNA 与纤维化分级的关联（图注列出但正文未详细描述 r 值）。
- IHC（Figure 2A）：RUNX1 核阳性主要在非实质细胞（NPC），实质细胞（肝细胞）几乎阴性；可能包括内皮细胞和肝星状细胞。
- RUNX1 IHC 评分与纤维化评分正相关（r=0.80, p<0.001）（Figure 2B）。
- RUNX1 IHC 评分与 NAS 正相关（r=0.77, p<0.001）（Figure 2C）。
- RUNX1 IHC 评分与炎症分级正相关（r=0.79, p<0.01）（Figure 2D）。
- RUNX1 IHC 评分与 RUNX1 mRNA 正相关（r=0.81, p<0.001）（Figure 2E）。

**3.3 PA 处理的肝细胞释放 VEGF 和 TGF-β 诱导内皮 RUNX1（Figure 3, Suppl. Figure S3）**
- PA 处理 Huh7 细胞：脂滴蓄积（BODIPY，Suppl. Fig. S3A）；CCL2、CXCL8、PPARγ、PRKCE 表达轻度升高（Figure 3A）；但 **RUNX1 本身未受 PA 影响**（Figure 3A）。
- HUVEC 用 PA-Huh7 CM 处理后：RUNX1 及其靶基因 CCL2 显著上调，血管生成基因 CXCR4、VCAM1、VEGFR1、PRKCE 也上调（Figure 3B）。
- HUVEC 直接 PA 处理：RUNX1 轻度升高但远低于 CM 效果，且伴随细胞死亡（Suppl. Fig. S3B）。
- 小鼠 LSEC + PA-原代肝细胞 CM：RUNX1 mRNA 升高 >2 倍（Suppl. Fig. S3C）。
- PA-Huh7 CM 中 VEGF 和 TGF-β 显著高于 BSA 对照；PDGF-BB 几乎检测不到（Figure 3C）。
- VEGF（10 ng/mL）和 TGF-β（10 ng/mL）分别直接处理 HUVEC 24 h，均显著上调 RUNX1 mRNA（Figure 3D）。
- VEGF 阻断抗体使 PA-Huh7 CM 诱导的 RUNX1 表达降低约 60%（Suppl. Fig. S3D）。

**3.4 RUNX1 调控内皮黏附分子和血管生成基因表达（Figure 4, Suppl. Figure S4/S5）**
- RUNX1 siRNA 敲低（>50%）后（HUVEC + PA-Huh7 CM）：VEGFR1、PRKCE、PI3KCA 下调；**VCAM1、PECAM1、CCL2 显著下调**（Figure 4A）。
- pRUNX1 过表达（>4 倍）后：PECAM1、VCAM1、CCL2 mRNA 显著升高；额外加 VEGF 不进一步增强（除 ICAM1 外）（Figure 4B）。
- VEGF + pRUNX1 对 ICAM1 有叠加效应，提示 VEGF 可能同时通过 RUNX1 依赖和非依赖途径调控 ICAM1。
- 流式细胞术（PECAM1 和 VCAM1 蛋白）确认了 mRNA 层面的结果（Figure 4C）。
  > **注**: 正文 Section 3.4 第 4 段在 "flow cytometry for PECAM1 and VCAM1 (F..." 处截断，Figure 4C/4D 对应正文缺失。图注 4C 为"流式定量分析"，4D 为"CCL2 levels (pg/mL) in culture media"。Discussion 提到"CCL2 release from ECs was significantly altered by RUNX1 expression"，交叉可证。
- CCL2 ELISA：pRUNX1 过表达组 CCL2 分泌高于对照（Figure 4D）。

**3.5 RUNX1 增强内皮血管生成能力（Figure 5, Suppl. Figure S6）**
- VEGF 和/或 pRUNX1 转染的 HUVEC：Matrigel 管腔形成增强，branch points 增多（Figure 5A,B），tube length 增加（Figure 5C）。
- PA-Huh7 CM 处理的 HUVEC 管腔形成强于 BSA-Huh7 CM 对照（Suppl. Fig. S6A）。
- PA-Huh7 CM 诱导的管腔形成增强可被 RUNX1 siRNA 显著抑制（Suppl. Fig. S6A-C）。

### 5. 作者如何解读（讨论与推论）

> 以下为 Discussion 中的作者解读，非数据事实。

- **RUNX1 是 NASH 内皮炎症和血管生成的新中介**：作者提出脂肪变性肝细胞（steatotic hepatocytes）释放 VEGF/TGF-β → 诱导内皮 RUNX1 → 上调黏附分子（VCAM1/PECAM1）和 CCL2 → 促进白细胞招募和血管生成 → 加重 NASH 炎症。这是全文核心因果链。
- **VEGF 和 RUNX1 协同**：VEGF 既上游诱导 RUNX1，又可能与 RUNX1 平行作用（ICAM1 的叠加效应），两者共同作为 NASH 中血管生成和促炎诱导者。
- **RUNX1 与 HSC 的关系**：作者承认 RUNX1 在 HSC 中调控 TIMP1 和 HSC 激活（ref [14,26]），但本研究聚焦内皮特异性表达。推测 HSC、Kupffer 细胞中 RUNX1 也可能通过不同机制参与 NASH。
- **RUNX1 与氧化应激**：PA 处理 → ROS → RUNX1 上调，类比高糖通过 ROS-HIF1α 诱导 RUNX1（糖尿病视网膜病变模型，ref [24]）。
- **VEGFR1 作为 RUNX1 下游**：RUNX1 敲低后 VEGFR1 下调，提示 VEGFR1 可能是 RUNX1 介导血管生成的下游效应器，但是否直接转录靶标待验证。
- **CCL2 的新角色**：CCL2 与 NASH 严重程度正相关；RUNX1 调控内皮 CCL2 分泌，提供了 RUNX1/CCL2 介导炎症细胞浸润和血管生成的新机制。
- **经典血管生成基因未差异**：VEGFA/VEGFR1/VEGFR2 在人队列中未显著差异，但 RUNX1 及其靶基因差异显著，提示 RUNX1 通路可能是 NASH 中比 VEGF 本身更上游的调控节点。
- **研究局限**：作者明确指出需要体内 RUNX1 敲低实验来验证其在炎症和纤维化中的精确贡献（"In vivo RUNX1 depletion studies...are highly requisite"）。

### 6. 下一步应该做什么（自我延伸）

> 针对用户自身课题：**内皮 RUNX1 经 LIF 血管分泌信号加重 APAP 肝损伤**。

**6a. 本文献提供的直接线索**
- 本文是 RUNX1-LSEC-NASH 证据链的**人关联+体外机制层**，直接支撑 Tripathi2021 的小鼠体内因果证据的前端。两篇构成证据阶梯：Kaur2019（人关联 + 体外）→ Tripathi2021（小鼠体内因果）。
- 本文的体外模型（PA-Huh7 CM → HUVEC/LSEC）可以直接用于你的课题：用 APAP 处理肝细胞收集 CM → 作用于 LSEC → 检测 RUNX1 上调和 LIF 表达。
- 本文验证了 VEGF 和 TGF-β 作为 RUNX1 上游诱导信号。在你的 APAP 模型中，损伤的肝细胞是否同样释放 VEGF/TGF-β 诱导 LSEC RUNX1？这连接了"肝细胞损伤 → 内皮 RUNX1 上调"的上游环节。
- 本文证明 RUNX1 过表达足以诱导 VCAM1/PECAM1/CCL2（功能获得实验），Tripathi2021 证明敲低减少表型（功能丧失）。两者互补。

**6b. 具体下一步实验建议**
1. **APAP-CM 模型迁移**：用 APAP 处理原代肝细胞/Huh7 → 收集 CM → 作用于 LSEC/HUVEC → 检测 RUNX1 和 LIF mRNA/蛋白。验证"APAP 损伤肝细胞 → 旁分泌 → 内皮 RUNX1 上调"。
2. **RUNX1 → LIF 转录调控验证**：本文未检测 LIF。基于本文的 RUNX1 过表达/敲低系统（pRUNX1 / siRNA in HUVEC），直接加测 LIF 表达，是最快验证你假设的方式。
3. **VEGF/TGF-β 上游验证**：本文证明 VEGF/TGF-β 诱导 RUNX1。APAP 损伤后肝细胞是否释放 VEGF/TGF-β？如果是，VEGF/TGF-β 中和抗体是否能阻断 APAP-CM 诱导的 LSEC RUNX1 上调和 LIF 表达？
4. **血管分泌方向性**：本文止步于内皮细胞自身表型（黏附分子、CCL2 分泌）。你的课题延伸到 LSEC → 肝细胞的旁分泌。可用 transwell（LSEC 下层 / 肝细胞上层）+ RUNX1 过表达/敲低，检测下层培养基中 LIF 浓度和上层肝细胞损伤指标。
5. **CCL2 的平行验证**：本文首次将 RUNX1-CCL2 轴置于 NASH 内皮。APAP 模型中 RUNX1 是否也调控 LSEC CCL2 分泌？CCL2 与 LIF 是独立下游还是协同？

**6c. 文献缺口**
- 本文无体内干预实验（作者自己承认），因果证据需 Tripathi2021 补充。
- 本文未检测 LIF，不构成对你假设的直接支持或反对。
- 人组织 IHC 中 RUNX1 阳性细胞标注为"NPC, presumably ECs and HSCs"，未做内皮特异性标志物共染色（如 CD31/VEGFR3），因此 RUNX1 在人 NASH 肝中的细胞定位不如 Tripathi2021 精确。
- 本文使用 HUVEC 作为主要体外模型而非 LSEC，HUVEC 与 LSEC 表型存在差异（如窗孔结构、吞噬能力），结论外推到 LSEC 需谨慎。

## 逐图拆解

| 图表 | 变量/分组/n/统计 | Take-home |
|---|---|---|
| **Figure 1A** | RUNX1 mRNA vs NAS；正常人(n=33)/脂肪变性(n=46)/NASH(n=43)；Pearson r | RUNX1 mRNA 与 NASH 活动度评分正相关。 |
| **Figure 1B** | RUNX1 mRNA vs 脂肪变性分级；同上队列；Pearson r | RUNX1 mRNA 与脂肪变性严重程度正相关。 |
| **Figure 1C** | RUNX1 mRNA vs 炎症分级；同上队列；Pearson r | RUNX1 mRNA 与炎症分级正相关。 |
| **Figure 1D** | RUNX1 mRNA vs 纤维化分级；同上队列；Pearson r | RUNX1 mRNA 与纤维化分级关联（图注列出，正文未详述 r 值）。 |
| **Figure 2A** | IHC，RUNX1 蛋白，NASH 肝活检(n=16)；评分 1–4 级 | RUNX1 核阳性主要在 NPC，实质细胞几乎阴性；阳性程度随评分递增。 |
| **Figure 2B** | RUNX1 IHC 评分 vs 纤维化评分；n=16；Pearson r=0.80, p<0.001 | RUNX1 蛋白与纤维化评分强正相关。 |
| **Figure 2C** | RUNX1 IHC 评分 vs NAS；n=16；Pearson r=0.77, p<0.001 | RUNX1 蛋白与 NAS 强正相关。 |
| **Figure 2D** | RUNX1 IHC 评分 vs 炎症分级；n=16；Pearson r=0.79, p<0.01 | RUNX1 蛋白与炎症分级强正相关。 |
| **Figure 2E** | RUNX1 IHC 评分 vs RUNX1 mRNA；n=16；Pearson r=0.81, p<0.001 | RUNX1 蛋白与 mRNA 水平一致，互相验证。 |
| **Figure 3A** | Huh7 基因表达；BSA vs PA (200 µM, 48h)；n=4；mean±SD；*p<0.05 | PA 处理肝细胞轻度上调 CCL2/CXCL8/PPARγ/PRKCE，但 RUNX1 不变。 |
| **Figure 3B** | HUVEC 基因表达；BSA-Huh7 CM vs PA-Huh7 CM；n=4；mean±SD；*p<0.05 | PA-Huh7 CM 显著上调 HUVEC 中 RUNX1、CCL2、CXCR4、VCAM1、VEGFR1、PRKCE。 |
| **Figure 3C** | CM 中 VEGF/PDGF-BB/TGF-β 蛋白（ELISA, pg/mL）；BSA vs PA Huh7 CM；n=3 | PA 组 VEGF 和 TGF-β 显著升高；PDGF-BB 几乎检测不到。 |
| **Figure 3D** | HUVEC RUNX1 mRNA；未刺激 vs VEGF(10ng/mL) vs TGF-β(10ng/mL)，24h；n=3；*p<0.05, **p<0.001 | VEGF 和 TGF-β 均直接诱导 HUVEC RUNX1 表达。 |
| **Figure 4A** | HUVEC 基因表达（fold change）；NC siRNA vs RUNX1 siRNA + PA-Huh7 CM；n=3；mean±SD；*p<0.05 | RUNX1 敲低后 VEGFR1/PRKCE/PI3KCA/VCAM1/PECAM1/CCL2 显著下调。 |
| **Figure 4B** | HUVEC 基因表达；pControl vs pRUNX1 ± VEGF(10ng/mL)；n=3；mean±SD | RUNX1 过表达上调 PECAM1/VCAM1/CCL2；VEGF 叠加效应仅见于 ICAM1。 |
| **Figure 4C** | 流式定量 PECAM1 和 VCAM1 蛋白；pControl vs pRUNX1 ± VEGF；n=3 | 蛋白层面确认 RUNX1 上调 PECAM1/VCAM1（正文截断，依据图注和 Discussion 补证）。 |
| **Figure 4D** | CCL2 分泌（ELISA, pg/mL）；pControl vs pRUNX1 ± VEGF；n=4；mean±SD | RUNX1 过表达增加 HUVEC CCL2 分泌。 |
| **Figure 5A** | Matrigel 管腔形成图像；pControl vs pRUNX1 ± VEGF；4× objective | 定性显示 pRUNX1 和/或 VEGF 增强管腔形成。 |
| **Figure 5B** | Branch points/field；pControl vs pRUNX1 ± VEGF；n=3；mean±SD；*p<0.05 | RUNX1 过表达和 VEGF 均增加分支点数。 |
| **Figure 5C** | Tube length/field；pControl vs pRUNX1 ± VEGF；n=3；mean±SD；*p<0.05 | RUNX1 过表达和 VEGF 均增加管腔长度。 |
| **Table 1** | 人肝组织 qRT-PCR 验证的 DEGs（含 RUNX1 及靶基因）；正常人(n≥33)/脂肪变性(n≥46)/NASH(n≥43) | RUNX1 及其靶基因（CCL2/NOS3/PI3KCA/PRKCE）在 NASH 中差异表达；经典血管生成基因（VEGFA/VEGFR1/VEGFR2）无差异。 |

## 批判（scientific-paper-reader-pro 清单）

- **优点**:
  - 人组织队列样本量较大（qRT-PCR 验证 n=33/46/43），远超许多同类研究，增强了关联结论的可信度。
  - 双中心验证（德国 Regensburg + 印度 ILBS），跨种族/跨中心一致性增强外推性。
  - 从人关联 → 体外机制（上游诱导 + 下游效应）→ 功能验证（敲低 + 过表达）的逻辑链完整。
  - 同时使用 gain-of-function（过表达）和 loss-of-function（敲低），双向验证因果方向。
  - 小鼠 LSEC 验证了 HUVEC 结论的跨物种/细胞类型可迁移性。
  - VEGF 阻断抗体实验提供了 VEGF 作为上游诱导信号的直接证据。
  - 统计方法选择合理：人样本用非参数 Kruskal-Wallis（避免正态假设），体外用 t-test。

- **局限与偏倚**:
  - **人 IHC 细胞定位不精确**：RUNX1 阳性标注为"NPC, presumably among others in ECs and HSCs"，未做 CD31/VEGFR3 等内皮标志物共染色。RUNX1 在人 NASH 肝中是否确实定位于内皮，本篇仅是推测，精确细胞定位需 Tripathi2021（小鼠 Vegfr3 共染色）补充。
  - **体外模型 vs 体内**：HUVEC 是脐静脉内皮，非肝窦内皮；Huh7 是肝癌细胞系，非正常肝细胞。PA-Huh7 CM 模型模拟脂毒性但无法完全重现 NASH 肝微环境（多种细胞交互、免疫细胞参与、慢性炎症背景）。
  - **截断缺失**：Section 3.4 正文截断（Figure 4C/4D 对应段落），影响流式和 CCL2 ELISA 的详细数据描述。Supplementary Tables（S1-S6）数值未提取，无法核验队列详细特征和 DEGs 统计值。
  - **相关性 ≠ 因果**：人组织数据是横断面的相关性分析，无法证明 RUNX1 上调是 NASH 的原因还是结果。
  - **RUNX1 → 黏附分子/CCL2 的直接转录调控未验证**：本文未做 ChIP 或启动子报告基因，RUNX1 对 VCAM1/PECAM1/CCL2 的调控可能是间接的（如经 NF-κB）。
  - **RUNX1b 为主要亚型但数据未展示**：正文称"RUNX1b as the predominant isoform (data not shown)"，关键信息缺失。
  - **样本量（体外）**：体外实验 n=3-4，统计效力有限；Matrigel 实验主观性较高（branch points 计数可能受观察者偏差影响）。
  - **无体内干预**：作者自己承认需体内敲低验证。这一点由 Tripathi2021 后续补充。
  - **性别/年龄/合并症信息缺失**：正文未详细描述队列的性别分布、年龄、BMI、糖尿病合并率等，这些是 NASH 的重要混杂因素（Suppl. Table S1/S2 有但未提取）。
  - **PA 对 HUVEC 的直接毒性**：PA 直接处理 HUVEC 导致细胞死亡，只用了 CM 间接模型，可能遗漏 PA 对内皮的直接效应。

- **替代解释**:
  - **RUNX1 上调可能是继发于炎症的代偿反应**：而非驱动因素。人组织中 RUNX1 与 NAS 相关可能反映"炎症越重 → RUNX1 越高"，而非"RUNX1 高 → 炎症重"。体外过表达实验部分缓解这一疑虑，但体内因果仍需 Tripathi2021。
  - **CM 中的其他因子**：PA-Huh7 CM 中除 VEGF/TGF-β 外可能有其他因子（如 IL-6、TNF-α、脂质介质）参与 RUNX1 诱导。VEGF 阻断仅降低 60%，提示还有其他诱导途径。
  - **HUVEC vs LSEC 差异**：HUVEC 大静脉内皮，LSEC 有独特窗孔和高胞吞能力，两者对 RUNX1 通路信号的响应可能不同。小鼠 LSEC 验证了方向一致性，但定量差异未知。

## 概念链接

- [[RUNX1]] — 核心靶分子，人 NASH 肝中上调，与疾病严重程度正相关
- [[NASH]] — 疾病背景，人 NASH 肝组织队列
- [[LSEC]] — 体外用小鼠 LSEC 验证 RUNX1 上调（Suppl. Fig. S3C）；人 IHC 推测定位于内皮
- [[ICAM1-VCAM1]] — RUNX1 下游效应器，过表达/敲低验证 VCAM1/PECAM1
- [[免疫细胞浸润]] — 作者解读：RUNX1 → 黏附分子 + CCL2 → 白细胞招募（假设，未直接验证浸润）
- [[CCL2]] — RUNX1 直接靶基因，人 NASH 中与 NAS 正相关，RUNX1 调控内皮 CCL2 分泌
- [[TGF-β]] — PA 肝细胞释放，直接诱导内皮 RUNX1
- [[VEGF]] — PA 肝细胞释放，直接诱导内皮 RUNX1；阻断抗体降低 60% RUNX1 诱导
- [[Tripathi2021-RUNX1-LSEC-NASH]] — 后续研究，在小鼠 MCD-NASH 模型中体内验证 RUNX1 敲低因果效应

## 与我的课题的连接（Lego-brick）

> 用户课题：内皮 RUNX1 经 LIF 血管分泌信号加重 APAP 肝损伤

**证据链定位**:
- Kaur2019 = **人关联 + 体外机制**（证据等级：关联 + 功能验证，无体内干预）
- Tripathi2021 = **小鼠体内因果**（证据等级：体内干预 + 细胞特异性敲低）
- 证据链方向：人关联（Kaur2019）→ 体外机制（Kaur2019）→ 小鼠体内因果（Tripathi2021）

**可拼接的砖块**:
1. **PA-CM 模型迁移**：Kaur2019 的 PA-Huh7 CM → HUVEC/LSEC 模型可直接迁移为 APAP-Huh7/原代肝细胞 CM → LSEC，验证"损伤肝细胞 → 内皮 RUNX1 上调"。
2. **RUNX1 过表达/敲低系统**：pRUNX1 和 siRNA 工具已验证，可直接用于检测 LIF 是否受 RUNX1 调控。
3. **VEGF/TGF-β 上游通路**：Kaur2019 确认 VEGF/TGF-β 诱导 RUNX1。APAP 损伤后肝细胞释放的因子是否重叠？如 APAP 也释放 VEGF/TGF-β，则上游通路共享。
4. **RUNX1 → CCL2 轴**：本文首次将 RUNX1-CCL2 置于 NASH 内皮。你的 LIF 假设与 CCL2 可能是 RUNX1 的平行或协同下游。

**需要新刻的砖块**:
1. **LIF 检测**：本文和 Tripathi2021 均未检测 LIF。你的独有假设。
2. **APAP 急性 vs PA 慢性脂毒性**：PA 模拟慢性脂毒性，APAP 是急性药物毒性。RUNX1 上调的动力学和上游信号可能不同。
3. **血管分泌方向性**：本文止步于内皮自身表型（黏附分子、CCL2 分泌到培养基），未验证 LSEC → 肝细胞的旁分泌方向性。你的课题需要 transwell 验证。
4. **LIF vs 黏附分子/CCL2 通路的关系**：本文终点是 VCAM1/PECAM1/CCL2 → 免疫浸润；你的终点是 LIF → 肝细胞损伤。两者可能并行。

**冲突点**:
- Kaur2019 人 IHC 推测 RUNX1 定位于"ECs and HSCs"，未做内皮标志物共染色；Tripathi2021 在小鼠中用 Vegfr3 共染色确认 RUNX1 特异定位于 LSEC（HSC 无变化）。两者在人 vs 小鼠、IHC vs IF 共染色精度上不同，但不冲突——Tripathi2021 更精确地验证了 Kaur2019 的推测。
- Kaur2019 报告 RUNX1 在 HSC 中有角色（引用 ref [14,26]）；Tripathi2021 在 MCD 模型中未观察到 HSC RUNX1 变化。这可能因模型差异（Kaur2019 引用的 HSC 研究可能用不同模型/纤维化阶段）。

## 证据锚点

| 结论 | 图表锚点 | DOI |
|---|---|---|
| RUNX1 mRNA 在人 NASH 肝中与 NAS 正相关 | Figure 1A | 10.3390/cells8101277 |
| RUNX1 mRNA 与脂肪变性分级正相关 | Figure 1B | 10.3390/cells8101277 |
| RUNX1 mRNA 与炎症分级正相关 | Figure 1C | 10.3390/cells8101277 |
| RUNX1 蛋白（IHC）主要在 NPC，实质细胞阴性 | Figure 2A | 10.3390/cells8101277 |
| RUNX1 IHC 评分与纤维化正相关（r=0.80, p<0.001） | Figure 2B | 10.3390/cells8101277 |
| RUNX1 IHC 评分与 NAS 正相关（r=0.77, p<0.001） | Figure 2C | 10.3390/cells8101277 |
| RUNX1 IHC 评分与炎症分级正相关（r=0.79, p<0.01） | Figure 2D | 10.3390/cells8101277 |
| RUNX1 IHC 与 mRNA 一致（r=0.81, p<0.001） | Figure 2E | 10.3390/cells8101277 |
| PA 处理肝细胞不改变 RUNX1 但上调 CCL2/CXCL8 等 | Figure 3A | 10.3390/cells8101277 |
| PA-Huh7 CM 上调 HUVEC RUNX1/CCL2/VCAM1/VEGFR1 等 | Figure 3B | 10.3390/cells8101277 |
| PA-Huh7 CM 中 VEGF 和 TGF-β 升高，PDGF-BB 无 | Figure 3C | 10.3390/cells8101277 |
| VEGF 和 TGF-β 直接诱导 HUVEC RUNX1 | Figure 3D | 10.3390/cells8101277 |
| VEGF 阻断抗体降低 CM 诱导的 RUNX1 约 60% | Suppl. Fig. S3D | 10.3390/cells8101277 |
| 小鼠 LSEC + PA-肝细胞 CM 后 RUNX1 >2 倍上调 | Suppl. Fig. S3C | 10.3390/cells8101277 |
| RUNX1 siRNA 敲低后 VCAM1/PECAM1/CCL2 下调 | Figure 4A | 10.3390/cells8101277 |
| pRUNX1 过表达上调 PECAM1/VCAM1/CCL2 | Figure 4B | 10.3390/cells8101277 |
| 流式确认 PECAM1/VCAM1 蛋白变化（正文截断） | Figure 4C | 10.3390/cells8101277 |
| RUNX1 过表达增加 CCL2 分泌 | Figure 4D | 10.3390/cells8101277 |
| RUNX1 + VEGF 增强 Matrigel 管腔形成 | Figure 5A-C | 10.3390/cells8101277 |
| PA-Huh7 CM 诱导的管腔形成可被 RUNX1 siRNA 抑制 | Suppl. Fig. S6 | 10.3390/cells8101277 |
| RUNX1 及靶基因在 NASH 差异表达；VEGFA/VEGFR1/2 无差异 | Table 1, Suppl. Table S6 | 10.3390/cells8101277 |
