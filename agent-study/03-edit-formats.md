# 03 · 编辑格式与动作可靠性

> 本章回答：如何让 LLM 的自由文本变成可靠的文件修改？为什么 aider 支持多种编辑格式？
> 当模型写错格式或匹配不上时，系统如何把它拉回来？

---

## 1. 编辑格式本质：给"动作"设计协议

通用 agent 用 tool call 表达动作；aider 的选择更窄、也更深：**只做代码编辑，但把编辑
协议设计到极致**。模型不是调用 `write_file`，而是输出一段带标记的文本：

````
path/to/file.py
```python
<<<<<<< SEARCH
旧代码
=======
新代码
>>>>>>> REPLACE
```
````

`Coder.create` 根据 `edit_format` 选择解析器（`aider/coders/base_coder.py:190–194`），解析器把文本
变成 `(path, original, updated)` 元组，再由确定性的应用器落盘。

这样做的好处：

- 模型只需一次输出就能表达多处修改；
- 协议可校验、可报错、可局部重试；
- 不依赖模型是否支持 function calling；
- 对"编辑"这个场景，比通用工具循环更省 token、更稳定。

代价：格式本身成为模型负担，因此需要大量提示词、示例、失败反馈和模型适配。

---

## 2. 格式家族一览

| `edit_format` | 实现 | 输出形态 | 优点 | 主要风险 |
|---|---|---|---|---|
| `whole` | `aider/coders/wholefile_coder.py` | 整文件代码块 + 文件名 | 最稳，模型只需重写 | token 贵；大文件易截断 |
| `diff` | `aider/coders/editblock_coder.py` | `SEARCH/REPLACE` 块 | 省 token；局部修改 | SEARCH 必须匹配；格式易错 |
| `diff-fenced` | `aider/coders/editblock_fenced_coder.py` | 带围栏的 `SEARCH/REPLACE` | 兼容爱加围栏的模型 | 同上 |
| `udiff` | `aider/coders/udiff_coder.py` | 标准 unified diff | 模型熟悉；可局部应用 | 行号/上下文易错 |
| `udiff-simple` | `udiff_simple.py` | 简化 unified diff | 更宽容 | 表达力较弱 |
| `patch` | `aider/coders/patch_coder.py` | V4A patch（`*** Begin Patch`） | 支持 add/delete/update/move；带模糊匹配 | 解析复杂；模型需训练 |
| `architect` | `aider/coders/architect_coder.py` | 先规划，再由编辑模型落地 | 规划与执行分离，质量高 | 两次调用，成本高 |
| `ask` | `aider/coders/ask_coder.py` | 只回答，不改文件 | 安全 | 不能完成任务 |
| `editor-*` | `editor_*_coder.py` | 纯编辑提示，适配复制粘贴/弱模型 | 更聚焦 | 上下文能力弱 |

模型默认格式在 `aider/models.py` 的 `ModelSettings.edit_format`（127）中定义；不少模型默认
`diff`，未知模型默认 `whole`。aider 还支持用户用 `.aider.model.settings.yml` 覆盖。

**核心权衡**：`whole` 用 token 换确定性；`diff` 用解析复杂度换 token；`patch` 用格式
复杂度换表达力；`architect` 用成本换质量。没有 universally best，只有与模型能力匹配。

---

## 3. diff 格式：SEARCH/REPLACE 的完整流水线

### 3.1 解析

`EditBlockCoder.get_edits`（`aider/coders/editblock_coder.py:21`）调用
`find_original_update_blocks`（439–535）。解析器逐行扫描：

