# pange-skills

把「先分析、先拍板、再动手、必须验证」固化成一套可执行的需求工作流，适用于 Qoder、DeepSeek Harness 等 agent harness。规则来自实际项目里反复出现的卡点，不是通用 prompt 合集。

## 三个技能

| 技能 | 何时用 | 负责 |
|---|---|---|
| `pange-workflow` | 任何需求、缺陷、发版任务开始 | 判模式、九步闸门、首句目标、项目卡、B/N 问题预算、按端派发、并行与子代理（修复轮 fresh）、复盘强制、外部技能挂载、硬边界 |
| `pange-plan-docs` | 写项目卡、事项、方案、验收、DDL、接口、前端设计、文档瘦身 | 项目卡七字段、B/N 问题预算、B/P/D 清单、需求深化、双形状方案、验收标准、任务卡（Interfaces / Expected）、方案九节、agent-facing 文档规则 |
| `pange-delivery` | 改完代码、验收、评审、上线、交接、汇报、清理注释 | 验证门禁、项目验证技能、性能七问、影响面证明、对抗评审、测试取舍、决策流水、两轴评审分级（默认不写人日）、注释审计、提交、发布与跨会话交接 |

`pange-workflow` 是入口；另外两个按 description 自动匹配，也可显式调用（如 `/pange-workflow`）。

## 流程一句话

读项目卡 → 判模式（迭代 / 全新 / 热修缺陷 / 热修迭代）→ 只读分析 + 需求深化 + B/N 问题预算 + 验收标准 → B/P/D 事项 → 拍板闭环 → 双形状方案 + 数据与接口设计 → 任务纵切与按端派发（评审分级、进度台账、决策流水）→ 验证技能与真实产物验收（测试取舍、影响面证明、对抗评审）→ 根因与复盘强制 → 批次提交。

| 模式 | 判据 | 关键不降级 |
|---|---|---|
| 迭代需求 | 有历史代码，改或加功能 | 全量 |
| 全新需求 | 基本无历史代码 | 架构与分层先定 |
| 热修缺陷 | 线上缺陷、立刻发版 | 根因证明、复现、回归、回滚 |
| 热修迭代 | 小功能快速发版 | 验收、真实产物、提交说明 |

## 硬机制

| 机制 | 落点 | 作用 |
|---|---|---|
| 需求深化四问 | `pange-plan-docs` | 把任务改深，不扩范围 |
| 两个形状 | `pange-plan-docs` | 写代码前比较两种设计，不抛光第一个 |
| 项目验证技能 | `pange-delivery` | 把「怎么证明 app 真的工作」脚本化 |
| 性能七问 | `pange-delivery` | 数字可信才写结论 |
| 复盘强制 | `pange-workflow` | 重复错误按最高层修，检查要在旧错上变红 |
| 影响面证明 | `pange-delivery` | 小 diff 找一条安全事实并用运行证明，不交「我觉得安全」 |
| 对抗评审 | `pange-delivery` | 2 个不同模型对手，只留可复现 finding |
| 测试取舍 | `pange-delivery` | 宁可不加，也不加坏测试；不划算换可执行检查 |
| 决策流水 | `pange-workflow` + `pange-delivery` | 长任务追加 `decisions.tsv`，回来能核对 |
| 首句目标 | `pange-workflow` | 开工第一句复述目标与最小改动，再报模式/派发面 |
| 项目卡 | `pange-workflow` + `pange-plan-docs` | 先读 AGENTS.md / docs/pange/profile.md；项目差异只进卡，不写进全局技能 |
| 问题预算 | `pange-plan-docs` | 每题标 B/N，B 只停受影响分支，同一问题最多追问一次，问题成批问 |
| 评审不写人日 | `pange-delivery` | 默认只给做 / 不做 / 后置 + 优先级 + 依赖 + 风险 + 验证方式 |

部分机制参考 Lauren Tan（poteto）的 pstack（MIT License），按 pange 的闸门与 Lead 边界改造。

## 安装

### 方式一：git clone（DSH / 任意 harness）

技能目录就是一个普通目录，把仓库放进 harness 的 skills 路径即可：

```bash
# DSH
git clone git@github.com:holysabre/pange-skills.git ~/.dsh/skills

# Qoder（全局）
git clone git@github.com:holysabre/pange-skills.git ~/.qoder/skills
```

