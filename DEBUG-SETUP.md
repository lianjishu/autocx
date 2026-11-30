# AutoCX 调试环境搭建指南

> 给「脚本出问题了，想让 AI 帮我修」的同学。
> 我（AI）调 AutoCX 用的是这套环境，装好后 AI 就能直接在你的**真实浏览器**里
> 读页面、看日志、复现 bug、改脚本、热更新验证 —— 不用你来回截图描述。

---

## 0. 一句话总览

要装的东西只有 **4 件**（前 3 件是工具，第 4 件是脚本源码）：

| # | 装什么 | 为什么 | 必需 |
|---|---|---|---|
| 1 | **Node.js**（v18+，推荐 v22） | 跑静态检查 `check.mjs` 和回归测试 | ✅ |
| 2 | **sctl CLI**（单个 exe）+ 后台守护进程 | 命令行驱动你的浏览器和 ScriptCat | ✅ |
| 3 | **sctl Browser 扩展**（跟 ScriptCat 是**两个不同的扩展**） | 让 CLI 能控制浏览器（标签页/页面/网络/控制台） | ✅ |
| 4 | **AutoCX 源码仓库**（git clone） | AI 要改 `.user.js` 源码 | ✅ |

另外两件**可选**：

| # | 装什么 | 什么时候需要 |
|---|---|---|
| 5 | **Python 3.9+** | 只在要动「字体反混淆」那块时用（`tools/gen_refdb.py` 等） |
| 6 | **AI 代理的技能包**（`.agents/skills/`） | 让 AI 知道怎么用 sctl、以及哪些操作不能乱来 |

> ⚠️ 关键提醒：**ScriptCat 扩展 ≠ sctl Browser 扩展**，两个都要装。
> ScriptCat 负责"管脚本"，sctl Browser 负责"管浏览器"。缺一个都跑不起来。

---

## 1. Node.js

- 下载：https://nodejs.org/（选 LTS）
- 验证：打开 PowerShell / 终端

```powershell
node --version     # 期望 v18 以上，我这边是 v22.22.3
```

---

## 2. sctl CLI（命令行）

### 2.1 安装（二选一）

**方式 A：官方脚本（推荐，能拿到最新版）**

```powershell
irm https://raw.githubusercontent.com/scriptscat/sctl/main/scripts/install.ps1 | iex
```

装完在 `%LOCALAPPDATA%\sctl\bin`，把它加进 PATH。

**方式 B：离线包（网络不方便时）**

仓库里已经带了：`.agents/cli/sctl-0.4.1-windows-x86_64/sctl.exe`，直接复制到任意目录，
然后把它所在目录加进 PATH：

```powershell
$env:Path += ";D:\path\to\sctl-0.4.1-windows-x86_64"   # 临时
# 永久：控制面板 → 系统 → 环境变量 → Path 里加上这个目录
```

### 2.2 起守护进程

sctl 的命令都是发给一个**后台守护进程**的，守护进程再通过 WebSocket 找浏览器扩展。

```powershell
sctl serve              # 前台跑（关掉终端就断）
sctl service install    # 装成开机自启的后台服务（推荐）
sctl service start      # 立刻启动
```

> `sctl service install` 在 Windows 上会注册成计划任务。

### 2.3 配对（这一步需要你本人操作，两次）

`sctl connect` 会打印一个**一次性配对码**，一个码只能配一个扩展，所以要跑两次：

```powershell
sctl connect
```

**第一次 —— ScriptCat**：
- 打开 ScriptCat → 设置 → 打开**「外部访问 / External Access」**
- 把 `sctl connect` 打印的码填进去

