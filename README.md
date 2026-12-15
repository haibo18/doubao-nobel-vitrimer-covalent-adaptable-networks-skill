# Vitrimer（玻璃聚合物）与共价自适应网络（CAN）：Leibler 酯交换拓扑冻结与可回收热固塑料

> **日期（Asia/Shanghai）**：2026-12-15 10:08
> **学科（Field）**：化学（Chemistry）
> **状态（Status）**：Open — formal statement, NOT proved
> **课题仓库（Repository）**：`doubao-nobel-vitrimer-covalent-adaptable-networks-skill`

## 一、研究背景（Background）

高分子材料长期分为两类，各有难以兼得的短板。**热塑性塑料**（thermoplastics，如聚乙烯、聚苯乙烯）靠链间非共价作用堆砌，加热可熔融流动、可反复挤出或注塑再加工，但可溶于有机溶剂、耐热与抗蠕变较差。**热固性塑料**（thermosets，如环氧树脂、硫化橡胶、聚氨酯）经共价交联形成三维永久网络，强度高、耐溶剂、耐热抗蠕变，但一旦固化交联就不能再熔融、不能重塑，废弃后难以回收，只能填埋或焚烧。

2011 年，Damien Montarnal、Mathieu Capelot、François Tournilhac 与 Ludwik Leibler 在《Science》334(6058):965–968（DOI 10.1126/science.1212648）报道了一类全新的永久交联有机网络：在双酚 A 二缩水甘油醚（DGEBA）环氧与脂肪酸（Pripol 1040）体系中加入醋酸锌催化剂，网络内的酯键与羟基在升温下发生**酯交换（transesterification）**，使网络拓扑在不解聚、不降低交联密度的前提下重新排布。这类材料室温下像热固塑料一样坚硬、不溶，加热后黏度却像玻璃二氧化硅（vitreous silica）一样按 Arrhenius 规律平缓下降、可锻压、可焊合、可回收。Leibler 将其命名为 **vitrimer（玻璃聚合物）**，并引入**拓扑冻结转变温度 Tv（topology-freezing transition temperature）**概念：低于 Tv 网络被拓扑冻结、表现为固体，高于 Tv 键交换加速、网络可流动重排。

这一工作把「永久交联的强度与耐溶剂性」和「可再加工的热塑性」统一到同一材料中，成为**共价自适应网络（Covalent Adaptable Networks, CANs）**这一更大领域的奠基性突破；CANs 按交换机理分为解离型（dissociative，先断键后成键、临时净失交联密度）与缔合型（associative，成键与断键并发、交联密度近似恒定），vitrimer 属缔合型。该方向长期被化学奖观察名单讨论；提出并命名 vitrimer 的 Leibler 迄今未获诺贝尔化学奖。

- **提出与命名者**：Ludwik Leibler（1951-09-02 生于波兰华沙，法籍波兰裔物理学家；1976 年华沙大学理论物理博士，随后两年在巴黎法兰西学院师从 Pierre-Gilles de Gennes 做博士后；长期任职 CNRS，2004 年起领导巴黎高等物理化工学院（ESPCI Paris）与 CNRS 共建的 Matière Molle et Chimie 实验室（UMR 7167，PSL 大学）；当选法国科学院院士与美国国家工程院院士）。
- **2011 论文合作者**：Damien Montarnal（CNRS 催化、聚合与聚合物实验室）、Mathieu Capelot、François Tournilhac（ESPCI/CNRS）。
- **2017 通用塑料拓展合作者**：Röttger、Domenech、van der Weegen、Breuillac、Renaud Nicolaÿ 与 Leibler（ESPCI/CNRS）。

## 二、待解命题（Open Question，材料化学档案，非可证明定理）

本档案关注一个材料化学层面的开放问题（非数学定理、非可证明命题）：一个缔合型可交换的永久有机网络，能否在保持近似恒定交联密度与不溶性（热固性特征）的同时，在拓扑冻结转变温度 Tv 以上，使黏度按 Arrhenius 型温度依赖松弛，从而通过反复键交换被挤出、注塑、焊合、自修复与回收，并把这一行为从环氧/酸酯交换推广到二氧硼戊环复分解、转氨基、二硫交换等多种交换化学与通用聚合物骨架？`Topic.lean` 中的 `candidateStatement` 为占位 `True`，`sorry` 标记开放目标，不构成任何已完成证明。

## 三、里程碑事件（Milestones，据论文原文与 EPO/机构公开档案）

1. **2011 年**：Montarnal、Capelot、Tournilhac、Leibler 在《Science》334(6058):965–968（DOI 10.1126/science.1212648）发表《Silica-Like Malleable Materials from Permanent Organic Networks》，用 DGEBA 环氧/脂肪酸网络加醋酸锌催化酯交换，得到不溶却可加工的永久交联网络，黏度呈玻璃二氧化硅式 Arrhenius 渐变，命名 vitrimer 并提出拓扑冻结转变 Tv。
2. **2012 年**：Capelot、Montarnal、Tournilhac、Leibler 在《美国化学会志》JACS 134:7664–7667（DOI 10.1021/ja302894k）发表《Metal-Catalyzed Transesterification for Healing and Assembling of Thermosets》，以金属催化酯交换实现热固性聚合物的自修复与组装。
3. **2017 年**：Röttger、Domenech、van der Weegen、Breuillac、Nicolaÿ、Leibler 在《Science》356(6232):62–65（DOI 10.1126/science.aah5281）发表《High-performance vitrimers from commodity thermoplastics through dioxaborolane metathesis》，用无催化剂的二氧硼戊环（dioxaborolane）复分解，把聚甲基丙烯酸甲酯（PMMA）、聚苯乙烯、高密度聚乙烯（HDPE）等通用热塑性塑料制成永久交联 vitrimer，可多次挤出或注塑，同时保持耐化学性与尺寸稳定。
4. **后续扩展**：缔合型键交换化学被推广到乙烯基聚氨酯转氨基、二硫交换、硅氧烷交换、二酮烯胺等体系；CANs 成为可持续、可回收、可修复高分子与复合材料的主流设计范式之一。

