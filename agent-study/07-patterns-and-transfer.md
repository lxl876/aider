# 07 · 模式提炼与迁移：从 aider 到现代 Agent

> 最后一章不再讲 aider 的细节，而是把它压缩成可复用的模式，并映射到你熟悉的
> zcode / Claude Code 这类工具调用型 agent。

---

## 1. 十二个可复用模式

### 模式 1：动作协议优先（Contract-first Action）

**aider 做法**：先定义编辑格式（SEARCH/REPLACE、V4A、unified diff），再写提示词、解析器、
错误反馈。提示词与解析器共享同一份语法。

**迁移**：给 agent 的每个动作定义 JSON Schema / 语法，工具描述、参数校验、错误信息
都从同一份 schema 生成。不要让"提示词说一套、执行器认另一套"。

**证据**：`aider/coders/editblock_prompts.py:120–159` ↔ `aider/coders/editblock_coder.py:439–535`。

---

### 模式 2：确定性解析器是信任边界

**aider 做法**：LLM 输出只是"候选文本"，必须通过 `get_edits` 解析成结构化元组，才能
进入应用阶段。解析失败立即抛错，不猜测。

**迁移**：工具调用参数必须经过严格校验（类型、枚举、路径存在性），校验失败返回结构化
错误给模型，而不是"尽力执行"。

**证据**：`aider/coders/base_coder.py:2296–2316`；`aider/coders/patch_coder.py:283–288`。

---

### 模式 3：错误信息就是提示词（Error as Prompt）

**aider 做法**：SEARCH 失败时返回"哪一块失败、实际文件片段、其他块已成功、不要重发"，
而不是一句 "failed"。

**迁移**：工具执行失败时，返回可操作的修复信息：错误位置、期望格式、实际值、
已完成的部分、下一步建议。错误信息的设计质量直接决定自愈成功率。

**证据**：`aider/coders/editblock_coder.py:82–124`；`aider/coders/udiff_coder.py:16–43`。

---

### 模式 4：有界自愈（Bounded Self-repair）

**aider 做法**：反思最多 3 次；lint/test 修复前询问用户；超过上限停止。

**迁移**：为每个任务设置重试预算（次数/ token/ 金额/ 时间），超限转人工或失败，
避免"无限反思"烧钱和死循环。

**证据**：`aider/coders/base_coder.py:101`、`939–941`。

---

### 模式 5：事务化修改（Transactional Edits）

**aider 做法**：编辑前 dry-run；脏文件先提交；编辑后立即 auto-commit；`/undo` 只撤销
aider 的提交，并检查是否已 push、是否有脏文件。

**迁移**：任何自动化修改都要有检查点（git、数据库事务、对象版本）。回滚不是"重新生成"，
而是精确恢复到修改前状态。

**证据**：`aider/coders/base_coder.py:2269–2336`、`2375–2395`；`aider/commands.py:560–655`。

---

### 模式 6：上下文是编译产物（Context as Compilation）

**aider 做法**：8 个块按权威性/稳定性/近因排序；repo map 用图排序；历史用摘要；
token 预算显式管理。

**迁移**：不要 `messages.append(...)` 拼上下文。建立一个 Context Builder，分层：
系统指令、工具说明、检索结果、记忆摘要、当前任务；每层有预算和排序策略。

**证据**：`aider/coders/chat_chunks.py:16–55`；`aider/coders/base_coder.py:1226–1331`。

---

### 模式 7：结构化检索优于向量堆砌

**aider 做法**：tree-sitter 标签 + 文件依赖图 + 个性化 PageRank + token 预算二分。

**迁移**：代码 agent 的检索不应只有向量相似度。符号图、调用关系、git 历史、文件重要性
都是强信号；检索结果要可解释、可调试。

**证据**：`aider/repomap.py:365–574`、`676–706`。

---

### 模式 8：模型分层路由（Model Routing）

**aider 做法**：主模型做推理/编辑，弱模型做摘要/commit，editor 模型做 architect 的执行。

**迁移**：按任务难度路由模型；用便宜模型做分类、摘要、格式化，用强模型做规划与关键决策。
把路由策略写成配置，而不是散落在代码里。

**证据**：`aider/models.py:127–150`、`603–625`；`aider/coders/architect_coder.py:22–37`。

---

### 模式 9：不可逆动作必须人类确认

