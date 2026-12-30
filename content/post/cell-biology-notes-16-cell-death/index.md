---
title: "细胞生物学学习笔记 16 | 程序性细胞死亡：从凋亡到坏死性凋亡、焦亡与铁死亡"
description: "Chapter 15 课程复习笔记 | 凋亡的形态学与免疫学特征、caspase 级联、Bcl-2 家族、外源性与内源性途径、Apoptosome、坏死性凋亡、焦亡、铁死亡及四种程序性死亡比较"
slug: "cell-biology-notes-16-cell-death"
date: 2026-12-30 00:00:00+0000
categories:
  - Course Notes
tags:
  - Cell Biology
  - Apoptosis
  - Necroptosis
  - Pyroptosis
  - Ferroptosis
weight: 2
---

# **细胞生物学学习笔记 16 | 程序性细胞死亡：从凋亡到坏死性凋亡、焦亡与铁死亡**

---

> **对应课件：** Cell death 2026（Page 1–95，Programmed cell death: From apoptosis to necroptosis, pyroptosis and ferroptosis）
> **本章核心内容：** 发育性细胞死亡的早期发现（Hamburger、Levi-Montalcini，1986 诺奖）与凋亡概念（Kerr 1972）；凋亡的形态学特征（细胞皱缩、染色质凝聚与 DNA 规律性断裂形成 ladder、质膜出泡形成凋亡小体）与免疫学特性（膜保持完整、内容物不外泄、被巨噬细胞迅速吞噬、**不引起炎症**）；凋亡研究的四条独立路线与代表人物（线虫遗传学/caspase：Horvitz、Yuan、Hengartner；肿瘤学/Bcl-2：Korsmeyer、Croce；外源性死亡受体：Nagata、Dixit；内源性线粒体：王晓东、Newmeyer、Kroemer、Green、Reed）；线虫 ced-3/ced-4/ced-9 与哺乳动物 caspase、Apaf-1、Bcl-2 的同源关系；caspase 级联（起始型含 CARD/DED，效应型 Caspase 3/7 底物成千）；CAD/iCAD 与 DNA 断裂；PS 外翻（flippase 抑制 + scramblase 激活）与胞葬作用；Bcl-2 家族三类（BH3-only 启动者、多域抗凋亡守卫、Bax/Bak 效应者）与它们之间"三角关系"；存活因子与致死的两条路径；FAS/FASL 与 Bid/tBid 的连接；线粒体途径：细胞色素 c 释放、Apaf-1 + dATP + pro-caspase-9 → 凋亡小体（apoptosome）；TNF 信号的两面性与 NF-κB/IAP/Smac；坏死性凋亡（RIPK1/RIPK3/MLKL）；焦亡（炎性 caspase-1/4/11、炎症小体、Gasdermin D）；铁死亡（Fe²⁺、H₂O₂、PUFA 过氧化、GPX4 与 FSP1）；四种程序性死亡的比较。
> **复习目标：** 能说出凋亡的形态学与免疫学特征；能写出 caspase 级联的三级结构（起始型 → 效应型 → 底物）；能解释 CAD/iCAD 如何导致 DNA ladder；能解释 PS 外翻机制及其作为"eat me"信号；能按三类说出 Bcl-2 家族的成员与功能，并说明促凋亡/抗凋亡/效应者之间的相互作用；能复述外源性（FASL/TNF/TRAIL → 死亡受体三聚体 → FADD → Caspase-8）与内源性（Bax/Bak → MOMP → 细胞色素 c → Apaf-1 → 凋亡小体 → Caspase-9）途径及 Bid 的桥梁作用；能说出细胞色素 c 在呼吸链与凋亡中的双重角色；能用自己的话说清坏死性凋亡、焦亡、铁死亡的定义、关键分子与形态/免疫学后果；能根据"形态、驱动分子、是否依赖 Caspase、是否炎性"比较四种程序性死亡。

## 一、从发育性细胞死亡到程序性细胞死亡（p1–5）

### 1. 发育性细胞死亡的观察（p2）

> Developmental neuron death — massive neuron death during embryonic development observed in the 1940s.

- 知道神经元失去营养因子支持会死，但未发展成关于细胞死亡的理论，更没有进展成研究课题。（Hamburger 1900–2001；Rita Levi-Montalcini 1909–2012；1986 诺贝尔奖。）

### 2. Apoptosis 的提出（p3）

> Apoptosis（凋亡，花瓣凋落）— proposal as a form of programmed cell death.
> John F. R. Kerr（1934–2024）

- 课件列出发现凋亡相关现象的多种组织系统：子宫内膜、睾丸切除后的前列腺、肾上腺皮质、直肠腺癌。Kerr 等用"apoptosis"一词命名这种受调控的死亡形式。

### 3. 凋亡的形态学与免疫学特征（p4，重点 ★）（p4）

> **生物学本质：** 受基因调控的自主、有序的细胞死亡过程，旨在维持内环境稳态。
>
> **形态学特征：**
> - 细胞皱缩（cell shrinkage）
> - 染色质凝聚与 DNA 规律性断裂（电泳形成 **DNA ladder**）
> - 质膜出泡并包裹细胞器形成**凋亡小体（apoptotic body）**
>
> **免疫学特性：**
> - 整个过程中**细胞膜保持完整**，内容物不外泄，凋亡小体迅速被巨噬细胞吞噬，因此**不引起炎症反应**。

**记忆要点：** "皱缩、凝聚、出泡成小体；膜完整、不外泄、无炎症。"

> 补充（课件未展开）：DNA ladder 是因为 Caspase 3/7 切割 iCAD（见 p19）释放 CAD，CAD 在核小体连接区切割 DNA，产生约 180–200 bp 整数倍片段，电泳呈梯状条带。