- 识别 `<<<<<<< SEARCH`、`=======`、`>>>>>>> REPLACE`（正则 386–396）；
- 向前最多 3 行找文件名（`find_filename`，538–599）；
- 处理"新文件"：SEARCH 为空、下一行就是 `=======`；
- 把 shell 代码块（```bash 等）单独收集，作为 `shell_commands`，不当作编辑。

文件名解析有四级回退：

1. 精确匹配 `valid_fnames`；
2. basename 匹配；
3. `difflib.get_close_matches` 模糊匹配（cutoff 0.8）；
4. 带扩展名的候选。

这是为了兼容模型常见的"文件名写在围栏里/带反引号/带路径前缀"等变体。

### 3.2 应用：匹配阶梯

`do_replace`（364–383）先把 SEARCH/REPLACE 去掉可能的围栏包装，再调用
`replace_most_similar_chunk`（157–188）。匹配按"从严格到宽容"逐级尝试：

1. **完全匹配**：连续行元组完全相等（`perfect_replace`，146–154）。
2. **忽略前导空白**：模型经常整体少缩进或多缩进；把所有行统一去掉最小公共缩进后再匹配，
   成功后把同样的缩进加回 REPLACE（243–273）。
3. **忽略 SEARCH 开头的空行**：模型偶尔多加一个空行（169–173）。
4. **`...` 省略匹配**：SEARCH 中用 `...` 表示"这里省略若干行"，要求两侧 `...` 成对且
   各段在文件中唯一（190–240）。
5. **模糊编辑距离匹配**：代码存在，但被**禁用**（184–187 的 `return` 之后才是它）。

第 5 点是一个非常重要的工程决策：**宁可失败并让模型重试，也不要静默地改错位置**。
模糊匹配可能把相似代码替换到错误位置，产生难以发现的 bug；而明确失败会把"哪一段没匹配、
文件里实际长什么样"反馈给模型，修复成本更低。

### 3.3 失败反馈：错误信息就是下一轮提示词

`apply_edits`（41–124）会收集所有失败块，抛出一个 `ValueError`，内容包含：

- `# N SEARCH/REPLACE blocks failed to match!`
- 每个失败块的原文；
- `Did you mean to match some of these actual lines from {path}?`（`find_similar_lines`
  用 `SequenceMatcher` 找最相似的片段，602–628）；
- 如果 REPLACE 内容已经在文件里：`Are you sure you need this block?`
- `The SEARCH section must exactly match ... including all white space...`
- 如果还有其他块成功：`The other N blocks were applied successfully. Don't re-send them.
  Just reply with fixed versions of the blocks above that failed to match.`

这段文本不是给用户看的日志，而是**给模型看的修复指令**：它告诉模型失败位置、正确参考、
已成功的部分不要重发。随后 `apply_updates` 捕获 `ValueError`，设置
`reflected_message`，进入反思循环（`aider/coders/base_coder.py:2305–2316`）。

### 3.4 预演与权限

- `apply_edits_dry_run`（38–39）先对每个块试算，不写盘；这样能在真正修改前发现失败块。
  **注意一个细节**：dry-run 不落盘，所以同一文件的后一个块看不到前一个块的修改。如果
  两个块相互依赖（后一个 SEARCH 前一个 REPLACE 后的内容），dry-run 可能误判失败。
  这是"预演"用确定性换来的局限，也是读代码时要能看出的边界。
- `prepare_to_edit`（`aider/coders/base_coder.py:2269`）对每个目标文件调用 `allowed_to_edit`
  （2191–2240）：
  - 已加入 chat → 允许；
  - 未加入 chat → 询问；
  - 新文件 → 询问是否创建；
  - gitignore 文件 → 拒绝。
- 如果文件有未提交改动，`check_for_dirty_commit`（2175–2189）会先提交，确保 `/undo`
  有干净的基线。

---

## 4. whole 格式：用 token 换确定性

`WholeFileCoder`（`aider/coders/wholefile_coder.py`）要求模型输出完整文件：

````
path/to/file.py
```python
...完整内容...
```
````

`get_edits`（22–122）逐行扫描围栏，推断文件名。文件名来源有优先级：

1. `block`：围栏上一行明确写了文件名；
2. `saw`：前文提到过 `` `file.py` ``；
3. `chat`：如果 chat 里只有一个文件，直接用它。

同一文件如果被多个来源识别，按 `block > saw > chat` 只取最可靠的一次（108–122）。

优点是模型不需要精确匹配旧代码，几乎不会"应用失败"；缺点是：
- 大文件输出成本高、易被 max_tokens 截断；
- 模型可能"顺手"改写无关部分；
- 需要额外的 diff 渲染让用户看清变化（`render_incremental_response`，16–20）。

**适用场景**：新文件、小文件、弱模型、diff 格式反复失败的兜底。