**aider 做法**：编辑未加入 chat 的文件、创建文件、运行 shell、修复 lint/test 都要确认；
shell 即使用 `--yes` 也要求显式 yes。

**迁移**：区分"可逆/低风险"与"不可逆/高风险"动作；后者默认审批，支持一次批准/全部批准/
永不再问，但要有审计记录。

**证据**：`aider/coders/base_coder.py:2191–2240`、`2450–2485`；`aider/io.py:807–925`。

---

### 模式 10：能力注册表（Capability Registry）

**aider 做法**：`ModelSettings` 用 YAML 描述每个模型的编辑格式、上下文、缓存、system role、
reasoning 标签等；用户可覆盖。

**迁移**：为模型/工具/环境建能力矩阵（支持 function calling？支持并行？上下文多大？
是否支持图片？），运行时据此选择策略，而不是硬编码 if/else。

**证据**：`aider/models.py:127–158`；`aider/resources/model-settings.yml`。

---

### 模式 11：评估要拆开"能力"与"协议"

**aider 做法**：benchmark 同时记录 pass rate 与 well-formed rate，把"代码写错"和
"格式没解析"分开。

**迁移**：评估 agent 时至少分三层：任务成功率、动作合规率、成本/延迟。否则优化方向
会拍脑袋。

**证据**：`benchmark/README.md:100–128`。

---

### 模式 12：显式状态机，少用框架魔法

**aider 做法**：主循环就是一个 `while` + 顺序步骤；没有隐藏的 agent executor。

**迁移**：核心循环自己写，框架只用于边缘能力（模型接入、解析、存储）。可读性就是
可维护性和可调试性。

**证据**：`aider/coders/base_coder.py:1419–1623`。

---

## 2. aider ↔ 现代工具调用型 Agent 对照表

| aider 概念 | zcode / Claude Code 类概念 | 本质 |
|---|---|---|
| `edit_format` + 解析器 | tool schema + tool executor | 把模型输出变成确定性动作 |
| `SEARCH/REPLACE` 块 | `Edit` / `apply_patch` 工具 | 局部修改协议 |
| `whole` 格式 | `Write` 工具 | 整文件写入 |
| `confirm_ask` | 权限模式 / 工具审批 | 人类在环 |
| `.aiderignore` | 工具路径白名单/黑名单 | 缩小爆炸半径 |
| repo map | 代码索引 / `Grep` / `Glob` 工具 | 代码检索 |
| `reflected_message` 反思 | 测试失败后的 self-repair 循环 | 有界自愈 |
| `architect` | Plan mode / planner-executor | 规划与执行分离 |
| `weak_model` | 模型路由 / 小模型 | 成本优化 |
| `auto_commit` | checkpoint / rewind | 事务与回滚 |
| `/undo` | rewind / restore checkpoint | 精确回滚 |
| `ChatChunks` | context assembly / prompt builder | 上下文工程 |
| `aider/commands.py` | slash commands | 交互协议 |
| `benchmark/` | eval harness | 离线评估 |
| `ModelSettings` | model capability registry | 能力适配 |
| `functions`（少量使用） | 原生 tool calling | 通用动作协议 |

**重要差异**：

- aider 的动作空间是**封闭的编辑协议**；现代 agent 的动作空间是**开放的工具集**。
  开放带来能力，也带来权限、参数校验、工具选择错误等新问题。
- aider 的"规划"很轻（architect 只是两阶段）；现代 agent 有显式 plan mode、todo、
  子 agent。规划能力增强，但状态管理和失败恢复更复杂。
- aider 默认单会话、单进程；现代 agent 可能并发、多 agent 协作，需要分布式锁、
  任务队列、冲突解决。

---

## 3. 如果要把 aider 的模式用于生产，需要补什么

| 缺口 | 风险 | 建议 |
|---|---|---|
| 无沙箱执行 | 模型生成的 shell/test 可能破坏系统 | 容器/VM 隔离、网络与文件系统限制 |
| 无策略引擎 | 可能改敏感文件/执行危险命令 | 路径 allowlist、命令 allowlist、审批流 |
| 无预算控制 | 反思/上下文可能烧钱 | 每任务 token/金额/时间预算 |
| 无分布式状态 | 多用户/多会话冲突 | 外部会话存储、乐观锁、任务队列 |
| 无结构化观测 | 出问题难定位 | OpenTelemetry、每次尝试的 trace |
| 语义验证弱 | 测试没覆盖就发现不了错 | 类型检查、静态分析、更多测试、人工 review |
| 无长期记忆 | 重复学习 | 记忆层 + 检索 + 过期策略 |
| 无确定性回放 | 无法复现问题 | 记录输入、上下文 hash、模型参数、随机种子 |

