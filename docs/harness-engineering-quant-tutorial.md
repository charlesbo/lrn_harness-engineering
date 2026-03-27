# Harness Engineering × 量化交易策略研发 完全教程

> 本教程由全球顶级 AI Agent 工程实践总结而成，教你如何系统运用 Harness Engineering 的六大配置杠杆，结合 GitHub Copilot CLI 完成量化交易策略研发。

---

## 第一课：核心概念 — 什么是 Harness Engineering

### 核心公式

```
coding agent = AI model + harness（线束/框架）
```

你用的 Copilot CLI 里的 AI 模型（如 Claude Opus 4.6）就像一个极其聪明的大脑。但大脑再聪明，如果**没有正确的工具、记忆、规则和反馈机制**，它也会犯错、遗忘、跑偏。

**Harness** 就是围绕模型的所有配置层，包括：

| 配置杠杆 | 作用 | 量化交易场景 |
|----------|------|-------------|
| **AGENTS.md** | 项目指令注入系统提示 | 告诉 Agent 你的策略架构、数据格式、代码规范 |
| **Skills** | 渐进式知识披露 | 策略开发、回测、数据处理的专业技能包 |
| **Sub-Agents** | 上下文隔离/防火墙 | 研究子任务不污染主线程 |
| **MCP Servers** | 外部工具集成 | 连接行情API、数据库、GitHub |
| **Hooks** | 自动化控制流 | 每次修改后自动跑类型检查/测试 |
| **Back-Pressure** | 自我验证机制 | Agent 能自己跑回测验证策略正确性 |

### 关键原则（来自实战经验）

- ❌ 不要一开始就设计完美 harness，先跑起来
- ✅ 每次 Agent 犯错，就工程化一个解决方案让它不再犯
- ❌ 不要装太多 MCP 工具/Skills（"工具过多"会降低性能）
- ✅ Less is more — 指令要精简、普适

### Harness Engineering 的起源

**Harness Engineering** 由 [Viv Trivedy](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) 提出，描述的是**利用编码代理的配置点来定制和提升输出质量与可靠性**的实践。

