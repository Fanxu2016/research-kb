---
doi: 10.1007/s10495-024-01970-5
journal: Apoptosis
year: 2024
authors: Zhou P, Tao K, Zeng L, Zeng X, Wan Y, Xie G, Liu X, Zhang P
article_type: Original
status: 全文精读
ingested: 2026-12-19
tags: [liver-trm, AIH, CD69, CD103, IRG1, itaconate, JAK3, STAT3, P53, apoptosis, IL-15, TGF-β, ConA]
integrity: 降权
---

# IRG1/Itaconate inhibits proliferation and promotes apoptosis of CD69+CD103+CD8+ tissue-resident memory T cells in autoimmune hepatitis by regulating the JAK3/STAT3/P53 signalling pathway

- **引用**: Zhou P, et al. Apoptosis. 2024;29(9-10):1738-1756.
- **原文**: [[raw/papers/Zhou2024-IRG1-Itaconate-Trm-Apoptosis/fulltext.pdf]]
- **一句话结论**: 在ConA诱导的AIH小鼠中，IRG1/衣康酸通过抑制JAK3/STAT3/P53信号通路减少CD69+CD103+CD8+ Trm扩增并促进其凋亡，从而减轻肝损伤；体外TGF-β/IL-15诱导的CD8+ Trm中OI处理可降低p-JAK3/p-STAT3并上调P53、cleaved caspase3/PARP。

## 诚信分级：降权（审计修正 2026-12-19）

> **审计修正留痕**：本页原诚信分级为"可用"（2026-12-19初始五步筛查结论），现下调为"降权"。原"可用"判定不删，保留于下方；降权理由追加于后。

### 原始"可用"判定（2026-12-19 初始五步筛查）
- **外部记录**: Crossref注册正确，DOI 10.1007/s10495-024-01970-5；update-to/updated-by空；无撤稿/更正/关注声明；PMID待查。PubPeer被Cloudflare拦截未能检索（覆盖限度）。期刊Apoptosis为Springer旗下正规期刊（IF ~5.2），非掠夺性。
- **图片筛查**: 对Fig.1-8（H&E、IHC、IF共染、WB、流式凋亡、RNA-seq热图/火山图、生存曲线、定量柱状图）以pdftoppm 150dpi渲染后目检。未发现同一图像/局部在不同条件间重复、翻转、裁剪复用；WB背景未见过曝抹除或条带拼接；IF各组视野组织结构互不相同；流式门控百分比与柱状图方向一致；定量图误差线标注为mean±SD。低分辨率目检不能排除所有修图，但无可见红旗信号。
- **统计筛查**: 体内ConA/OI分组n=6（部分剂量探索n=5）；体外实验标注"three independent experiments"；使用Student's t-test或one-way ANOVA+Tukey's post-hoc；P<0.05显著。小鼠样本量偏小（模型常见），独立单位（细胞/小鼠）交代尚好；未见明显伪重复或检验误用信号。多重比较校正情况未明示（Tukey用于组间比较）。
- **可复核性**: 抗体来源、试剂公司、仪器型号（iBright CL1000）已交代；qPCR引物序列给出。原始数据声明为"available from the corresponding author on reasonable request"——可复核性差，非公开仓库。无代码/流式门控原始文件链接。伦理批号仅写"approved by the Ethics Committee of Huazhong University of Science and Technology, China"，无具体编号。
- **外部一致性**: 2024年新发表，独立团队复现待观察；IRG1/itaconate抗炎作用与本组先前4-OI减轻CCl4肝损伤研究（Li et al. 2021, Front Pharmacol）方向一致；JAK3/STAT3-P53作为增殖/凋亡轴与领域已知一致。
- **覆盖限度**: PubPeer未能成功检索；未用ImageJ对WB条带做像素级比对；RNA-seq原始数据未公开存放信息。
- **原始可用理由**: 无明显学术不端信号；方法基本可复现；核心结论（IRG1/itaconate→Trm凋亡↑、肝损伤↓）在体内外一致。样本量小和数据可得性差作为局限在矩阵中标注，不单独支撑关键前提。

### 降权理由（审计修正 2026-12-19 追加）
初始五步筛查未覆盖以下外部证据与机制审查项，经追加审查后认定D4不宜以"可用"单独支撑关键前提：

- **(a) 通讯作者团队WB诚信瑕疵**：通讯作者陶凯雄（Tao K）、张鹏（Zhang P）团队2022年发表于 *Int J Biol Sci* 的论文经期刊发布正式更正（erratum DOI: 10.7150/ijbs.73868），更正内容涉及GAPDH内参WB条带误用与条带放错位置。该团队为D4通讯作者同一团队，D4核心机制验证依赖WB（p-JAK3/JAK3、p-STAT3/STAT3、P53、cleaved caspase3/PARP、BCL-2、IRG1、GAPDH），WB完整性可信度因此下调。
- **(b) IRG1/itaconate→JAK3/STAT3/P53通路零件拼装**：文献将itaconate-JAK3-STAT3-P53串联为单一通路，但：
  - itaconate实证的直接共价修饰靶点为**JAK1**（2022 *Cell Metab* 报道itaconate共价修饰JAK1残基），非JAK3；
  - D4未提供itaconate与JAK3的近端靶点验证（如点击化学/ITAC探针/酶活体外验证），仅报告OI处理后p-JAK3↓的下游读数；
  - STAT3→p53段无转录调控机制证据（STAT3已知可直接结合p53启动子促转录，但D4仅报告p-STAT3↓与P53↑的相关性，未做ChIP/报告基因验证通路因果）。
  - 该通路为多零件拼装，非经单篇充分验证的完整机制链。
