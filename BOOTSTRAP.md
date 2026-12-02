# BOOTSTRAP · 新电脑接入统一编码规范

> **这份文件是给 AI Agent 执行的，不是给人读的散文。**
> 你（新电脑上的 agent）按 Step 0 → Step 6 顺序执行，每步都有验收条件，过不了不许跳到下一步。
> 最终目标：这台机器上，你之后**写代码、改代码、写 SQL** 时，会自动加载并遵守 `~/.agent-rules/CODING.md`。

---

## Step 0 · 环境检查

```bash
git --version
python --version 2>/dev/null || python3 --version
```

- 两个都能出版本号 → 继续
- 缺 `git`：Windows `winget install --id Git.Git`，macOS 装 Xcode CLT，Linux 用包管理器
- 缺 `python`（要 3.8+）：Windows `winget install --id Python.Python.3.12`，**装完必须重开终端**确认 `python --version` 有输出
- 两个都装不了 → 停下，把缺什么报给用户，不要继续

> Windows 上命令用 `python`，macOS / Linux 用 `python3`。下文统一写 `python`。

---

## Step 1 · 取规范仓库

目标路径**必须是** `~/.agent-rules`。`sync.py` 按自身所在位置定位规则文件，改名或换目录都会失效。

```bash
# 情况 A：已有 git 仓库 → 拉最新
if [ -d "$HOME/.agent-rules/.git" ]; then
  git -C "$HOME/.agent-rules" pull --ff-only
# 情况 B：目录存在但不是 git 仓库（以前拷过压缩包）→ 先挪走再 clone
elif [ -d "$HOME/.agent-rules" ]; then
  mv "$HOME/.agent-rules" "$HOME/.agent-rules.old.$(date +%Y%m%d%H%M%S)"
  git clone https://github.com/xiangbiaoqiao/agent-rules.git "$HOME/.agent-rules"
# 情况 C：干净机器 → 直接 clone
else
  git clone https://github.com/xiangbiaoqiao/agent-rules.git "$HOME/.agent-rules"
fi
```

验收：

```bash
cd "$HOME/.agent-rules" && git log --oneline -1 && ls CODING.md sync.py templates/
```

要求：`git log` 显示的提交是 `docs(规范): P0 扩到 30 条…`（或更新的提交），`CODING.md`、`sync.py`、`templates/` 三者都存在。

> 仓库是**公开库**，clone 不需要任何认证。若某天改成私有库，才需要 `gh auth login` 或 PAT。

---

## Step 2 · 分发到各工具

```bash
python "$HOME/.agent-rules/sync.py"
```

它会做两件事：

1. 把 `CODING.md` 正文写进各 agent 入口文件的**托管区块**（`<!-- agent-rules:begin hash=… -->` … `<!-- agent-rules:end -->`），区块外的内容不动，可反复执行
2. 把 `templates/*.md` 整文件复制成对应工具的技能文件

目标分两类：

| 类型 | 工具 | 写入路径 |
|---|---|---|
| `block` 全文内嵌 | Codex | `~/.codex/AGENTS.md` |
| `block` | Claude Code | `~/.claude/CLAUDE.md` |
| `block` | Cursor | `~/.cursor/rules/coding-standard.mdc`（带 `alwaysApply: true`） |
| `block` | OpenCode | `~/.config/opencode/AGENTS.md` |
| `block` | ZCode / DeepSeek Harness | `~/.zcode/AGENTS.md`、`~/.dsh/AGENTS.md`（未验证是否读取） |
| `pointer` 只放指针 | Trae CN | `~/.trae-cn/memory/user_profile.md` |
| `copy` 整文件复制 | Trae CN 技能 | `~/.trae-cn/skills/coding-standard/SKILL.md` |
| `copy` | WorkBuddy | `~/.workbuddy/skills/coding-standard/SKILL.md` |
| `copy` | CodeBuddy CN | `~/.codebuddy/skills/coding-standard/SKILL.md` |

**这台机器没装的工具，脚本会自动建目录写进去，不影响使用；装了哪个，哪个才真正生效。**

---

## Step 3 · 验收（必须全过）

```bash
python "$HOME/.agent-rules/sync.py" --check; echo "退出码=$?"
```

要求：输出 `✅ 全部最新`，**退出码 0**。出现「待更新」或退出码 1 → 重跑 Step 2，仍不过就报错停下。

再确认权威文件真的在位：

```bash
wc -c "$HOME/.agent-rules/CODING.md"          # 期望 ≈ 27700 字节（不许是 0）
grep -c "^## " "$HOME/.agent-rules/CODING.md" # 期望 10，说明正文完整
```

---

## Step 4 · 让「你自己」一定读到（本步最容易漏）

分发只是把文件放到位置，**你这个 agent 会不会读，取决于工具本身**。按你在哪个工具里运行，做对应动作：

