# 用 aider 系统学习 Agent 工程

> 目标不是"会用 aider"，而是从这份约 2 万行的 Python 代码里，反推出可迁移的 agent 工程方法：
> **运行时怎么转、上下文怎么组织、动作怎么可靠落地、质量怎么保证、效果怎么评估。**

本仓库快照：`5dc9490`（2026-05-22），核心代码约 1.4 万行，Python 3.10+。

---

## 0. 为什么 aider 适合当教材

- **它把 agent 的"动作"做成了可验证的协议**。不是让模型自由调用工具，而是让模型输出
  `SEARCH/REPLACE` 之类的编辑格式，再由确定性代码解析、校验、落盘。这是研究"LLM 输出 →
  可靠系统动作"的最佳样本。
- **它有完整的质量闭环**：编辑前 dry-run、编辑后 lint/test、失败反思、git 提交与 `/undo`、
  人工确认。很多 agent 项目只演示"能改代码"，aider 演示"改错了怎么办"。
- **它没有框架黑盒**。不依赖 LangChain/LlamaIndex，所有状态都在显式代码里，适合逐行阅读。
- **它有离线可验证的评估体系**：benchmark、单测、模型能力矩阵，能区分"模型会写代码"与
  "协议能落地"。

一个关键认知：**aider 的主路径不是 ReAct 式自主工具调用循环，而是一个"上下文编译器 +
编辑协议解析器 + 验证事务系统"**。理解这一点，后面的代码结构会非常清晰。

---

## 1. 三条主线与一个心智模型

三条主线（也是你提出的三个问题）：

1. **运行原理**：一次用户输入如何变成一次或多次 LLM 调用、文件修改和 git 提交？
2. **核心技术**：上下文如何拼装？仓库地图如何排序？编辑格式如何保证可应用？
3. **任务质量**：当模型输出不合法、匹配失败、语法错误、测试失败时，系统如何发现、修复、回滚？

心智模型（贯穿全部文档）：

```
交互层   aider/main.py / aider/io.py / aider/commands.py
            │  读取输入、斜杠命令、确认框
            ▼
决策层   aider/coders/base_coder.py + coders/* + prompts
            │  编译上下文 → 调模型 → 解析动作 → 反思
            ▼
环境层   aider/repo.py / aider/repomap.py / aider/linter.py / run_cmd.py
            │  文件、git、语法树、测试命令
            ▼
         真实仓库
```

一条主线数据流：

```
用户输入
  → 预处理（命令 / 文件名提及 / URL）
  → 组装 ChatChunks
  → LLM（流式、重试、超长续写）
  → 解析编辑（diff / whole / udiff / patch）
  → dry-run → 权限检查 → dirty commit → 落盘
  → auto commit（检查点）
  → lint → 反射修复
  → shell → test → 反射修复
  → 把本轮移入 done_messages，进入下一轮
```

---

## 2. 代码地图（按重要性排序）

| 层 | 文件 | 作用 | 必读入口 |
|---|---|---|---|
| 入口 | `aider/main.py` | 参数、配置、模型、仓库、Coder 工厂、主循环 | `main()` 451；`Coder.create` 973；`SwitchCoder` 1159 |
| 主循环 | `aider/coders/base_coder.py` | 组装上下文、调用 LLM、应用编辑、lint/test、反思、提交 | `run` 876；`run_one` 924；`send_message` 1419；`apply_updates` 2296；`auto_commit` 2375 |
| 上下文 | `aider/coders/chat_chunks.py` | 消息分块与顺序、prompt cache 标记 | `all_messages` 16；`add_cache_control_headers` 28 |
| 提示词 | `aider/coders/*_prompts.py`、`aider/prompts.py` | 系统提示、示例、格式规则、摘要/commit 提示 | `aider/coders/editblock_prompts.py` 全文；`aider/coders/base_prompts.py` |
| 仓库检索 | `aider/repomap.py` | tree-sitter 标签 → 依赖图 → 个性化 PageRank → token 预算 | `get_ranked_tags` 365；`pagerank` 525；二分 676 |
| 编辑格式 | `aider/coders/editblock_coder.py` 等 | 解析并应用模型输出 | `find_original_update_blocks` 439；`do_replace` 364 |
| 双模型 | `aider/coders/architect_coder.py` | 规划模型 + 编辑模型 | `reply_completed` 11 |
| 静态检查 | `aider/linter.py` | tree-sitter 语法、py compile、flake8 fatal | `lint` 82；`basic_lint` 201 |
| 版本控制 | `aider/repo.py` | git 提交、diff、忽略规则、commit message | `commit` 131；`get_commit_message` 326 |
| 历史压缩 | `aider/history.py` | 递归摘要，控制历史 token | `summarize_real` 33；`summarize_all` 98 |
| 命令 | `aider/commands.py` | `cmd_*` 自动注册、斜杠命令、模型切换 | `run` 312；`cmd_test` 993；`cmd_undo` 560 |
| 交互 | `aider/io.py` | 确认框、输入、流式输出 | `confirm_ask` 807 |
| 模型层 | `aider/models.py` | 能力矩阵、上下文窗口、成本、模型设置 | `ModelSettings` 127；`ModelInfoManager` 161 |
| 评估 | `benchmark/benchmark.py` | Exercism 端到端评测 | `benchmark/README.md` |

