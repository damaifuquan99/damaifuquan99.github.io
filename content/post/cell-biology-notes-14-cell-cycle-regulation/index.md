---
title: "细胞生物学学习笔记 14 | 细胞周期调控：Cyclin-CDK、检验点与细胞增殖"
description: "Chapter 13 课程复习笔记 | MPF 与细胞周期研究史、Cyclin/CDK 系统、Rb-E2F 与限制点、复制许可、SAC 与 APC/C、DNA 损伤检验点、生长/存活因子与过度增殖的防止"
slug: "cell-biology-notes-14-cell-cycle-regulation"
date: 2026-12-16 00:00:00+0000
categories:
  - Course Notes
tags:
  - Cell Biology
  - Cell Cycle
  - CDK
  - Checkpoint
  - Cancer
weight: 2
---

# **细胞生物学学习笔记 14 | 细胞周期调控：Cyclin-CDK、检验点与细胞增殖**

---

> **对应课件：** Lecture 13 - Cell cycle regulation-2026（Page 1–73，细胞周期调控）
> **本章核心内容：** MPF 的发现（Masui & Markert 1971；Lohka 1988 纯化鉴定 32 KD + 45 KD 两个亚基）、PCC 实验（Rao & Johnson 1970–74，M 期细胞与 G1/S/G2 细胞融合，仙台病毒介导，间期核出现早熟凝集染色体）、Hartwell 芽殖酵母 CDC 基因与 checkpoint 概念、Nurse 裂殖酵母 cdc2 / cdc25 / wee1、Hunt 发现 cyclin（1982 海胆卵）、2001 诺奖；Cyclin/CDK 系统（cyclin 周期性合成与降解、CDK 需 cyclin 结合 + CAK 磷酸化才能完全激活，还受磷酸化与 CKI 调控）；四类 cyclin（G1 / G1-S / S / M）与 CDK 4,6 / 2 / 2 / 1；生长因子触发两波基因表达（早期反应基因 c-jun、c-fos、myc；延迟反应基因 E2F、cyclin D/E、CDK）；Rb/E2F 与限制点（R point）；S-CDK 与复制许可（licensing）保证每周期只复制一次；M-Cdk 正反馈的突然激活与 M 期事件；纺锤体组装检验点（SAC）与 Mad2、APC-Cdc20、separase；有丝分裂退出（Cdc20-APC 失活与 Cdh1-APC 激活）；四个检验点（G1/S、G2/M、纺锤体组装、DNA 损伤）；SCF 与 APC 的两大蛋白降解系统；细胞生长、增殖与存活的信号（mitogen、growth factor、survival factor）；生长与增殖可协调也可解耦；过度增殖的防止（凋亡、p53、端粒、衰老）。
> **复习目标：** 能说出 MPF、PCC 两种实验各证明了什么；能写出 Cyclin-CDK 系统的基本逻辑与四类 cyclin 的对应 CDK；能解释 CDK 的活化（cyclin 结合、CAK 磷酸化）与抑制（抑制性磷酸化、CKI：p21/p27/p16）；能说明 Rb-E2F 通路和 G1 限制点；能解释 S-CDK 如何通过 licensing 保证 DNA 复制一次；能说明 M-Cdk 正反馈激活的机制与作用；能说清 SAC 的信号（未结合微管的动粒 → Mad2 → 抑制 Cdc20-APC）及后期启动的蛋白水解链；能区分 G1/S、G2/M、M 期（纺锤体组装）、DNA 损伤四个检验点；能总结细胞生长与细胞增殖的协调与解耦；能说出防止过度增殖的多种机制。

## 一、细胞周期研究历程：MPF、PCC、CDC 与 Cyclin（p1–16）

### 1. MPF 的概念（p3）

> 1971 年，Masui and Markert 在非洲爪蟾卵细胞成熟研究中，第一次明确提出了 MPF（maturation promoting factor，成熟促进因子）的概念。图中示 **Germinal vesicle breakdown（生发泡破裂）**——卵母细胞从前期 I 恢复减数分裂成熟的形态标志。

### 2. 早熟染色体凝集（PCC，p4–5）

> Rao 和 Johnson（1970、1972、1974）将 HeLa 细胞同步于不同阶段，然后与 M 期细胞混合，在灭活仙台病毒介导下诱导细胞融合，发现与 M 期细胞融合的间期细胞产生了形态各异的早熟凝集染色体（prematurely condensed chromosome，PCC），这种现象叫做早熟染色体凝集（premature chromosome condensation）。