### 4. 凋亡的生理与病理作用（p5）

> - 发育中组织塑形：指间蹼的消失、蝌蚪尾巴退化、多余神经元的死亡；
> - 清除异常的免疫细胞（自身免疫活性），防止自身免疫疾病；
> - 清除受损（如 DNA 损伤）的细胞，防止癌变。

## 二、凋亡研究的四条独立路线（p6–7、22、39、46、64）

> **Four independent lines of apoptosis research：**
> 1. **Line 1. Developmental genetics & caspase**（发育遗传学与 caspase）
> 2. **Line 2. Oncology & Bcl-2 family**（肿瘤学与 Bcl-2 家族）
> 3. **Line 3. Extrinsic death receptors**（外源性死亡受体）
> 4. **Line 4. Intrinsic mitochondria**（内源性线粒体）

**代表人物与工作（p64）：**

| 路线 | 人物 | 机构 | 主要贡献 |
|---|---|---|---|
| 1 | H. Robert Horvitz | MIT | 线虫程序性死亡的遗传学 |
| 1 | 袁钧瑛（Junying Yuan） | Harvard | 克隆 ced-3、ced-4 |
| 1 | Michael O. Hengartner | ETH | 克隆 ced-9 |
| 2 | Stanley Korsmeyer | Harvard（1950–2005） | 证明 BCL-2 抑制细胞死亡、定位线粒体外膜、发现 Bax |
| 2 | Carlo M. Croce 等 | Univ. Pennsylvania | 发现 t(14;18) Bcl-2 转位 |
| 3 | Shigekazu Nagata（長田重一） | Osaka University | 鉴定 FAS 与 FASL |
| 3 | Vishva Dixit 等 | — | 外源性死亡受体与 FADD/Caspase-8 |
| 4 | 王晓东（Xiaodong Wang） | UT Southwestern | 纯化细胞色素 c 与凋亡小体 |
| 4 | 李蓬 | — | 体外重建 Caspase-3 激活（Li et al., Cell 1997） |
| 4 | Douglas Green / John Reed / Donald Newmeyer / Guido Kroemer | — | 无细胞凋亡体系、Bcl-2 的线粒体机制 |

> p64 备注：诺奖只给了 Horvitz（线虫），某种程度上反映"四选三难以抉择"；John Sulston 是最大赢家（线虫基因组/细胞谱系）。

## 三、线虫遗传学与 Caspase 的发现（p8–15）

### 1. C. elegans 中的程序性细胞死亡（p8–9）

- 早期很长一段时间，程序性细胞死亡被等同于凋亡。
- **Sulston & Horvitz 在 70 年代**于 MRC LMB 筛选鉴定了凋亡突变体。
- Horvitz 在 MIT 建立实验室后将研究方向一分为二：Programmed cell death；Development/neurobiology。

### 2. 关键基因的克隆（p10–14）

- **Ellis HM, Horvitz HR. Cell 1986**：*Genetic control of programmed cell death in the nematode C. elegans.*
- **Yuan & Horvitz 1990, 1992**：ced-3、ced-4 作为 pro-death 基因，细胞自主作用。
- **Yuan & Horvitz, Cell 1993**：**ced-3 编码一个与哺乳动物白细胞介素-1β 转换酶（ICE，即今天的 caspase-1）相似的蛋白**——线虫工作重要性的关键。
- **Miura & Yuan, Cell 1993**：**ICE（caspase-1）过表达在哺乳动物细胞中引起凋亡**（染色质凝聚），一锤定音。
- **Hengartner & Horvitz, Nature 1992 / Cell 1994**：**ced-9 保护细胞免于程序性死亡**；ced-9 是哺乳动物原癌基因 **Bcl-2 的功能同源物**。Ced-9 蛋白 C 端有一段疏水（跨膜）区。（"92 年获得 Harvard AP，90 年 Harvard Instructor" 等备注）

**核心同源关系：**

| 线虫 | 哺乳动物 |
|---|---|
| ced-3 | Caspase（ICE/Caspase-1 家族） |
| ced-4 | Apaf-1 |
| ced-9 | Bcl-2 |

### 3. Apoptotic caspase cascade（p15，重点 ★）

> - **Initiator（起始型）caspase**：含有 **CARD 或 DED** 结构域（CARD：Caspase recruitment domain；DED：Death Effector Domain）；底物有限，主要以激活 executioner caspase 为主。
> - **Executioner（效应型）caspase**：底物数以千计，是诱导凋亡的直接执行者。

### 4. 起始型 Caspase 的激活（p17，重点 ★）

> 上游信号通过 Initiator caspase 的 CARD/DED domain 诱导其**寡聚化和自切割**；protease domain 的大小亚基切割后发生重排，完成活化。
> 代表性成员：**Caspase-8（外源途径）**；**Caspase-9（内源途径）**。

### 5. 效应型 Caspase 的激活（p18，重点 ★）

- 代表性成员：**Caspase-3 和 Caspase-7**。
- 效应型 caspase 底物数以千计，是凋亡的直接执行者。p18 示 Caspase-3 的体外切割成熟过程（大亚基 p17 和小亚基 p12 形成异四聚体）。

### 6. 下调效应——DNA 断裂（p19，重点 ★）

> **CAD：caspase-activated DNase（caspase 激活的核酸酶）**
> CAD 平时被 **iCAD（CAD 的抑制蛋白）**抑制；**Caspase 3/7 切割 iCAD**，释放 CAD 的 DNase 活性，切割染色质 DNA，产生 DNA ladder。

- p20 提及 Shigekazu Nagata、王晓东的早期工作：给出了蛋白复合物（CAD 与 iCAD 的发现），但当时未说清具体是哪一个、是否直接切割 DNA。

