# RIG-I/MDA5–MAVS 胞质 RNA 病毒传感轴：DExD/H-box 解旋酶模式识别、5'-三磷酸 RNA 配体与线粒体抗病毒信号

- **日期 / Date:** 2026-12-14 07:10 (Asia/Shanghai)
- **学科 / Field:** 生理学或医学（先天免疫 / 病毒识别）
- **状态 / Status:** Open — formal statement, NOT proved（开放命题，仅形式化占位，未完成证明）
- **课题英文:** The RIG-I/MDA5–MAVS cytosolic RNA-virus sensing axis: DExD/H-box helicase pattern recognition, the 5'-triphosphate RNA ligand, and mitochondrial antiviral signaling (Yoneyama–Fujita 2004; Kato–Akira 2006; MAVS/IPS-1/VISA/Cardif four-group identification 2005; Hornung–Pichlmair 2006)

> 诚实边界（必读）：本仓库记录一个「有望获诺贝尔奖」的公开候选课题。「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 1. 研究背景

哺乳动物先天免疫需要在不依赖适应性免疫的数小时内识别入侵病原的保守分子特征（PAMP）并启动抗病毒干扰素应答。病毒 RNA 在复制过程中会产生宿主细胞正常 mRNA 所没有的结构特征：5′-三磷酸末端（5′-ppp，病毒聚合酶直接起始转录遗留）、缺乏 5′ 帽与核苷修饰的双链 RNA（dsRNA）、长双链复制中间体。早期已知膜上的 Toll 样受体（TLR3/7/8）在内体腔室识别部分病毒核酸，但胞质中是否存在另一套独立的 RNA 感受器、宿主如何把「自身加工成熟 RNA」与「病毒未加工 RNA」区分开，长期不清楚。

2004 年，日本京都大学病毒研究所 **藤田尚志（Takashi Fujita）** 团队经 cDNA 表达克隆筛选，鉴定出 **RIG-I（retinoic acid-inducible gene I，Ddx58）** 为胞质 dsRNA 诱导干扰素-β 的关键 DExD/H-box RNA 解旋酶感受器；随后与阪大 **审良静男（Shizuo Akira）** 团队合作，确立 RIG-I 样受体（RLR）家族——RIG-I、MDA5、LGP2——分工识别不同 RNA 病毒，并由 2005 年四个独立实验室同时鉴定的线粒体衔接子 **MAVS（又名 IPS-1/VISA/Cardif）** 把信号传到 TBK1–IRF3/IRF7 与 NF-κB，诱导 I 型干扰素与抗病毒刺激基因（ISG）。2006 年两组独立证明 RIG-I 的真正配体是病毒 RNA 的 **5′-三磷酸末端**，而非笼统的 dsRNA，从而解释了自我/非我区分的分子基础。

## 2. 关键研究者与机构

- **Takashi Fujita（藤田尚志）**，京都大学大学院生命科学研究科 / 病毒研究所（Institute for Virus Research, Kyoto University），RIG-I 发现的通讯作者；一作 **Mitsutoshi Yoneyama（米山光俊）**。
- **Shizuo Akira（审良静男）**，大阪大学微生物病研究所（Research Institute for Microbial Diseases, Osaka University）Host Defense 部门，IPS-1 共同作者与 RIG-I/MDA5 分工敲除研究共同通讯；Hiroki Kato、Osamu Takeuchi、Taro Kawai 为其团队核心成员。
- **MAVS 衔接子 2005 年四组独立发现（并列，非单一发明人）**：
  - Rashu B. Seth, Lijun Sun, Chin-Kai Ea, **Zhijian J. Chen（陈志坚）**，UT Southwestern，*Cell*（唯一定位线粒体外膜）；
  - Taro Kawai, K. Takahashi, S. Sato, …, Shizuo Akira，*Nature Immunology*（IPS-1）；
  - L. G. Xu, Y. Y. Wang, K. J. Han, L. Y. Li, Z. Zhai, **Hong-Bing Shu（舒红兵）**，武汉大学，*Molecular Cell*（VISA）；
  - Etienne Meylan, J. Tschopp 等，洛桑大学，*Nature*（CARDIF，并证明被 HCV NS3/4A 蛋白酶切割）。
- 配体识别：Veit Hornung & Gunther Hartmann（波恩大学）；Andreas Pichlmair & Caetano Reis e Sousa（牛津/伦敦 Crick）。

## 3. 里程碑论文与证据

