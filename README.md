# today-lean-analytics

```yaml
skill: lean-analytics
repo: https://github.com/AlibabaDamo888/today-lean-analytics
for: Today (todayai.cn) local skill
category: data
what: "精益分析：给创业公司挑一个唯一的北极星指标、定合理目标、判断一个数是「好」还是「差」、审一张看板——面向增长阶段的漏斗与留存分析。"
use_when:
  - "「我该盯哪个指标」「这个数算好吗」「看板怎么精简」"
not_for:
  - "财务核算（用 founder-cfo）"
  - "大数据 BI 搭建"
triggers:
  - "该盯哪个指标"
  - "这个数据算好还是差"
  - "看板怎么精简"
  - "北极星指标"
skill_path: ~/.today/skills/user/lean-analytics/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-lean-analytics.git ~/.today/skills/user/lean-analytics
commands:
  - "读 references/upstream-skill.md 的完整流程（wondelai/skills）"
input: "业务模式、当前数据/看板"
output: "北极星指标 + 看板精简建议"
runtime: "纯提示词"
upstream: https://github.com/wondelai/skills
upstream_stars: "4,373"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wondelai/skills](https://github.com/wondelai/skills)（2026-12-28：4,373 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-lean-analytics.git ~/.today/skills/user/lean-analytics
```

说「帮我看看该盯哪个指标，现在这些数据算好还是差」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/business-model-metrics.md
references/case-studies.md
references/five-stages.md
references/good-metrics.md
references/omtm.md
references/upstream-skill.md
```

## 致谢

- 上游：[wondelai/skills](https://github.com/wondelai/skills)

## 许可证

MIT，见 `LICENSE`。