### 7. 下调效应——PS 外翻（p21，掌握翻转酶和爬行酶概念）

> **PS（磷脂酰丝氨酸）外翻作为"eat me"信号：** 抑制翻转酶（Flippase）和激活爬行酶（Scramblase）的协同作用完成。
>
> - **静息状态的维持：** 正常细胞中，翻转酶持续将 PS 泵向细胞膜内叶，维持膜脂质的不对称分布。
> - **Caspase-3/7 激活：** 翻转酶失活（关闭"向内泵"）——Caspase-3/7 切割翻转酶使其失活，停止把 PS 运回内叶；爬行酶激活（打开"双向通道"）——Caspase-3/7 切割并激活磷脂爬行酶。
> - **PS 顺浓度梯度外翻：** 激活的磷脂爬行酶形成非特异性通道，允许磷脂在脂双层内外叶之间双向自由扩散，导致 PS 暴露于细胞膜表面。
> - **巨噬细胞识别与吞噬：** 外翻至细胞表面的 PS 被吞噬细胞表面受体直接识别，触发**胞葬作用（Efferocytosis）**清除凋亡小体。

> 课件备注："掌握翻转酶和爬行酶的概念，过程不会考了。"

## 四、Line 2：Bcl-2 家族与凋亡调控（p23–38）

### 1. BCL-2 的发现：从染色体转位到癌基因（p24–29）

- **Tsujimoto et al., Science 1984**：从白血病患者克隆 t(14;18) 染色体断裂点，**Bcl-2-IgH 重排导致 BCL-2 过表达**（来自 UPenn 的 Carlo Croce 实验室；"UPenn 的传统：爱观察 leukemia 染色体异常"）。
- p25：费城染色体（Philadelphia chromosome）——Nowell & Hungerford 1960；Janet Rowley 1973 确认是 22 号与 9 号染色体易位；1980s 克隆 **BCR-ABL1**（ABL1 是 kinase）；1990s 开发 BCR-ABL1 抑制剂，2001 获批（格列卫 Gleevec）；Sawyers 等研究耐药并开发二代抑制剂。
- p27–29：**确认 BCL-2 的致癌潜能**——Vaux/Cory/Adams（*Nature* 1988）；Reed 等（1988）；McDonnell/Korsmeyer（*Cell* 1989）：BCL-2-IgH 转基因小鼠脾脏中 B 细胞异常增多；野生型小鼠 B 细胞在体外自发死亡，而转基因小鼠的 B 细胞强烈抵抗死亡。
- **转录因子 TF → 促凋亡 BH3-only / 抗凋亡因子**（p26 图示）。

### 2. Korsmeyer 的学术贡献（p30）

> 1. 证明 BCL-2 抑制细胞死亡（多个 lab 之一）；
> 2. 发现 BCL-2 在**线粒体外膜**发挥功能；
> 3. 发现 BCL-2 的互作蛋白 **Bax（线粒体外膜打孔蛋白）**。

- 关键论文：Hockenbery et al. *Nature* 1990（Bcl-2 是线粒体内膜蛋白，阻断程序性细胞死亡）；Oltvai et al. *Cell* 1993（Bcl-2 与 Bax 异二聚化）；Veis et al. *Cell* 1993（Bcl-2 缺失小鼠出现严重淋巴样凋亡、多囊肾、毛发色素减少）。

### 3. Bcl-2 家族成员与功能（p31，重点 ★）

> **功能上分为三类：**
> 1. **促凋亡蛋白（initiators，启动者）**：**BH3-only 蛋白**——BIM、PUMA、BAD、NOXA、BIK、HRK、BMF 和 tBID；
> 2. **抗凋亡蛋白（guardians，守卫者）**：**Bcl-2 家族**——BCL-2、BCL-X_L、BCL-W、MCL1、A1 和 BCL-B；
> 3. **促凋亡效应蛋白（effectors，效应者）**：**Bax、Bak（Bok）**。
>
> **结构共同之处：**
> 1. 都含有 **BH3 domain**；
> 2. **C 端都有一个跨膜区**（定位到线粒体外膜上）。
>
> （图示来自 Czabotar et al., *Nat Rev Mol Cell Biol* 2014）

**结构记忆：**

- BH3-only：只有 BH3 结构域 + 跨膜区，分子最小，是"感受器/启动者"；
- 抗凋亡多域蛋白（BCL-2、BCL-X_L、BCL-W、MCL1、A1、BCL-B）：BH1–BH4 + 跨膜区，形成疏水沟结合 BH3；
- 效应蛋白（BAX、BAK、BOK）：BH1–BH4 + 跨膜区，可寡聚成孔。

### 4. Bcl-2 家族之间的相互作用——"三角关系"（p32，重点 ★）

> 1. **抗凋亡蛋白可以结合并抑制促凋亡蛋白与促凋亡效应蛋白**；
> 2. **促凋亡蛋白可以直接结合并激活促凋亡效应蛋白**。

- 反应网络：BH3-only（BIM、PUMA、BAD、NOXA 等）→ 中和（sequester）抗凋亡 BCL-2 家族（BCL-2、BCL-X_L、BCL-W、MCL1、A1、BCL-B）或直接激活（direct activation）BAX/BAK；最终 BAX/BAK 寡聚 → 线粒外膜通透化（cytochrome c release）→ 凋亡小体形成 → caspase 激活 → 凋亡。

### 5. 启动者与守卫者的相互中和（p33）

> 结构基础：
> 1. Guardian 的 α2、α3、α4、α5、α6 形成 **Bcl-2 fold**；
> 2. Initiator 的 **BH3 domain 形成 α 螺旋**，直接结合在 Bcl-2 fold 的疏水沟中。
> （图示：BCL-X_L 的 BH3 结合沟与 BIM BH3 结合 MCL1 的结构；Asp–Arg 盐桥等细节。）