- 图中为 **M 期 HeLa 细胞与袋鼠（Ptk）G1、S、G2 期细胞融合产生 PCC**：
  - G1 细胞 → **细单线 PCC（single chromatid）**
  - S 细胞 → **粉末状 PCC（pulverized）**
  - G2 细胞 → **双线 PCC（double chromatid）**
- 这些形态差异反映该细胞处于哪个时相（DNA 含量/凝缩状态不同）。
- **结论：** "Experimental Demonstration that cells contain factors that stimulate entry into mitosis."——证明细胞中存在能促进进入有丝分裂的因子。

### 3. 命名与纯化（p6、p16）

- 人们猜测 M 期细胞中存在某种物质促进染色体凝聚和细胞分裂，后来从不同类型的 M 期细胞中分别提取出能够促进细胞分裂的因子，统称为 **MPF**（maturation promoting factor / mitosis promoting factor，成熟促进因子 / 有丝分裂促进因子）。
- 1988 年 M. J. Lohka 纯化爪蟾 MPF，鉴定由 **32 KD 和 45 KD 两种蛋白**组成，二者结合可使多种蛋白质磷酸化（即 CDK1 + cyclin B 的雏形）。

### 4. 酵母细胞周期基因的发现（p7–12）

- 材料：**温度敏感型突变（ts）**在限制温度下阻断特定基因功能，把细胞周期停在某一时相。
- **p10（Hartwell，芽殖酵母）：** 1960s 分离出几十个与细胞分裂有关的基因，即 **CDC（cell division cycle gene）** 基因；如芽殖酵母的 **cdc28** 在 G2/M 转换点发挥重要作用。Hartwell 还通过研究对放射线的感受性，提出了 **checkpoint（细胞周期检验点）** 概念：DNA 受损时细胞周期会停下来。
- **p11（Nurse，裂殖酵母）：** 1970s 发现许多细胞周期调控基因：**cdc2、cdc25** 突变型在限制温度下无法分裂；**wee1** 突变型则提早分裂；而 cdc25 和 wee1 都突变的个体却会正常分裂。进一步发现 **cdc2 和 cdc28 都编码一个 34 KD 的蛋白激酶**，促进细胞周期进行；**wee1 和 cdc25 分别抑制和促进 cdc2 的活性**——这解释了 cdc25 与 wee1 双突变可恢复野生型表型。
- **p12：** Cdc25 表达不足，细胞长得过长而不分裂；Wee1 表达不足，细胞很小就开始分裂。
- **要点：** Wee1 是抑制性激酶（磷酸化 CDK 的 Tyr15），Cdc25 是激活型磷酸酶（去磷酸化 Tyr15），二者相互拮抗决定细胞进入分裂的时机与细胞大小的检验。

### 5. Cyclin 的发现（p13–14）

- 1983 年 **Timothy Hunt** 首次发现海胆卵受精后，在卵裂过程中两种蛋白质的含量随细胞周期变化：在每一轮间期开始合成，**G2/M 时达到高峰，M 结束后突然消失**，下一轮间期又重新合成，故命名为 **周期蛋白（cyclin）**。后来在爪蟾、海胆、果蝇和酵母中均发现类似情况；各类动物来源的 cyclin mRNA 均能诱导蛙卵成熟。
- 同步化的早期胚胎细胞被偶然用于细胞周期调控研究，是得天独厚的研究系统。
- p14 的科普引文：Hunt 于 **1982 年 7 月 23 日**的凝胶上发现"最早就很强的带在卵即将一分为二时突然变弱"，意识到某种蛋白会被特意降解以推动细胞周期前进。

### 6. 2001 年诺贝尔生理学或医学奖（p15）

> Leland Hartwell、Timothy Hunt 和 Paul Nurse 因对细胞周期调控机理的研究获奖。

## 二、Cyclin/CDK 系统（p16–27）

### 1. 分子组成（p17）

- **CDK：cyclin dependent kinase（周期蛋白依赖性激酶）**——催化亚基。
- **Cyclin：在每个细胞周期中经历合成与降解循环的蛋白**——调节亚基。
- 只有 cyclin 与 CDK 结合，CDK 才具有活性。

