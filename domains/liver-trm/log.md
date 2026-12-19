# 操作日志

## 入库记录

### 2026-12-18 — find-research-gap-coldstart 阶段1综述批量入库（11篇）
- **来源**: find-research-gap-coldstart 技能阶段1精读的11篇综述
- **操作**: 新建 liver-trm 子库，11篇综述入库
  - raw 文件归位：有全文的9篇（R2/R3/R5/R7/R8/R9/R11）从 demo/gap-trm/fulltext/ 复制至 raw/papers/；R1/R4/R10 无独立全文文件（WebFetch 获取未保存），R6 仅Wayback摘要页——均标注全文状态
  - 文献页：wiki/papers/ 11篇文献页（六问框架精读要点 + 逐图拆解 + 批判清单）
  - 概念页：新建12个概念页（Trm/CD69-CD103/Hobit-Blimp1-Runx3/IL-15/TGF-β/CXCR6-CXCL16/LSEC/HIF2α/BLIMP1/bystander-activation/PD-1-Paradox/prime-and-trap）
  - index.md 更新；概念页间双向 wikilink
- **元数据**: 全部以 DOI 注册信息为准（Crossref 核实）；缺失留空
- **提取质量**: 各篇标注全文来源与字符数

### 2026-12-19 — find-research-gap-coldstart 阶段2补完入库（13篇全文）
- **来源**: 用户提交13篇全文（4篇PDF: R6/D1/D2/D3+mmc2；8篇BioC XML: D5/D6/D9/D11/D12/R17/R18/R19；1篇JATS XML: R14）至 ~/workbuddy-workspace/demo/gap-trm/submitted/
- **操作**: 13篇全部精读入库
  - raw 文件归位：12个新目录（You2021/Stary2026/Pu2025/Tieu2024/Kalinoski2024/Zhong2026/Wiggins2021/Pallett2020/Ai2026/Iijima2024/Xu2025/Yan2026）+ R6补充PDF；源文件按格式归位（PDF/XML/docx）
  - 文献页：12篇新wiki/papers/文献页（六问框架精读要点+诚信分级+批判+概念链接+Lego-brick）；R6页面从"摘要精读"升级为"全文精读"（六问/逐图拆解/批判/证据锚点全部更新）
  - 概念页：12个概念页全部追加证据条目（每条带DOI+诚信分级标注[可用/降权]+原创/综述标记）；关系网络与分歧待核实更新
  - index.md 更新：新增"阶段2补完深读入库"节（13篇列表含诚信分级标注）
- **诚信分级**: 9篇XML文献逐篇跑integrity-check模块（stage2-integrity-supplement.md）；R6/D1/D2/D3采用已有分级（R6=可用, D1/D2/D3=降权）
  - 可用（8篇）: D5/D6/D9/D11/D12/R14/R17/R18/R19 + R6
  - 降权（3篇）: D1/D2/D3
  - D6建议移出B/E深读清单（心脏Trm非肝Trm，22→21篇），页面作为跨器官类比保留
- **元数据**: 全部以DOI注册信息为准（Crossref核实）；缺失留空
- **降权处理**: D1/D2/D3结论在概念页中标[降权]标注，仅作支持性证据；机制链标注"待独立复现"

### 2026-12-19 — find-research-gap-coldstart 阶段2剩余10篇入库（9篇全文+1篇缺口）
- **来源**: 阶段2深读清单剩余10篇（D4/D7/D8/D10/D13/D14/R12/R13/R15/R16），全文在 ~/workbuddy-workspace/demo/gap-trm/fulltext2/
- **操作**: 9篇全文精读入库 + D4全文缺口如实报告
  - raw 文件归位：9个新目录（Barros2023/Kirchmeier2024/Hasan2021/Park2025/Koda2021/Mao2026/Li2026/Tian2025/Lan2025），9篇PDF经pdftotext -layout提取fulltext.txt
  - 文献页：9篇新wiki/papers/文献页（六问框架精读要点+诚信分级+批判+概念链接+Lego-brick）
  - 概念页：12个概念页全部追加证据条目（每条带DOI+诚信分级标注[可用/可用·综述]+原创/综述标记）；关系网络与分歧待核实更新
  - index.md 更新：新增"阶段2剩余深读入库"节（9篇列表含诚信分级标注 + D4缺口声明）