### 6. 两个主要效应蛋白：Bax 与 Bak（p34）

> 1. **BAX 定位于细胞质，激活时转位至线粒体，聚点（寡聚化）**（GFP-Bax 活细胞成像：0 min 弥散在胞质，随时间出现线粒体上的绿色亮点）；
> 2. **BAK 定位于线粒体外膜，平时弥散分布，激活时聚点**。

### 7. Bax/Bak 孔的形成与扩大（p35）

> **BAX/BAK 形成的孔不是固定组分和大小的通道，而是由 BAX/BAK 不停聚合、不断扩大的"伤口"一样的孔洞。**

### 8. 存活的两条路径（p36，重点 ★）

> **Survival factors 促进抗凋亡蛋白的转录表达，或者通过磷酸化抑制促凋亡蛋白的活性。**
>
> Survival factors 经常是 **growth factor**，激活 **RTK**。该机制被肿瘤反复利用，通过突变直接激活 RTK，兼顾生长驱动和维持存活的双重需求。

- 机制图：
  - (A) 存活因子 → 激活的受体 → 激活的转录调控因子 → 增加抗凋亡 Bcl-2 蛋白的转录/表达 → 抑制凋亡；
  - (B) 存活因子 → 激活的受体 → 激活的 **Akt 激酶** → 磷酸化 **Bad**（被抑制的 Bad 与 14-3-3 结合留在胞质）→ 释放抗凋亡 Bcl-2 蛋白 → 抑制凋亡。

### 9. 死亡的两条路径（p37，重点 ★）

> 1. **抑制维持抗凋亡蛋白信号的来源**，如抑制 RTK 或其下游 kinase；
> 2. **转录诱导促凋亡蛋白**，如 DNA damage 通过 **P53** 诱导 **BIM/PUMA/NOXA** 等。

### 10. 从机制到药物（p38）

- **10 年研发，2016 年获批**（Venetoclax，BCL-2 抑制剂），治疗**慢性淋巴细胞白血病**；2025 年销售额约 28 亿美元。基于结构的理性设计（来自 AbbVie）起核心贡献。
- （课件备注："不用记"）

## 五、Line 3：外源性死亡受体途径（p40–45）

### 1. FAS/FASL 的鉴定（p41–43）

- Shigekazu Nagata（大阪大学）用**经典表达克隆（expression cloning）**鉴定 FAS 与 FAS ligand。
- 需要：① 从表达目标受体的细胞制备 cDNA library；② 不表达目标受体的细胞（抗体杀不死）作为测试细胞。

### 2. FASL–FAS 信号（p44，重点 ★）

> - **FASL、TRAIL 及它们的受体都是三聚体**；
> - 主要通过激活后**招募 FADD 接头蛋白**，进而招募并激活起始者 caspase（**Caspase-8**，Cell 1996，晚于线虫 1993）；
> - **核心生理功能：**
>   1. **激活诱导的 T/B 细胞死亡（AICD）**：T/B 细胞被抗原反复激活后，细胞会同时上调 Fas 和 FasL，启动自杀与互杀，防止免疫系统过度反应；
>   2. **清除自身反应性 T/B 细胞**。

### 3. Bid/tBid 连接外源性与内源性途径（p45）

> Caspase-8 介导的 **Bid 切割生成 tBid**，连接 extrinsic 和 intrinsic pathways。

- 机制：Caspase-8 切割 Bid → tBID 转位至线粒体 → 中和 Bcl-2 家族并激活 BAX/BAK（或直接激活 BAK/BAX）→ 线粒体外膜通透化 → 放大死亡信号（尤其 Type II 细胞）。

## 六、Line 4：内源性线粒体途径（p46–63）

### 1. 背景（p46–48）

- 1993/94 年代，线粒体参与 apoptosis 的可能性已出现在地平线，但其参与方式与具体作用仍是一团迷雾。
- **无细胞体系（cell-free apoptosis）的竞赛：**
  - Newmeyer, Farschon & Reed (*Cell* 1994): *Cell-free apoptosis in Xenopus egg extracts: inhibition by Bcl-2 and requirement for an organelle fraction enriched in mitochondria.*
  - Martin et al. (*EMBO J* 1995): *Cell-free reconstitution of Fas-, UV radiation- and ceramide-induced apoptosis.*
  - Guido Kroemer (*J Exp Med* 1996)。
  - 参与者：Douglas Green（St. Jude）、John Reed、Don Newmeyer、Guido Kroemer。

### 2. 王晓东的切入（p49–56）

- p49–51：王晓东的个人经历——北京师范大学本科（微生物实验课看螺旋体，诚实报告"还是没看到"，被薛少白教授鼓励考研究生）、CUSBEA 项目（吴瑞 1981 年发起，至 1989 年培养 422 人，包括王晓东、袁钧瑛、骆利群等）。
- p52：Goldstein & Brown 实验室（1985 诺奖，胆固醇代谢）读博，6 年只发一篇 PNAS，被称为"不成功的 PhD"。
- p53：**Wang X, Sato R, Brown MS, Hua X, Goldstein JL. SREBP-1, a membrane-bound transcription factor released by sterol-regulated proteolysis. *Cell* 1994**——从细胞匀浆纯化激活胆固醇合成的转录因子 SREBP，意外发现 SREBP 是膜蛋白，在无胆固醇时被切割入核。
- p54：继续从细胞匀浆纯化切割 SREBP 的蛋白酶，**纯化到了 Caspase-3**——完成与 apoptosis 的历史性交汇；知道 Caspase-3 可能不是切割 SREBP 的真正蛋白酶（切割位点不同），但获得了在细胞匀浆中检测 Caspase-3 活性的 assay。
- p55：在 Emory 建立实验室（1994），从细胞匀浆中纯化激活 Caspase-3 的因子；1997 年搬回 UTSW；入选 HHMI；2004 年美国科学院院士。

