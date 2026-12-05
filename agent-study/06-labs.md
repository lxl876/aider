# 06 · 实验手册：从读代码到亲手验证

> 读代码只能建立"我以为我懂了"的错觉。本章的每个实验都要求你观察一个具体输出、
> 回答一个问题、留下一个结论。前 5 个实验不需要真实 LLM API；后 3 个需要。

---

## 0. 环境准备

```bash
cd /workspace
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# 验证
python -c "import aider; print(aider.__version__)"
pytest tests/basic/test_editblock.py -q
```

> 依赖较重。若只想做"纯解析"实验，也至少需要 `tree-sitter`、`grep-ast`、`networkx`
> 等核心依赖；直接安装 `-e .` 最省事。

---

## 实验 1：看清一次请求的真实消息

**目标**：验证 ChatChunks 的顺序与 system prompt 的内容。

```bash
OPENAI_API_KEY=dummy python -m aider \
  --model gpt-4o-mini \
  --show-prompts \
  --no-show-model-warnings \
  --yes-always \
  aider/coders/base_coder.py
```

观察：

1. 第一条 system 消息包含哪些部分？（角色、格式规则、平台、语言、shell）
2. `examples` 是独立消息还是拼进 system？
3. 文件内容是用什么 role 发送的？前后各有一条什么消息？
4. 末尾的 `reminder` 在哪里？内容是什么？
5. 输出里有没有 repo map？它出现在文件内容之前还是之后？

**结论问题**：如果把 `reminder` 删掉，模型的格式错误率可能如何变化？为什么？

---

## 实验 2：观察仓库地图的取舍

**目标**：理解 token 预算如何影响地图内容。

```bash
# 默认预算
python -m aider --show-repo-map --model gpt-4o-mini --yes-always \
  aider/coders/base_coder.py

# 小预算
python -m aider --show-repo-map --map-tokens 256 --model gpt-4o-mini --yes-always \
  aider/coders/base_coder.py

# 大预算
python -m aider --show-repo-map --map-tokens 2048 --model gpt-4o-mini --yes-always \
  aider/coders/base_coder.py
```

观察：

1. 256 token 时保留了哪些文件/符号？2048 时多了什么？
2. chat 中的 `aider/coders/base_coder.py` 是否出现在地图里？为什么？
3. 地图里每个文件只显示哪些行？函数体被保留了吗？
4. 把 `aider/coders/base_coder.py` 从命令行参数去掉（无 chat 文件），地图是否变大？

**结论问题**：仓库地图的"信息密度"来自哪里？为什么它比"文件名列表"有用？

---

## 实验 3：解析器游乐场

**目标**：不调用 LLM，直接观察 `SEARCH/REPLACE` 如何被解析和匹配。

创建 `/tmp/parser_lab.py`：

````python
from aider.coders.editblock_coder import (
    find_original_update_blocks,
    replace_most_similar_chunk,
    DEFAULT_FENCE,
)

def parse(text):
    return [e for e in find_original_update_blocks(text, DEFAULT_FENCE, ["demo.py"]) if e[0]]

# 1. 正常解析
resp = """demo.py
```python
<<<<<<< SEARCH
return a - b
=======
return a + b
>>>>>>> REPLACE
```"""
print("parsed:", parse(resp))

# 2. 缺分隔符：应抛 ValueError，且带位置提示
bad = """demo.py
```python
<<<<<<< SEARCH
return a - b
>>>>>>> REPLACE
```"""
try:
    parse(bad)
except ValueError as e:
    print("parse error:\n", e)

# 3. 精确匹配
whole = "def add(a, b):\n    return a - b\n"
print("exact:", replace_most_similar_chunk(whole, "    return a - b\n", "    return a + b\n"))

# 4. 缩进不一致：应能通过"忽略前导空白"修复
whole2 = "def add(a, b):\n        return a - b\n"
print("indent:", replace_most_similar_chunk(whole2, "    return a - b\n", "    return a + b\n"))

# 5. 内容真的不同：应返回 None（不会模糊替换）
whole3 = "def add(a, b):\n    return a - b  # TODO\n"
print("mismatch:", replace_most_similar_chunk(whole3, "    return a - b\n", "    return a + b\n"))

