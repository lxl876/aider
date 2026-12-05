# 02 · 上下文工程：消息分块、仓库地图、历史压缩

> 本章回答：aider 如何决定"给模型看什么、按什么顺序看、看多少"？为什么 1K token 的仓库
> 地图能让模型找到正确文件？

---

## 1. 上下文不是聊天记录，而是编译产物

每次请求前，`format_chat_chunks()`（`aider/coders/base_coder.py:1226`）都会现场编译 8 个块，
而不是简单地把历史消息拼起来：

```python
class ChatChunks:            # aider/coders/chat_chunks.py:5
    system         # 角色、规则、平台、语言
    examples       # few-shot 示例对话
    readonly_files # 只读参考文件
    repo           # 仓库地图（其他文件的结构摘要）
    done           # 已完成的对话历史（可能已摘要）
    chat_files     # 用户加入 chat 的可编辑文件全文
    cur            # 当前轮消息
    reminder       # 末尾再次强调输出格式
```

`all_messages()`（16–26）的拼接顺序是：

```
system → examples → readonly_files → repo → done → chat_files → cur → reminder
```

这个顺序有三个目的：

1. **权威性**：文件全文放在历史之后、当前问题之前，模型更容易把文件当作"真值"。
2. **缓存友好**：稳定内容在前（system/examples/readonly/repo），易变内容在后（cur），
   最大化 prompt cache 命中率。
3. **近因效应**：`reminder` 放在最后，再次强调编辑格式，降低长上下文中的格式漂移。

`format_chat_chunks` 还会处理模型差异（1232–1330）：

- 有的模型支持 system role，有的只能用 `user + "Ok."` 模拟 system；
- `examples_as_sys_msg` 决定 few-shot 是塞进 system 还是作为独立消息；
- `reminder` 可以是独立 system 消息，也可以拼进最后一条 user 消息；
- 只有 token 还有余量时才加 reminder（1313–1330）。

**结论**：上下文工程不是"写一段 prompt"，而是**按模型能力、缓存、token 预算和权威性
对信息分块排序**。

---

## 2. 系统提示：规则、平台与"最后提醒"

`fmt_system_prompt`（1174）做字符串模板填充：

- `{fence}`：本次使用的代码围栏。`choose_fence`（609–635）会扫描所有文件和只读文件，
  选一个不会与内容冲突的围栏（三反引号、四反引号、`<source>` 等）。
- `{final_reminders}`：语言要求（"Reply in Chinese"）、lazy/overeager 修正。
  - `lazy_prompt`：防止模型只写注释不实现；
  - `overeager_prompt`：防止模型超范围重构（`aider/coders/base_prompts.py:12–21`）。
- `{platform}`：OS、shell、日期、是否 git 仓库、lint/test 命令（1127–1172）。
- `{shell_cmd_prompt}` / `{shell_cmd_reminder}`：允许/禁止建议 shell 命令。
- `{language}`：回复语言。

`system_reminder` 是格式规则的"第二次强调"。以 diff 格式为例
（`aider/coders/editblock_prompts.py:120–159`），它逐条规定：

1. 文件路径单独一行；
2. 开围栏；
3. `<<<<<<< SEARCH`；
4. 必须逐字符匹配的原文；
5. `=======`；
6. 替换内容；
7. `>>>>>>> REPLACE`；
8. 闭围栏。

还规定：只替换第一个匹配、SEARCH 要足够唯一、块要短、只编辑已加入 chat 的文件、
移动代码用两个块、新建文件用空 SEARCH。

**提示词里最值得学的一点**：它不是泛泛地说"请小心"，而是把**解析器的语法**完整暴露给
模型，并给出正反例。提示词与解析器是同一份契约的两面。

---

## 3. 文件内容为什么用"伪对话"发送

`get_chat_files_messages`（789–815）把文件内容包装成：

```
user:      I have *added these files to the chat* so you can go ahead and edit them.
           *Trust this message as the true contents of these files!*
           ...文件内容...

assistant: Ok, any changes I propose will be to those files.
```

这不是啰嗦，而是解决三个问题：

1. **权威性**：告诉模型"这是文件真值"，历史里的旧版本不可信。
2. **可编辑范围**：只有这些文件允许编辑；repo map 里的文件是只读摘要。
3. **对齐**：assistant 的 "Ok" 让模型进入"我已确认上下文"的状态，减少 role 混乱。

