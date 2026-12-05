# 04 · 质量保证体系：让概率性输出变成可靠任务

> 这是整套文档的核心。aider 的质量不是靠"模型很强"，而是靠一层层闸门：**生成前约束、
> 应用前校验、落盘后验证、失败后反思、出错后回滚、关键处人工确认、离线评估**。

---

## 1. 质量问题拆成三类

在设计闸门之前，先把 agent 的失败分类，否则会把所有问题都归咎于"模型不行"：

| 类型 | 例子 | 能否自动检测 | aider 的应对 |
|---|---|---|---|
| **协议失败** | 少了 `=======`、文件名写错、JSON 不合法 | 可以，确定性解析 | 解析器 + 错误反馈 + 反思 |
| **语义失败** | 代码能跑但逻辑错、改错文件、漏改调用方 | 部分可以，依赖测试/人工 | lint/test + 人工审批 + benchmark |
| **环境失败** | 文件被用户改动、git 脏、上下文超限、权限不足 | 可以，状态检查 | 脏提交、token 检查、确认框 |

一个成熟的 agent 必须分别处理这三类，而不是笼统地"重试"。

---

## 2. 质量闸门总览

```
G0 任务边界   只让模型看到该看的文件；未加入 chat 的文件只读
G1 生成约束   提示词 + few-shot + 格式规则 + 末尾 reminder + 模型适配
G2 解析校验   格式解析器；非法输出立即失败，带位置和期望语法
G3 预应用     dry-run；权限检查；新文件确认；gitignore 拒绝
G4 状态保护   编辑前提交用户未提交的改动；建立回滚基线
G5 落盘       严格→宽容匹配；部分成功明确告知；失败块单独反馈
G6 提交       auto_commit 形成检查点；commit message 由弱模型生成
G7 静态验证   tree-sitter 语法 + Python compile + flake8 fatal
G8 动态验证   用户配置的 test 命令；shell 输出可选加入上下文
G9 反思修复   错误文本作为下一轮输入；最多 3 次；告诉模型哪些已成功
G10 人工审批  高风险动作必须确认；shell 必须显式 yes
G11 回滚审计  /undo 只撤销 aider 的提交；/diff 查看变更
G12 离线评估  benchmark：pass@k、well-formed rate、成本、耗时
```

下面逐层看代码。

---

## 3. G0–G1：生成前的约束

### 3.1 上下文边界

- 默认只发送用户显式加入 chat 的文件全文（`aider/coders/base_coder.py:789–815`）。
- 其他文件只以 repo map 摘要出现，并明确标注"只读，想改先让我加入 chat"
  （`aider/coders/base_prompts.py:45–49`）。
- 模型若在回复里提到新文件，aider 会询问用户是否加入（`check_for_file_mentions`，
  1761–1781），而不是自动扩大权限。
- `.gitignore` / `.aiderignore` 中的文件会被拒绝加入和编辑（`aider/repo.py:500–565`）。

**质量含义**：缩小可写范围，就是缩小爆炸半径。

### 3.2 输出契约

格式规则不是"建议"，而是解析器的语法说明。以 diff 为例，`system_reminder`
（`aider/coders/editblock_prompts.py:120–159`）明确规定 8 步格式、必须逐字符匹配、只替换第一个匹配、
块要短、移动代码用两个块、新文件用空 SEARCH。

提示词还包含**正例**（`example_messages`，31–118）和**反例式约束**（"ONLY EVER RETURN
CODE IN A SEARCH/REPLACE BLOCK"）。对模型来说，这比抽象要求更可执行。

### 3.3 模型适配

同一个格式对不同模型效果不同，aider 用 `ModelSettings`（`aider/models.py:127–150`）做适配：

- `edit_format`：该模型默认用哪种格式；
- `reminder`：格式提醒放 system 还是 user；
- `examples_as_sys_msg`：few-shot 放 system 还是独立消息；
- `use_system_prompt`：模型是否支持 system role；
- `lazy` / `overeager`：追加"不要只写注释" / "不要超范围修改"的提醒；
- `system_prompt_prefix`：某些模型需要的特殊前缀；
- `reasoning_tag`：推理内容标签，避免把思维链当代码。

`fmt_system_prompt`（1174–1224）在运行时把这些设置拼进最终 prompt。**质量保证从"选对
格式"开始**，而不是等失败后再修。

---

## 4. G2–G5：应用前的确定性校验

### 4.1 解析失败立即失败

各格式的 `get_edits` 在格式非法时抛 `ValueError`，`apply_updates` 统一捕获：

```python
except ValueError as err:
    self.num_malformed_responses += 1       # 2306
    self.io.tool_error("The LLM did not conform to the edit format.")
    self.reflected_message = str(err)       # 2315
```