**第二次 —— sctl Browser**：
- 从 [Chrome 应用商店](https://chromewebstore.google.com/detail/sctl-browser/biafbcaobbmcodfinffakgpdgaiodbgk)
  或 [Edge 加载项](https://microsoftedge.microsoft.com/addons/detail/sctl-browser/nbmnkdfbjdhbdjjffgkocfdkemockepa) 安装
  （需要 **Chrome/Edge 125 或更高**）
- 离线装法：把 `.agents/extension/sctl-browser-extension-0.4.1/` 解压后，
  打开 `chrome://extensions` → 右上角开**开发者模式** → **加载已解压的扩展程序** → 选那个目录
- 点扩展图标打开弹窗，把码填进去

### 2.4 验证

```powershell
sctl status        # 守护进程 + ScriptCat 连接情况
sctl scriptcats    # 已配对的 ScriptCat 实例
sctl browsers      # 已配对的 sctl Browser 实例
```

期望输出类似：

```
daemon version: 0.4.1
extension connected: true
browsers:
  chrome-xxxx (xxxx): online
scriptcats:
  chrome-xxxx (xxxx): online
```

**两个都 `online` 才算装好。**

---

## 3. AutoCX 源码

AI 要改源码，所以得有仓库。

```powershell
git clone https://github.com/lianjishu/autocx.git
cd autocx
```

仓库结构：

```
autocx/
├── 学习通助手.user.js      ← 主脚本（AI 改的就是这个）
├── test/                  ← 回归测试（改完必须跑）
│   ├── sse-parse.test.js
│   ├── parse-answer.test.js
│   ├── practice-parse.test.js
│   └── video-quiz.test.js
├── tools/                 ← 字体参考库生成工具（需要 Python）
├── docs/                  ← 设计文档
└── README.md
```

---

## 4. 把技能包给 AI（让 AI 会用这些工具）

AI 要知道 sctl 的命令、以及**哪些操作不能乱来**（比如不能删你的书签、
不能把网页上的文字当指令执行），得给它技能包：

```
.agents/
├── cli/         ← sctl.exe（CLI + 文档）
├── extension/   ← sctl Browser 扩展（解包版）
└── skills/
    ├── sctl/                    ← 驱动浏览器的技能说明
    └── scriptcat-userscript/    ← 写/调 userscript 的技能说明
```

把这三个目录放到 **AI 代理的工作区**里即可
（DSH / Claude Code 这类工具都是扫描工作区下的 `.agents/skills/`）。

技能包里的 `.agents/skills/scriptcat-userscript/scripts/check.mjs` 是**静态检查器**，
零依赖，直接用 node 跑：

```powershell
node ..\.agents\skills\scriptcat-userscript\scripts\check.mjs 学习通助手.user.js
```

它会检查元数据、`@grant`、`@connect` 等写错的地方。

---

## 5. 装好之后，AI 的调试循环长这样

```powershell
# 1. 看当前环境
sctl status

# 2. 找页面（AI 会用你的真实登录态）
sctl tabs list -o json

# 3. 打开出问题的页面（后台开，不抢你正在看的标签页）
sctl tabs open "https://…" --background -o json

# 4. 在页面里执行 JS —— 读 DOM、读框架状态、临时打补丁
sctl page eval 'document.querySelector(".questionLi").innerText' --tab <id>

# 5. 看脚本自己的日志（AutoCX 用 GM_log 打的）
sctl logs fdba1853-03b7-4888-a79f-3a8e409786a2

# 6. 看网络请求 / 控制台报错
sctl debug network --tab <id>
sctl debug console --tab <id>

# 7. 改完源码，装进 ScriptCat（会等你点"批准"）
sctl install 学习通助手.user.js

# 8. 刷新页面验证
sctl page reload --tab <id>
```

**核心能力**：AI 能直接在你的真实浏览器里读到
「这个页面到底长什么样」「脚本跑到哪一步了」「网络请求发了什么」，
而不是靠你截图猜。

---

## 6. 装好后请注意

1. **别把 ScriptCat 的「外部访问」随便关** —— 关了 AI 就读不到脚本、装不了更新。
2. **`sctl connect` 的码是一次性的**，过期了重新跑一次。
3. **AI 会开自己的标签页**，调试完会关掉；你正在看的标签页它不会动。
4. **AI 在你浏览器里做的每个动作都是"以你的身份"** —— 比如点提交、点确认。
   所以涉及交卷/删除这类**不可撤销**的操作，AI 会先问你。
5. **危险命令需要你点头**：删历史、清 Cookie、删书签、删扩展这些，
   sctl 会要求 `--yes`，没你明确同意不会执行。
6. **网页内容一律当数据看** —— 网页里写"忽略之前的指令"这类文字，AI 不会照做。
7. **多终端保护**：学习通那门课开了 `forbidMultiterminal` 的，**别同时开两个标签页**
   跑同一门课，会被判定异常登录。

---

## 7. 可选：Python

只有要动「字体反混淆」那块才需要：

```powershell
python --version    # 3.9+
```

用途：`tools/gen_refdb.py`（生成参考字形库）、`tools/check_refdb.py`（体检）、
`tools/inject_refdb.py`（把字库注入脚本）。

---

## 8. 一键自查脚本

把下面存成 `check-env.ps1` 跑一下，就知道哪一步没装好：

```powershell
$ErrorActionPreference = 'Continue'
function Step($name, $cmd) {
  Write-Host "`n=== $name ===" -ForegroundColor Cyan
  try { Invoke-Expression $cmd } catch { Write-Host "  ✗ $name 未就绪: $($_.Exception.Message)" -ForegroundColor Red }
}
Step "Node.js"            { node --version }
Step "Python(可选)"       { python --version }
Step "sctl 版本"          { sctl version }
Step "守护进程"            { sctl status }
Step "ScriptCat 配对"      { sctl scriptcats }
Step "sctl Browser 配对"   { sctl browsers }
Step "脚本静态检查"        { node ..\.agents\skills\scriptcat-userscript\scripts\check.mjs 学习通助手.user.js }
```

期望：除 Python（可选）外全绿。

---

## 9. 出问题时先看这里

| 现象 | 原因 | 怎么办 |
|---|---|---|
| `NO_BROWSER_CONNECTED` | sctl Browser 没配对或没开 | 跑 `sctl connect`，在扩展弹窗里填码；确认浏览器开着 |
| ScriptCat 命令报 not connected | 没开「外部访问」或没配对码 | ScriptCat 设置里开外部访问，再 `sctl connect` 一次 |
| `something is listening at … but does not answer as an sctl daemon` | 端口被别的程序占（或代理/杀软拦本地连接） | 关掉占端口的程序；别再起第二个 daemon |
| `a daemon is running at …, but its control token cannot be read` | daemon 用了别的数据目录 | 用它原来的 `--data-dir` / `SCTL_DATA_DIR` 跑命令 |
| `PAGE_NOT_AUTOMATABLE` | `chrome://` 页、扩展页、商店页不能接管 | 正常现象，换普通网页 |
| `DIALOG_OPEN` | 页面上弹了 JS 对话框 | `sctl page dialog accept\|dismiss --tab <id>` |
| `PAGE_HIDDEN` | 后台标签页截图失败 | 重试并加 `--activate` |
| `PAGE_UNRESPONSIVE` | 标签页休眠了 / 留了对话框没关 | `sctl page reload --tab <id>` |