### 2. 调控的两层逻辑（p18）

> - Cyclin/CDK 推动细胞周期进程；
> - 检验点（checkpoint）控制细胞周期进程顺利进行，阻止非正常分裂；
> - 检验点受损，细胞周期可以继续，但会出错。

### 3. 控制系统应具备的六项特性（p19）

> 1. A timer that turns on each event at a specific time, thus providing a fixed amount of time for the completion of each event;
> 2. A mechanism for initiating events in the correct order;
> 3. A mechanism to ensure that each event is triggered only once per cycle;
> 4. Binary switches (via positive feedback) that trigger events in a complete, irreversible fashion;
> 5. Robustness, backup mechanism;
> 6. Adaptability, so that the system's behavior can be modified to suit specific cell types or environmental conditions.

**中文：** 计时器；正确的顺序触发的机制；每个事件每周期只触发一次的机制；双稳态开关（正反馈）使事件完整、不可逆地触发；鲁棒性与备份机制；适应性（可按细胞类型或环境调整）。

### 4. 触发系统与控制（检验点）系统（p20–21）

- p20 "The triggering system"：周期中 cyclin 浓度起落驱动 CDK 顺序激活（图示 cyclin 曲线与各时相）。
- p21 "The control system (checkpoints)"：在触发系统之上叠加检验点，使非正常状态可以刹车。

### 5. 周期性蛋白水解（p22–24）

> The cell-cycle control system depends on cyclical proteolysis.

- **SCF（Skp1-cullin-F-box protein complex）**：活性在整个细胞周期中基本恒定（p23 图示不断降解 CDK 抑制蛋白等底物）。
- **APC（anaphase-promoting complex，后期促进复合体）**：**APC-Cdc20 复合体在 M 期被特异开启**（p24）。
- 两种 E3 泛素连接酶通过泛素-蛋白酶体途径降解不同底物，是周期顺序性与不可逆性的基础。
- 逻辑链：SCF 在 G1/S 降解 CKI 与 cyclin 等；APC-Cdc20 在中期→后期降解 securin 与 cyclin B；APC-Cdh1 在后期→G1 降解更多底物。

### 6. 四类 cyclin 与对应 CDK（p25）

> - **G1 cyclins** 响应外/内部信号，在 G1 与 CDK 结合，刺激 **G1/S 与 S cyclin** 的表达；
> - **G1/S-cyclins** 在 G1 末与 CDK 结合，**使细胞承诺进入 DNA 复制**；
> - **S-cyclins** 在 S 期与 CDK 结合，**为 DNA 复制起始所必需**；
> - **M-cyclins** 推动有丝分裂事件。

对应关系（p52–53 的表格/图示）：

| Cyclin | CDK |
|---|---|
| Cyclin D | CDK4、CDK6 |
| Cyclin E | CDK2 |
| Cyclin A | CDK2（S 期）、CDK1（G2） |
| Cyclin B | CDK1（M 期） |

### 7. CDK 活性的多重调控（p26–28）

- **完全激活需要两步（p26）：** cyclin 结合 + **CAK（CDK-activating kinase）磷酸化**（磷酸化 CDK 的激活环 T-loop 上的苏氨酸残基）。
- **抑制性磷酸化/去磷酸化的进一步调控（p27）：** 激酶 Wee1 在 ATP 结合位点附近的 Tyr15（和 Thr14）加磷酸抑制活性；磷酸酶 Cdc25 去磷酸化而激活。
- **CKI（CDK inhibitor proteins）：** 结合并抑制 cyclin-CDK，如 **p21、p27、p16**。图中标注：p21、p27 属 CIP/KIP 家族，p16 属 INK4 家族。
- 另有磷酸化/去磷酸化、CKI 抑制等进一步调节（p28 的总结图）。

## 三、进入新的细胞周期：生长因子与 G1 期（p29–34）

### 1. 生长因子触发两波基因表达（p31）

- **早期反应基因（immediate early genes）**：`c-jun`、`c-fos`、`myc` 等——无需新蛋白合成即可快速诱导。
- **延迟反应基因（delayed-response genes）**：E2Fs、Cyclin D/Es、CDKs 等。
- 顺序：信号 → Ras/MAPK → 早期基因（Jun/Fos/Myc）→ 延迟基因（cyclin D、E2F）→ G1/S 推进。