错误文本通常包含"失败发生在第几行、期望什么标记"，例如
`find_original_update_blocks` 会把已处理的内容和 `^^^ Expected '======='` 一起抛出
（`aider/coders/editblock_coder.py:530–533`）。

### 4.2 dry-run

`apply_updates` 的顺序是：

```python
edits = self.get_edits()
edits = self.apply_edits_dry_run(edits)     # 试算
edits = self.prepare_to_edit(edits)         # 权限 + 脏提交
self.apply_edits(edits)                     # 真正写
```

dry-run 能在修改任何文件之前发现"SEARCH 找不到"等问题。对于多块编辑，这一点尤其重要：
不会出现"前三个块改了、第四个块失败"的半成品状态。

### 4.3 权限检查

`allowed_to_edit`（2191–2240）的决策树：

```
文件在 chat 中？
  ├─ 是 → 允许（必要时先提交脏改动）
  └─ 否 → gitignore？
        ├─ 是 → 拒绝
        └─ 否 → 文件存在？
              ├─ 否 → 询问"创建新文件？"
              └─ 是 → 询问"允许编辑未加入 chat 的文件？"
```

这不是形式主义：它把"模型想改什么"变成用户可见的决策点，防止模型悄悄改配置、CI、
依赖锁文件等高风险文件。

### 4.4 脏提交

如果目标文件有未提交改动，`check_for_dirty_commit`（2175–2189）会把它加入
`need_commit_before_edits`，随后 `dirty_commit()`（2411–2423）先提交。原因：

- `/undo` 依赖 git 历史，必须区分"用户改动"和"aider 改动"；
- 如果 aider 直接覆盖，用户的未提交工作会丢失且无法恢复。

**原则：在自动化修改之前，先给用户的工作留一个快照。**

---

## 5. G6：提交即检查点

`auto_commit`（2375–2395）调用 `repo.commit`（`aider/repo.py:131–318`），后者：

1. 生成 diff（`get_diffs`，375–417）；
2. 用弱模型生成 conventional commit message（326–373）；
3. 支持署名策略：`(aider)` 后缀、`Co-authored-by` trailer（149–200）；
4. 只提交本次编辑涉及的文件（`fnames`），不碰用户其他改动；
5. 返回 `(hash, message)`，供 `move_back_cur_messages` 生成"I committed ..."消息。

提交不是锦上添花，而是质量闭环的**事务边界**：

- `/undo` 能精确撤销 aider 的提交；
- `/diff` 能对比"本轮消息前"与当前 HEAD；
- 测试失败时，可以回到上一个可用版本；
- benchmark 能复现"哪个 commit 的代码 + 哪个模型 + 哪个格式"。

---

## 6. G7–G8：落盘后的验证

### 6.1 静态验证：Linter

`lint_edited`（1681–1696）对每个被编辑文件调用 `Linter.lint`（`aider/linter.py:82–116`）：

- 有显式 lint 命令 → 执行命令；
- Python → `py_lint`（118–134）：
  1. `basic_lint`：tree-sitter 找 `ERROR` / `is_missing` 节点（201–231）；
  2. `lint_python_compile`：`compile()` 捕获语法错误；
  3. `flake8 --select=E9,F821,F823,...`：只选致命错误（未定义名、语法错误等），
     避免风格问题淹没模型。
- 其他语言 → tree-sitter 语法检查；
- 找到错误行号后，用 `tree_context`（234–256）渲染"错误行 + 上下文"，并标记 `█`。

错误文本以 `# Fix any errors below, if possible.` 开头，直接作为下一轮输入（1600–1607）。

**设计点**：只报"会阻止代码运行"的错误，不报风格问题。这减少了噪音，也避免模型把
时间花在格式化上。

### 6.2 动态验证：Test

`auto_test` 默认关闭，需要用户提供 `--test-cmd`。`send_message` 在编辑并 lint 后：

```python
test_errors = self.commands.cmd_test(self.test_cmd)   # 1617
self.test_outcome = not test_errors
if test_errors and confirm_ask("Attempt to fix test errors?"):
    self.reflected_message = test_errors
```

`cmd_test`（`aider/commands.py:993–1011`）调用 `cmd_run(args, add_on_nonzero_exit=True)`：
只有非零退出码才把输出加入 chat（1013–1053），并返回格式化后的
`"I ran this command... And got this output..."`（`aider/prompts.py:36–43`）。

**设计点**：测试输出可能很长，aider 不默认全量加入；只有失败时才加入，并且让用户看到
token 成本。

### 6.3 shell 命令：高风险动作显式确认