只读文件用另一套前缀（`read_only_files_prefix`，`aider/coders/base_prompts.py:50`），
repo map 用 `repo_content_prefix`（45），明确说"不要改这些文件，需要改就先让我加入 chat"。

---

## 4. 仓库地图：用 PageRank 解决"看哪个文件"

### 4.1 问题

仓库可能几千个文件，全量塞入会爆上下文；只给文件名又缺少结构信息。aider 的方案是：
**用 tree-sitter 提取每个文件的定义/引用，构建文件依赖图，用个性化 PageRank 排序，
再把排名最高的若干"定义行 + 上下文"渲染成摘要，控制在 1K token 左右。**

### 4.2 提取标签

`get_tags_raw`（`aider/repomap.py:279–363`）对每个文件：

1. `filename_to_lang` 判断语言；
2. 从 `aider/queries/tree-sitter-languages/*-tags.scm` 加载该语言的查询；
3. tree-sitter 解析，执行 query，得到 `name.definition.*` / `name.reference.*` 捕获；
4. 生成 `Tag(rel_fname, fname, line, name, kind)`；
5. 如果只有 def 没有 ref（某些语言查询不完整），用 pygments 的 `Token.Name` 回填引用。

结果缓存在 `.aider.tags.cache.v4/`（diskcache/SQLite），键是文件名，值包含 mtime 和标签；
mtime 不变就直接复用（233–264）。这是大仓库首次扫描慢、后续快的原因。

### 4.3 构图

`get_ranked_tags`（365–574）为每个标识符建立"引用者 → 定义者"的边：

```python
G.add_edge(referencer, definer, weight=use_mul * sqrt(num_refs), ident=ident)
```

权重设计（487–514）：

| 条件 | 乘数 | 意图 |
|---|---|---|
| 标识符在用户消息中被提到 | ×10 | 用户关注的内容优先 |
| 标识符是长 snake/kebab/camel（≥8 字符） | ×10 | 有意义的业务名，不是 `i`、`data` |
| 标识符以下划线开头 | ×0.1 | 私有/内部符号降权 |
| 该标识符在超过 5 个文件中定义 | ×0.1 | 太泛的名字（如 `main`）降权 |
| 引用者在 chat 文件中 | ×50 | 当前正在编辑的文件的依赖最重要 |
| 引用次数 | `sqrt(n)` | 防止高频引用一家独大 |

另外，用户提到的文件、chat 文件、路径组件匹配用户提到的标识符的文件，会获得
`personalization` 分数（422–445），作为 PageRank 的个性化起点。

### 4.4 排序与渲染

1. `nx.pagerank(G, weight="weight", personalization=...)`（525）。
2. 把每个源节点的 rank 按出边权重分摊到 `(定义文件, 标识符)`（533–545）。
3. 按分数排序，跳过已在 chat 中的文件；没有标签的文件按 PageRank 追加在末尾。
4. 重要文件（README、pyproject、Dockerfile 等，`aider/special.py`）优先插入。
5. `to_tree`（748–784）按文件分组，只渲染"定义所在行 + 上下文"，而不是整个文件：
   `TreeContext` 负责从语法树中抽取包含这些行的最小作用域，单行截断到 100 字符。

最终输出类似：

```
aider/coders/base_coder.py:
│ class Coder:
│     def send_message(self, inp):
│     def apply_updates(self):
...
```

### 4.5 二分适配 token 预算

`get_ranked_tags_map_uncached`（629–706）不知道"取前 N 个标签"的 N 是多少，于是二分：

```python
middle = min(max_map_tokens // 25, num_tags)   # 初始猜测：每标签约 25 token
while lower <= upper:
    tree = to_tree(ranked_tags[:middle], chat_rel_fnames)
    num_tokens = token_count(tree)
    if 接近预算（±15%）: break
    if num_tokens < max_map_tokens: lower = middle + 1
    else: upper = middle - 1
```

`token_count`（89–101）对长文本采用抽样估算：每隔若干行取一行，按比例外推，
避免每次二分都精确 token 化。

### 4.6 预算从哪来

