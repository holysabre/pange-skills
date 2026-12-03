# pange-skills

我在多种 agent harness（Qoder / DeepSeek Harness 等）上用的需求工作流技能集：把「先分析、先拍板、再动手、必须验证」固化成三个可执行技能。规则来自实际项目里反复出现的卡点，不是通用 prompt 合集。

## 三个技能

| 技能 | 何时用 | 负责 |
|---|---|---|
| `pange-workflow` | 任何需求、缺陷、发版任务开始 | 判模式、九步闸门、并行与子代理规则、硬边界 |
| `pange-plan-docs` | 写事项、方案、验收、DDL、接口、前端设计 | B/P/D 清单、验收标准、任务纵切、方案九节、输入收集 |
| `pange-delivery` | 改完代码、验收、上线、交接、汇报 | 真实命令验证、两轴评审、提交、发布与跨会话交接 |

`pange-workflow` 是入口；另外两个是它在文档与交付阶段的展开，按 description 自动匹配，也可显式调用。

## 流程一句话

判模式（迭代 / 全新 / 热修缺陷 / 热修迭代）→ 只读分析 + 验收标准 → B/P/D 事项 → 拍板闭环 → 数据与接口设计 → 实现对照 → 验收 → 根因与复盘 → 批次提交。

| 模式 | 判据 | 关键不降级 |
|---|---|---|
| 迭代需求 | 有历史代码，改或加功能 | 全量 |
| 全新需求 | 基本无历史代码 | 架构与分层先定 |
| 热修缺陷 | 线上缺陷、立刻发版 | 根因证明、复现、回归、回滚 |
| 热修迭代 | 小功能快速发版 | 验收、真实产物、提交说明 |

## 使用

本机仓库工作树就是一个 harness 的 skills 目录（DSH 为 `~/.dsh/skills`，Qoder 为 `~/.qoder/skills`）。新机器上：

```bash
# 目标目录需为空，或先移走同名技能
git clone git@github.com:holysabre/pange-skills.git ~/.dsh/skills
```

无需注册，DSH 读取 `SKILL.md` 的 description 自动匹配。优先级：

> 本轮明确指令 > 仓库 README/AGENTS.md > pange-workflow > ponytail（只决定改多小）> 通用习惯

单文件小改与纯问答不走流程；说「直接改 / 别废话」进入快速模式（验证与不提交不降级），说「正常模式」关闭。

## 结构

```
pange-workflow/   SKILL.md + README.md
pange-plan-docs/  SKILL.md + README.md
pange-delivery/   SKILL.md + README.md
```

- `SKILL.md`：给 agent 执行的规则，含触发范围与「不适用」。
- `README.md`：给人看的导航，说明为什么存在、怎么触发、边界在哪，不复制规则全文。
- 单个 `SKILL.md` 超过 200 行才拆 `references/`，主文件只留索引与「何时读取」表。

本仓库只跟踪 `pange-*` 专属技能；同目录下的其他技能属于本机安装，未纳入版本控制。

## 可选增强（mattpocock/skills）

装了 `mattpocock/skills` 时，`pange-workflow` 的「外部技能挂载」表会在对应节点显式调用 `grilling`、`tdd`、`code-review`、`diagnosing-bugs` 等技能；未安装时全部降级为 pange 自带规则，流程不变。
验证锚点：`mattpocock/skills @ 793bb19`（2026-12-03）。

## 边界

默认停在未提交，用户明确说「提交」才提交。不 push、不建 PR、不改 TAPD/工单、不部署、不删数据、不改线上配置、不上传资料库——除非明确要求。

## 维护

- 规则只从实际返工、事故或反复卡点里加；一条能落地，不加口号，复盘新增注日期。
- 触发范围写进 description，并写清「不适用」，减少误触发。
- 改动先改 `SKILL.md`，再同步对应 `README.md`，两者不一致时以 `SKILL.md` 为准。