# 6. 重复行：只替换第一个匹配
whole4 = "x = 1\nx = 1\n"
print("first only:", replace_most_similar_chunk(whole4, "x = 1\n", "x = 2\n"))
````

运行：

```bash
python /tmp/parser_lab.py
```

观察：

1. 第 2 个用例的错误信息包含什么？它是给用户看的还是给模型看的？
2. 第 4 个用例为什么能成功？缩进是怎么被恢复的？
3. 第 5 个用例为什么返回 `None` 而不是"尽力替换"？
4. 第 6 个用例的结果说明 SEARCH 唯一性为什么重要？

**进阶**：把第 5 个用例的 SEARCH 改成带 `...` 的形式，观察 `try_dotdotdots` 的行为。

---

## 实验 4：跑测试，理解"确定性边界"

```bash
pytest tests/basic/test_editblock.py -q
pytest tests/basic/test_udiff.py -q
pytest tests/basic/test_repomap.py -q
pytest tests/basic/test_coder.py -q
```

观察：

1. 哪些测试在 mock LLM？哪些在测纯函数？
2. `test_editblock.py` 里有多少用例在测"失败反馈"而不是"成功应用"？
3. `test_repomap.py` 如何构造仓库和查询？
4. 如果让你加一个"缩进不匹配但内容相同"的测试，你会放在哪个文件？

**结论问题**：为什么 aider 的单测重点在解析器/状态机，而不是"端到端让模型改代码"？

---

## 实验 5：追踪一次真实 turn（需要 API Key）

```bash
export OPENAI_API_KEY=sk-...
python -m aider \
  --model gpt-4o-mini \
  --llm-history-file /tmp/aider-llm.log \
  --verbose \
  --yes-always \
  demo.py
```

在交互里输入：

```
把 add() 改成返回 a + b
```

观察 `/tmp/aider-llm.log`：

1. 第一次请求的消息顺序；
2. 模型回复的格式；
3. 如果故意让它失败（例如先手动改掉 `return a - b` 那一行），错误反馈长什么样；
4. 反思请求与第一次请求的差异（多了哪些消息）。

**安全提示**：`--yes-always` 会自动同意编辑和命令，只在临时仓库里使用。

---

## 实验 6（压轴）：100 行迷你 agent

**目标**：用 aider 的解析器 + 一个"假 LLM"，亲手实现"生成 → 解析 → 落盘 → 测试 →
反思"的闭环。这个实验把整份文档串起来。

创建 `/tmp/mini_agent.py`：

````python
"""最小可用的编辑 agent：假 LLM + aider 的 SEARCH/REPLACE 解析器。"""
import subprocess
import sys
import tempfile
from pathlib import Path

from aider.coders.editblock_coder import (
    DEFAULT_FENCE,
    do_replace,
    find_original_update_blocks,
)

TASK = "fix add() so it returns the sum"

# 第一轮：故意让 SEARCH 匹配不上（文件里有 # TODO）
ROUND1 = """fix.py
```python
<<<<<<< SEARCH
    return a - b
=======
    return a + b
>>>>>>> REPLACE
```"""

# 第二轮：模型看到错误反馈后修正 SEARCH
ROUND2 = """fix.py
```python
<<<<<<< SEARCH
    return a - b  # TODO
=======
    return a + b
>>>>>>> REPLACE
```"""

def apply_response(response: str, root: Path):
    edits = [e for e in find_original_update_blocks(response, DEFAULT_FENCE, ["fix.py"]) if e[0]]
    errors, changed = [], []
    for path, original, updated in edits:
        full = root / path
        content = full.read_text() if full.exists() else ""
        new_content = do_replace(full, content, original, updated, DEFAULT_FENCE)
        if new_content is None:
            errors.append(
                f"SEARCH 未匹配 {path}：\n{original}\n"
                f"文件实际内容：\n{content}"
            )
        else:
            full.write_text(new_content)
            changed.append(path)
    return changed, "\n".join(errors)