### 2. Rb-E2F 与限制点（p32–33）

- **Rb 蛋白是 E2F 的抑制蛋白**，在哺乳动物 G1 期细胞中起"刹车"作用，设定**限制点（Restriction point，R point）**。
- **p16、p27** 通过抑制 CDK4/6、CDK2 等阻止 Rb 磷酸化（图中标注 P16ink4、P27 作用于 Rb 磷酸化通路）。
- G1 进展与 S 期启动的失控在癌细胞中常常发生，导致不受限制的细胞周期进入和增殖。
- **R 点含义：** 越过 R 点前细胞依赖胞外信号、对限制条件敏感；一旦越过，即使撤去生长因子，细胞也将完成这一轮分裂。

### 3. Cyclin D 受多信号调控（p34）

- Cyclin D 是"信号整合器"：受有丝分裂原、生长因子、Wnt、黏附等多种信号调节，其转录和蛋白稳定性都受控。
- 问题页："Is Cyclin D continuously required?"——指周期蛋白 D 的持续存在是否必要，用于说明 G1 期的信号依赖性与检验。

## 四、S 期与 DNA 只复制一次（p35–36）

- S 期由 **S-CDK** 触发。
- 问题："How does S-CDKs control that DNA replication happens only once per cycle?"——即 **复制许可（licensing）**：
  - 复制起始位点在 G1 被装载起始复合体（前复制复合体 pre-RC，含 MCM 等），需 **APC/C 低活性 + Cdk 低活性** 的状态；
  - 进入 S 期后 S-CDK 磷酸化相关因子，**阻止新起点再装载**，同时激活已许可的起点启动复制；
  - 因此每个复制起点在**一个周期内只能发放一次拷贝**。
- 课后思考问题：**How about those ARS not used?**（酵母自主复制序列 ARS 中未被使用的那些起点如何被抑制？——课件未展开，属于开放问题）。
- 图示源自 MBOC Fig 17-23 的 licensing。

## 五、M 期的进入与退出（p37–46）

### 1. M-CDK 的突然激活（p37–39）

- M 期由 **M-CDK 的积累与突然激活**触发；G2 期 M-CDK 浓度逐渐升高，大量 M-CDK 的**突然激活通过正反馈**实现。
- 参与因素：**Polo kinase**、DNA replication checkpoint；p38 提到 M-CDK 还能抑制磷酸酶 **PP2A**；p39 为反馈调控示意图。
- **正反馈回路（典型）：** M-Cdk 激活 Cdc25（去磷酸化激活更多 M-Cdk），同时磷酸化抑制 Wee1 → 自我放大，形成"全或无"的双稳态开关。
- 一旦激活，M-Cdk **触发 M 期的所有事件**：DNA 凝缩、核膜崩解、纺锤体组装等（p40）。
- M-Cdk 与纺锤体附着检验点机制共同**激活 APC-Cdc20**，促进姐妹染色单体分离。

### 2. 纺锤体组装检验点（SAC，p41–44）

> - **未结合微管的动粒**能发出一个可扩散的信号，抑制 **APC-Cdc20** 的激活；
> - **Mad2 蛋白结合在未整列的动粒上**，并抑制 Cdc20；
> - 具体机制还不是很清楚，可能涉及动粒上的张力及 Mad2 的构象改变；
> - 整列完成后，Mad2 从动粒上消失，Cdc20 激活 APC，APC-Cdc20 诱导 **separase 激活和染色体分离**。

- p41–44 图示：Unattached chromosomes block sister-chromatid separation；Sister chromatid separation is triggered by proteolysis；The spindle-attachment checkpoint（Mad2 在动粒上的定位）。
- **蛋白水解链（补充，课件图）：** APC-Cdc20 泛素化降解 **securin**；securin 降解后 **separase（分离酶）** 释放并切割 **cohesin**，姐妹染色单体分离。

### 3. 有丝分裂的退出（p45–46）

> - Exit from mitosis is triggered by the **inactivation of M-CDKs**；
> - 这主要经 **ubiquitin-dependent proteolysis via Cdc20-APC complex**；
> - M-Cdk 失活导致 Cdc20-APC 复合体失活；
> - M-Cdk 失活导致 **Cdh1-APC** 复合体激活（A delay mechanism，延迟机制）；
> - 之后 APC-Cdh1 在 G1 持续存在，降解更多有丝分裂底物与 cyclin。
> - p46 图示 metaphase 到 G1 的 cyclin 降解与 APC-Cdh1。

