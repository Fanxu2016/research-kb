---
type: hypothesis
domain: liver-trm
status: proposed
created: 2026-12-19
tags: [AILD, Trm, IL-15, IL-15Rα, CD122, antigen-specificity, bystander-activation, TCR]
---

# H1：IL-15信号阻断可减少AILD肝Trm负荷并改善肝损伤

## If-Then
- **If** AILD（AIH/PBC）肝Trm的病理性扩增主要由IL-15/transpresentation等微环境信号驱动的旁观者活化所维持（而非自身抗原持续识别），
- **then** 阻断IL-15信号（anti-CD122、anti-IL-15Rα或耗竭IL-15提供细胞）应能显著减少肝Trm负荷并改善肝损伤/纤维化，
- **because** IL-15是Trm维持与旁观活化的核心信号，且在PBC（B细胞-IL-15Rα-CD4 Trm）、AH（LSEC-IL-15-CD8 Trm）、NASH resolution（IL-15维持Trm）中已被证实为Trm扩增的关键上游驱动。

## 所答 Gap
- [[G1-AILD-Trm-antigen-vs-bystander]]

## 判定规则（分析前冻结）
- **支持**：
  - 人AIH/PBC肝Trm TCR repertoire显示寡克隆扩增但无共享已知自身抗原特异性。
  - IL-15阻断在AILD模型中减少Trm并改善损伤。
  - 耗竭LSEC/B细胞/巨噬细胞等IL-15来源细胞可复制该效应。
- **反驳**：
  - AILD Trm TCR可识别明确自身抗原（如CYP2D6、PDC-E2）。
  - 抗原特异性Treg或耐受诱导优先清除Trm。
  - IL-15阻断无效或仅部分有效。
- **不确定**：
  - 混合模式——部分Trm克隆抗原依赖、部分旁观者驱动；需亚群/克隆水平解析。

## 设计骨架
- **分组**：
  - 人：AIH活动期（n≥20）、AIH缓解期（n≥10）、PBC（n≥10）、健康/其他肝病对照（n≥10）。
  - 小鼠：ConA-AIH + anti-CD122/anti-IL-15Rα/isotype；NOD.c3c4或pDIA3抗原特异性AIH模型（若可行）。
- **终点**：
  - 主要：肝Trm比例/绝对数（流式/成像）、TCR clonality/共享抗原特异性、肝损伤评分/ALT/AST/纤维化marker。
  - 次要：血清IL-15水平、IL-15来源细胞谱（LSEC/KC/B细胞/巨噬细胞）。
- **样本量依据**：人单细胞TCR-seq每组≥10例可检测top 10克隆；小鼠每组n=8-10可检测30% Trm减少（α=0.05, power=0.8）。
- **对照与盲法**：流式/成像分析者盲法；同型对照；IL-15阻断设剂量梯度+时间窗；人样本设疾病活动度匹配。

## 关联
- **依据文献**：[[Tieu2024-Trm-Maintenance-SciImmunol]] · [[Pu2025-PBC-Bcell-IL15R-Trm-JHepatol]] · [[Zhong2026-LSEC-IL15-Trm-AH-HepatolCommun]] · [[Koda2021-Trm-Fibrosis-NatCommun]] · [[You2021-AIH-CD69CD103-Trm-Hepatology]] · [[Stary2026-AIH-Trm-Fibrosis-LiverInt]]
- **相关概念**：[[Trm]] · [[IL-15]] · [[bystander-activation]] · [[CD69-CD103]]