1. **Yoneyama, Kikuchi, Natsukawa, Shinobu, Imaizumi, Miyagishi, Taira, Akira & Fujita (2004)**，*Nature Immunology* 5(7):730–737，DOI 10.1038/ni1087：经 cDNA 文库对 poly(I:C) 诱导 IRF 报告的功能筛选，发现 RIG-I 为含双 CARD 的 DExD/H-box RNA 解旋酶；解旋酶 ATP 酶活性负责 dsRNA 信号，CARD 向下游转导，激活 NF-κB 与 IRF-3，诱导 I 型干扰素。
2. **Yoneyama, Kikuchi, Matsumoto, Imaizumi, Miyagishi, Taira, Foy, Loo, Gale, Akira & Fujita (2005)**，*Journal of Immunology* 175(5):2851–2858，DOI 10.4049/jimmunol.175.5.2851：系统比较 RIG-I、MDA5、LGP2 三个 DExD/H-box 解旋酶在抗病毒先天免疫中的共享与独特功能，确立 RLR 家族。
3. **Kato, Takeuchi, Sato, Yoneyama, Yamamoto, Matsui, Uematsu, Jung, Kawai, Ishii, Yamaguchi, Otsu, Tsujimura, Koh, Reis e Sousa, Matsuura, Fujita & Akira (2006)**，*Nature* 441:101–105：RIG-I 与 MDA5 基因敲除小鼠证明二者差异化识别——RIG-I 识别副粘病毒、水泡性口炎病毒（VSV）、日本脑炎病毒、流感病毒等，MDA5 特异识别小核糖核酸病毒（如脑心肌炎病毒 EMCV）。
4. **MAVS/IPS-1/VISA/Cardif（2005，四组同期独立）**：
   - Seth, Sun, Ea & Chen (2005)，*Cell* 122(5):669–682，DOI 10.1016/j.cell.2005.08.012：鉴定 MAVS（mitochondrial antiviral signaling），N 端 CARD、C 端跨膜域锚定于线粒体外膜，位于 RIG-I 下游、IRF3/NF-κB 磷酸化上游，RNA 干扰沉默后病毒复制失控；
   - Kawai et al. (2005)，*Nature Immunology* 6(10):981–988（IPS-1）；
   - Xu, Wang, Han, Li, Zhai & Shu (2005)，*Molecular Cell* 19:727–740（VISA）；
   - Meylan et al. (2005)，*Nature* 437:1167–1172（CARDIF），并证明丙型肝炎病毒（HCV）NS3/4A 丝氨酸蛋白酶切割该衔接子使其脱离线粒体以逃逸免疫。
5. **Hornung, Ellegast, Kim, Brzózka, Jung, Kato, Poeck, Akira, Conzelmann, Schlee, Endres & Hartmann (2006)**，*Science* 314:994–997，DOI 10.1126/science.1132505：证明未帽化的 5′-三磷酸 RNA（3pRNA）才是 RIG-I 的配体，5′ 帽化或核苷修饰（真核转录后加工特征）废除识别，5′ 磷酸酶处理废除应答，5′-ppp RNA 直接结合 RIG-I。
6. **Pichlmair, Schulz, Tan, Näslund, Liljeström, Weber & Reis e Sousa (2006)**，*Science* 314:997–1001，DOI 10.1126/science.1132998：流感 A 病毒感染并不产生大量 dsRNA，RIG-I 由带 5′-磷酸的病毒基因组单链 RNA 激活，流感 NS1 蛋白与 RIG-I 结合拮抗该应答。

**前驱（诚实说明）**：干扰素（IFN）概念由 Isaacs & Lindenmann 1957 提出，TLR 膜识别通路由 Akira 等在 1990–2000 年代建立，均为独立前期工作；本课题聚焦胞质 RLR–MAVS 轴，不重复 TLR 与 cGAS-STING（胞质 DNA 传感，已单独收录）。

## 4. 应用场景与生产工艺

- **应用**：广谱抗病毒与疫苗佐剂。5′-ppp 短双链 RNA 作为 RIG-I 激动剂可作为广谱先天免疫佐剂/抗病毒先导，用于流感、新冠、RSV 等 RNA 病毒疫苗与肿瘤免疫激活；RIG-I 通路异常也与自身炎症、自身免疫（如 AGS 样 RIG-I 功能获得突变）和慢性感染相关，是抗炎/免疫调节靶点。
- **工艺要点（研究与试剂层面）**：
  1. 配体制备：体外转录（IVT）合成带 5′-三磷酸的短平端双链 RNA（3pRNA），以磷酸酶去磷酸化、5′ 帽化或核苷修饰作为阴性对照；
  2. 报告与读数：HEK293 等细胞转染 RIG-I 表达质粒 + IFN-β 启动子荧光素酶报告，测 IRF3/NF-κB 激活与 IFN-β 分泌；
  3. 遗传学验证：RIG-I/MDA5/MAVS 敲除或敲低细胞与小鼠，比较不同病毒（VSV、SeV、EMCV、流感）的 IFN 诱导差异；
  4. 结构与生化：纯化 RIG-I 解旋酶/CTD 与 5′-ppp dsRNA 复合物，测 ATP 酶、结合亲和力与构象变化；
  5. 临床转化：RIG-I 激动剂多以合成 RNA 配体或脂质体递送进入早期佐剂/抗肿瘤试验，需控制全身 IFN 过度释放的细胞因子风险。

## 5. 待解命题（定性档案，非单一可证定理）

