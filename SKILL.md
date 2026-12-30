---
name: lean-analytics
description: "精益分析：给创业公司挑一个唯一的北极星指标、定合理目标、判断一个数是「好」还是「差」、审一张看板——面向增长阶段的漏斗与留存分析。用户说「该盯哪个指标」时用。"
metadata:
  version: "today.1"
  today:
    category: data
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# lean-analytics（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「我该盯哪个指标」「这个数算好吗」「看板怎么精简」
- **不用**：财务核算（用 founder-cfo）
- **不用**：大数据 BI 搭建

## 怎么做

1. 业务类型 → 合适的指标体系（上游给了各种商业模式对应表）。
2. 定 1 个北极星 + 2–3 个支撑指标；给判断标准（好/一般/差）。
3. 审现有看板：删掉不指向决策的指标。

## 规则

- 指标必须能指导动作。
- 定数与判断标准要有依据。