---

## 4. 学完 aider 后，如何切入 zcode（TypeScript）

你熟悉 Python，下一步学 TypeScript 项目时，可以按同样的"三层 + 三问"方法：

1. **入口与循环**：找到 CLI/服务入口、agent loop、状态对象。
2. **动作协议**：工具如何定义、参数如何校验、结果如何回传、失败如何反馈。
3. **上下文**：系统提示、工具描述、代码检索、历史压缩、缓存。
4. **质量**：权限、审批、沙箱、checkpoint、测试、评估。
5. **工程**：模型路由、成本、并发、观测、配置。

TypeScript 需要额外补的语言特性：

- 类型系统（结构化类型、泛型、联合类型）用于工具 schema；
- `async/await` 与流式处理；
- Node 的进程/文件/子进程 API；
- 常见 schema 库（zod 等）与工具调用框架；
- 打包/运行时（ESM、tsx、esbuild）。

**不要**把 aider 的结论直接套到 zcode：先确认它的动作是"封闭编辑协议"还是"开放工具集"，
再决定质量闸门放在哪。

---

## 5. 自建 Agent 质量检查清单（一页版）

```markdown
## 动作协议
- [ ] 每个动作有 schema/语法，提示词与执行器一致
- [ ] 解析失败有明确错误，不猜测、不静默修复
- [ ] 错误信息包含位置、期望、实际、下一步

## 权限与边界
- [ ] 默认最小可写集
- [ ] 扩大权限必须人类确认
- [ ] 敏感路径/命令有 allowlist/denylist
- [ ] shell/网络/数据库操作有沙箱或审批

## 事务与回滚
- [ ] 修改前有检查点
- [ ] 失败不会留下半成品
- [ ] 回滚经过演练，不是假设可用
- [ ] 回滚不会覆盖用户未提交的工作

## 验证
- [ ] 静态检查（语法/类型/lint）
- [ ] 动态检查（测试/端到端）
- [ ] 验证输出按 token 成本决定是否入上下文
- [ ] 语义正确性有人工 review 或更强验证

## 自愈
- [ ] 反思有次数/token/金额上限
- [ ] 成功部分明确告知模型
- [ ] 超限转人工，不无限重试

## 观测与评估
- [ ] 记录每次尝试的输入、输出、格式、成本、结果
- [ ] 区分任务成功率与协议合规率
- [ ] 有可复现的离线评测集
- [ ] 有回滚成功率、越权次数等安全指标

## 成本与延迟
- [ ] 上下文预算显式
- [ ] 模型分层路由
- [ ] 缓存策略与失效策略
- [ ] 每任务预算与熔断
```

---

## 6. 最后的三个判断

1. **aider 最值得学的不是某个提示词，而是"假设模型会犯错"的工程姿态。**
   它把每一次 LLM 输出都当作不可信输入，用解析、dry-run、lint、test、git、人工确认
   层层兜底。
2. **agent 的质量上限由模型决定，质量下限由工程决定。**
   模型决定"能不能做对"，工程决定"做错时会不会把系统搞坏"。aider 把下限做得很高。
3. **不要急着上多 agent / 复杂框架。**
   aider 用 2 万行、单进程、显式状态机，完成了真实世界的代码编辑任务。先把
   "协议 + 上下文 + 验证 + 回滚"四件事做好，再谈编排。

---

## 7. 结课自测

1. 用一句话解释：为什么 aider 的 `SEARCH/REPLACE` 失败后，模型下一轮更容易成功？
2. 如果你要给 aider 增加"自动跑测试并修复"的默认行为，你会改哪几个函数？风险是什么？
3. 把 aider 的 repo map 换成向量检索，哪些质量指标可能下降？为什么？
4. 设计一个"多 agent 协作改代码"的系统，如何复用 aider 的质量闸门？新增哪些闸门？
5. 你现在能给自己团队的第一个 agent 项目写出哪 7 条不可妥协的质量要求？