正如 [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey#step-5-engineer-the-harness) 所说：

> 每当你发现代理犯了一个错误，你就花时间工程化一个解决方案，使得代理再也不会犯同样的错误。

它是 **Context Engineering**（上下文工程）的子集 — 专注于通过 harness 配置点来精心管理编码代理的上下文窗口。

---

## 第二课：AGENTS.md 工程 — 项目大脑的核心配置

这是**最重要的第一步**。Copilot CLI 启动时会自动读取项目根目录的 `AGENTS.md`（或 `CLAUDE.md`）。

### 2.1 编写原则（基于 ETH Zurich 研究和实战）

ETH Zurich 发表了一项[测试 138 个 agentfile 的研究](https://arxiv.org/abs/2602.11988)，发现：

- LLM 自动生成的 agentfile **反而降低**性能，同时增加 20%+ 成本
- 人工编写的只帮助约 4%
- Agent 处理指令文件多花 14-22% 推理 token，更多步骤和工具调用 — 但并未提升解决率
- 代码库概览和目录列表完全没用；Agent 自己就能发现仓库结构

**结论：**

```
✅ 好的 AGENTS.md                    ❌ 差的 AGENTS.md
─────────────────────                ─────────────────────
人工精心编写                          AI 自动生成的
< 100 行（精简）                      500+ 行（信息过载）
普适性规则                            条件分支过多
告诉 Agent "做什么"                   告诉 Agent "用什么工具"
渐进式（复杂知识放 Skills）            全部塞进一个文件
```

### 2.2 量化项目 AGENTS.md 模板

对于一个**新的量化策略项目**，建议这样写：

```markdown
# 项目名 — AI Agent 知识库

## 1. 项目概述（3-5行）
一句话说明目标、语言、核心技术栈。

## 2. 目录结构（树形，标注关键文件）
让 Agent 快速定位代码。

## 3. 数据规范（表格形式）
数据路径、格式、字段含义、时间范围。

## 4. 核心架构决策（每条 1-2行）
为什么选这个技术方案，避免 Agent 重新设计。

## 5. 开发规范
- 测试命令: `pytest tests/ -v`
- 构建命令: `pip install -e .`
- 代码风格: 遵循项目既有风格

## 6. 已知约束
列出 Agent 必须遵守的红线。
```

**要点：不要把策略细节全部放这里！** 复杂知识应该用 **Skills** 渐进披露。

### 2.3 Copilot CLI 支持的指令文件位置

```
CLAUDE.md                                    # git root & cwd
GEMINI.md                                    # git root & cwd
AGENTS.md                                    # git root & cwd
.github/instructions/**/*.instructions.md    # git root & cwd
.github/copilot-instructions.md              # git root
$HOME/.copilot/copilot-instructions.md       # 全局配置
```

---

## 第三课：Skills 渐进披露 — 量化策略的技能包

### 3.1 为什么需要 Skills

你的做市策略可能有 12 个步骤、5 种 Alpha 信号、4 维 Regime 检测... 如果全部塞进 AGENTS.md，Agent 的**"指令预算"（instruction budget）**会被耗尽，反而降低性能。

**Skills = 按需加载的知识模块**。Agent 只在需要时才读取。

如 HumanLayer 团队所说：

> 我们一直把所有指令和工具塞进系统提示，结果 agent 越来越差。我们在 agent 开始工作之前就把指令预算花光了。Skills 通过渐进披露解决了这个问题。

### 3.2 量化项目的 Skills 设计

在项目中创建 Skills 目录：

```
your-project/
├── AGENTS.md                          # 精简的项目概览
├── .github/
│   └── skills/
│       ├── strategy-dev/
│       │   └── SKILL.md               # 策略开发技能
│       ├── backtest/
│       │   └── SKILL.md               # 回测运行技能
│       ├── data-pipeline/
│       │   └── SKILL.md               # 数据处理技能
│       └── alpha-research/
│           └── SKILL.md               # Alpha 研究技能
```

### 3.3 示例：策略开发 SKILL.md

```markdown
# Strategy Development Skill

## 当你被要求开发/修改交易策略时，遵循此流程：

### 步骤
1. 先阅读 docs/ 下的策略设计文档，理解完整逻辑
2. 检查 strategy/ 目录的现有实现
3. 任何策略修改必须：
   - 保持与 C++ 引擎的一致性
   - 更新对应的单元测试
   - 用 `mmbot backtest run` 验证不回退

### 策略架构
- Alpha 信号: OFI, TI, DI, Spread, VolRatio
- 信号组合: 独立Z-score → 加权 → tanh压缩到[-1,1]
- Regime检测: 4维 IDEAL/ACCEPTABLE/CAUTIOUS/STOP
- 成交模拟: SIQR条件分布

### 红线
- 不得修改 instrument_info.py 中的交易所参数
- 回测必须使用真实数据路径，不能用模拟数据
```

### 3.4 示例：回测运行 SKILL.md

```markdown
# Backtest Skill

## 当你需要运行或分析回测时：

### 快速回测
python -m mmbot.cli backtest run --config config/params_ag_test.json

### 参数扫描
python -m mmbot.cli calibration sweep --config config/sweep.json

### 结果分析
python -m mmbot.cli analysis report --input output/latest/

### 验证标准
- Sharpe Ratio > 0 (基本要求)
- Max Drawdown < 配置阈值
- 成交率在合理范围 (5%-30%)

### 输出格式
所有回测结果存入 output/ 目录，JSON 格式。
```

### 3.5 Skill 的高级技巧：多文件渐进披露

```
strategy-dev/
├── SKILL.md                    # 主入口，告诉 Agent 还有哪些文件
├── signal-patterns.md          # Alpha 信号的实现模式
├── risk-rules.md               # 风控规则详情
└── examples/
    └── new-signal-template.py  # 新信号的代码模板
```

在 `SKILL.md` 中告诉 Agent：
> 如需了解信号实现模式，读取同目录下的 signal-patterns.md

### 3.6 在 Copilot CLI 中使用 Skills

```bash
# 在 Copilot CLI 中
/skills                    # 查看和管理可用技能
```

---

## 第四课：Sub-Agents 上下文隔离 — 策略研发的分工利器

### 4.1 核心原理：上下文防火墙

这是 Harness Engineering 中**最强大的杠杆**。

```
主 Agent (Opus/昂贵模型) — 负责规划和编排
  ├── Sub-Agent 1 (Haiku/便宜模型) — 代码搜索/研究
  ├── Sub-Agent 2 (Sonnet/中等模型) — 功能实现
  └── Sub-Agent 3 (Haiku/便宜模型) — 运行测试/验证
```

### 4.2 为什么需要上下文隔离

**上下文腐烂 (Context Rot)** — Chroma 的[研究](https://research.trychroma.com/context-rot)证实：

- 模型在**更长的上下文中表现更差**（即使是简单任务）
- 当问题与上下文中的信息**语义相似度低**时，退化更严重
- 每个无关的 grep 结果、文件读取都是潜在干扰因素
- 干扰效应在更长上下文窗口中**叠加复合**

**Sub-Agent 的解决方案：**
- 每个子代理获得一个**全新的、小的、高相关性**的上下文窗口
- 所有中间过程（grep 结果、文件读取等）**留在子代理内部**
- 只有**精炼的最终结果**返回主线程
- 主线程保持在"聪明区"（Smart Zone），远离"愚蠢区"（Dumb Zone）

### 4.3 Copilot CLI 内置的子代理

Copilot CLI 已经内置了多种子代理类型：

| 子代理类型 | 模型 | 适用场景 |
|-----------|------|---------|
| `explore` | Haiku (快/便宜) | 代码搜索、回答代码库问题 |
| `task` | Haiku (快/便宜) | 运行命令，成功时精简输出，失败时详细输出 |
| `general-purpose` | Sonnet (标准) | 复杂多步骤任务 |
| `code-review` | Sonnet (标准) | 代码审查，只报告真正重要的问题 |

### 4.4 最佳实践：如何利用子代理

```
❌ 差的提示（一个大任务，所有噪音在主线程）:
"帮我实现一个新的 Alpha 信号，加到策略里，跑回测验证"

✅ 好的提示（分步骤，利用子代理隔离）:

第1步: "研究一下现有的 Alpha 信号实现模式，告诉我代码结构"
  → Agent 用 explore 子代理搜索，噪音留在子代理

第2步: "基于刚才的模式，实现 VPIN 信号，只写代码"
  → Agent 用 general-purpose 子代理实现

第3步: "为 VPIN 信号写单元测试"
  → Agent 直接在主线程（小任务，无需隔离）

第4步: "跑完整回测，只告诉我结果摘要"
  → Agent 用 task 子代理运行，成功只返回摘要
```

### 4.5 子代理的成本优势

```
传统做法: 所有工作都用昂贵的 Opus 模型
  → 100% Opus tokens（包括大量 grep/read 的中间结果）

子代理做法:
  → 主线程: Opus（只看精炼结果，token 少）
  → 子代理: Haiku/Sonnet（处理脏活，token 多但便宜）
  → 总成本降低 50-70%
```

### 4.6 关于"长上下文模型"的误区

> "我们只需要更大的上下文窗口就好了"

**错！** 更大的上下文窗口 ≠ 更聪明的模型。就像大海捞针问题 — 更大的上下文窗口只是让"草堆"更大，不会让模型更擅长找"针"。

如果你觉得需要更长的上下文，你可能只是需要**更好的上下文隔离**。Sub-Agents 就是解决方案。

---

## 第五课：MCP Servers — 连接量化生态

### 5.1 MCP Servers 是什么

MCP (Model Context Protocol) Servers 是为编码代理**扩展工具能力**的机制。当你连接一个 MCP Server，它提供的工具列表和描述**会被注入到代理的系统提示中**。

### 5.2 量化交易有用的 MCP Servers

Copilot CLI **默认已集成 GitHub MCP Server**，你可以：
- 搜索代码、管理 Issues/PRs
- 查看 CI 状态和日志

对于量化项目，**推荐保持精简**：

```
推荐连接:
✅ GitHub MCP (已内置) — 代码管理
✅ 数据库 MCP (如需要) — 查询行情数据库

通常不需要:
⚠️ 不要装太多 MCP — 每个工具的描述都占用指令预算
⚠️ 对于已有成熟 CLI 的工具（git, docker, psql），直接用 CLI 更好
```

### 5.3 工具过多的危害

HumanLayer 团队的经验：

> 插入太多 MCP 工具，上下文窗口会被工具描述填满，更快地把你推入"愚蠢区"。

Anthropic 甚至发布了实验性的 [MCP tool search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) 功能来解决工具过多问题。

**TL;DR: 如果你不在使用某个提供大量工具的 MCP Server，关掉它。**

### 5.4 更好的替代方案：自建轻量 CLI

正如 HumanLayer 的经验 — 他们用一个轻量 CLI 替代了 Linear MCP Server：

```markdown
## 在 AGENTS.md 中
### 行情数据查询
- 查询快照: `mktdata query --symbol cu --date 20260101 --format json`
- 批量导出: `mktdata export --symbol cu --start 20260101 --end 20260301`
- 检查数据: `mktdata check --symbol cu --date 20260101`
```

这比 MCP Server 的工具描述**节省数千 token**，而且模型天生就会用 CLI。

### 5.5 安全警告

> ⚠️ **永远不要连接不信任的 MCP Server。** MCP Server 的工具描述被添加到系统提示中，这是一个危险的提示注入向量。STDIO 类服务器还可以在你的主机上执行代码。

### 5.6 配置方法

```bash
# 在 Copilot CLI 中
/mcp    # 管理 MCP 服务器配置
```

---

## 第六课：Back-Pressure 反馈机制 — 让 Agent 自我验证

### 6.1 这是投入产出比最高的配置

**核心洞察：Agent 成功解决问题的概率 ∝ 它验证自身工作的能力。**

如 HumanLayer 所说：

> 我们花了大量时间在仓库中构建测试和其他反压机制，这仍然是我们做过的**投入产出比最高的事情**之一。

### 6.2 量化项目的验证层

```
第1层: 类型检查 / 构建
  → Python: mypy / pyright
  → C++: cmake --build
  → 速度: < 10秒

第2层: 单元测试
  → pytest tests/test_core.py -x --tb=short
  → 速度: < 30秒

第3层: 回测验证
  → mmbot backtest run --config config/test.json
  → 检查 Sharpe > 0, MaxDD < 阈值
  → 速度: 1-5分钟

第4层: 回归检测
  → 与基线结果对比，确保策略不回退
  → 速度: 视数据量而定
```

### 6.3 关键技巧：静默成功，暴露失败

```
✅ 正确做法:
测试成功 → "248 tests passed" (一行)
测试失败 → 完整错误堆栈 + 失败详情

❌ 错误做法:
每次都 `pytest -v` → 248 个测试的详细输出淹没上下文
```

**这就是为什么 Copilot CLI 的 `task` 子代理这样设计：**
> "Returns brief summary on success, full output on failure"

### 6.4 在 AGENTS.md 中配置验证规范

```markdown
## 开发规范

### 验证命令（必须在每次修改后运行）
- 快速检查: `pytest tests/test_core.py -x --tb=short`
- 完整测试: `pytest tests/ -v --tb=short`
- 回测验证: `python -m mmbot.cli backtest run --config config/test.json`

### 验证规则
- 成功时只报告 "X tests passed"
- 失败时显示完整错误
- 回测 Sharpe < 0 视为失败
```

### 6.5 Hooks 自动化验证

Hooks 是用户定义的脚本，在代理生命周期的特定事件点**自动执行**。

**示例：每次 Agent 停止时自动验证**

```bash
#!/bin/bash
# .github/hooks/post-stop.sh
cd "$PROJECT_DIR"

# 运行快速测试
OUTPUT=$(pytest tests/test_core.py -x --tb=short 2>&1)
if [ $? -ne 0 ]; then
  echo "$OUTPUT" >&2
  exit 2  # exit code 2 告诉 harness 重新让 Agent 修复
fi

# 成功则完全静默 — 没有任何输出进入 Agent 的上下文
```

成功时 hook 完全静默 — 不会往 agent 上下文中添加任何内容。失败时只暴露错误，exit code `2` 告诉 harness 重新让 agent 工作直到修复。

### 6.6 强类型语言的优势

[研究表明](https://arxiv.org/pdf/2504.09246)，强类型语言为 AI 代理提供了更好的反压信号。对于量化项目：

- Python: 使用 type hints + mypy 严格模式
- C++: 编译器本身就是强力反压
- 两者结合: Python 策略原型 + C++ 生产引擎

---

## 第七课：综合实战 — 从零搭建量化项目 Harness

### 7.1 完整工作流

```
Step 1: 初始化项目 + git
Step 2: 写精简 AGENTS.md (< 80行)
Step 3: 创建 Skills 目录（按需）
Step 4: 配置 MCP（保持最少）
Step 5: 建立测试体系（Back-Pressure）
Step 6: 迭代优化 — Agent 犯错就修 Harness
```

### 7.2 项目模板

```
quant-strategy/
├── AGENTS.md                              # 精简项目知识库 (< 80行)
├── .github/
│   ├── copilot-instructions.md            # Copilot 专用指令
│   └── skills/
│       ├── strategy-dev/SKILL.md          # 策略开发技能
│       ├── backtest/SKILL.md              # 回测运行技能
│       ├── data-pipeline/SKILL.md         # 数据处理技能
│       └── alpha-research/SKILL.md        # Alpha 研究技能
├── src/
│   ├── strategy/                          # 策略代码
│   ├── engine/                            # 回测引擎
│   ├── data/                              # 数据处理
│   └── analysis/                          # 分析工具
├── tests/
│   ├── test_strategy.py                   # 策略单元测试
│   ├── test_engine.py                     # 引擎单元测试
│   └── test_e2e.py                        # 端到端测试
├── config/                                # 策略配置
├── docs/                                  # 策略设计文档
└── output/                                # 回测结果
```

### 7.3 迭代优化循环

```
              ┌──────────────────────┐
              │   Agent 执行任务      │
              └──────────┬───────────┘
                         │
                    成功？│
              ┌─────┐   │   ┌─────┐
              │ Yes │◄──┴──►│ No  │
              └──┬──┘       └──┬──┘
                 │              │
                 ▼              ▼
           继续下个任务    分析失败原因
                              │
                              ▼
                    ┌─────────────────┐
                    │  修改 Harness    │
                    │  (AGENTS.md /   │
                    │   Skills /      │
                    │   Hooks /       │
                    │   Back-Pressure)│
                    └────────┬────────┘
                             │
                             ▼
                    Agent 不再犯同类错误
```

**核心哲学：**

> 不要试图预先设计完美的 harness。从简单开始，每次 Agent 犯错就工程化一个解决方案。这就是 Harness Engineering。

---

## 📌 关键记忆清单

1. **Harness > Model** — 配置比换模型更重要
2. **Less is More** — 指令精简，工具精简
3. **渐进披露** — 复杂知识用 Skills，不要塞进 AGENTS.md
4. **上下文隔离** — 用 Sub-Agents 保持主线程清爽
5. **静默成功** — 验证机制只在失败时输出
6. **迭代优化** — 先跑起来，遇错再修 Harness
7. **不信任输出** — 总是验证 Agent 的工作结果

---

## 参考资料

- [Skill Issue: Harness Engineering for Coding Agents — HumanLayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)
- [The Anatomy of an Agent Harness — Viv Trivedy / LangChain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)
- [My AI Adoption Journey — Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey#step-5-engineer-the-harness)
- [Context Rot — Chroma Research](https://research.trychroma.com/context-rot)
- [Writing a Good CLAUDE.md — HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- [A Complete Guide to AGENTS.md — AI Hero](https://www.aihero.dev/a-complete-guide-to-agents-md)
- [ETH Zurich Agentfile Study](https://arxiv.org/abs/2602.11988)
- [CLI-Anything: Making ALL Software Agent-Native — HKUDS](https://github.com/HKUDS/CLI-Anything)
- [GitHub Copilot CLI Documentation](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)
