# 05 · 工程化与评估：模型层、成本、命令系统、Benchmark

> 本章回答：aider 如何把"调用 LLM"工程化？如何控制成本与延迟？如何证明改动真的提升了质量？

---

## 1. 模型抽象：不只是一个模型名

`models.Model`（`aider/models.py:331`）把"模型"拆成三层信息：

### 1.1 能力与设置（ModelSettings）

`ModelSettings`（127–150）定义了一个模型在 aider 里的行为：

```python
name
edit_format            # 默认编辑格式
weak_model_name        # 摘要/commit 用的弱模型
use_repo_map           # 是否使用仓库地图
send_undo_reply        # /undo 后是否让模型回复
lazy / overeager       # 追加提示修正
reminder               # 格式提醒放 sys 还是 user
examples_as_sys_msg    # few-shot 放哪
extra_params           # provider 特有参数
cache_control          # 是否支持 prompt cache
use_system_prompt      # 是否支持 system role
streaming              # 是否支持流式
editor_model_name      # architect 的编辑模型
reasoning_tag          # 推理内容标签
system_prompt_prefix   # 某些模型需要的特殊前缀
accepts_settings       # 支持 reasoning_effort / thinking_tokens 等
```

这些设置在 `aider/resources/model-settings.yml` 中按模型/前缀匹配加载
（154–158），用户可用 `.aider.model.settings.yml` 覆盖（`aider/main.py:335–358`）。

**工程价值**：把"模型差异"从散落的 if/else 收集成数据。新增模型通常只改 YAML，
不改代码。

### 1.2 价格与上下文窗口（ModelInfoManager）

`ModelInfoManager`（161）从 litellm 的 `model_prices_and_context_window.json` 拉取元数据
（162–166），带 24 小时缓存（184–221），并支持本地覆盖文件。它提供：

- `max_input_tokens` / `max_output_tokens`；
- `input_cost_per_token` / `output_cost_per_token`；
- `supports_vision` / `supports_pdf_input`；
- `supports_assistant_prefill`（决定能否"无限输出"）。

`get_repo_map_tokens`（782–789）据此决定仓库地图预算：

```python
map_tokens = max_input_tokens / 8
map_tokens = min(map_tokens, 4096)
map_tokens = max(map_tokens, 1024)
```

小上下文模型给 1K，大上下文模型最多 4K。这是**按模型能力分配上下文预算**的典型做法。

### 1.3 运行时路由：主/弱/编辑模型

- `main_model`：核心推理与编辑；
- `weak_model`：摘要、commit message（`aider/coders/base_coder.py:510`、`aider/repo.py:326–373`）；
- `editor_model`：architect 模式的执行模型（`aider/coders/architect_coder.py:22–26`）。

`get_weak_model`（603–625）在没有配置时回退到主模型；`commit_message_models`
（623）返回 `[weak_model, main_model]`，按顺序尝试——弱模型失败或超上下文时自动升级。

**工程价值**：把"贵模型做难事、便宜模型做杂事"变成默认架构，而不是事后优化。

---

## 2. 调用层：流式、重试、成本

### 2.1 流式

`send`（`aider/coders/base_coder.py:1783`）调用 `model.send_completion`（`aider/models.py:985`），
`show_send_output_stream`（1900–1975）逐 chunk 累计：

- content 累加到 `partial_response_content`；
- reasoning_content 包进 `<reasoning>` 标签，最后再剥离（1986–1992）；
- 每个 chunk 可触发 `live_incremental_response`，由 `mdstream` 实时渲染 Markdown
  （1977–1984、`mdstream.py`）。

流式不仅是为了体验：它让用户在长输出过程中可以中断（Ctrl-C），并且 `FinishReasonLength`
时能拿到已生成内容做 prefill 续写。

### 2.2 重试

`send_message` 的重试策略（1449–1488）：

