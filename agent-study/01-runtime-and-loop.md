# 01 · 运行时与主循环

> 本章回答：一条用户消息如何变成 LLM 调用、文件修改和 git 提交？状态存在哪里？失败后如何继续？

---

## 1. 启动链：从命令行到一个 Coder

`aider/main.py` 的 `main()`（451 行起）做了四件事：

1. **解析配置**：命令行 → `.aider.conf.yml`（当前目录、git 根、home 三级）→ `.env`。
   配置解析进行了两轮，因为 `.env` 里可能定义新的参数（464–504）。
2. **选择模型**：`select_default_model`（777）→ `models.Model`（822）。
   模型对象不只是名字，它携带编辑格式、上下文窗口、是否支持流式、是否使用 repo map、
   弱模型/编辑模型等能力（见 `models.ModelSettings`，`aider/models.py:127`）。
3. **定位仓库**：`GitRepo`（903–922）。aider 假定你在 git 仓库里工作，因为 git 既是
   上下文来源（tracked files），也是质量保障（提交/回滚）。
4. **创建 Coder**：`Coder.create`（973）。这是**策略模式**：根据 `edit_format` 选择不同的
   Coder 子类（`aider/coders/base_coder.py:190–194`）。

```
main()
 ├─ args / conf / .env
 ├─ Model(main, weak, editor)
 ├─ GitRepo
 ├─ Coder.create(edit_format=...)
 └─ while True: coder.run()   # 捕获 SwitchCoder，换模型/模式后重建 Coder
```

`SwitchCoder` 是一个异常，不是返回值。`/model`、`/architect`、`/ask` 等命令抛出它，
主循环捕获后用 `Coder.create(from_coder=...)` 重建 Coder，并把文件、历史、成本等状态带过去
（`aider/main.py:1159–1180`，`aider/coders/base_coder.py:153–188`）。

**设计点**：Coder 不是全局单例，而是可替换的运行时对象；切换模型/模式不会丢会话状态。

---

## 2. 会话状态：cur_messages 与 done_messages

Coder 维护两份消息：

- `cur_messages`：当前这一轮（turn）的临时消息，包含用户输入、模型回复、工具输出。
- `done_messages`：已经完成、需要长期保留的历史。

一次成功编辑后，`move_back_cur_messages(saved_message)`（1036–1046）把 `cur_messages`
整体追加到 `done_messages`，并追加一条**合成对话**：

```
user: I committed the changes with git hash abc123 & commit msg: ...
assistant: Ok.
```

这条合成消息非常关键：它告诉模型"你刚才的编辑已经真实落盘并提交了"，避免模型下一轮
重复提交或怀疑文件内容。`saved_message` 来自 `auto_commit` 的返回值
（`aider/coders/base_coder.py:2375–2395`），没有 git 时则用 `files_content_gpt_edits_no_repo`。

`move_back_cur_messages` 之后还会触发 `summarize_start()`：如果 done 超过阈值，后台线程
用弱模型做摘要（1002–1034）。所以**历史不是无限增长的原文，而是"摘要 + 近期原文"**。

---

## 3. 一次 turn 的完整时序

入口是 `run()`（876）→ 读输入 → `run_one()`（924）→ `send_message()`（1419）。
`send_message` 是核心，按顺序做 10 件事：

### 3.1 预处理

`preproc_user_input`（912）：

- 以 `/` 或 `!` 开头 → 走 `Commands.run`（`aider/commands.py:312`），可能抛 `SwitchCoder`。
- 否则扫描输入中的文件名并询问是否加入 chat（`check_for_file_mentions`，1761）。
- 扫描 URL 并询问是否抓取（`check_for_urls`，964）。

注意：**aider 不会自动把整个仓库塞给模型**。它默认只发送用户显式加入 chat 的文件，
其余文件仅以 repo map 的摘要形式出现。这是上下文成本控制的第一道闸门。

### 3.2 记录用户消息并编译上下文

```python
self.cur_messages += [dict(role="user", content=inp)]   # 1425
chunks = self.format_messages()                          # 1429
messages = chunks.all_messages()
if not self.check_tokens(messages):                      # 1431
    return
```