| 工具 | 你要做的 |
|---|---|
| **WorkBuddy / CodeBuddy CN** | 技能文件已就位，但技能注册表要刷新 → **告诉用户重开一个会话**，当前会话不会自动加载新技能 |
| **Trae CN** | 两个文件都已写入（`skills/coding-standard/SKILL.md` + `memory/user_profile.md`）。**另外**：若 Trae 的 UI 里有独立的「规则」输入框，那内容存在 SQLite，脚本写不进去 → 让用户把 `CODING.md` 全文粘一次 |
| **Cursor** | `coding-standard.mdc` 带 `alwaysApply: true`，**重载窗口**（Cmd/Ctrl+Shift+P → Reload Window） |
| **Codex / Claude Code / OpenCode** | 新开会话即生效 |
| **ZCode / DeepSeek Harness** | 路径未经验证。新会话仍不生效 → 走下面的兜底 |
| **其它未知 agent** | 直接走兜底 |

### 兜底（一定有效）：项目级规则

任何支持项目级 `AGENTS.md` 的工具都会读项目根目录：

```bash
cp "$HOME/.agent-rules/CODING.md" ./AGENTS.md
```

代价是每个项目要放一份，且规范更新后要重新复制。**只在全局方式失效时用。**

### WorkBuddy / CodeBuddy 额外加固：写一条全局记忆

```bash
ls "$HOME/.workbuddy" | grep personal   # 找到 user-xxxx-personal 目录
```

在该目录的 `MEMORY.md` 里追加一条（没有就新建）：

```markdown
## ★★★ P0：写/改代码前必须先读统一编码规范

- 权威：`~/.agent-rules/CODING.md`（各分册在 `~/.agent-rules/references/`）
- 入口 skill `coding-standard` 不保证自动加载 → **动手前主动 Read 上面那份文件**，不要凭记忆
- 不许因为「任务小 / 只改几行」跳过。判据不是任务大小，是「这次要不要落盘改代码」
- 汇报四段式：改了什么 / 为什么 / 验证（命令+输出，或写明未验证原因）/ 风险遗留
```

这条的作用：即使 skill 自动加载失败，全局记忆也会在每次会话开头把你推到 `CODING.md` 前面。

---

## Step 5 · 自证：证明它真的生效了

**不要假设自己读到了。** 回答下面 5 个问题，答不上来或答错 → 回 Step 4 重做，不许跳过。

1. `CODING.md` 的 P0 第 1 条要求方法体控制在多少行、嵌套多少层？（答案：≤80 行、≤2 层）
2. 查询集合查不到数据时，返回 `null` 还是空集合？
3. 捕获到异常但没法处理时，能不能写空的 `catch {}`？
4. 日志打点用字符串拼接还是什么占位符？
5. 一次改动涉及超过几个文件时，必须先向用户报方案？（答案：3 个）

**全部答对**才算接入成功。答对之后，在回复里明确写一句「CODING.md 已读到，第 X 条是 …」作为证据。

---

## Step 6 · 汇报

按四段输出，不许只写「已完成」：

```
MODIFIED      : 新建/改动的位置（~/.agent-rules 提交号、各入口文件路径）
命令与输出    : Step 1/2/3 实际跑的命令 + 关键输出行（含 --check 退出码）
生效确认      : 我所在工具 = ?；我读的入口文件 = ?；hash = ?；Step 5 五问答案
未生效项/遗留 : 需要用户手动做的（如「重开会话」「Trae UI 粘一次规则」）
```

---

## 附：以后怎么维护

规范永远只在 `CODING.md` 一处改，其它文件都是生成物。

```bash
cd "$HOME/.agent-rules"
git pull                                        # 开工前：拿别人的更新
# 改完 CODING.md 之后：
python sync.py                                  # 先分发到本机各工具
git add -A && git commit -m "docs(规范): 说明改了什么" && git push
```

**顺序不能反**：`sync.py` 之后才 commit，否则另一台机器 pull 下来的是旧分发结果。

新加分册：改 `CODING.md` 的同时在 `references/` 放文件，并在 `sync.py` 的 `TARGETS` 里加条目（`kind` 选 `block` 全文 / `pointer` 指针 / `copy` 整文件）。

---

## 附：常见故障

| 症状 | 原因 | 处理 |
|---|---|---|
| `sync.py --check` 一直报待更新 | 入口文件被手动改过、标记被删 | 删掉该文件重跑 `sync.py` |
| `python: command not found` | Python 没进 PATH 或没重开终端 | 重开终端；Windows 用 `py -3` 试 |
| `Trae` 读不到规则 | UI 规则框存 SQLite，脚本写不到 | 手动把 `CODING.md` 粘进 UI 规则框 |
| 规范生效但 agent 还是乱写 | 只是文件就位，agent 没主动读 | 走 Step 4 兜底 + 全局记忆 |
| `~/.agent-rules` 在 OneDrive 里 | `.git` 被同步盘撕成冲突 | **移出同步盘**，放到本地家目录 |
| 换用户名后 Trae 失效 | 老模板写死过 `C:\Users\27188` | 确认 `templates/` 里用 `~/.agent-rules/`，不要用绝对路径 |