### 3. 细胞色素 c 与凋亡小体的纯化（p56–62）

- **凋亡刺激诱导细胞色素 c 释放（p57）**。
- **线粒体凋亡途径（p58，重点 ★）：**
  > - 释放的 **Cytochrome c** 与胞质中的 **Apaf-1** 结合，在 **dATP** 存在下诱导 Apaf-1 寡聚化形成**七聚体轮状复合物——凋亡小体（Apoptosome）**；
  > - 凋亡小体招募并激活起始者 **Pro-caspase-9**（变为活性 Caspase-9）。
- p59：**Complete reconstitution of Caspase-3 activation in vitro（Li et al., Cell 1997）**——纯化的细胞色素 c、Apaf-1、dATP、pro-caspase-9 与 pro-caspase-3 可**在体外完全重建** Caspase-3 的激活。
- p61：**Ced-4 蛋白与 Apaf-1 有很弱的同源性**（Zou et al., Cell 1997）——线虫与哺乳动物机制的对应。
- p62：**细胞色素 c 在凋亡中作用的最终证明**（Hao Z et al., Cell 2005）：
  - **Cytochrome c K27A 突变不影响呼吸链功能，但不与 Apaf-1 互作**；
  - **K27A 突变 knockin 小鼠完美复现 Caspase-9 敲除表型**——说明细胞色素 c 的凋亡功能与其呼吸链功能可分离。

### 4. 线粒体在凋亡中的"意外角色"（p63）

> - 进化上，哺乳动物发展出了 **Bax/Bak、cyto C 环节**；
> - 它无法被模式生物（线虫和果蝇）的遗传学研究发现；
> - 也无法被哺乳动物系统的遗传学研究发现——**Cytochrome c 敲除致死**。

**意义：** 细胞色素 c 是呼吸链必需基因，敲除致死，所以遗传学筛选难以发现其凋亡功能；只能靠生化纯化（王晓东路线）揭示。

## 七、后凋亡时代：TNF 信号的两面性与坏死性凋亡（p66–78）

### 1. TNF 与抗 TNF 治疗（p68）

- Humira（阿达木单抗）中和 TNFα，治疗类风湿关节炎、银屑病关节炎、强直性脊柱炎、克罗恩病、溃疡性结肠炎等；峰值销售额 200 多亿美元/年，专利过期后仍有 90–100 亿美元/年。

### 2. TNF 信号的两面性（p69）

> TNF 是强烈的促炎因子，对细胞死亡调节呈现两面性：
> - TNF **快速激活 NF-κB 通路**；
> - NF-κB 诱导大量炎性因子，同时诱导 **IAPs**，抑制 **caspase-8**，维持细胞存活；
> - **抑制 NF-κB 通路或 IAPs** 可解除对 caspase-8 的抑制，启动 apoptosis（条件性激活 apoptosis）；
> - **Smac** 是线粒体释放的 IAP 抑制蛋白。

### 3. Smac mimetic（p70–73）

- **Smac/DIABLO 通过 N 端 4 个氨基酸（AVPI）结合并抑制 IAPs**——完美的药物模板；设计 **Smac mimetic** 去抑制 IAPs、帮助 Caspase 激活。
- **Smac mimetic 与 TNF 家族协同诱导凋亡**（Li et al., Science 2004）：单药诱导凋亡能力很差，必须与 TNFα 家族联用。
- Smac mimetic 直接关掉 IAPs 活性，将 TNF signaling 全部导向 apoptosis。
- 问题：虽然绝大多数 cell line 和新鲜肿瘤细胞在 TNFα + Smac mimetic 下凋亡，但**无法给病人打 TNFα/FasL/TRAIL**，该发现无法转化；相关公司最终消失。

### 4. 从"怪细胞"到坏死性凋亡（p74–78）

- **p74：** 一个自分泌 TNFα 的细胞系：TNF + Smac mimetic 处理下没有凋亡，但加入 **caspase 抑制剂**后反而呈现 **necrosis（坏死）**表型（He et al., Cell 2009）。
- **p76：** 王晓东的逻辑——TNF 名字既然有坏死，且体内也观察到 TNF 诱导的坏死，则必然存在其机制，只是缺乏细胞模型；现在有了虽看起来诡异的模型。
- **p77：** **Identification of RIP3-MLKL pathway determining necroptosis**（Sudan He, PhD）。
- **p78：坏死性凋亡（necroptosis）的定义（记关键词，不用复刻）：**
  > 坏死性凋亡是一种通常在 **caspase-8 受阻**时被激活、经 **RIPK1/RIPK3 复合物（necrosome）**磷酸化 **MLKL**，诱发 **MLKL 寡聚上膜打孔**，造成**质膜破裂并诱发炎症**的受调节细胞坏死。

**关键词链：** caspase-8 受阻 → RIPK1/RIPK3 复合物 → MLKL 磷酸化 → MLKL 寡聚转位到质膜 → 打孔 → 质膜破裂 → 内容物/DAMPs 释放 → 炎症反应。

## 八、Part III：焦亡（Pyroptosis，p79–86）

### 1. 定义（p80，记关键词，不用复刻）

> 细胞焦亡是一种由**炎性 caspase** 启动、**Gasdermin 家族蛋白**介导成孔并引发**细胞肿胀破裂、释放促炎因子**的**溶解性程序性细胞死亡**。
> （Feng Shao，NIBS，北京）

