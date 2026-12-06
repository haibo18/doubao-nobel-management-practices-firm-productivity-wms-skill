# Changelog / 变更记录

本项目遵循语义化版本号（Semantic Versioning）。
This project follows Semantic Versioning.

## [0.1.0] — 2026-12-06

### Added

- 初始课题仓库：企业管理实践的测量与实证经济学（World Management Survey 管理评分、目标/监控/激励实践与企业生产率、盈利、存活率关联；Bloom–Van Reenen–Sadun）。
- Initial topic repository: empirical economics of firm management practices (WMS scoring; targets/monitoring/incentives practices and firm productivity, profitability and survival; Bloom–Van Reenen–Sadun).
- 中英双语 README（README.md / README.en.md），章节逐条对齐。
- Bilingual READMEs (README.md / README.en.md), aligned section by section.
- Lean 4 开放命题占位 Topic.lean（namespace NobelDaily，sorry 为未完成目标，云端未编译验证）。
- Lean 4 open-conjecture stub Topic.lean (namespace NobelDaily; sorry marks an unfinished goal; not compiled or verified in the cloud).
- Lake 配置 lakefile.toml、工具链 lean-toolchain、.gitignore。
- Lake configuration lakefile.toml, toolchain lean-toolchain, and .gitignore.

### Notes

- “有望获奖”为公开热度与影响力视角下的选题判断，不构成获奖预测。
- The “potential laureate” framing is a selection judgement based on public visibility and influence; it is not a prize prediction.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。
- The cloud runtime has no Lean toolchain or Mathlib cache; a successful lake build is not guaranteed, and sorry does not mean the proof is complete.