---

## 3. 学习路线（按阶段，不按时间）

每个阶段都是"读代码 → 回答关键问题 → 做实验 → 留下产出"。不要只读不跑。

### 阶段 1：建立全局观（文档 01）
- 读 `aider/main.py` 的启动链与 `aider/coders/base_coder.py` 的 `run/run_one/send_message`。
- 产出：画出一次用户输入的完整时序图，标出 3 个可能失败并重试的点。
- 通过标准：能不看代码说清 `cur_messages` 与 `done_messages` 的区别，以及何时搬运。

### 阶段 2：上下文工程（文档 02）
- 读 `aider/coders/chat_chunks.py`、`aider/coders/base_prompts.py`、`aider/repomap.py`、`aider/history.py`。
- 产出：解释为什么仓库地图能放进 1K token 还不"胡说"；写出仓库地图的排序公式。
- 通过标准：能手工算出一个标识符对文件排名的贡献方向（不需要精确数值）。

### 阶段 3：动作与可靠性（文档 03）
- 读四种编辑格式的实现与提示词。
- 产出：对比 `whole` / `diff` / `udiff` / `patch` 的 token 成本、失败模式、修复能力。
- 通过标准：能解释"为什么 aider 禁用了编辑距离模糊匹配"。

### 阶段 4：质量保证（文档 04，核心）
- 读 `apply_updates`、`allowed_to_edit`、`lint_edited`、`auto_commit`、`repo.commit`。
- 产出：画出一张"失败模式 → 检测点 → 恢复动作 → 代码位置"的表。
- 通过标准：能给自己的 agent 设计一套质量闸门，并说明每道闸门漏掉会怎样。

### 阶段 5：工程化与评估（文档 05）
- 读 `aider/models.py`、`aider/io.py`、`aider/commands.py`、`benchmark/`。
- 产出：设计一套 agent 评估指标（不只 pass@1）。
- 通过标准：能解释 well-formed rate 与 pass rate 为什么要分开统计。

### 阶段 6：动手实验（文档 06）
- 跑单测、`--show-prompts`、`--show-repo-map`、解析器实验、迷你 agent。
- 产出：一个 100 行以内、能"解析-落盘-测试-反思"的迷你 agent。
- 通过标准：故意喂错误格式，能触发你自己的修复回路。

### 阶段 7：迁移到现代 agent（文档 07）
- 把 aider 的概念映射到 zcode / Claude Code 一类工具调用型 agent。
- 产出：一张"aider 概念 ↔ 现代 agent 概念"对照表 + 自建 agent 检查清单。

---

## 4. 三遍读法

- **第一遍（结构）**：只读函数名、类名、调用关系，不纠结细节。目标是能画出模块图。
- **第二遍（数据）**：跟踪一个具体变量，例如 `partial_response_content` 从产生到落盘，
  或 `cur_messages` 从用户输入到摘要。目标是理解"数据长什么样"。
- **第三遍（失败）**：专门找 `except`、`ValueError`、`confirm_ask`、`reflected_message`。
  目标是理解"系统如何不把事情做坏"。

---

## 5. 环境准备

```bash
cd /workspace
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest tests/basic/test_editblock.py -q
```

> 依赖较重（litellm、tree-sitter、networkx 等）。只读代码不需要安装；做实验 06 需要。

---

## 6. 进度清单

- [ ] 01 能画出主循环时序图
- [ ] 02 能讲清 ChatChunks 顺序与仓库地图算法
- [ ] 03 能对比四种编辑格式
- [ ] 04 能背出 7 道质量闸门与失败恢复表
- [ ] 05 能设计评估指标
- [ ] 06 完成迷你 agent
- [ ] 07 完成概念映射表

---

## 7. 文档索引

| 文档 | 主题 |
|---|---|
| [01-runtime-and-loop.md](01-runtime-and-loop.md) | 启动链、主循环、会话状态、反思回路 |
| [02-context-engineering.md](02-context-engineering.md) | 消息分块、系统提示、仓库地图、历史压缩、缓存 |
| [03-edit-formats.md](03-edit-formats.md) | 编辑协议、匹配算法、失败反馈、双模型 |
| [04-quality-assurance.md](04-quality-assurance.md) | 质量闸门、失败模式表、回滚、人工确认、指标 |
| [05-engineering-and-evaluation.md](05-engineering-and-evaluation.md) | 模型抽象、成本、流式、命令系统、benchmark |
| [06-labs.md](06-labs.md) | 可执行实验与迷你 agent |
| [07-patterns-and-transfer.md](07-patterns-and-transfer.md) | 可复用模式、与 zcode 的映射、自检清单 |

---

## 8. 一句话总结

aider 的核心竞争力不在提示词写得多好，而在于：**它假设模型一定会犯错，并为每一种错误
准备了确定性的检测点、可读的纠错反馈和可回滚的提交边界。** 这正是 agent 工程与"套壳
聊天"的分水岭。