### 2. Caspase 家族：凋亡与更多（p81）

- p81 图示：Caspase-1、4、5、11 等炎性 caspase（caspase-1 曾被袁均瑛用于过表达诱导细胞凋亡，Cell 1993）；Caspase-3、6、7 效应型；Caspase-8、9、10 起始型。

### 3. 炎症小体（inflammasome，p82）

> - **经典炎症小体**由 **sensor（NLRP3 等）、adaptor（ASC 等，非必需）、Caspase-1** 构成；
> - 通过不同 sensor 感知**细菌、病毒、寄生虫、无菌性细胞损伤与代谢异常**；
> - 目的是**激活 Caspase-1 蛋白酶活性**。
> （知道炎症小体和炎性 caspase 概念，不用记细节）

### 4. 炎症小体的下游效应（p83，记文字 ★）

> 活化的炎性 caspase（1、4、11 等）：
> - **切割 Pro-IL-1β 等，完成炎性因子成熟**；
> - **切割并活化 GSDMD（Gasdermin D），在膜上打孔，释放炎性因子和细胞内容物**。

### 5. Gasdermin D 的发现与成孔（p84–86）

- p85：**GSDMD 的激活与跨膜孔形成**；与 Bax/Bak 打孔相比，**GSDMD 孔（成分和大小）相对固定**（约 10–15 nm，可容纳 IL-1β 等）。
- p86：**Gasdermin 是一个家族**（GSDMA–GSDME 等），众多成员的切割与生理功能有待发掘。

## 九、Part IV：铁死亡（Ferroptosis，p87–93）

### 1. 定义（p88）

> **铁死亡是 2012 年由 Brent Stockwell 实验室正式命名，是一种铁依赖性的、由脂质过氧化物（Lipid ROS）过度累积驱动的调节性细胞死亡（RCD）。**

### 2. 铁死亡的三个核心驱动条件（p89）

> 1. **Fe²⁺ 过载**；
> 2. **氧化应激产生 H₂O₂**；
> 3. **多不饱和脂肪酸磷脂（PUFAs，polyunsaturated fatty acids）**。
>
> 通过**芬顿反应（Fenton reaction）**将 H₂O₂ 转化为破坏力极强的羟自由基（·OH）：Fe²⁺ + H₂O₂ → Fe³⁺ + ·OH + OH⁻。

### 3. PUFA 脂质过氧化的自我扩增机制（p90）

> 1. **起始反应：** LH + ·OH → H₂O + L·（脂质自由基）
> 2. **扩增反应：**
>    - L· + O₂ → LOO·（脂质过氧自由基）
>    - LOO· + LH（新的 PUFA）→ L· + LOOH（脂质氢过氧化物，积累在细胞内）
>    - 1+2 净反应：L· + O₂ + LH → L· + LOOH
> 3. **积累的 LOOH 发生芬顿反应：** LOOH + Fe²⁺ → LO· + ·OH + Fe³⁺
>
> **可怕之处：** 一个自由基不断再生、放大，导致脂质 ROS 自我扩增。

### 4. 抑制铁死亡的两套保护系统（p91）

> **GPX4 和 FSP1 两套保护系统最重要：**
> - **GPX4** 利用 **GSH** 作为还原力，清除 **LOOH**（将 LOOH 还原为 LOH，同时 GSH 被氧化为 GSSG）；
> - **FSP1** 利用 **NAD(P)H** 作为还原力，清除 LO· 与 LOO·。
>
> （图中另示 FSP1-CoQ10/VK 通路、DHODH 通路、GCH1/BH4 通路、7-DHC 通路及 PUFAs/MUFAs 比例调控；课件标注"不用记"）

### 5. 动物实验证据（p92–93）

- p92：**急性 GPX4 敲除导致肾功能衰竭**（JP Friedmann Angeli et al., *Nat Cell Biol* 2014；Marcus Conrad 实验室）——诱导 GPX4 敲除小鼠在 0–25 天内死亡，肾组织出现铁死亡（忽略 Alox15 敲除的视觉干扰）。
- p93：**神经元诱导敲除 GPX4 24 周导致神经退行性变**（Lorenz et al., *Cell* 2025）——小胶质细胞（microglia，脑中的巨噬细胞）强烈炎症反应。
- （课件标注"不用记"）

## 十、四种程序性细胞死亡的比较（p94，复习参考）

| 类型 | 诱导刺激 | 核心分子与复合物 | 执行机制 | 细胞形态 | 炎症与免疫 |
|---|---|---|---|---|---|
| **细胞凋亡（Apoptosis）** | 死亡受体/线粒体途径（Fas/TNF-R 配体结合、DNA 损伤） | Caspase-8 / Caspase-9（起始）→ Caspase-3 / Caspase-7（效应）；Caspase-2（PIDDosome，Caspase-6/7 缺失时） | Caspase 级联切割细胞骨架与 DNA 修复酶、CAD 切割 DNA | 细胞皱缩、染色质凝聚、核碎裂、凋亡小体形成 | **膜保持完整、无炎症反应**（免疫耐受/胞葬） |
| **程序性坏死（Necroptosis）** | TNF-α / TLR 配体激活（在 Caspase-8 受阻时） | **RIPK1 + RIPK3**（坏死小体 Necrosome）→ MLKL 磷酸化 | **MLKL 寡聚并转位至质膜打孔** | 细胞肿胀、质膜破裂、细胞内容物溢出 | **释放 DAMPs，诱发强烈炎症反应** |
| **细胞焦亡（Pyroptosis）** | PAMPs / DAMPs（细菌、病毒、炎性因子激活炎症小体 NLRP3/AIM2 等） | 炎性 Caspase-1/4/5/11（经典炎症小体）；**GSDMD** | 切割 GSDMD → **GSDMD N 端在质膜打孔**（GSDME 也可被 Caspase-3 切割） | 细胞肿胀、质膜形成大孔、渗透性裂解 | **释放 IL-1β/IL-18 等促炎因子和内容物，炎性死亡** |
| **铁死亡（Ferroptosis）** | 铁过载（Fe²⁺ 过多）/ System x_c⁻ 抑制 / GPX4 失活 / RS-3 | **GPX4** 失活、**FSP1/CoQ10** 失活；PUFAs + Fe²⁺ | 脂质过氧化（Lipid ROS）自我扩增，**质膜脂质过氧化损伤** | 线粒体变小、膜密度增加、嵴减少或消失，质膜破裂 | 氧化应激与释放内容物诱发炎症（免疫原性较强） |

