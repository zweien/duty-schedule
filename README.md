# duty-schedule

一个 [Claude Code](https://docs.claude.com/en/docs/claude-code) skill，用自然语言操作 [值班排班系统](https://github.com/zweien/scheduling)（`zweien/scheduling`）——查询值班、换班、统计（含节假日）、导出值班表。无需手写 curl。

> 本仓库本身就是这个 skill：根目录即 skill 内容（`SKILL.md` + `scripts/` + `assets/`）。

## 能力示例

在安装了本 skill 的 Claude Code 会话里直接说：

- 「查一下本周谁值班」
- 「把下周三的值班换成张三」
- 「统计今年每个人值班几次、节假日值班几次」
- 「导出本月值班表」

skill 会通过 `scripts/api.sh` 调用值班系统的 REST API（Bearer 鉴权）。

## 安装

把本仓库克隆到 Claude Code 的 skills 目录（用户级或项目级均可），**目录名需为 `duty-schedule`**（与 `SKILL.md` 的 `name` 一致）：

```bash
# 用户级（所有项目可用）
git clone https://github.com/zweien/duty-schedule.git ~/.claude/skills/duty-schedule

# 或项目级（仅某个项目）
git clone https://github.com/zweien/duty-schedule.git <project>/.claude/skills/duty-schedule
```

## 配置

在 skill 目录下创建 `.env`（已被 `.gitignore` 忽略，不会提交）：

```bash
cd ~/.claude/skills/duty-schedule
cp assets/env.example .env
```

编辑 `.env`：

```dotenv
SCHEDULING_API_TOKEN=sch_xxxxxxxxxxxxxxxxxxxxxxxx   # 浏览器登录值班系统 → Token 管理页创建
SCHEDULING_BASE_URL=http://localhost:3000           # 线上：https://scheduling.zweien.xyz
```

> 查询 / 统计 / 导出用任意 token；**换班（PATCH）需要 admin 角色**的 token。

## 依赖

- `bash`、`curl`（`scripts/api.sh` 用到）
- 一个已部署的 [`zweien/scheduling`](https://github.com/zweien/scheduling) 实例（或本地 `bun dev`）
