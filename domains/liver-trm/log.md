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

## 待确认

### 概念合并候选
- TGF-β 概念页：immune-liver 子库已有 TGF-β 概念页（NASH 语境），本子库新建 TGF-β-liver-trm（Trm 语境）。两者为同一实体不同语境，提议晋升至 _shared/concepts/ 后合并，待用户确认。
- LSEC 概念页：immune-liver 子库已有 LSEC 概念页（RUNX1/NASH 语境），本子库新建 LSEC-trm（Trm 语境）。同一实体，提议晋升合并，待用户确认。

### 数据缺口待补
- R1（Han&Shin 2025）：全文经 WebFetch 获取但未保存独立文本文件，raw 仅 metadata.md
- R4（Bartsch 2020）：同上，全文经 WebFetch 获取但未保存
- R6（Christo 2024）：Annual Reviews Cloudflare 墙，全文未获取，raw 仅 Wayback 摘要页
- R10（Dijkgraaf 2021）：同 R1/R4，WebFetch 获取未保存