def run_test(root: Path):
    code = "from fix import add; assert add(2, 3) == 5, add(2, 3)"
    r = subprocess.run([sys.executable, "-c", code], cwd=root, capture_output=True, text=True)
    return r.returncode, (r.stdout + r.stderr).strip()

def main():
    root = Path(tempfile.mkdtemp(prefix="mini-agent-"))
    (root / "fix.py").write_text("def add(a, b):\n    return a - b  # TODO\n")
    print(f"workspace: {root}")

    for round_no, response in enumerate([ROUND1, ROUND2], 1):
        print(f"\n=== round {round_no} ===")
        changed, errors = apply_response(response, root)
        print("changed:", changed)

        code, output = run_test(root)
        if code == 0:
            print("test: PASS")
            print("final file:\n" + (root / "fix.py").read_text())
            return

        print(f"test: FAIL\n{output}")
        if errors:
            # 这就是下一轮要发给模型的 reflected_message
            print("\n[reflected_message]\n" + errors)

    print("\n达到最大反思次数，停止")

if __name__ == "__main__":
    main()
````

运行：

```bash
python /tmp/mini_agent.py
```

观察：

1. 第一轮 `do_replace` 返回了什么？错误文本是否足够让"模型"修正？
2. 第二轮为什么能成功？
3. 你的循环有没有次数上限？如果没有，什么情况下会死循环？
4. 如果测试失败但编辑成功，你的错误反馈会包含什么？

**扩展任务**（任选其一）：

- 把假 LLM 换成真实 `litellm.completion`，用 system prompt 要求输出 SEARCH/REPLACE；
- 增加 lint：落盘后跑 `python -m py_compile`，失败则进入下一轮；
- 增加 git 检查点：每轮前 `git add -A && git commit`，失败时 `git reset --hard`；
- 增加 dry-run：先对每个块调用 `do_replace`，全部成功才写盘；
- 对比 `whole` 格式：让假 LLM 输出整个文件，观察 token 与失败率差异。

---

## 实验 7：对比编辑格式（需要 API Key）

在临时目录创建一个 50 行左右、有 3 处 bug 的小项目，分别用：

```bash
python -m aider --model gpt-4o-mini --edit-format whole --yes-always --no-auto-commits
python -m aider --model gpt-4o-mini --edit-format diff  --yes-always --no-auto-commits
python -m aider --model gpt-4o-mini --edit-format udiff --yes-always --no-auto-commits
```

记录：

| 格式 | 输入 token | 输出 token | 成本 | 是否一次成功 | 反思次数 | 失败原因 |
|---|---|---|---|---|---|---|
| whole | | | | | | |
| diff | | | | | | |
| udiff | | | | | | |

**结论问题**：在你的模型上，哪种格式的"成本 × 成功率"最好？这与模型训练数据有什么关系？

---

## 实验 8：读 benchmark，设计自己的评估

不用跑 benchmark，先读数据：

- `benchmark/README.md` 的报告字段；
- `aider/website/_data/polyglot_leaderboard.yml`、`architect.yml`、`edit_leaderboard.yml`。

练习：

1. 找一份报告，计算 `pass_rate_2 - pass_rate_1`，说明"自我修复"贡献了多少。
2. 找 `percent_cases_well_formed` 最低的模型，猜它失败在格式还是能力。
3. 比较同模型不同 `edit_format` 的 `total_cost` 与 `pass_rate_1`，画一张二维图。
4. 为你自己的工作流设计 10 个任务，写清评分方式、尝试次数、要记录的指标。

---

## 实验记录模板

每个实验留一条记录，避免"看过就忘"：

```markdown
### 实验 N：<名称>
- 假设：
- 命令：
- 观察（原始输出/截图/数字）：
- 与预期的差异：
- 结论（一句话）：
- 如果重做，我会改：
```

---

## 完成标准

- [ ] 能不看代码解释 `--show-prompts` 输出的每一段来自哪里
- [ ] 能解释仓库地图在 256/2048 token 下的差异
- [ ] 能手工制造并修复一次 SEARCH 不匹配
- [ ] 迷你 agent 能跑通两轮并打印失败反馈
- [ ] 能说出你的模型最适合哪种编辑格式，并用数据支撑