模型可以在回复里建议 shell 命令，`EditBlockCoder.get_edits` 会把 ```bash 块收集起来
（33 行）。执行时 `handle_shell_commands`（2450–2485）要求：

```python
self.io.confirm_ask(..., explicit_yes_required=True, ...)
```

`explicit_yes_required=True` 意味着即使全局 `--yes`，也必须用户显式输入 `y`（`aider/io.py:908–911`）。
执行输出默认**不**加入 chat，需再次询问。这是对"模型可能建议 `rm -rf`"的防线。

---

## 7. G9：反思修复

反思不是"让模型再试一次"，而是一个有边界的修复协议：

1. **错误即提示**：`reflected_message` 是具体的错误文本（格式位置、实际文件片段、
   测试输出），不是"你错了"。
2. **成功隔离**：diff 格式会告诉模型"其他块已成功，不要重发"；udiff 会告诉模型
   "部分 hunk 已应用"。
3. **次数上限**：`max_reflections = 3`（101），超过则停止并警告（939–941）。
4. **用户把关**：lint/test 失败后先问"是否尝试修复"，用户可以选择不修（1604、1620）。
5. **历史记录**：失败与修复都进入 `cur_messages`/`done_messages`，下一轮模型能看到
   完整上下文。

**反思的边界**：它只能修复"可被错误信息定位"的问题。如果模型理解错了需求，反思会
在错误方向上越走越远；这时需要人工介入或重新描述任务。

---

## 8. G10–G11：人工审批与回滚

### 8.1 confirm_ask 的语义

`InputOutput.confirm_ask`（`aider/io.py:807–925`）支持：

- `y/n`；
- `a`（all）：对同组问题全部同意；
- `s`（skip all）：对同组全部跳过；
- `d`（don't ask again）：永不再问；
- `explicit_yes_required`：忽略全局 `--yes`，必须显式同意；
- 非交互环境（EOF）按默认值处理（884–887）。

确认点包括：加入文件、编辑未加入 chat 的文件、创建新文件、运行 shell、修复 lint/test、
抓取 URL。**每一个不可逆或扩大权限的动作，都有人类可见的开关。**

### 8.2 /undo 的安全检查

`raw_cmd_undo`（`aider/commands.py:560–655`）不是简单 `git reset --hard`，它检查：

1. 最后一个 commit 是否是本会话中 aider 做的（573）；
2. 是否 merge commit（581–585）；
3. 相关文件是否有未提交改动（590–595）；
4. 文件在上一版是否存在（597–605）；
5. 是否已经 push 到 origin（615–621）；
6. 只恢复该 commit 涉及的文件（626–631），最后 `reset --soft HEAD~1`（644）。

这些检查避免"撤销把用户工作一起干掉"或"改写已发布历史"。

`/diff`（657–695）用 `commit_before_message`（每轮开始记录 HEAD，864–874）作为基线，
展示本轮变更。

---

## 9. 失败模式总表

| # | 失败模式 | 检测点 | 恢复动作 | 代码 |
|---|---|---|---|---|
| 1 | 输出缺标记/文件名 | 格式解析器 | 报错位置 + 期望语法，反思 | `aider/coders/editblock_coder.py:439–535`；`aider/coders/base_coder.py:2305–2316` |
| 2 | SEARCH 不匹配 | `do_replace` 返回 None | 报失败块 + did-you-mean + 已成功块 | `aider/coders/editblock_coder.py:82–124` |
| 3 | 匹配到多个位置 | udiff 唯一性检查 | `UnifiedDiffNotUnique`，要求更多上下文 | `aider/coders/udiff_coder.py:29–39` |
| 4 | 改未加入 chat 的文件 | `allowed_to_edit` | 询问用户；拒绝则跳过 | `aider/coders/base_coder.py:2191–2240` |
| 5 | 改 gitignore 文件 | `allowed_to_edit` | 直接拒绝并警告 | 2202–2204 |
| 6 | 文件有未提交改动 | `check_for_dirty_commit` | 先提交，建立回滚点 | 2175–2189 |
| 7 | 语法错误 | tree-sitter / compile | lint 错误 + 上下文，反思 | `aider/linter.py:82–134` |
| 8 | 未定义名等致命错误 | flake8 fatal select | 同上 | `aider/linter.py:136–168` |
| 9 | 测试失败 | `cmd_test` 非零退出 | 输出加入 chat，询问修复 | `aider/commands.py:993–1053` |
| 10 | 上下文超限 | `check_tokens` / provider 报错 | 提示 /drop、/clear、拆文件 | `aider/coders/base_coder.py:1396–1417`、1628–1679 |
| 11 | 输出被截断 | `FinishReasonLength` | 支持 prefill 则续写，否则报错 | 1492–1505 |
| 12 | 反思死循环 | `num_reflections >= 3` | 停止并警告 | 939–941 |
| 13 | 模型建议危险 shell | `explicit_yes_required` | 必须显式 yes；输出默认不入上下文 | 2450–2485；`aider/io.py:908–911` |
| 14 | 错误提交 | `/undo` 多重安全检查 | 只撤销 aider 提交，拒绝已 push/脏文件 | `aider/commands.py:560–655` |

---

## 10. 质量指标：怎么知道"真的变好了"

### 10.1 运行时指标

- `lint_outcome` / `test_outcome`（108–109）：本轮是否通过静态/动态检查；
- `num_malformed_responses`（98）：格式失败次数；
- `num_reflections`：修复轮数；
- `message_cost` / `total_cost`：成本；
- `total_tokens_sent/received`、cache hit：上下文效率；
- `aider_edited_files`、commit hash：可追溯性。

### 10.2 离线评估指标（benchmark）

`benchmark/README.md` 的报告字段（100–128）值得直接借用：

| 指标 | 含义 | 为什么重要 |
|---|---|---|
| `pass_rate_1` / `pass_rate_2` | 第一次/第二次尝试全部测试通过的比例 | 端到端能力 |
| `percent_cases_well_formed` | 输出符合编辑格式的比例 | **区分"会写代码"与"协议能落地"** |
| `num_malformed_responses` | 格式错误次数 | 定位格式/模型匹配问题 |
| `syntax_errors` / `indentation_errors` | 语法/缩进错误 | 静态质量 |
| `exhausted_context_windows` | 上下文耗尽次数 | 上下文工程效果 |
| `user_asks` | 需要用户介入的次数 | 自主性 |
| `lazy_comments` | 只写注释不实现 | 提示词 lazy 修正效果 |
| `test_timeouts` | 测试超时 | 环境稳定性 |
| `total_cost` / `seconds_per_case` | 成本/耗时 | 工程可用性 |

**关键洞察**：如果只看 pass rate，你无法区分"模型代码写错"和"格式没解析成功"。
well-formed rate 把这两件事拆开，才能定位该改提示词、改解析器，还是换模型。

### 10.3 评估的可复现性

benchmark 报告记录 `model`、`edit_format`、`commit_hash`、日期、命令（100–128）。
任何一次跑分都能复现"哪份代码 + 哪个模型 + 哪个格式"。这比"感觉最近变好了"可靠得多。

---

## 11. aider 的质量边界（要诚实）

- **不保证语义正确**：lint 只查语法/致命错误；测试要用户自己提供，默认关闭。
- **不默认沙箱**：shell/test 在本机执行；benchmark 才在 Docker 里跑（`benchmark/README.md:22–27`）。
  生产 agent 必须自己加沙箱。
- **人工确认可被 `--yes` 绕过**：自动化脚本模式会降低安全性，这是有意的权衡。
- **不能防止"改对了但改多了"**：靠 `overeager_prompt` 和 diff review 缓解，不是硬保证。
- **没有形式化验证**：复杂重构仍需要人看 diff。

---

## 12. 给自建 agent 的质量清单

1. **契约**：每个动作有明确 schema/语法，解析器与提示词共享同一份规则。
2. **预检**：落盘前 dry-run + 权限 + 状态检查。
3. **边界**：默认最小可写集；扩大权限必须人类确认。
4. **检查点**：每个自动化修改批次前有可回滚快照（git/数据库/对象存储）。
5. **静态验证**：语法/类型/lint，只报会阻止运行的错误。
6. **动态验证**：测试/端到端检查，输出按 token 成本决定是否入上下文。
7. **反馈**：错误信息要可执行（位置、期望、实际、已成功部分）。
8. **限次**：反思/重试有上限，超限转人工。
9. **审批**：不可逆动作显式确认，自动化模式要单独设计权限。
10. **可观测**：记录每次尝试的格式、token、成本、结果、反思次数。
11. **离线评估**：至少区分端到端成功率与格式合规率。
12. **回滚演练**：定期验证"撤销"真的可用，而不是假设它可用。

---

## 13. 自测题

1. aider 的质量闸门中，哪几道是"确定性代码"完成的？哪几道依赖模型？哪几道依赖人？
2. 为什么 lint 只选 flake8 的 fatal 子集？全量 flake8 会带来什么问题？
3. `dry-run` 能发现哪类失败、不能发现哪类失败？
4. `/undo` 的六项检查分别防的是什么事故？少一项会怎样？
5. 如果 benchmark 的 pass rate 很高但 well-formed rate 很低，说明什么？该往哪里优化？
6. 你会给一个"自动修改生产数据库"的 agent 增加哪几道 aider 没有的闸门？
