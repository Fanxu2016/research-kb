---
type: concept
aliases: [ICAM1, VCAM1, intercellular adhesion molecule 1, vascular cell adhesion molecule 1, 黏附分子]
created: 2026-12-16
---
# ICAM1-VCAM1

## 定义

ICAM1（Intercellular adhesion molecule 1，CD54）和 VCAM1（Vascular cell adhesion molecule 1，CD106）是内皮细胞表面的免疫球蛋白超家族黏附分子，介导白细胞与内皮细胞的黏附和跨内皮迁移。在炎症状态下上调，是白细胞招募至组织的关键门控分子。

## 证据条目（按时间追加，每条带 DOI 与图表锚点）

### Kaur et al. 2019（体外功能验证）

1. **Kaur et al. 2019** — RUNX1 siRNA 敲低后 HUVEC 中 VCAM1 和 PECAM1 mRNA 显著下调（+ PA-Huh7 CM 条件）。DOI: 10.3390/cells8101277 | 锚点: Figure 4A
2. **Kaur et al. 2019** — pRUNX1 过表达上调 HUVEC 中 PECAM1 和 VCAM1 mRNA；额外 VEGF 不进一步增强（除 ICAM1 有叠加效应）。DOI: 10.3390/cells8101277 | 锚点: Figure 4B
3. **Kaur et al. 2019** — 流式细胞术确认 PECAM1 和 VCAM1 蛋白水平受 RUNX1 调控（正文截断，图注和 Discussion 交叉可证）。DOI: 10.3390/cells8101277 | 锚点: Figure 4C
4. **Kaur et al. 2019** — PA-Huh7 CM 处理 HUVEC 后 VCAM1 mRNA 上调（与 RUNX1 同方向）。DOI: 10.3390/cells8101277 | 锚点: Figure 3B

### Tripathi et al. 2021（体内验证）

5. **Tripathi et al. 2021** — RUNX1 siRNA NLC 处理后，CD31+ LSEC 的 VCAM1 和 ICAM1 MFI 显著低于 vehicle 组（flow cytometry）。DOI: 10.3390/ijms22168489 | 锚点: Fig.5c
6. **Tripathi et al. 2021** — 黏附分子下降伴随肝内 CD45+CD3+ T 细胞和 CD11b+F4/80+ 单核/巨噬细胞比例显著降低。DOI: 10.3390/ijms22168489 | 锚点: Fig.6a-d
7. **Tripathi et al. 2021** — 作者解读：RUNX1 敲低 → 黏附分子下降 → 免疫细胞浸润减少 → 炎症减轻。DOI: 10.3390/ijms22168489 | 锚点: Discussion, Conclusions（作者解读的因果链）

## 关系网络

- **上游**: [[RUNX1]] →（可能经 NF-κB）→ ICAM1/VCAM1/PECAM1 上调
- **上游诱导**: [[VEGF]] 与 RUNX1 对 ICAM1 有叠加效应，提示 VEGF 经 RUNX1 依赖和非依赖双途径（Kaur2019）
- **表达细胞**: [[LSEC]]（CD31+，Tripathi2021 体内）；HUVEC（Kaur2019 体外）
- **下游**: → [[免疫细胞浸润]]（T 细胞、单核/巨噬细胞）
- **证据链**: Kaur2019（体外 RUNX1 敲低/过表达 → VCAM1/PECAM1 mRNA+蛋白变化）→ Tripathi2021（体内 LSEC RUNX1 敲低 → VCAM1/ICAM1 MFI 下降 → 浸润减少）
- **与用户课题**: 用户课题终点是 LIF 介导的肝细胞损伤，本文终点是黏附分子介导的免疫浸润。两者可能是 RUNX1 的平行下游通路。

## 分歧与待核实

- **RUNX1 → ICAM1/VCAM1/PECAM1 是否直接转录调控**: Kaur2019 和 Tripathi2021 均仅显示 RUNX1 敲低/过表达后黏附分子变化，未验证直接调控（ChIP/启动子报告基因）。RUNX1 已知调控 NF-κB，NF-κB 直接调控 ICAM1/VCAM1 启动子，因此可能是间接通路。
- **MFI vs 阳性率**: Tripathi2021 仅报告 MFI，未报告阳性细胞百分比，无法区分表达降低 vs 阳性细胞减少。Kaur2019 报告 mRNA fold change + 流式蛋白，但也未报告阳性率。
- **HUVEC vs LSEC 差异**: Kaur2019 主要用 HUVEC（大静脉内皮），Tripathi2021 用 LSEC（肝窦内皮）。两种细胞类型的黏附分子调控可能存在差异。