## 六、检验点与 DNA 损伤响应（p47–54）

### 1. 四个检验点（p48）

- **G1/S 检验点**：控制细胞由静止状态的 G1 进入 DNA 合成期。相关事件：细胞外环境是否适宜？细胞体积是否足够大？（R point）
- **G2/M 检验点**：决定细胞一分为二的控制点。相关事件：DNA 复制是否完成？DNA 是否损伤？细胞体积是否足够大？
- **中-后期检验点（纺锤体组装检验点）**：任何一个着丝点没有正确连接到纺锤体上，都会抑制 APC 活性，阻止中-后期转换。
- **DNA 损伤检验点**：在整个周期中监视 DNA 损伤（p47 图示 DNA damage checkpoint 与 p53）。

### 2. DNA 损伤与 p53（p47、p69、p71）

- 过量 DNA 损伤经 **p53** 诱导凋亡（p69）：p53 激活 PUMA、BAX/BAK → 线粒体外膜通透化（MOMP）→ 细胞色素 c 释放 → Caspase 9 → Caspase 3 → 凋亡；辅助/冗余途径含 ER 应激、ROS、PIDDosome → Caspase 2 → BID → tBID。
- p53 位于防止癌变的核心（p71）：**过度增殖信号、DNA 损伤、端粒缩短、缺氧**等应激汇聚到稳定而激活的 p53 → 细胞周期停滞、衰老或凋亡。

### 3. Checkpoint 与周期图（p49–51）

- p49–51 为细胞周期检验点总图，把 G1/S、G2/M、中-后期、DNA 损伤四个检验点与信号通路（ATM/ATR → Chk1/Chk2 → p53 等）对应起来。

### 4. Cyclins/CDKs 沿周期（p52–54）

- p52：**Cyclin — D/E/A/B；CDK — 4,6 / 2 / 2 / 1**。
- p53：周期中 cyclin 与 CDK 的波浪式浓度变化图。
- p54：**RB → Phos-RB** 的示意图——Rb 被 Cyclin/CDK 磷酸化后释放 E2F，推动 S 期基因转录。

## 七、当前细胞增殖调控研究热点（p55）

> - The cell cycle machineries: engine molecule, Cyclin-Cdk kinases and CKI
> - Checkpoints—Signal pathway
> - The regulation of DNA replication initiation
> - The cell-cycle control system: The control of proteolysis by SCF and APC during the cell cycle
> - Cell cycle and Disease

## 八、细胞生长、增殖与存活（p56–66）

### 1. 四种信号因子（p57）

> - **Mitogens（有丝分裂原/促细胞分裂剂/分裂素）**：刺激细胞分裂，主要通过触发一波 **G1-S-CDK 活性**，解除原本阻断细胞周期推进的胞内负性控制；
> - **Growth factors（生长因子）**：通过促进蛋白质等大分子合成、抑制其降解来刺激**细胞生长（细胞质量增加）**；
> - **Survival factors（存活因子）**：通过抑制凋亡促进细胞存活；
> - **XXXX factors**：通过抑制增殖、启动分化程序促进细胞分化（课件原文用 XXXX 留空，即 **differentiation factors，分化因子**）。

### 2. 多细胞生物的细胞是"合作"的（p58）

> Unlike free-living cells such as bacteria, which compete for survive, the cells of a multicellular organism are committed to collaboration.

- 图中显示各时相 CDK 与检验点的关系：DNA 损伤阻断 G1-Cdk/G1-S-Cdk、未复制 DNA 阻断 S-Cdk、DNA 损伤阻断 M-Cdk、染色体未附着纺锤体阻断 APC/C；G1/S-cyclin 和 S-cyclin 的合成受 G1-Cdk 和 G1/S-Cdk 的推动；DNA 再复制被防止。

### 3. Mitogen 如何触发细胞分裂（p59）