在给定病毒 RNA 样本下，能否建立定量的自我/非我判据：把 5′-磷酸化状态、末端平端/突出、双链长度、核苷修饰与二级结构，系统映射到 RIG-I 与 MDA5 的区分激活阈值，并刻画 MAVS 在线粒体/过氧化物酶体/MAM 膜上的聚集（prion-like 聚合）如何定量放大到 TBK1–IRF3 与 NF-κB 双通路的 IFN 输出，解释病毒（NS1、NS3/4A、V 蛋白）如何在分子层面打断该轴。

## 6. 预期贡献

- 阐明胞质 RNA 病毒识别的分子签名（5′-ppp、平端短 dsRNA、长 dsRNA 分工），补齐与 TLR（内体）、cGAS-STING（胞质 DNA）并列的第三条先天免疫核酸传感轴；
- 为广谱抗病毒佐剂、疫苗与自身炎症疾病提供可靶向的受体—衔接子框架；
- 揭示线粒体在代谢之外作为抗病毒信号平台的新角色。

## 7. 局限与风险

- 「有望获奖」为公开热度与影响力选题判断，**不预测获奖、非原创成果**；本方向无单独 Clarivate 引文桂冠背书（2025 引文桂冠 cGAS-STING 属胞质 DNA 轴，已单独收录，授词未覆盖 RLR），Fujita、Akira、Chen、Shu、Tschopp 迄今均未因本轴获诺贝尔生理学或医学奖。
- MAVS 衔接子由 2005 年四个实验室同期独立命名（MAVS/IPS-1/VISA/Cardif），贡献分散、单一得主归属难预判；Chen ZJ 另以 cGAS-STING 闻名，本仓仅将其列为 MAVS 共同发现者之一，不并入 DNA 轴叙事。
- RIG-I 配体从「dsRNA 笼统」修正为「5′-ppp 平端短 dsRNA」、MDA5 识别长 dsRNA/核苷修饰规避等细节仍有结构与物种层面争论；病毒拮抗机制多样。
- RIG-I 激动剂全身诱导 IFN 有细胞因子风暴与自身炎症风险，临床剂量与递送未成熟。
- `candidateStatement` 为占位 True、`sorry` 未完成证明，云端无 Lean/Mathlib，不保证 lake build。

## 8. 关键资料 References

- Yoneyama, Kikuchi, Natsukawa, Shinobu, Imaizumi, Miyagishi, Taira, Akira & Fujita 2004, *Nature Immunology* 5:730–737, DOI 10.1038/ni1087（RIG-I 发现）— https://www.nature.com/articles/ni1087
- Yoneyama et al. 2005, *Journal of Immunology* 175:2851–2858, DOI 10.4049/jimmunol.175.5.2851（RIG-I/MDA5/LGP2 家族）
- Kato et al. 2006, *Nature* 441:101–105（RIG-I vs MDA5 敲除小鼠分工）
- Seth, Sun, Ea & Chen 2005, *Cell* 122:669–682, DOI 10.1016/j.cell.2005.08.012（MAVS，唯一定位线粒体）— https://www.cell.com/fulltext/S0092-8674(05)00816-0
- Kawai et al. 2005, *Nature Immunology* 6:981–988（IPS-1）；Xu et al. 2005, *Molecular Cell* 19:727–740（VISA）；Meylan et al. 2005, *Nature* 437:1167–1172（CARDIF/HCV NS3/4A 切割）
- Hornung et al. 2006, *Science* 314:994–997, DOI 10.1126/science.1132505（5′-ppp RNA 为 RIG-I 配体）— https://www.science.org/doi/10.1126/science.1132505
- Pichlmair et al. 2006, *Science* 314:997–1001, DOI 10.1126/science.1132998（流感 ssRNA 5′-磷酸激活 RIG-I，NS1 拮抗）— https://www.science.org/doi/10.1126/science.1132998
- Clarivate Citation Laureates 2025 官方新闻稿（cGAS-STING 组，DNA 轴，划界参考）— https://ir.clarivate.com/news-events/press-releases/news-details/2025/Clarivate-Unveils-Citation-Laureates-2025---Highlighting-Nobel-Class-Research-with-Global-Impact/default.aspx
- Kato & Fujita, "Cytoplasmic Viral RNA Sensors: RIG-I-Like Receptors" 综述（PMC7151769）— https://pmc.ncbi.nlm.nih.gov/articles/PMC7151769/

## 9. 仓库结构

```
doubao-nobel-rig-i-mavs-rna-viral-sensing-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 与中文章节逐条对齐的英文版
├── Topic.lean         # Lean 4 开放命题 stub（namespace NobelDaily, sorry 未证）
├── lakefile.toml     # lake 配置，lean_lib NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md       # 0.1.0 初始条目（中英双语）
```

## 10. 许可 License

本仓库内容采用 **Apache License 2.0**。This repository is licensed under
the Apache License 2.0. 仅供公开课题记录与研究追踪，不构成医疗或投资建议。