- 只对 `LiteLLMExceptions` 标记为可重试的错误；
- 退避从 0.125s 开始翻倍，超过 `RETRY_TIMEOUT=60s` 放弃（`aider/models.py:26`）；
- 上下文超限不重试，直接进入引导；
- 其他异常打印 traceback 并结束。

`simple_send_with_retries`（`aider/models.py:1039`）是给摘要/commit 这类非流式调用用的简化版。

### 2.3 成本

`calculate_and_show_tokens_and_cost`（1994–2068）优先使用 provider 返回的 usage，
否则用 token 估算。成本计算（2070–2100）区分：

- 普通输入 token；
- cache write（Anthropic 按 1.25×）；
- cache hit（Anthropic 按 0.10×，DeepSeek 有自己的 cache hit 价格字段）；
- 输出 token。

每次消息后显示 `Tokens: ... sent, ... cache hit, ... received. Cost: $... message,
$... session.`，并上报 analytics（2102–2126）。

**工程价值**：成本是一等指标，和 token 一起实时可见；否则"上下文越堆越多"会在账单上
才被发现。

---

## 3. Prompt Cache 与延迟优化

- 块顺序稳定（见文档 02），缓存标记打在 examples/system、repo、chat_files 的末尾
  （`aider/coders/chat_chunks.py:28–55`）。
- `cacheable_messages`（57–63）截断到最后一条带标记的消息，用于预热。
- `warm_cache`（`aider/coders/base_coder.py:1340–1394`）后台线程每约 5 分钟发一次 `max_tokens=1`
  的请求，保持缓存不过期；可用 `AIDER_CACHE_KEEPALIVE_DELAY` 调整。
- 只有 `cache_prompts` 开启且模型 `cache_control` 支持时才生效。

**权衡**：缓存预热会产生额外请求和少量费用，但对长时间交互的会话，能显著降低首 token
延迟和输入成本。

---

## 4. 命令系统：用命名约定代替注册表

`Commands`（`aider/commands.py:36`）没有显式命令表：

- 任何 `cmd_xxx` 方法自动成为 `/xxx` 命令（276–285）；
- 前缀匹配唯一时执行；有歧义时报错（300–332）；
- `!` 前缀直接映射到 `/run`（312–315）；
- 命令可通过抛 `SwitchCoder` 切换 Coder（`cmd_model` 112、`cmd_architect` 1190）。

`SwitchCoder` 携带新 Coder 的 kwargs，主循环捕获后 `Coder.create(from_coder=coder)`
重建（`aider/main.py:1159–1180`），并把文件、历史、成本、命令对象带过去
（`aider/coders/base_coder.py:153–188`）。

**工程价值**：低仪式感、易扩展；缺点是命令发现依赖 `dir()`，类型提示较弱。

---

## 5. IO 与配置：为交互式 CLI 设计

- `InputOutput`（`aider/io.py:230`）封装 prompt_toolkit、颜色、补全、多行模式、通知。
- `confirm_ask`（807）支持分组 all/skip、never、显式 yes；非交互 EOF 走默认值。
- `get_input`（523）提供路径补全、命令补全、`@` 文件引用。
- 配置搜索顺序：当前目录 `.aider.conf.yml` → git 根 → home（`aider/main.py:464–477`），
  再叠加 `.env` 与模型设置/元数据文件（`aider/main.py:305–409`）。
- 启动时把慢导入（litellm、networkx、numpy）放后台线程（`aider/main.py:1226–1269`），
  优化首次交互延迟。

这些细节不直接提升"任务质量"，但决定工具是否适合长时间、高频使用。

---

## 6. 测试体系

- `pytest.ini` 指定 `tests/basic`、`tests/help`、`tests/browser`、`tests/scrape`；
- `tests/basic` 有 33 个测试文件、约 473 个 `test_` 函数（本快照）；
- 重点覆盖：
  - `test_editblock.py`：文件名解析、SEARCH/REPLACE 匹配、失败反馈；
  - `test_udiff.py`：hunk 应用与部分成功；
  - `test_repomap.py`：标签、排序、token 预算；
  - `test_coder.py`：主循环、反思、提交、lint/test；
  - `test_repo.py`、`test_linter.py`、`test_models.py`、`test_io.py`。