- **PDGF、EGF、FGF、Erythropoietin（促红细胞生成素）……**
- 信号链：mitogen → mitogen receptor（RTK）→ **Ras → MAPK 级联** → 激活基因调控蛋白 → 细胞核：
  - **immediate early gene expression**（早期反应基因）→ 基因调控蛋白 → **delayed-response gene expression**（延迟基因）→ cyclin D 等；
  - Cyclin D-CDK4/6 磷酸化 Rb → 释放 E2F → **G1/S-cyclin（cyclin E）与 S-cyclin（cyclin A）** 表达；
  - 正反馈：E2F 也激活自身和 cyclin E；cyclin E-CDK2 进一步磷酸化 Rb。
- 图中关键点：**active Rb protein 抑制 E2F**；磷酸化（inactive Rb）后 E2F 释放。正反馈形成双稳态开关，使细胞不可逆地进入 S 期。

### 4. 存活信号（p60）

- **IGF** 等 survival signal → 受体酪氨酸激酶 → **PI(4,5)P₂ → PI(3,4,5)P₃**（由 PI3-kinase 催化，**PTEN** 拮抗）→ 招募 **PDK1** 与 **Akt**（PH domain）→ PDK1 与 mTOR 磷酸化并激活 Akt。
- 激活的 Akt **磷酸化 Bad** → Bad 与 14-3-3 蛋白结合被隔离 → 不再抑制抗凋亡蛋白 Bcl-2/Bcl-xL → **抑制凋亡（inhibition of apoptosis）**。
- 要点：存活因子通过抑制促凋亡蛋白（Bad）来维持存活。

### 5. 生长因子与细胞生长（p61）

- **NGF、EGF、IGF……** → growth factor receptor → PI3-kinase → PI(3,4,5)P₃ → **AKT → mTOR**；氨基酸、葡萄糖等营养也通过 mTOR 感应。
- mTOR 下游：**S6K → S6**、**4E-BP → eIF4E** 促进翻译，基因调控因子促进**核糖体合成**，另有 **AKT 抑制蛋白质降解**。
- 结果：**PROTEIN SYNTHESIS AND CELL GROWTH**（蛋白质合成与细胞生长）。
- 注意区分：mitogen 走 Ras-MAPK/cyclin 通路驱动**分裂**；growth factor 走 PI3K-Akt-mTOR 通路驱动**生长（质量增长）**。

### 6. 生长与增殖的协调与解耦（p62–65）

p63 总结：

> - **Growth and proliferation can be coordinated but also can be uncoupled.**
> - **Muscle and nerve cells can grow without proliferation**（肌细胞、神经细胞可只生长不分裂）；
> - **Eggs can grow to very large size without dividing, but once fertilized, they can divide without growth**（卵细胞可长得极大而不分裂，受精后可不生长而只分裂）；
> - **Many growth factors also regulate cell cycle** by, for example, up-regulating cyclin transcription（许多生长因子也通过上调 cyclin 转录等调控细胞周期）。

- p64：**Myc** 是协调生长与增殖的关键转录因子——Myc 既上调 **cyclin D**、**SCF 亚基**（促进 p27 降解）、**E2F**（推动 G1/S 与 Rb 磷酸化，进入 S 期），又促进**核糖体合成**与**细胞生长**。
- p65：三种协调模式示意——(A) 酵母：一个胞外因子同时驱动生长与分裂；(B) 神经元/卵母细胞：生长因子与 mitogen 分开；(C) 一般情况：胞外因子同时分支调控生长和分裂。
- 问题页 p66："How to prevent excessive proliferation?"（如何防止过度增殖？）

## 九、防止过度增殖（p67–71）

### 1. 没有存活信号时 → 细胞死亡（p67）

- 细胞需要**多个存活信号（A、B、C）**同时存在才存活；缺乏存活信号则启动凋亡。

### 2. 过度 mitogen 信号 → 细胞死亡（p68）

- **过度 Myc 产生** → 激活 **Arf** → **Mdm2 失活** → p53 稳定并激活 → 细胞周期停滞或凋亡。
- Ras 的过度激活同样可通过该检查机制引起细胞死亡。
- **意义：** 正常细胞用"癌基因诱导的检查"防止异常增殖；癌细胞往往同时失活 p53 等检验点。

### 3. 过度 DNA 损伤 → p53 → 凋亡（p69）

- 见上文第六节第 2 条：p53 → PUMA → BAX/BAK → MOMP → 细胞色素 c → Caspase 9 → Caspase 3 → 凋亡；Caspase 2/BID 途径为辅助。