- **(c) ConA急性模型不足以确立Trm身份**：D4采用ConA诱导急性肝炎模型（给药后数小时至数天），以CD69+CD103+CD8+界定Trm。但CD69是T细胞急性激活标志，急性炎症模型中CD69上调可能反映近期激活而非稳定组织驻留程序；无parabiosis/i.v. CD45 labeling驻留验证，CD69+CD103+在急性模型中不能等同于已确立的Trm身份。
- **(d) 覆盖限度如实标注**：PubPeer对D4检索被Cloudflare拦截未查成；D4的WB条带未做像素级比对（ImageJ densitometry pixel-level comparison），仅150dpi渲染目检无可见红旗。

### 降权处理方式
- D4机制链（IRG1/itaconate→JAK3/STAT3/P53→Trm凋亡）**不作gap前提**；
- D4仅作支持性证据（"IRG1/itaconate作为Trm负调控代谢信号的候选通路存在，但靶点与Trm身份确立有待验证"）；
- 含/不含D4降权篇的敏感性说明见 stage3.md G2/H3 节。

## 六问
### 1. 作者想知道什么
IRG1/衣康酸是否通过调控CD69+CD103+CD8+ Trm的增殖/凋亡来减轻AIH肝损伤，其下游信号通路是什么。
### 2. 他们做了什么
- 体内：ConA诱导AIH小鼠，予外源性4-octyl itaconate（OI）或IRG1-/-小鼠；检测肝损伤（H&E/Ishak、ALT/AST/IL-6/TNF-α/IL-10）、生存率、肝内CD8/CD69/CD103/IHC/IF。
- 体外：PBMC→IL-2扩增→IL-15/TGF-β诱导CD8+ Trm→OI处理；CCK-8、凋亡流式、IF（Ki-67/TUNEL/cleaved PARP/p-STAT3）、WB（p-JAK3/JAK3、p-STAT3/STAT3、P53、cleaved caspase3、cleaved PARP、BCL-2、IRG1、GAPDH）。
- 机制验证：IRG1/JAK3/STAT3/P53 shRNA knockdown rescue实验；RNA-seq+KEGG pathway分析。
### 3. 为什么这样做
AIH中CD69+CD103+CD8+ Trm扩增已知与疾病严重度相关（You2021），但Trm病理扩增的负调控分子及可干预靶点不明。IRG1/衣康酸是近年抗炎代谢物，其在Trm中的调控作用未报道。
### 4. 结果显示了什么
- ConA+OI（25/50 mg/kg）剂量依赖性降低肝损伤评分、ALT/AST、IL-6/TNF-α，升高IL-10；提高生存率。
- OI降低肝内CD69+CD103+CD8+ Trm比例及Ki-67+，升高TUNEL+、cleaved PARP+（凋亡↑）。
- 体外OI降低CD69+CD103+ Trm比例、CCK-8增殖、Ki-67；升高凋亡、p-JAK3/p-STAT3↓、P53↑、cleaved caspase3/PARP↑、BCL-2↓。
- shIRG1敲低或JAK3/STAT3 shRNA敲低模拟OI效应（P53↑、凋亡↑）；shP53 rescue可逆转IRG1 knockdown的促凋亡效应。
- RNA-seq差异基因富集于JAK-STAT信号通路。
- IRG1-/-小鼠ConA后肝损伤更重、Trm更多、p53更低；OI在IRG1-/-小鼠中仍有部分保护作用（提示外源OI可弥补内源IRG1缺失）。
### 5. 作者如何解读
IRG1/衣康酸通过抑制JAK3/STAT3激活、上调P53，抑制CD69+CD103+CD8+ Trm增殖并促进其凋亡，从而减轻ConA诱导AIH。
### 6. 下一步应该做什么
- 人AIH肝组织中验证IRG1表达与Trm负荷/凋亡的关系；
- 明确衣康酸是直接作用于Trm还是间接经KC/巨噬细胞；
- 区分保护性vs病理性Trm亚群对IRG1信号的响应差异；
- 在慢性（非急性ConA）AIH模型中验证。

## 批判
- **优点**: 靶点新（IRG1/itaconate）、机制链完整（代谢物→信号通路→转录因子→凋亡）、体内外+基因敲除+rescue多层次、与临床AIH Trm扩增问题直接挂钩。
- **局限**: ①仅使用ConA急性模型，非抗原特异性AIH；②n=5-6小鼠，样本量小；③体外Trm诱导依赖TGF-β/IL-15，但未用经典驻留实验证明（无parabiosis/i.v. CD45 labeling）；④原始数据不公开；⑤伦理批号未给出具体编号；⑥IF定量基于"five random fields"，存在取样偏倚风险；⑦人样本未验证。
- **替代解释**: OI可能通过广泛抑制炎症（非Trm特异）减轻肝损伤；Trm减少可能是炎症减轻后的伴随现象，而非直接凋亡驱动。

## 概念链接
- [[Trm]] — 组织驻留记忆T细胞定义与标志
- [[CD69-CD103]] — CD69+CD103+ Trm核心表型
- [[IL-15]] — Trm维持/扩增关键细胞因子
- [[TGF-β-liver-trm]] — CD103表达诱导
- [[bystander-activation]] — Trm非抗原依赖活化背景
- *候选概念页（待用户确认）*: JAK3-STAT3-IRG1 / AIH-Trm-pathogenesis / itaconate-immunometabolism

## 反向链接（本文献局限催生的gap）
- [[G2-liver-Trm-protective-pathogenic-switch]] — IRG1/itaconate作为Trm负调控代谢信号参与保护/病理角色切换
- [[H3-microenvironment-balance-Trm-role-switch]] — IL-15/TGF-β/IRG1-itaconate平衡假设