`format_chat_chunks`（1226）会现场编译出 8 个块：system、examples、readonly_files、repo、
done、chat_files、cur、reminder。顺序不是随意的，见文档 02。

### 3.3 调用 LLM：流式、重试、超长续写

`send_message` 内部是一个 `while True`（1457）：

- 正常：`yield from self.send(...)`（1783），流式片段累计到 `partial_response_content`。
- 可重试错误：指数退避，`retry_delay` 从 0.125s 翻倍，直到 `RETRY_TIMEOUT`
  （1449–1488）。不可重试错误直接展示并结束。
- 上下文超限：`ContextWindowExceededError` → 标记 `exhausted`，跳出。
- 输出被截断：`FinishReasonLength`。如果模型支持 assistant prefill，就把已生成内容作为
  assistant 前缀再请求一次，实现"无限输出"（1492–1505）；否则按上下文耗尽处理。
- `finally` 中统一收尾：停止 spinner、拼接多段输出、去掉 reasoning 内容（1513–1523）。

### 3.4 记录回复，检查"回复里提到的文件"

```python
self.add_assistant_reply_to_cur_messages()   # 1534
...
add_rel_files_message = self.check_for_file_mentions(content)  # 1561
if add_rel_files_message:
    self.reflected_message = add_rel_files_message
    return
```

如果模型在回复里说"我还需要看 foo.py"，aider 会询问用户是否加入；加入后把
`added_files` 提示作为 `reflected_message`，让模型继续。这是**模型主动请求上下文**的机制，
但必须经过用户确认。

### 3.5 解析并应用编辑

```python
edited = self.apply_updates()   # 1585
```

`apply_updates`（2296）是一条事务流水线：

```
get_edits()                 # 子类实现：把文本解析成 [(path, ...)]
apply_edits_dry_run()       # 先试算，不落盘
prepare_to_edit()           # 权限检查 + 记录需要先提交的脏文件
apply_edits(edits)          # 真正写文件
```

任何 `ValueError`（格式不合法、SEARCH 不匹配）都会被捕获，转成
`reflected_message`，并把错误文本反馈给模型（2305–2316）。这是 aider 的**自愈入口**。

### 3.6 提交、迁移消息、验证

```python
if edited:
    saved_message = self.auto_commit(edited)     # 1589
    self.move_back_cur_messages(saved_message)   # 1594

if edited and self.auto_lint:
    lint_errors = self.lint_edited(edited)       # 1600
    if lint_errors and user agrees:
        self.reflected_message = lint_errors
        return

shared_output = self.run_shell_commands()        # 1609

if edited and self.auto_test:
    test_errors = self.commands.cmd_test(self.test_cmd)  # 1617
    if test_errors and user agrees:
        self.reflected_message = test_errors
        return
```

顺序很重要：**先提交，再 lint/test**。这样即使后续修复失败，上一个可用版本仍在 git 里，
`/undo` 有明确的回滚点。lint 之后还会再调用一次 `auto_commit(edited, context="Ran the linter")`
（1601），形成"编辑提交 → lint →（必要时）修复"的小事务。

### 3.7 反思回路

`run_one`（924）在 `send_message` 返回后检查 `reflected_message`：

```python
while message:
    self.reflected_message = None
    list(self.send_message(message))
    if not self.reflected_message:
        break
    if self.num_reflections >= self.max_reflections:  # 默认 3
        warning; return
    self.num_reflections += 1
    message = self.reflected_message
```

所以一次用户 turn 可能包含多次 LLM 调用：初次生成 + 最多 3 次修复。`max_reflections = 3`
（101）是**防失控**的硬边界。

---

## 4. 完整时序图

