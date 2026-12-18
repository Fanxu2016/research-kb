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