- **诚信分级**: 9篇全部跑integrity-check模块
  - 可用·原创（5篇）: D7(Barros)/D8(Kirchmeier)/D10(Hasan)/D13(Park)/D14(Koda)
  - 可用·综述（4篇）: R12(Mao)/R13(Li)/R15(Tian)/R16(Lan)
  - 全文缺口: D4(Zhou 2024) — Springer paywall，fulltext2/Zhou2024文件为HTML预览页含`<meta name="access" content="No">`+"log in via an institution"标记，仅摘要可用，未精读入库
- **D4处理**: stage2.md原标注"全文已获取 HTML(txt)"有误——实际为Springer paywall预览页。按铁律"缺哪篇如实报告不许摘要冒充"，D4不创建wiki/papers/页，在index.md/stage2-remaining10.md中如实报告为全文缺口
- **D6移出确认**: D6(Kalinoski 2024, 心脏Trm)在阶段2补完批次中已建议移出B/E深读清单（22→21篇），本批次确认——D6页面作为跨器官类比保留在子库中，但不计入21篇核心清单
- **元数据**: 全部以DOI注册信息为准（Crossref核实+PubPeer检索，均无retraction/comment）
- **跨器官标注**: D7(肺+肠+肝)/D8(NALT)标注为跨器官类比证据；R12/R13/R15/R16为综述含跨器官整合

## 待确认

### 概念合并候选（延续阶段1）
- TGF-β 概念页：immune-liver 子库已有 TGF-β 概念页（NASH 语境），本子库 TGF-β-liver-trm（Trm 语境）。同一实体不同语境，提议晋升至 _shared/concepts/ 后合并，待用户确认。
- LSEC 概念页：immune-liver 子库已有 LSEC 概念页（RUNX1/NASH 语境），本子库 LSEC-trm（Trm 语境）。同一实体，提议晋升合并，待用户确认。
- **新候选**: IL-15概念页中"transpresentation细胞来源谱"条目（DC/LSEC/B细胞/巨噬细胞）——是否应在概念页内建立子节按细胞来源分类，还是维持当前时间序列？待用户确认。

### 概念晋升候选（新）
- **LSEC-IL-15-PI3K-AKT轴**（Zhong 2026）: E方向最直接证据——LSEC not only structural niche but amplify IL-15 via PI3K-AKT。当前证据分散在[[LSEC-trm]]和[[IL-15]]概念页中。是否新建独立概念页"LSEC-IL15-PI3K-AKT"？待用户确认。
- **Trm retention机制（LFA-1 vs CD103）**: Christo 2024提出肝Trm使用LFA-1而非CD103介导retention，但D1/D2在AIH中显示CD103+扩增。是否新建概念页"Trm-retention-mechanism"整合该分歧？待用户确认。

### 数据缺口待补
- R1（Han&Shin 2025）：全文经 WebFetch 获取但未保存独立文本文件，raw 仅 metadata.md
- R4（Bartsch 2020）：同上，全文经 WebFetch 获取但未保存
- R6（Christo 2024）：Annual Reviews Cloudflare 墙 → **2026-12-19已补：用户提交PDF，pdftotext提取全文精读**
- R10（Dijkgraaf 2021）：同 R1/R4，WebFetch 获取未保存
- D4（Zhou 2024, DOI:10.1007/s00018-024-05410-6）：Springer paywall，fulltext2/中HTML预览页非全文——~~2026-12-19确认全文缺口~~。
- **2026-12-19更正**: 上述D4 DOI记录有误。实际深读清单D4为Zhou P et al. 2024 Apoptosis DOI:10.1007/s10495-024-01970-5，全文PDF已由用户提交至submitted/D4-Zhou2024.pdf；已跑integrity-check（可用）并精读入库，wiki/papers/Zhou2024-IRG1-Itaconate-Trm-Apoptosis.md已创建。原`10.1007/s00018-024-05410-6`是另一篇Zhou 2024 Cell Mol Life Sci，与深读清单无关。

## 阶段3完成记录（2026-12-19）