```
用户输入
  │
  ├─ /命令 ──────────────► Commands.run ──► SwitchCoder? ──► 重建 Coder
  │
  └─ 自然语言
       ├─ 文件名提及 → 询问加入 chat
       ├─ URL → 询问抓取
       ▼
  cur_messages += user
       ▼
  format_chat_chunks()
       ├─ system（角色 + 规则 + 平台 + 语言）
       ├─ examples（few-shot）
       ├─ readonly_files
       ├─ repo map（其他文件的结构摘要）
       ├─ done_messages（摘要 + 历史）
       ├─ chat_files（可编辑文件全文）
       ├─ cur_messages
       └─ reminder（末尾再次强调格式）
       ▼
  check_tokens → 超限则确认是否强发
       ▼
  LLM（流式；可重试错误指数退避；截断可续写）
       ▼
  partial_response_content
       ▼
  add_assistant_reply_to_cur_messages()
       ▼
  回复里提到新文件？ → 询问加入 → reflected_message
       ▼
  apply_updates()
       ├─ get_edits()：解析编辑协议
       ├─ dry-run
       ├─ allowed_to_edit()：权限/新文件/未加入 chat
       ├─ dirty_commit()：先提交用户未提交的改动
       └─ apply_edits()：写盘
       ▼
  auto_commit() → git 提交（检查点）
       ▼
  move_back_cur_messages("I committed ...")
       ▼
  lint → 失败则 reflected_message ──┐
  shell commands                    │
  test → 失败则 reflected_message ───┤
       ▼                            │
  reflected_message? ───────────────┘ 最多 3 次
       ▼
  回到等待输入
```

---

## 5. 失败与恢复：运行时视角

| 失败点 | 代码位置 | 行为 |
|---|---|---|
| API 限流/网络错误 | 1461–1488 | 指数退避重试；超过 `RETRY_TIMEOUT` 则放弃 |
| 上下文窗口超限 | 1464–1466、1536–1547 | 记录 `num_exhausted_context_windows`，提示精简上下文 |
| 输出被 max_tokens 截断 | 1492–1505 | 支持 prefill 的模型续写；否则按超限处理 |
| 模型输出格式错误 | 2305–2316 | 捕获 `ValueError`，把错误文本作为下一轮输入 |
| SEARCH 不匹配 | `aider/coders/editblock_coder.py:82–124` | 报"哪一块失败、其他块已成功、你可能想匹配这些行" |
| 编辑未加入 chat 的文件 | `allowed_to_edit` 2191–2240 | 询问用户；新文件也需确认 |
| 文件有未提交改动 | `check_for_dirty_commit` 2175–2189 | 先提交，保证可回滚 |
| lint 失败 | 1599–1607 | 询问是否修复；同意则进入反思 |
| 测试失败 | 1616–1623 | 询问是否修复；同意则把测试输出作为下一轮输入 |
| 反思次数过多 | 939–941 | 停止并警告，避免死循环 |
| 用户中断 | 1489–1491、1575–1583 | 把 `^C KeyboardInterrupt` 写入历史并让模型知情 |

---

## 6. 关键设计决策（值得迁移）

1. **状态机显式化**：没有隐式的 agent 循环，所有阶段都在 `send_message` 里按顺序发生，
   可读、可测试、可插入新闸门。
2. **一次 turn 多次 LLM 调用**：反思是"重新请求"，不是"同一条消息里自我批评"。
   模型看到的是具体的错误文本和正确格式示例，修复成功率更高。
3. **先提交再验证**：git 是事务日志，不是可选项。任何自动化修改都必须有回滚点。
4. **人体工学的最小化**：默认只让用户加少量文件；其余靠 repo map 提示"哪些文件可能需要
   加入"，把上下文选择权留给用户。
5. **弱模型做脏活**：摘要、commit message 用 `weak_model`，主模型只做核心推理
   （`aider/models.py:603–625`、`aider/repo.py:326–373`）。

---

## 7. 自测题

1. `cur_messages` 与 `done_messages` 的边界在哪一行？为什么编辑成功后要追加
   "I committed ..." 而不是直接清空？
2. 一次 `send_message` 在什么情况下会调用两次 LLM？分别对应哪两个机制？
3. 为什么 lint 在 `auto_commit` 之后执行？如果反过来会怎样？
4. `SwitchCoder` 为什么用异常实现？它携带了哪些状态？
5. 如果去掉 `max_reflections`，系统可能出现什么行为？

---

## 8. 对应实验

- 实验 1：`--show-prompts` 观察一次 turn 的完整消息序列（见 06）。
- 实验 2：用 `--verbose` + `--llm-history-file` 对比反思前后的消息差异。
- 实验 3：构造一个格式错误的回复，观察 `reflected_message` 如何被填充。