### 4. 端粒是细胞增殖的"内置极限"（p70）

> Telomere is the built-in-limit for cell proliferation.

- 正常体细胞每次分裂端粒缩短（见笔记 12）→ 达到极限后触发 **RB 与 p53 失活/激活路径**：
  - **Senescence（衰老）**：细胞退出周期、停止分裂；
  - **Crisis（危机）**：端粒过短导致基因组不稳定与死亡；
  - 少数细胞若 **spontaneous telomere stabilization 并表达 TERT**，可跨过危机获得 **immortality（永生化）**。

### 5. p53 是防止癌变细胞增殖的核心（p71）

- 过度增殖信号、DNA 损伤、端粒缩短、缺氧 → 稳定激活的 **p53** → **细胞周期停滞 / 衰老 / 凋亡**。
- p53 是"基因组卫士"：其失活使异常增殖细胞逃脱检查，是多数肿瘤的关键事件之一（详见笔记 15 癌症部分）。

## 十、主要内容问题（p72）与本章要点（p73）

> **Major questions**
> - What controls cell and organ growth?
> - The coordination of proliferation and growth.
> - The coordination of proliferation and differentiation.
> - The coordination of proliferation among a group of cells in a piece of tissue.

> **Key points of this lecture**
> - Biochemical events along the cell cycle and their regulation
> - Control of cell proliferation, cell growth and cell survival

## 复习自测提示

1. 问：MPF 是什么？谁提出？答：成熟促进因子（maturation/mitosis promoting factor）；1971 年 Masui 和 Markert 在爪蟾卵成熟研究中提出；1988 年 Lohka 纯化，含 32 KD 和 45 KD 两种蛋白。
2. 问：PCC 实验的结论？答：与 M 期细胞融合的间期细胞出现早熟凝集染色体，说明 M 期细胞含有促使间期核进入有丝分裂的因子；G1、S、G2 分别形成细单线、粉末状、双线 PCC。
3. 问：Hartwell、Nurse、Hunt 各自的贡献？答：Hartwell 用芽殖酵母 ts 突变体分离 CDC 基因并提 checkpoint 概念；Nurse 用裂殖酵母发现 cdc2/cdc25/wee1 并阐明 cdc2 编码 34 KD 蛋白激酶及 wee1/cdc25 的拮抗；Hunt 发现 cyclin。
4. 问：Cyclin/CDK 系统的基本逻辑？答：cyclin 作为调节亚基周期合成与降解，与 CDK 结合；CDK 为催化亚基，cyclin 结合 + CAK 磷酸化后完全激活；CKI 与抑制性磷酸化可使其失活。
5. 问：四类 cyclin 与对应 CDK？答：D–CDK4/6，E–CDK2（G1/S），A–CDK2/CDK1（S/G2），B–CDK1（M）。
6. 问：CDK 活性的多重调控方式？答：cyclin 结合、CAK 磷酸化（激活）、Wee1 抑制性磷酸化（Thr14/Tyr15）、Cdc25 去磷酸化（激活）、CKI（p16、p21、p27）抑制、蛋白降解。
7. 问：Rb-E2F 通路如何控制 G1/S？答：G1 期非磷酸化 Rb 结合并抑制 E2F；cyclin D-CDK4/6 与 cyclin E-CDK2 磷酸化 Rb 后释放 E2F，激活 S 期基因转录；p16/p21/p27 抑制该过程。
8. 问：限制点（R 点）的含义？答：G1 晚期细胞越过 R 点前依赖胞外生长因子，一旦越过则不再依赖外源信号而完成本轮周期；Rb 是 R 点的分子刹车。
9. 问：生长因子引起的两波基因表达？答：早期反应基因 c-jun、c-fos、myc；延迟反应基因 E2F、cyclin D/E、CDKs。
10. 问：S-CDK 如何保证 DNA 每周期只复制一次？答：复制许可（licensing）机制——G1 期在起点装载 pre-RC（MCM），S 期 S-CDK 激活已许可起点并同时阻止再许可（再装载），故每个起点每周期只发放一次。
11. 问：M-Cdk 如何突然激活？答：G2 期 M-cyclin 积累，通过 Cdc25 激活与 Wee1 抑制的正反馈形成双稳态开关；Polo kinase、PP2A 等参与。
12. 问：M-Cdk 激活后触发哪些事件？答：染色质凝缩、核膜崩解、纺锤体组装、细胞器膜泡化等 M 期事件；并与 SAC 协同激活 APC-Cdc20。
13. 问：SAC 的机制与意义？答：未结合微管的动粒产生可扩散抑制信号，Mad2 结合动粒并抑制 Cdc20，从而抑制 APC；全部动粒整列后 Mad2 消失，Cdc20 激活 APC-Cdc20 → separase 激活 → 姐妹染色单体分离。
14. 问：有丝分裂退出如何发生？答：APC-Cdc20 泛素化降解 cyclin B（M-Cdk 失活）；随后 APC-Cdh1 激活，降解剩余底物，细胞回到 G1。
15. 问：SCF 与 APC 的区别？答：都是 E3 泛素连接酶；SCF 活性在整个周期相对恒定，底物随磷酸化状态变化；APC 活性在 M 期被开启（Cdc20）并在 G1 由 Cdh1 维持；APC 还降解 securin 与 cyclin B。
16. 问：四个检验点及各自检查什么？答：G1/S（外环境与体积、R 点）；G2/M（DNA 复制完成、DNA 损伤、体积）；中-后期/纺锤体组装（所有着丝点正确连接纺锤体）；DNA 损伤（全周期监视 DNA 损伤）。
17. 问：p53 在检验点中的作用？答：DNA 损伤等应激使 p53 稳定并激活，诱导细胞周期停滞、衰老或凋亡；通过 p21 抑制 CDK、通过 PUMA/BAX 等诱导凋亡。
18. 问：mitogen、growth factor、survival factor 分别指什么？答：mitogen 促分裂（主要经 G1-S CDK 解除负调控）；growth factor 促生长（促蛋白合成、促质量增加，PI3K-Akt-mTOR）；survival factor 抑制凋亡促存活。
19. 问：生长与增殖可以解耦吗？举例。答：可以。肌细胞、神经细胞只生长不分裂；卵细胞长得很大而不分裂，受精后只分裂不生长。
20. 问：Myc 如何协调生长与增殖？答：上调 cyclin D、SCF 亚基（促 p27 降解）、E2F 推动 S 期，同时促进核糖体合成和细胞生长。
21. 问：防止过度增殖的机制有哪些？答：缺乏存活信号→凋亡；过度 Myc/Ras→Arf-Mdm2-p53 检查→停滞/凋亡；DNA 损伤→p53→凋亡；端粒缩短→衰老或危机；p53 失活是癌细胞失控的关键。
22. 问：端粒与永生化？答：端粒随分裂缩短，达到极限触发衰老（senescence）或危机（crisis）；极少数细胞重新表达 TERT 稳定端粒而永生化。
23. 问：细胞周期主线上的蛋白酶体降解事件？答：SCF 降解 CKI 等（G1/S）；APC-Cdc20 降解 securin/cyclin B（后期）；APC-Cdh1 在 G1 继续降解底物。