**一句话记忆：**

- **凋亡**：Caspase 级联、皱缩、不炎性；
- **坏死性凋亡**：MLKL 打孔、肿胀破裂、炎性；
- **焦亡**：Gasdermin 打孔、肿胀破裂、炎性；
- **铁死亡**：铁依赖的 PUFA 过氧化、膜破裂、炎性。

## 复习自测提示

1. 问：凋亡的形态学三特征？答：细胞皱缩；染色质凝聚与 DNA 规律性断裂（DNA ladder）；质膜出泡并包裹细胞器形成凋亡小体。
2. 问：为什么凋亡不引起炎症？答：全过程细胞膜保持完整、内容物不外泄，凋亡小体迅速被巨噬细胞吞噬（胞葬作用）。
3. 问：凋亡的生理作用？答：发育塑形（指间蹼消失、蝌蚪尾巴退化、多余神经元）；清除自身反应性免疫细胞；清除 DNA 损伤等受损细胞以防癌变。
4. 问：凋亡研究四条路线与代表？答：线虫遗传学与 caspase（Horvitz、袁钧瑛、Hengartner）；肿瘤与 Bcl-2（Korsmeyer、Croce）；外源死亡受体（Nagata、Dixit）；内源线粒体（王晓东、Newmeyer、Kroemer、Green、Reed）。
5. 问：线虫与哺乳动物凋亡基因的对应？答：ced-3 ↔ caspase，ced-4 ↔ Apaf-1，ced-9 ↔ Bcl-2。
6. 问：起始型与效应型 caspase 的区别？答：起始型含 CARD/DED 结构域，通过寡聚化和自切割激活，底物有限（Caspase-8、9）；效应型底物数以千计，是执行者（Caspase-3、7）。
7. 问：Caspase 3/7 如何引起 DNA 断裂？答：切割抑制蛋白 iCAD，释放 CAD 的 DNase 活性，在核小体间切割 DNA 形成 ladder。
8. 问：PS 外翻的机制？答：Caspase-3/7 使翻转酶失活、激活爬行酶，PS 由内叶被"泵入"转为双向自由扩散，暴露到外表面作为"eat me"信号被巨噬细胞识别。
9. 问：Bcl-2 家族三类的成员与功能？答：BH3-only（BIM、PUMA、BAD、NOXA 等）为启动者；Bcl-2/BCL-X_L/BCL-W/MCL1 等为抗凋亡守卫者；BAX/BAK 为促凋亡效应者。它们都有 BH3 结构域和 C 端跨膜区。
10. 问：Bcl-2 家族的"三角关系"？答：抗凋亡蛋白结合并抑制 BH3-only 与 Bax/Bak；BH3-only 结合并中和抗凋亡蛋白或直接激活 Bax/Bak；Bax/Bak 寡聚成孔。
11. 问：Bax 与 Bak 的激活有何不同？答：Bax 平时在胞质，激活后转位到线粒体并寡聚；Bak 平时定位线粒体外膜弥散分布，激活时原位寡聚。
12. 问：为什么 Bax/Bak 的孔不是固定通道？答：由 BAX/BAK 不断寡聚聚合、不断扩大的"伤口样"孔洞。
13. 问：维持存活的两条通路？答：存活因子（生长因子）促进抗凋亡 Bcl-2 蛋白转录表达；或经 RTK-Akt 磷酸化 Bad 并抑制 BH3-only 活性。
14. 问：诱导死亡的两条路径？答：抑制维持抗凋亡蛋白的信号（抑制 RTK/下游 kinase）；转录诱导促凋亡 BH3-only（如 p53 诱导 PUMA、NOXA、BIM）。
15. 问：FAS/FASL 与 Caspase-8 的激活？答：FAS 与其配体三聚体结合，招募 FADD → 招募并激活 Caspase-8；功能是 AICD 与清除自身反应性 T/B 细胞。
16. 问：Bid/tBID 的桥梁作用？答：Caspase-8 切割 Bid 生成 tBID，tBID 作用于线粒体激活 BAX/BAK，把外源途径连到内源途径。
17. 问：细胞色素 c 如何触发凋亡？答：从线粒体释放到胞质，与 Apaf-1 在 dATP 存在下寡聚形成七聚体凋亡小体（apoptosome），招募并激活 pro-caspase-9。
18. 问：Caspase-9 敲除与 Cytochrome c K27A knockin 的关系？答：K27A 不影响呼吸链，但不与 Apaf-1 互作，小鼠复现 Caspase-9 KO 表型，证明细胞色素 c 的凋亡功能可与其代谢功能分离。
19. 问：为什么线粒体途径不能靠经典遗传学筛选发现？答：细胞色素 c 是呼吸链必需基因，敲除致死；且模式生物（线虫、果蝇）没有这一环节（哺乳动物进化出 Bax/Bak–cyto c 放大）。
20. 问：TNF 信号的两面性？答：TNF 激活 NF-κB 诱导促炎和 IAP（抑制 Caspase-8、维持存活）；抑制 NF-κB/IAP 则导向凋亡；Caspase-8 进一步受阻时导向坏死性凋亡。
21. 问：Smac 是什么？答：线粒体释放的 IAP 抑制蛋白，N 端 4 个氨基酸结合 IAP；Smac mimetic 可解除 IAP 对 Caspase-8 的抑制，与 TNF 家族协同诱导凋亡。
22. 问：坏死性凋亡的定义与关键分子？答：Caspase-8 受阻时激活，经 RIPK1/RIPK3 复合物磷酸化 MLKL，MLKL 寡聚上膜打孔导致质膜破裂并诱发炎症。
23. 问：焦亡的定义与效应分子？答：炎性 caspase 启动、Gasdermin 家族蛋白介导成孔、细胞肿胀破裂并释放促炎因子的溶解性程序性死亡；核心是炎性 Caspase-1/4/5/11 切割 GSDMD。
24. 问：炎症小体的组成与功能？答：sensor（NLRP3 等）+ 适应蛋白 ASC（非必需）+ Caspase-1；感知病原/损伤信号以激活 Caspase-1。
25. 问：炎性 caspase 的两个下游效应？答：切割 Pro-IL-1β 等使其成熟；切割 GSDMD 释放 N 端成孔域在膜上打孔。
26. 问：铁死亡的定义与三大驱动条件？答：2012 年 Stockwell 命名；铁依赖、脂质过氧化物过度累积驱动；Fe²⁺ 过载、氧化应激产生 H₂O₂、多不饱和脂肪酸（PUFAs）。
27. 问：铁死亡的脂质过氧化如何自我扩增？答：·OH 引发 LH → L·；L·+O₂ → LOO·；LOO·+LH → L·+LOOH；LOOH 再与 Fe²⁺ 经 Fenton 反应生成 LO· 和 ·OH，循环放大。
28. 问：GPX4 与 FSP1 如何抑制铁死亡？答：GPX4 用 GSH 清除 LOOH；FSP1 用 NAD(P)H 清除 LO· 和 LOO·。
29. 问：四种程序性死亡的形态与免疫学比较？答：凋亡皱缩/不炎性；坏死性凋亡 MLKL 打孔/肿胀破裂/炎性；焦亡 Gasdermin 打孔/肿胀破裂/炎性；铁死亡 PUFA 过氧化/膜破裂/炎性。

