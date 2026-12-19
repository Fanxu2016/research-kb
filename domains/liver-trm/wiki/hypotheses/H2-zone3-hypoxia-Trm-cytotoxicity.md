---
type: hypothesis
domain: liver-trm
status: proposed
created: 2026-12-19
tags: [liver-Trm, zonal-heterogeneity, hypoxia, HIF, zone-3, cytotoxicity, spatial-transcriptomics]
---

# H2：zone 3低氧区富集高细胞毒性Trm，局部靶向有效

## If-Then
- **If** 肝小叶门脉-中央轴氧梯度塑造AILD Trm空间分布与活化状态，
- **then** zone 3（低氧，~5-7% O₂）应较zone 1（常氧，~9-11% O₂）富集CD69+CD103-、高细胞毒性/高耗竭marker的Trm，且体外低氧重编程可诱导Trm表型变化，
- **because** Hasan 2021证明低氧+TGF-β协同诱导**CD69+CD103+** Trm表型（>5倍增加；低氧主诱导CD69，TGF-β1主诱导CD103），Mao 2026框架提示zone 3为衰老/代谢应激热点，而体内人肝Trm以CD69+CD103-为主（Christo 2024/Han 2025）。

> **审计修正（2026-12-19）**：原because误将Hasan 2021诱导的表型写为"CD69+CD103-样"，实际为**CD69+CD103+**（核对原文）。H2预测zone 3富集CD69+CD103-的依据是**体内观察**（Christo 2024/Han 2025：人肝Trm dominantly CD103-），非Hasan体外结果。Hasan体外（低氧+TGF-β→CD69+CD103+）与体内（人肝Trm CD103-为主）存在张力，可能由肝微环境TGF-β浓度/其他retention机制（LFA-1）差异解释。H2核心判断（氧梯度塑造Trm空间分布）不受此修正影响；设计骨架中应同时检测CD103+/-亚群并解析TGF-β浓度依赖性。

## 所答 Gap
- [[G3-AILD-Trm-zonal-hypoxia]]

## 判定规则（分析前冻结）
- **支持**：
  - AILD肝组织空间成像显示CD69+CD103- Trm在zone 3富集。
  - zone 3 Trm效应分子（IFN-γ/TNF-α/perforin）和耗竭marker（PD-1/TIM-3）高于zone 1。
  - 体外2% O₂+TGF-β诱导人肝Trm获类似表型。
- **反驳**：
  - AILD Trm均匀分布或zone 1富集。
  - 低氧培养不增强细胞毒性。
  - LSEC/KC来源IL-15空间分布与Trm不一致。
- **不确定**：
  - 空间分布受炎症灶（汇管区）而非氧梯度主导；需分层分析。

## 设计骨架
- **分组**：人AIH/PBC肝切除/活检样本按zone 1/zone 3分区；体外人肝Trm分normoxia（21% O₂）/moderate hypoxia（5% O₂）/severe hypoxia（1-2% O₂）±TGF-β/IL-15。
- **终点**：
  - 主要：空间转录组/多色成像中Trm marker（CD8/CD69/CD103/CXCR6/PD-1）在zone 1/3的密度与表型。
  - 次要：体外低氧诱导的Trm转录组（HIF1α/HIF2α、CD69、CD103、效应分子、耗竭分子）。
- **样本量依据**：空间转录组每组≥5例；体外每条件n=5 donors。
- **对照与盲法**：病理医师盲法标注zone 1/3；空间分析设阴性对照/同型对照；体外设生物学重复。

## 关联
- **依据文献**：[[Hasan2021-Hypoxia-Trm-JCIInsight]] · [[Mao2026-SpatialNiche-LiverImmune-FrontMed]] · [[Zhong2026-LSEC-IL15-Trm-AH-HepatolCommun]] · [[Wiggins2021-Liver-CD4-Trm-Gut]] · [[Pallett2020-Liver-Trm-Longevity-JEM]]
- **相关概念**：[[Trm]] · [[CD69-CD103]] · [[TGF-β-liver-trm]] · [[IL-15]] · [[LSEC-trm]] · [[HIF2α]]
