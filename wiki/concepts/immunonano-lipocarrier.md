---
type: concept
aliases: [immunonano-lipocarrier, NLC, stealth immunonano-lipocarrier, 免疫纳米脂质载体]
created: 2026-12-16
---
# immunonano-lipocarrier

## 定义

Immunonano-lipocarrier（免疫纳米脂质载体）是本研究开发的 LSEC 靶向 siRNA 递送平台。结构为：stearyl chloride（SC）外壳 / soybean phosphatidylcholine（SPC）核心（包裹 siRNA）/ PEG-2000 包覆（stealthing，减少血浆蛋白结合和网状内皮系统摄取）/ coumarin-6 荧光标记 / VEGFR3 抗体表面锚定（LSEC 靶向）。制备采用 cold-High Shear Homogenization（HSH）技术，无共价偶联化学。

## 证据条目（按时间追加，每条带 DOI 与图表锚点）

1. **Tripathi et al. 2021** — 制备参数：粒径 263.9 nm，PDI 0.320，siRNA 包封率 ~93% ± 6.8%。DOI: 10.3390/ijms22168489 | 锚点: Fig.2b, Methods 4.2
2. **Tripathi et al. 2021** — VEGFR3 抗体孵育后 zeta potential 从 −3.39 mV → +2.53 mV（电荷翻转确认抗体附着）。DOI: 10.3390/ijms22168489 | 锚点: Fig.2c,d
3. **Tripathi et al. 2021** — 体外 LSEC 摄取率：有 VEGFR3 抗体 ~80%，无抗体 ~10%。DOI: 10.3390/ijms22168489 | 锚点: Fig.3a
4. **Tripathi et al. 2021** — MTT 测试浓度范围内无明显毒性。DOI: 10.3390/ijms22168489 | 锚点: Fig.3b
5. **Tripathi et al. 2021** — 体内分布：肝脏荧光最高，NLC 与 VEGFR2 共定位定位于肝窦内皮。DOI: 10.3390/ijms22168489 | 锚点: Fig.4a,b
6. **Tripathi et al. 2021** — 给药方案：尾静脉，3 次/周，总 12 µg siRNA/animal。DOI: 10.3390/ijms22168489 | 锚点: Methods 4.2

## 关系网络

- **靶向分子**: [[VEGFR3]] 抗体
- **靶细胞**: [[LSEC]]
- **载荷**: RUNX1 siRNA → 敲低 [[RUNX1]]
- **应用**: [[NASH]] / [[MCD模型]] 中 LSEC 特异性基因沉默
- **与用户课题**: 可移植到 APAP 模型实现 LSEC 特异性 RUNX1 敲低

## 分歧与待核实

- **抗体附着方式**: 非共价吸附（孵育 48 h），体内稳定性如何？抗体在血液循环中是否脱落？未验证。
- **PEG 免疫原性**: PEG-2000 包覆可引起抗 PEG 抗体产生，重复给药可能加速清除（accelerated blood clearance, ABC 现象），未评估。