## 参考文献与延伸阅读

- Alberts B, et al. *Molecular Biology of the Cell*, 7th ed. — Chapter 18 细胞死亡（Apoptosis）。
- Lodish H, et al. *Molecular Cell Biology*, 9th ed.
- 丁明孝等.《细胞生物学》第 5 版. 高等教育出版社.
- 课件引用的文献（按课件页面所列）：
  - Ellis HM, Horvitz HR. Genetic control of programmed cell death in the nematode C. elegans. *Cell*. 1986.
  - Yuan J, Horvitz HR. The C. elegans cell death gene ced-3 encodes a protein similar to mammalian interleukin-1 beta-converting enzyme. *Cell*. 1993.
  - Miura M, Zhu H, Rotello R, Hartwieg EA, Yuan J. Induction of apoptosis in fibroblasts by IL-1 beta-converting enzyme. *Cell*. 1993.
  - Hengartner MO, Horvitz HR. C. elegans cell survival gene ced-9 encodes a functional homolog of the mammalian proto-oncogene bcl-2. *Cell*. 1994.
  - Tsujimoto Y, et al. Cloning of the chromosome breakpoint of neoplastic B cells with the t(14;18) chromosome translocation. *Science*. 1984.
  - Vaux DL, Cory S, Adams JM. Bcl-2 gene promotes haemopoietic cell survival and cooperates with c-myc to immortalize pre-B cells. *Nature*. 1988.
  - McDonnell TJ, et al. bcl-2-immunoglobulin transgenic mice demonstrate extended B cell survival and follicular lymphoproliferation. *Cell*. 1989.
  - Oltvai ZN, Milliman CL, Korsmeyer SJ. Bcl-2 heterodimerizes in vivo with a conserved homolog, Bax. *Cell*. 1993.
  - Newmeyer DD, Farschon DM, Reed JC. Cell-free apoptosis in Xenopus egg extracts. *Cell*. 1994.
  - Wang X, et al. SREBP-1, a membrane-bound transcription factor released by sterol-regulated proteolysis. *Cell*. 1994.
  - Li P, et al. Cytochrome c and dATP-dependent formation of Apaf-1/caspase-9 complex initiates an apoptotic protease cascade. *Cell*. 1997.
  - Zou H, et al. Apaf-1, a human protein homologous to C. elegans CED-4, participates in cytochrome c-dependent activation of caspase-3. *Cell*. 1997.
  - Hao Z, et al. Specific ablation of the apoptotic functions of cytochrome c reveals a differential requirement for cytochrome c and Apaf-1 in apoptosis. *Cell*. 2005.
  - He S, et al. Receptor interacting protein kinase-3 determines cellular necrotic response to TNF-alpha. *Cell*. 2009.
  - Li L, et al. A small molecule Smac mimic potentiates TRAIL- and TNFalpha-mediated cell death. *Science*. 2004.
  - Czabotar PE, et al. Control of apoptosis by the BCL-2 protein family. *Nat Rev Mol Cell Biol*. 2014.
  - Friedmann Angeli JP, et al. Inactivation of the ferroptosis regulator Gpx4 triggers acute renal failure in mice. *Nat Cell Biol*. 2014.
  - Lorenz et al. *Cell*. 2025.