- **输入**: 22篇核心深读清单（13篇原创D1-D5,D7-D14 + 9篇综述R6,R12-R19；20篇已入库 + D4本次补齐）+ D6跨器官类比；12个概念页。
- **执行**: 综合矩阵（23篇=22篇核心+D6跨器官类比 × 系统/样本/设计/n/发现/局限/诚信 + 12概念维度映射）；局限频次统计（9类领域级局限）；矛盾清单（6对核心矛盾）；候选gap 5条；伪gap剔除 6条；五项真伪检验；确认gap 3条（G1高/G2高/G3中）；科学问题3条（H1/H2/H3）+设计骨架；Mermaid推理流程图。
- **产出文件**: `~/workbuddy-workspace/demo/gap-trm/stage3.md` 全文报告。
- **research-kb新增**: 
  - wiki/gaps/: G1-AILD-Trm-antigen-vs-bystander.md · G2-liver-Trm-protective-pathogenic-switch.md · G3-AILD-Trm-zonal-hypoxia.md
  - wiki/hypotheses/: H1-IL15-blockade-AILD-Trm.md · H2-zone3-hypoxia-Trm-cytotoxicity.md · H3-microenvironment-balance-Trm-role-switch.md
  - 文献页反向链接更新：Zhou2024-IRG1-Itaconate-Trm-Apoptosis.md
  - index.md 更新：Gap/假设页索引
- **铁律**: 未修改技能源码；D4五步诚信检测含图片渲染目检；降权篇做敏感性说明；无隔离篇；无编造。

## 阶段3审计修正记录（2026-12-19）

### D4降权（可用→降权使用）
- **触发**: 审计追加外部证据与机制审查，超出初始五步筛查覆盖范围。
- **降权理由**:
  - (a) 通讯作者陶凯雄(Tao K)/张鹏(Zhang P)团队2022年 *Int J Biol Sci* 论文有WB条带误用正式更正（erratum DOI:10.7150/ijbs.73868，GAPDH误用+条带放错）；D4核心机制验证依赖WB，WB完整性可信度下调。
  - (b) IRG1/itaconate→JAK3/STAT3/P53通路零件拼装：itaconate实证直接靶点为JAK1（2022 *Cell Metab* 共价修饰）非JAK3；D4无itaconate-JAK3近端靶点验证（点击化学/ITAC/酶活）；STAT3→p53无转录机制证据（ChIP/报告基因缺失），仅报告p-STAT3↓与P53↑相关性。
  - (c) ConA急性模型（数小时）测CD69+CD103+不能确立Trm身份：CD69为急性激活标志，无parabiosis/i.v. CD45 labeling驻留验证。
  - (d) PubPeer未查成（Cloudflare拦截）；WB未像素级比对（仅150dpi渲染目检）。
- **处理**: D4机制链不作gap前提；仅作支持性证据；含/不含D4敏感性说明纳入G2/H3。
- **修改文件**: stage3.md（分级总览/矩阵D4行/版图/矛盾清单/G2证据短板+敏感性/H3 because/铁律节）；Zhou2024文献页（诚信分级可用→降权，原判定留痕）；4概念页（TGF-β-liver-trm/CD69-CD103/Trm/IL-15的D4证据标注[可用·原创]→[降权·原创]）；G2 gap页（D4证据条目+竞争性解释标注降权）；H3假设页（because标注D4降权）；index.md（D4标注[可用]→[降权]）。

### 计数修正
- 综合矩阵实际23行（D1-D14=14 + R6/R12-R19=9）；原stage3.md多处写"22篇"指核心清单（不含D6），但矩阵行数应为23（含D6）。已统一：核心=22篇（13原创+9综述），矩阵=23篇（22核心+D6）。
- 可用·原创篇数：原表列10篇(D4/D5/D7-D14)但写"9篇"——D4降权后可用·原创=9篇(D5/D7-D14)，降权·原创=4篇(D1/D2/D3/D4)，与名单一致。
- 伪gap剔除6条、局限类别9类，与log一致，无需改。

### H2修正（CD103表型写反）
- **问题**: stage3.md H2 because与H2假设页because误将Hasan 2021诱导的表型写为"CD69+CD103-样"，实际Hasan 2021诱导的是**CD69+CD103+**（低氧主诱导CD69，TGF-β1主诱导CD103，协同→CD69+CD103+>5倍）。
- **H2逻辑影响**: H2预测zone 3富集CD69+CD103-的依据是**体内观察**（Christo 2024/Han 2025：人肝Trm dominantly CD103-），非Hasan体外结果。Hasan体外（低氧+TGF-β→CD69+CD103+）与体内（CD103-为主）存在张力，可能由肝微环境TGF-β浓度/LFA-1等retention机制差异解释。H2核心判断（氧梯度塑造Trm空间分布）不受影响；设计骨架应同时检测CD103+/-亚群。
- **修改文件**: stage3.md（H2 If-Then+审计修正说明）；H2假设页（because改正+审计修正说明）。