## 参考文献与延伸阅读

- Alberts B, et al. *Molecular Biology of the Cell*, 7th ed. — Chapter 17 细胞周期（Cyclin-CDK、Rb-E2F、APC/C、SAC、检验点）。
- Lodish H, et al. *Molecular Cell Biology*, 9th ed.
- 丁明孝等.《细胞生物学》第 5 版. 高等教育出版社.
- 课件引用的文献（按课件页面所列）：
  - Masui Y, Markert CL. Cytoplasmic control of nuclear behavior during meiotic maturation of frog oocytes. *J Exp Zool*. 1971.
  - Rao PN, Johnson RT. Mammalian cell fusion: studies on the regulation of DNA synthesis and mitosis. *Nature*. 1970.
  - Lohka MJ, et al. Purification of maturation-promoting factor. *PNAS*. 1988.
  - Hunt T. Discovery of cyclin (1982).
  - Hartwell LH, et al. Genetic control of the cell division cycle in yeast. *Science*. 1974.
  - Nurse P. Genetic control of cell size at cell division in yeast. *Nature*. 1975.
  - Zou H, et al. Apaf-1, a human protein homologous to C. elegans CED-4. *Cell*. 1997.
  - Figure sources: MBOC 4th/5th ed. Fig 17-23, 15-8, 15-64, 17-65, 17-66, 20-39a, 17-41, 17-44, 20-46.
