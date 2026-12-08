# 原子力显微镜（AFM）：探针—样品力探测与纳米尺度表面成像（Binnig–Quate–Gerber）

- 日期 / date: 2026-12-09 00:10 (Asia/Shanghai)
- 学科 / field: Physics（物理学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

扫描隧道显微镜（STM）依赖探针与样品之间的隧穿电流成像，只能测量导电样品；原子力显微镜（Atomic Force Microscope, AFM）则结合 STM 与触针轮廓仪（stylus profilometer）的原理，以探针—样品之间的机械力替代隧穿电流，从而在原子—纳米尺度表征导体、绝缘体乃至软物质与生物样品的表面。AFM 成为现代纳米科学在形貌、力学、电学、磁学等多模态表征上的通用平台。

**里程碑论文**：G. Binnig、C. F. Quate、Ch. Gerber，"Atomic Force Microscope"，*Physical Review Letters* 56(9):930–933，1986 年 3 月 3 日发表，DOI 10.1103/PhysRevLett.56.930。论文提出用 STM 方法测量小至 10⁻¹⁸ N 的力，并据此引入一种可在原子尺度研究绝缘体表面的新型显微镜；探针不损伤样品；初步空气环境结果给出约 30 Å 的横向分辨率与小于 1 Å 的垂直分辨率。该论文被引逾 1.5 万次。

**核心研究者**：

- **Christoph Gerber**：1942 年 5 月 15 日生于瑞士巴塞尔，巴塞尔大学物理系 titular professor em.（荣休名义教授）。他是瑞士国家纳米科学研究中心（NCCR Nanoscale Science）创始成员兼科学传播主任，并在巴塞尔大学瑞士纳米科学研究所（SNI）担任副主任逾 15 年；1966–2004 年任职于 IBM 苏黎世/吕施利孔研究室。他是 STM 与 AFM 的共同发明人，也是基于 AFM 技术的生化传感器共同发明人；发表 180 余篇同行评审论文，Web of Science 被引逾 5.1 万次；为美国物理学会（APS）、世界技术网络（WTN）与英国物理学会（IOP）会士。
- **Gerd Binnig**：IBM 苏黎世研究室；1986 年诺贝尔物理学奖已因 STM 与 Heinrich Rohrer 共享获奖（已获奖，本课题不将其列为候选）。
- **Calvin F. Quate**：斯坦福大学（兼 Xerox PARC）。

**原理与工作模式**：AFM 在微悬臂末端安装尖锐探针（早期为金刚石针尖）；探针逼近样品时，探针—样品间的范德华力、接触力、非接触力或轻敲（tapping）力使悬臂发生偏转，通常以激光束偏转法（optical lever）放大检测。系统可在超高真空、大气与生理液体等不同环境下工作；除形貌外，还可衍生导电 AFM、磁力显微镜、纳米力学/峰力定量成像与 AFM 生化传感器等通道。

**主要荣誉**：2016 年 Gerber 与 Binnig、Quate 共获 Kavli 纳米科学奖（表彰 AFM）；Gerber 于 2012 年 2 月获《Nature》终身成就奖，2023 年获世界文化理事会阿尔伯特·爱因斯坦科学奖；2024 年入选科睿唯安引文桂冠（Citation Laureate），获奖理由为「原子力显微镜的发明与应用」（for invention and application of atomic force microscopy）。

截至本轮调研，AFM 这一仪器方向本身尚未获得诺贝尔物理学奖。

## 待解命题

本仓库记录的开放目标不是复述 AFM 既有工程结论，而是把力探测—成像链条中的标定与反演关系形式化为待核验命题：

1. **力—偏转—位移标定**：给定悬臂刚度 k 与探针—样品力谱，悬臂偏转与法向力之间的映射如何刻画；可形式化的开放问题是：在热噪声、机械漂移与接触/非接触/轻敲不同模式下，力标定成立的条件，以及由此可达的垂直与横向分辨率边界。
2. **多模态信号反演**：在形貌之外，AFM 提取力学、电学、磁学性质的各可观测通道，其信号与局域材料性质之间满足何种定量反演关系；可形式化的开放问题是：各通道反演的适定性、不确定性与可区分性边界。

仓库内 Topic.lean 仅以 stub 形式记录上述命题，证明目标以 sorry 标记，未完成证明。

## 预期贡献