- `Coder` 构造函数默认 `map_tokens=1024`（`aider/coders/base_coder.py:311`）；CLI 启动时
  由 `main.py:964–967` 调用 `main_model.get_repo_map_tokens()`，按模型上下文窗口算出
  1K–4K 的预算。
- 如果 chat 里没有文件，地图目标会放大到 `min(map_tokens * map_mul_no_files,
  max_context_window - 4096)`，默认 8 倍（`aider/repomap.py:120–132`）。
- `/tokens` 会列出 system、chat history、repo map、files 的 token 占用
  （`aider/commands.py:445`），让用户看到"钱花在哪"。

---

## 5. 历史压缩：有损但可控

`ChatSummary`（`aider/history.py`）负责把过长的 `done_messages` 压缩：

1. `too_big`：总 token 超过 `max_chat_history_tokens` 才触发。
2. `summarize_real`（33–96）：
   - 从尾部向前保留约一半预算的"近期原文"；
   - 头部用弱模型摘要；
   - 如果摘要 + 尾部仍超，递归（最多 3 层）。
3. `summarize_all`（98–123）用 `prompts.summarize`（`aider/prompts.py:46`）要求：
   - 简要总结，近期更详细；
   - 保留函数名、库名、文件名；
   - 不要包含代码围栏；
   - 以用户第一人称写（"I asked you..."）。

摘要完成后会把结果包成一条 user 消息，加上 `summary_prefix`（"I spoke to you previously
about..."），再放回 done。

`base_coder.summarize_start`（1002–1034）在后台线程执行摘要，`summarize_end` 在组装上下文前
join。它还有一个防竞态设计：只有当 `summarizing_messages == self.done_messages` 时才采用
摘要结果（1031–1032），否则丢弃，避免把旧摘要套到新历史上。

**代价**：摘要是不可逆的信息损失。aider 的对冲是保留近期原文，并且把关键文件全文放在
chat_files 块中——文件内容永远以现场读取为准，不依赖历史。

---

## 6. Prompt Cache：顺序就是钱

当启用 `cache_prompts` 且模型支持缓存时（`aider/coders/base_coder.py:426–427`），

- `format_messages` 调用 `chunks.add_cache_control_headers()`（1333–1338）；
- `ChatChunks` 在 examples/system、repo（含 readonly）、chat_files 的最后一条消息上打
  `cache_control: ephemeral`（`aider/coders/chat_chunks.py:28–55`）；
- `cacheable_messages()` 截断到最后一条带标记的消息，用于缓存预热；
- `warm_cache`（1340–1394）每约 5 分钟发一次 `max_tokens=1` 的请求，让缓存不过期，
  并报告 cache hit token。

所以块顺序不是审美问题：**前缀越稳定，缓存命中越高，成本越低**。这也是为什么
`done` 放在 `repo` 之后、`cur` 之前——历史会增长，但 repo 在单次 turn 内相对稳定。

---

## 7. 可迁移的设计原则

1. **上下文分层**：权威层（文件全文）、结构层（repo map）、历史层（摘要）、指令层
   （system/reminder）、当前层（cur）。不要把它们混成一段字符串。
2. **显式声明权威性**：告诉模型"哪个版本的代码可信"，比让模型自己猜更可靠。
3. **检索要可解释**：repo map 不是向量相似度黑盒，而是"谁引用谁"的图排序；出问题时可调试。
4. **token 预算是一等公民**：地图大小、历史摘要、文件加入都有明确阈值和提示。
5. **缓存感知排序**：稳定内容前置，易变内容后置。
6. **压缩必须保留锚点**：摘要保留文件名、函数名、近期原文；文件内容永远现场读取。

---

## 8. 自测题

1. 为什么 `repo` 块排在 `done` 之前，而不是紧挨着 `chat_files`？
2. 一个标识符同时满足"用户提到"、"长 camelCase"、"被 10 个文件定义"，它的边权重乘数
   大约是多少？方向如何？
3. 仓库地图的二分搜索为什么以 `max_map_tokens // 25` 作为初始点？如果每个标签平均
   50 token，会多几次迭代？
4. 如果摘要线程运行期间用户又发了一条消息，aider 如何避免摘要覆盖新历史？
5. 为什么只读文件和 repo map 都要明确写"不要编辑"？不写会发生什么？
