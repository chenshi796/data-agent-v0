# STATUS — DataPilot-Lite

最后更新：2026-12-23 15:35（Asia/Shanghai）  
**只看这一页就知道下一步做什么。**

## 现在的位置

- 当前里程碑：**M0 · 裸 agent loop（W1）**
- 当前任务：**D1 收尾** —— 写 `hello_llm.py` 调通 DeepSeek（首次 commit / push 已完成；待新建并运行）
- 今天只做这一件事：完成第一次 DeepSeek 调用并保存输出

## 下一步（只做这个）

1. 在项目根目录新建 `hello_llm.py`：读 `.env` → 用 `openai` SDK（`base_url` 用 DeepSeek）调用 `deepseek-flash` → 打印回答和 `usage`（prompt_tokens / completion_tokens）。**本次请求加 `extra_body={"thinking": {"type": "disabled"}}` 关闭思考模式**（M0–M2 都先这样；以后开启要处理 reasoning_content，见 PROJECT_PLAN）。
2. 运行成功：在项目根执行 `.\.venv\Scripts\python.exe hello_llm.py`，把输出和 usage 记到 `NOTES.md`。
3. `git add hello_llm.py NOTES.md`（确认没有 `.env`）→ `git commit` → `git push`。
4. 然后进入 **D2**：建 `demo.db` + `tools.py` + 3 个 pytest。

## 已完成（证据见括号）

- [x] GitHub `data-agent-v0` 已 clone 到 `D:\projects\data-agent-v0`（`git remote -v`）
- [x] `.venv` 已建立，终端可见 `(.venv)`；`openai`、`python-dotenv`、`pytest` 已安装在 `.venv`（import 通过；openai 3.73.0 / pytest 9.2.0）
- [x] 根目录 `.gitignore` 已建；`git check-ignore -v .env .venv` 命中 `.gitignore:2:.env` 和 `.gitignore:1:.venv/`
- [x] `.env` 与 `.env.example` 已建，`.env` 能读到 key（只验证 bool，不打印 key）
- [x] `.env` 的 `DEEPSEEK_MODEL` 已改为 `deepseek-flash`（旧值 `deepseek-chat` 已修正）
- [x] `.env.example`：`DEEPSEEK_API_KEY=your-deepseek-api-key`、base_url、`deepseek-flash`
- [x] `PROJECT_PLAN.md`、`STATUS.md`、`AGENTS.md` 已创建
- [x] 第一次 commit `da5cdc9` 已推送：`.env.example`、`.gitignore`、`AGENTS.md`、`PROJECT_PLAN.md`、`STATUS.md`；随后 `2dc5dcb` 更新状态，`main...origin/main` 已同步
- [x] 教练已用 `.env` 实测 DeepSeek 调用成功：`content: hello`、`model: deepseek-flash`、`usage: 8 / 1 / 9`（关闭 thinking；**这是接口验证，不代表 hello_llm.py 已创建**）
- [x] 文档已补充：DeepSeek 默认开启思考模式，M0–M2 通过 `extra_body={"thinking": {"type": "disabled"}}` 关闭；带 tools 且开 thinking 时必须回传 reasoning_content
- [x] 2026-12-20 复核：`git status` 工作区干净，`main` 与 `origin/main` 同步，HEAD 为 `d3c7fda`；目录仍无 `hello_llm.py`、`NOTES.md`；`.env` 与 `.venv/` 均被 `.gitignore` 忽略；`.env` 中变量齐全、模型为 `deepseek-flash`；当前 Python 3.15.3，openai 3.73.0、python-dotenv 1.2.4、pytest 9.2.0
- [x] 2026-12-23 15:35 再次复核：HEAD 为 `e6b217e`，`main` 与 `origin/main` 同步、工作区干净；仍无 `hello_llm.py`、`NOTES.md`、`tools.py`、`demo.db`、`tests/`、`evals/`；当前下一步不变

## 未完成 / 当前卡点

- [ ] `hello_llm.py` 还没写（目录里还没有这个文件）
- [ ] D2–D6 还没开始

**当前阻塞：无。**（`.env` 现在已是 `deepseek-flash`；如调用失败，先贴完整报错。）

## 最近决策

- 只用 Python + LangGraph；Spring AI Alibaba 不学。
- 2026-12-18 官方文档：base_url `https://api.deepseek.com`，模型 `deepseek-flash`（旧 `deepseek-chat` 不用）。
- 模型调用：`openai` Python SDK 走 OpenAI 兼容接口 → 实际请求发给 DeepSeek，不是 OpenAI 模型。
- 思考模式默认开启；M0–M2 请求显式加 `extra_body={"thinking": {"type": "disabled"}}` 关闭，先降低学习复杂度。
- `.env` 必须保存在本地，但绝不进入 Git；模板放 `.env.example`。
- 每周新包/框架 ≤ 3；第一周只有 `openai`、`python-dotenv`、`pytest`。

## 下一步的验收标准（D1 收尾）

- 在项目根执行 `.\.venv\Scripts\python.exe hello_llm.py` 有正常回答，并能打印 usage 的 prompt_tokens / completion_tokens。
- 输出中模型名是 DeepSeek 的 `deepseek-flash`（不是 `deepseek-chat`）。
- `NOTES.md` 记录本次问题、回答、模型名和 usage；完成后 `git status --short` 不出现 `.env`；提交并推送后，`git log --oneline -3` 能看到这次 `hello_llm` 提交且工作区干净。
- 如果报错：记录 `python --version`、完整 traceback、已试方法，再发给教练。

## 下次对话怎么开始（复制即用）

```text
继续 DataPilot。先读 D:\projects\data-agent-v0\PROJECT_PLAN.md 和 STATUS.md，并运行 git status 看实际状态。
我现在在 M0 的 D1 收尾，下一步是写 hello_llm.py 调通 DeepSeek（首次提交已完成）。只教我这一小步；
先问我最多 3 个缺失信息；给我可直接运行的命令和验收标准。结束后给我要更新到 STATUS.md 的内容。
```

完成后对教练说：

```text
【完成了】D1 ...
【证据】hello_llm.py 输出、usage、git log
【卡点】无/...
```

> 教练注意：每次工作结束时更新本页的“现在的位置 / 下一步 / 已完成 / 卡点”。本文件是活的，`PROJECT_PLAN.md` 是稳定的。