- 理论层面：把探针—样品相互作用、悬臂力学与信号检测还原为可分析的力—偏转—信号映射，为扫描探针显微学的分辨率与灵敏度极限提供形式化基础。
- 应用层面：AFM 平台被用于半导体计量、材料表面形貌与缺陷分析、生物大分子与活细胞成像、软物质力学表征以及生化传感等实践领域；相关多模态通道服务于器件研发与质量控制。
- 形式化层面：若后续在 Lean 4 / Mathlib 中对力—偏转映射的标定条件、或多通道信号反演的适定性与不确定性给出严格陈述与证明，可作为扫描探针测量与纳米表征命题形式化的示范案例。

## 局限与风险

- 选题性质：「有望获奖」是基于公开研究热度、引文影响力与既有里程碑（2016 Kavli 纳米科学奖、2024 科睿唯安引文桂冠、2012《Nature》终身成就奖、2023 爱因斯坦科学奖等）的判断，不构成获奖预测，也不代表本仓库拥有原创科研成果。
- 年代与授奖惯例：AFM 发明于 1986 年，距今已四十年；诺贝尔物理学奖历史上对衍生仪器的补授较为谨慎，且 Binnig 已因 STM 获奖。AFM 达到原子分辨率也晚于 STM（据 Nature Nanotechnology 回顾约晚 8 年）。Kavli 奖、引文桂冠等荣誉不等同于诺贝尔奖。
- 证据边界：AFM 的分辨率与力灵敏度高度依赖工作模式、环境介质、探针状态与标定流程；本课题记录的是研究主线与待核验命题，不对任何具体仪器的分辨率、灵敏度或成像性能作实证断言。
- 重叠与避让：1986 年 Binnig/Rohrer（STM）与 Ruska（电子显微镜）已获奖；2024 年 Hopfield/Hinton（神经网络机器学习）、2023 年阿秒脉冲、2022 年纠缠光子、2021 年 Parisi（无序与涨落）均已获奖，本课题不将其列为候选；本课题聚焦 AFM 的探针—样品力探测显微学，与已覆盖的光学相干断层扫描（OCT）、XFEL 串行飞秒晶体学等成像方向在物理原理上相区别。
- 工具链边界：云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。

## 关键资料 References

1. American Physical Society: Binnig, G.; Quate, C. F.; Gerber, Ch., "Atomic Force Microscope", *Phys. Rev. Lett.* 56, 930–933 (1986), DOI 10.1103/PhysRevLett.56.930（结合 STM 与触针轮廓仪；可测力小至 10⁻¹⁸ N；绝缘体原子尺度表面；横向约 30 Å、垂直 <1 Å）。 — https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.56.930
2. Christoph Gerber curriculum vitae, University of Basel（巴塞尔大学荣休名义教授；IBM 1966–2004；STM/AFM 共同发明人；180+ 论文；2016 Kavli；2023 爱因斯坦科学奖；2024 引文桂冠；APS/WTN/IOP Fellow）。 — https://cantileversensors.unibas.ch/ChGerber/CV.html
3. Clarivate: Citation Laureates 2024 — Physics, Christoph Gerber, University of Basel, "for invention and application of atomic force microscopy"。 — https://ir.clarivate.com/news-events/press-releases/news-details/2024/Clarivate-Reveals-Citation-Laureates-2024/default.aspx
4. The Kavli Prize: Christoph Gerber autobiography（1966 年加入 IBM 研究室；与 Rohrer 合作；STM 与 AFM 经历）。 — https://www.kavliprize.org/christoph-gerber-autobiography
5. University of Basel, Swiss Nanoscience Institute: "Christoph Gerber — a life devoted to the nanosciences"（2016 年与 Binnig、Quate 共获 Kavli 纳米科学奖；2012 年《Nature》终身成就奖）。 — https://nanoscience.unibas.ch/en/news/details/christoph-gerber-ein-leben-fuer-die-nanowissenschaften/
6. Nature Nanotechnology 编辑部回顾（2016）：AFM 由 Binnig、Quate、Gerber 于 1986 年 3 月发表；STM 早五年；AFM 达到原子分辨率约晚 8 年。 — https://www.nature.com/articles/nnano.2016.64
7. Gerber 等综述："Atomic force microscopy from nanoscale imaging to holistic exploration"（悬臂力探测；超高真空到生理液体环境；半导体计量与多模态表征）。 — https://www.cantileversensors.unibas.ch/ChGerber/Publications_files/s42254-026-00956-3.pdf

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：英文摘要，与中文章节逐条对齐。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily；candidateStatement 与 theorem candidate，sorry 为开放目标）。
- lakefile.toml：Lake 项目配置，defaultTargets 与 lean_lib 名为 NobelDaily。
- lean-toolchain：固定工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 .lake 构建目录、olean/ilean 中间文件与 lake-manifest.json。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档采用 Apache-2.0 许可；References 节所列著作与论文版权归原作者与出版方所有。
