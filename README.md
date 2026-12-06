# 企业管理实践的测量与实证经济学：World Management Survey 管理评分与企业生产率差异

- 日期 / date: 2026-12-06 23:08 (Asia/Shanghai)
- 学科 / field: 经济学（Economics）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

长期以来，经济学家观察到企业之间、国家之间存在巨大且持续的全要素生产率（TFP）差异，但缺乏在跨国、跨企业口径下一致可比的管理实践测量工具。Nicholas Bloom（斯坦福大学）与 John Van Reenen（伦敦政治经济学院 LSE / 麻省理工学院 MIT）等人发展了结构化访谈评分方法，并与 Raffaella Sadun 等合作建立 World Management Survey（WMS，世界管理调查）数据库。

里程碑研究 Bloom 与 Van Reenen（2007）发表于《经济学季刊》（Quarterly Journal of Economics, 122(4): 1351–1408），基于美国、英国、法国、德国 732 家中型制造企业的调查数据，将管理实践归纳为目标设定、监控测量、激励设计等维度；结果显示管理实践评分与企业生产率、盈利能力、Tobin's Q 及存活率显著相关；美国企业平均管理水平优于欧洲企业，各国国内均存在管理极差的长尾；弱产品市场竞争以及家族企业按长子继承制移交管理权，与较差的管理实践相关。

后续 WMS 扩展到多国、多行业（含制造业、医院、学校）。据 LSE 公开材料，早期四波（2004、2006、2009、2014）覆盖约 12,342 家企业、34 个国家；综述研究估计跨国与国内 TFP 差距中约有四分之一可由管理实践解释。相关延伸包括 Bloom、Sadun 与 Van Reenen 关于跨国企业组织方式与信息技术使用的研究（2012），以及 Scur、Sadun、Van Reenen、Lemos 与 Bloom 对 WMS 十八年经验的总结（2021）。

荣誉与机构背景（据公开资料）：Van Reenen 为 LSE Ronald Coase 讲席教授、MIT 数字经济倡议 Digital Fellow、创新与扩散计划（POID）主任，获 2009 年 Yrjö Jahnsson 奖（欧洲经济学界对 45 岁以下学者的最高荣誉，被视为欧洲版 Clark 奖章）、2011 年 Arrow 奖、2014 年欧洲投资银行奖、2016 年 OBE；Bloom 为斯坦福大学 William D. Eberle 经济学教授、SIEPR 高级研究员。本课题仅记录公开可核实的履历与奖项，不据此推断获奖概率。

## 待解命题

核心开放问题：在控制可观测企业与行业特征后，一致测量的管理实践与企业绩效（生产率、盈利、存活）之间的关联在多大程度上是因果性的？管理实践在多大程度上可作为一种可测量、可干预的“技术”，解释跨国与跨企业的 TFP 分布？

朴素表述：设企业 i 的管理实践评分 m_i（目标、监控、激励三维度合成），绩效 y_i（如生产率或利润率），可观测特征 X_i；待识别的是条件关联与可能的因果效应：

  y_i = α + β·m_i + γ′·X_i + ε_i

开放命题是：β 是否稳定为正、其因果识别是否成立，以及竞争、家族治理、人力资本、信息摩擦等因素如何通过 m_i 影响绩效。本仓库仅给出开放命题的形式化占位，不声称已证明该关系。

## 预期贡献

- 为企业层面生产率差异提供可量化、可跨国比较的管理实践度量，补充传统资本、劳动与技术投入之外的解释维度。
- 为政策与管理实践干预（竞争政策、公司治理、家族企业传承、人力资本与信息披露）提供实证评估基础。
- 为组织经济学、产业组织与劳动经济学之间的交叉研究提供结构化数据与识别框架。

## 局限与风险

- 观测数据中的管理—绩效关联存在自选择、反向因果与遗漏变量问题；横截面相关不等于因果，因果幅度仍依赖实验与准实验识别。
- 访谈评分依赖访谈员校准与企业披露质量，存在测量误差与行业/国家口径偏差。
- 管理实践与企业文化、人力资本、制度环境相互交织，难以完全分离；跨国比较受制度与产业结构干扰。
- 本课题为公开热度与影响力视角下的选题判断，不构成诺贝尔奖获奖预测，也不代表原创科研成果。

## 关键资料 References

1. Bloom, N., & Van Reenen, J. (2007). Measuring and Explaining Management Practices Across Firms and Countries. Quarterly Journal of Economics, 122(4), 1351–1408. https://ideas.repec.org/a/oup/qjecon/v122y2007i4p1351-1408..html
2. NBER Working Paper 12216 (May 2006), Bloom & Van Reenen. https://www.nber.org/papers/w12216
3. World Management Survey — Manufacturing published papers. https://worldmanagementsurvey.org/academic-research/manufacturing/published-papers/
4. Nicholas Bloom profile, Stanford. https://profiles.stanford.edu/nicholas-bloom
5. Nicholas A. Bloom bio, Stanford GSB. https://www.gsb.stanford.edu/faculty-research/faculty/nicholas-bloom?id=10493
6. John Van Reenen biography, LSE CEP. https://cep.lse.ac.uk/_new/People/person.asp?id=1358
7. John Van Reenen — Awards & Prizes. https://www.johnvanreenen.com/affiliations
8. Scur, D., Sadun, R., Van Reenen, J., Lemos, R., & Bloom, N. (2021). The World Management Survey at 18: lessons and the way forward. Oxford Review of Economic Policy, 37(2), 231–258. https://www.hbs.edu/faculty/Pages/item.aspx?num=62939
9. WMS survey deck: about 12,342 firms, 34 countries, waves 2004/2006/2009/2014 (LSE CEP). https://cep.lse.ac.uk/textonly/_new/staff/vanreenen/pdf/2015_11_13_stanford.pdf
10. Van Reenen management-practices reading list (Bloom, Sadun, Van Reenen 2012 QJE/AER), LSE slides. https://www.lse.ac.uk/assets/richmedia/channels/publicLecturesAndEvents/slides/20120528_1500_LSEGrowthCommissionEvidenceSession4_JVanreenen_sl.pdf
11. 2026 年经济学奖得主参照（Hall & Woodford，已获奖，本课题避让）. https://www.nobelprize.org/prizes/economic-sciences/2026/summary/

## 仓库结构

- README.md：中文课题摘要（本文件）
- README.en.md：英文课题摘要，与中文章节逐条对齐
- Topic.lean：Lean 4 开放命题占位（namespace NobelDaily，sorry 为未完成目标）
- lakefile.toml：Lake 构建配置，默认目标与 lean_lib 名为 NobelDaily
- lean-toolchain：Lean 工具链版本
- .gitignore：忽略构建产物
- CHANGELOG.md：版本变更记录（中英双语）

## 诚实边界与许可

- “有望获奖”是基于公开热度、影响力与既有里程碑成果的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。
- 本仓库不存储、不提交任何凭证（token、密码等）。
- 许可：Apache-2.0。
