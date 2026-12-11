# 报告工作台 — 调度与元素交付 Skill

提示词型 skill（无脚本）：定义行业报告产品线中「调度 Agent + 可选研究元素交付」的角色契约。它不包含 20 页必写报告的生成引擎——引擎是外部对接方，本 skill 的产出通过 `page-fragment.json` 的合并契约接入；本体负责判定可选元素的可写性，并按元素定义产出 960×540 红灰单页。

## 工作方式

- **调度**：读元素 `element.json`（适用条件、数据需求、重叠声明、建议位置）→ 跑 `--assess-only` → 读 `assessment.json` → 按 verdict 三态出候选清单：
  - `recommended` 进候选清单并默认勾选
  - `optional` 进清单、默认不勾选并展示理由
  - `not_applicable` 不进清单，理由留档
- **制作**：元素被用户选定后，按 Research → Analysis → Delivery 产出五件套：`page.html`、`page-fragment.json`、`assessment.json`、`validation.json`、`analysis.json`
- **验收**：脚本字段校验 → 研究语义复核（人工）→ 浏览器三视口（960/1100/1440）视觉验收；JSON 校验通过 ≠ 视觉验收通过

## 配套元素仓库

- [scenario-depth-element](https://github.com/Gnomeshgh0714/scenario-depth-element) — 场景化应用深度（三轴矩阵单页，可安全追加为 P21）
- [industry-cluster-element](https://github.com/Gnomeshgh0714/industry-cluster-element) — 产业集群分布（分省地图单页）

## 去品牌化说明（2026-12-11）

本仓库由内部研究报告工作台的同名 skill 去品牌化而来：`leadleo-` 前缀、机构名、内部团队称呼已移除或泛化；两个配套元素名称改为其对应发布仓库名。本 skill 为纯提示词定义，无可执行代码与回归测试——元素级的质量校验与自测在配套元素仓库内。