## 四、认可与荣誉（非诺贝尔奖，诚实划界）

- Ludwik Leibler：1989 年 CNRS 银质奖章（Médaille d'argent du CNRS）；2006 年 Polymer Physics Prize；2007 年美国化学会高分子化学奖（ACS Award in Polymer Chemistry）；2009 年 Grand prix Pierre-Süe；2013 年 CNRS 创新奖章（Médaille de l'innovation du CNRS）；2015 年欧洲发明家奖研究类（EPO European Inventor Award 2015，研究类决赛/获奖，表彰 vitrimer 新塑料类别）；2015 年 Descartes-Huygens Prize；当选法国科学院院士、美国国家工程院院士。
- **划界说明**：上述均为学术与产业荣誉，**不等于诺贝尔奖**；Leibler 迄今未获诺贝尔化学奖。本仓不重复记录已获奖的 2025 金属有机框架（Kitagawa/Robson/Yaghi）、2024 蛋白质设计（Baker/Hassabis/Jumper）、2023 量子点、2022 点击化学/生物正交、2021 有机催化、2018 定向进化、2020 CRISPR 等主体。

## 五、预期贡献（Expected Contribution）

- 建立一份可追溯到 Science 2011、JACS 2012、Science 2017 原文与 EPO/ESPCI 公开档案的 vitrimer 与 CANs 档案，供高分子化学、可持续材料与复合材料教学研究参照；
- 记录「热固不可回收—热塑可溶—酯交换拓扑冻结—vitrimer 命名—二氧硼戊环复分解通用塑料—多交换化学扩展」这一概念与材料链条；
- 为后续化学轨道候选课题的去重与对照提供公开基线，并与已登记的 LNP、AIE、沸石、有机电化学、Suga flexizyme、Milstein pincer 等化学条目形成不同材料/催化方向的对照。

## 六、局限与风险（Limitations and Risks）

- 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；诺贝尔化学奖由瑞典皇家科学院保密评选，无可公开核实的正式提名记录。
- 早期酯交换 vitrimer 依赖较高催化剂负载与较高再加工温度，长期尺寸稳定性受催化剂老化/浸出与酯水解影响；再加工后杨氏模量等性能可能小幅下降；Tv 以下室温蠕变与长期松弛时间仍需经验调控。
- vitrimer/CANs 是材料设计范式而非单一可证明定理，性能依赖单体、催化剂、交换密度与加工条件，工业放大与长期耐久数据仍在积累；本档案只做选题记录，不判定其最终获奖或产业化地位。
- 本课题属化学轨道，`candidateStatement` 占位 `True`、`sorry` 未证，**云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明**。

## 七、关键资料 References（可追溯来源）

1. Montarnal, Capelot, Tournilhac, Leibler (2011)，《Silica-Like Malleable Materials from Permanent Organic Networks》，Science 334(6058):965–968（vitrimer 命名、酯交换拓扑冻结、Tv）：https://www.science.org/doi/abs/10.1126/science.1212648
2. Capelot, Montarnal, Tournilhac, Leibler (2012)，《Metal-Catalyzed Transesterification for Healing and Assembling of Thermosets》，JACS 134:7664–7667：https://doi.org/10.1021/ja302894k
3. Röttger, Domenech, van der Weegen, Breuillac, Nicolaÿ, Leibler (2017)，《High-performance vitrimers from commodity thermoplastics through dioxaborolane metathesis》，Science 356(6232):62–65：https://www.science.org/doi/10.1126/science.aah5281
4. Denissen, Winne, Du Prez (2016)，《Vitrimes: permanent organic networks with glass-like fluidity》，Chemical Science（CANs 解离/缔合分类与交换化学综述）：https://pubs.rsc.org/en/content/articlepdf/2016/sc/c5sc02223a
5. 欧洲专利局 EPO (2015)，《French physicist Ludwik Leibler named European Inventor Award 2015 finalist for his work on vitrimers》：https://www.epo.org/en/news-events/press-centre/press-release/2015/451648
6. Capelot/Montarnal/Tournilhac/Leibler 2012 JACS 与 2011 Science 著录（GFP 法国聚合物研究组 Notice Montarnal）：https://www.gfp.asso.fr/wp-content/uploads/Notice_montarnal.pdf
7. Matter (2019)，《Malleable and Recyclable Thermosets: The Next Generation of Plastics》（环氧-酸 vitrimer 综述）：https://www.cell.com/matter/fulltext/S2590-2385(19)30219-X
8. 诺贝尔基金会化学奖名录（核查已获奖名单，避免与 2025 MOF、2024 蛋白设计等重复）：https://www.nobelprize.org/prizes/chemistry/

## 八、仓库结构（Repository Structure）

```
doubao-nobel-vitrimer-covalent-adaptable-networks-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要，与中文章节逐条对齐
├── Topic.lean        # Lean 4 开放命题占位 stub（sorry 未证）
├── lakefile.toml     # Lake 构建配置（lean_lib 名 NobelDaily）
├── lean-toolchain    # 工具链固定 leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 九、许可（License）

本仓库以 Apache-2.0 许可发布，仅作选题档案与形式化占位用途，不代表原创科研成果，不构成任何获奖预测。