单测的特点是**以解析器和状态机为中心**，而不是 mock LLM 的端到端测试。这是这类系统
最划算的测试策略：LLM 输出不可控，但解析/应用/回滚是确定性的，应该重点测。

---

## 7. Benchmark：端到端评估

`benchmark/README.md` 说明：

- 基于 Exercism 的 polyglot 练习集；
- 每个任务：自然语言需求 → aider 修改文件 → 运行单元测试；
- 在 Docker 内运行，因为会执行 LLM 生成的代码（22–27）；
- 支持 `--threads`、`--num-tests`、`--keywords`、`--tries`；
- 报告 YAML 包含 `pass_rate_1/2`、`percent_cases_well_formed`、`num_malformed_responses`、
  `syntax_errors`、`exhausted_context_windows`、`user_asks`、`total_cost`、
  `seconds_per_case` 等（100–128）。

仓库还带 SWE-bench 相关脚本（`benchmark/swe_bench.py`、`swe-bench-lite.txt`），
说明评估可以扩展到真实 issue 修复。

### 7.1 如何为自己的 agent 设计评估

1. **任务集**：从真实工作流抽样，覆盖简单修改、跨文件重构、bug 修复、测试失败修复。
2. **确定性评分**：单元测试/端到端测试/静态检查，不依赖 LLM 当裁判。
3. **多次尝试**：pass@1、pass@2，区分"一次做对"与"会自我修复"。
4. **协议合规率**：well-formed rate，单独统计格式失败。
5. **成本与延迟**：每任务 token、美元、秒数。
6. **安全性**：危险命令拦截率、越权编辑次数、回滚成功率。
7. **自主性**：需要用户介入的次数。
8. **可复现**：记录代码版本、模型、格式、参数、随机种子。

### 7.2 指标之间的解释关系

| 现象 | 可能原因 | 优化方向 |
|---|---|---|
| pass rate 低，well-formed 高 | 模型代码能力/任务理解问题 | 换模型、改提示、加规划 |
| pass rate 低，well-formed 低 | 格式/模型不匹配 | 换编辑格式、加示例、换模型 |
| pass rate 高，成本高 | 上下文过大/反思过多 | repo map 预算、历史摘要、减少反思 |
| pass rate 高，user_asks 高 | 过于保守 | 放宽权限/自动确认（谨慎） |
| syntax errors 高 | 编辑格式/模型不稳定 | 换 whole/udiff、加 lint 反馈 |

---

## 8. 工程取舍：为什么不用 agent 框架

aider 的选择是**显式代码 + 少量库**：

- 不用 LangChain 之类抽象，避免"框架行为不可见"；
- 编辑协议、状态机、质量闸门全部可读可改；
- 依赖集中在 litellm（模型接入）、tree-sitter（解析）、networkx（图排序）、
  GitPython（版本控制）。

代价：

- 新模型/新 provider 需要适配；
- 没有通用 tool 生态；
- 单进程、单会话，不适合大规模并发。

但对于"AI pair programming"这个明确场景，这种取舍换来了可控性和可靠性。

---

## 9. 自测题

1. `ModelSettings` 里哪些字段直接影响"输出能否被解析"？哪些影响成本？
2. 为什么 `get_repo_map_tokens` 要按 `max_input_tokens / 8` 并夹在 1K–4K 之间？
3. 弱模型在哪些路径上被调用？如果弱模型比主模型贵，会发生什么？
4. benchmark 为什么必须在 Docker 里跑？本地跑的风险是什么？
5. 如果 pass rate 不变但 `num_malformed_responses` 翻倍，你会先查什么？
6. 设计一个"评估 aider 自身改动"的实验：改哪一行、跑哪些测试、看哪些指标？