---

## 5. udiff 格式：标准 diff 的宽容应用

`UnifiedDiffCoder`（`aider/coders/udiff_coder.py`）解析标准 unified diff：

- `get_edits`（52–67）提取 `(path, hunk)`；
- `apply_edits`（69–118）对每个 hunk 调用 `do_replace`（121–145）→ `apply_hunk`（151–200）。

`apply_hunk` 的策略：

1. 先直接应用；
2. 失败则把 hunk 中省略的上下文补全（`make_new_lines_explicit`）；
3. 把连续的空行/变更分段，逐段应用（`apply_partial_hunk`）；
4. 部分 hunk 成功时，仍写入成功部分，并报告失败 hunk（`other_hunks_applied`，41–43）。

错误信息区分两类（16–39）：

- `UnifiedDiffNoMatch`：文件里没有这些行；
- `UnifiedDiffNotUnique`：这些行出现多次，需要更多上下文。

这比 diff 格式更接近模型预训练时见过的 patch 形态，但依赖行号和上下文，模型写错行号时
仍要靠内容匹配兜底。

---

## 6. patch 格式：V4A 与模糊等级

`PatchCoder`（`aider/coders/patch_coder.py`）支持 `*** Begin Patch` / `*** End Patch` 的 V4A 格式，
可表达 Add / Delete / Update / Move。它的特点：

- `find_context_core`（55–77）做三级匹配：完全匹配（fuzz=0）、忽略行尾空白（fuzz=1）、
  忽略首尾空白（fuzz=100）；EOF 场景额外加惩罚（`find_context`，80–92）。
- 解析时先读取被引用文件，文件不存在直接报 `DiffError`（256–272）。
- 应用时再次校验删除行是否与当前文件一致（673–691），防止"解析后文件被改"的竞态。
- 同一文件多个 Update 块会合并（329–353），避免重复应用。

V4A 的优点是表达力强、对模型友好（GPT-4.1 系列常用）；缺点是解析器复杂，格式错误时的
错误信息不如 SEARCH/REPLACE 直观。

---

## 7. architect：规划与执行分离

`ArchitectCoder` 继承 `AskCoder`，但重写 `reply_completed`（`aider/coders/architect_coder.py:11–48`）：

1. 主模型（architect）只输出"怎么改"的自然语言方案，不直接改文件；
2. 用户确认（或 `--auto-accept-architect`）；
3. 用 `editor_model` + `editor_edit_format` 创建一个新的 Coder；
4. 把 architect 的输出作为 user message 喂给 editor，让它生成具体编辑；
5. editor 继承当前文件上下文，但清空对话历史（38–39），避免规划文本干扰编辑格式。

这是一个**两阶段 agent**：planner 负责正确性，executor 负责格式与落地。它把"想清楚"和
"改对"解耦，适合复杂重构；代价是两次模型调用和额外的上下文传递。

---

## 8. 可靠性设计的六个原则

1. **协议显式**：格式规则、示例、解析器、错误信息使用同一套语法。
2. **严格优先**：先精确匹配，再逐步放宽；放宽有边界，且失败要可解释。
3. **失败要教**：错误信息包含"实际文件内容片段"和"下一步怎么做"，而不只是"失败"。
4. **成功要告知**：告诉模型哪些块已成功，避免重复发送。
5. **先演算再落盘**：dry-run 把"解析成功但应用失败"提前暴露。
6. **可回滚**：任何落盘前都有 git 检查点；编辑失败不会留下半成品。

---

## 9. 自测题

1. 为什么 `diff` 格式在"精确匹配、空白匹配、`...` 匹配"之后停手，而不继续做编辑距离
   模糊匹配？举一个模糊匹配会造成真实 bug 的例子。
2. `whole` 格式的文件名推断有哪三个来源？优先级为什么是 `block > saw > chat`？
3. `udiff` 的"部分 hunk 成功"与 `diff` 的"部分块成功"在反馈策略上有什么共同点？
4. architect 模式为什么要清空 editor 的对话历史？不清空会怎样？
5. 如果让你为一种新模型选择编辑格式，你会看哪些能力指标？如何用 benchmark 验证？