目标目录需为空，或先把同名技能移走。

### 方式二：skills CLI（Qoder 等）

```bash
npx skills add holysabre/pange-skills -s '*' -g -a qoder --copy -y
```

- `-g` 装到用户级（Qoder 为 `~/.qoder/skills`）；项目级去掉 `-g`（`.qoder/skills`）。
- `-a` 按 harness 换 agent 名；Windows 建议保留 `--copy`，避免符号链接权限问题。
- 更新：`npx skills update -g`；clone 方式则 `git pull`。

无需注册：harness 读取 `SKILL.md` 的 description 自动匹配触发。

## 推荐配套：mattpocock/skills

pange 把「执行器」环节交给成熟技能，自己只保留流程与闸门。**推荐安装** [`mattpocock/skills`](https://github.com/mattpocock/skills)，`pange-workflow` 会按「外部技能挂载」表在对应节点显式调用：

| pange 节点 | 调用的技能 | 用在什么时候 |
|---|---|---|
| 拍板 | `grilling` | 待拍板项 ≥3 或决策相互依赖 |
| 接口 / 术语 | `codebase-design`、`domain-modeling` | 模块边界有争议、术语冲突或需沉淀 ADR |
| 实现 | `tdd` | 有测试框架、测试路径便宜明确的迭代 / 全新需求 |
| 评审 | `code-review` | 跨模块 / 动数据 / 改契约的大改 |
| 缺陷 | `diagnosing-bugs` | 偶发、难复现、回归类缺陷 |
| 复盘 | `retro` | 会话级复盘 |

安装（Qoder 全局示例）：

```bash
npx skills add mattpocock/skills -s '*' -g -a qoder --copy -y
```

- **可选依赖**：不装也能完整跑，所有节点自动降级为 pange 自带规则；装了只是增强，流程不变。
- 只挂载上表技能；`to-spec`、`to-tickets`、`handoff`、`implement-spec` 是手动专用技能，不挂载。
- 同一个 agent 只装一种分发方式（skills CLI 或插件），避免同名技能重复。
- 验证锚点：`mattpocock/skills @ 793bb19`（2026-12-03）；技能名不存在时按未安装处理。

## 使用

优先级：

> 本轮明确指令 > 仓库 README/AGENTS.md > pange-workflow > ponytail（只决定改多小）> 通用习惯

- 纯问答与只读分析不走流程；实现任务点明端就派给对应成员，Lead 不亲自写。
- 说「直接改 / 别废话」进入快速模式：跳过方案确认，仍按端派发；验证与「不提交」不降级。
- 说「正常模式」关闭本流程。
- 拍板未闭环不写业务代码；默认停在未提交，用户明确说「提交」才提交。

## 结构

```
pange-workflow/   SKILL.md + README.md + references/correct.md       工作流入口：模式、闸门、首句目标、并行/子代理、复盘强制
pange-plan-docs/  SKILL.md + README.md                                文档与设计：需求深化、双形状、事项、验收、DDL、接口
pange-delivery/   SKILL.md + README.md + references/verify-skill.md   验收与交付：验证技能、性能七问、影响面、对抗评审、测试取舍、决策流水、评审、提交、交接
```

- `SKILL.md`：给 agent 执行的规则，含触发范围与「不适用」。
- `README.md`：给人看的导航，说明为什么存在、怎么触发、边界在哪，不复制规则全文。
- `references/`：长模板与清单，`SKILL.md` 只留何时读取与硬规则。
- 两者不一致时以 `SKILL.md` 为准；单个 `SKILL.md` 超过 200 行或装不下长清单时拆 `references/`。

本仓库只跟踪 `pange-*` 专属技能；同目录下的其他技能属于本机安装，未纳入版本控制。

## 边界

默认停在未提交，用户明确说「提交」才提交。不 push、不建 PR、不改 TAPD/工单、不部署、不删数据、不改线上配置、不上传资料库——除非明确要求。

## 维护

- 规则只从实际返工、事故或反复卡点里加；一条能落地，不加口号，复盘新增注日期。
- 触发范围写进 description，并写清「不适用」，减少误触发。
- 改动先改 `SKILL.md`，再同步对应 `README.md`。
- pange 自身文档按 no-prose 原则维护：能编码的不写成散文；不能编码的才留；改完记 before→after 字节，量化消融按需。
