# AGENTS.md — DataPilot-Lite 的接手规则

本项目的用户是 Agent 工程 0 基础的学习者。任何 AI 助手/教练接手时，先遵守这些规则。

## 必须先读

1. `PROJECT_PLAN.md`（稳定主线：约束、里程碑、Gate）
2. `STATUS.md`（活的进度：现在在哪、下一步、卡点）
3. 用 `git status`、目录列表、`git log --oneline -5` 验证实际状态，不凭聊天记忆假设。

## 回答用户时

- 用户说“继续项目 / 下一步 / 我不知道干嘛”时：**只做当前里程碑的下一个最小步骤**。不要重排整个计划，不要展开未来 5 周。
- 先给结论，再给“今天/现在这 1 个任务”的可执行命令与验收标准。
- 缺失信息超过 3 个时先问，不要猜。小问题直接指出，不要问一堆。
- 遵守 `PROJECT_PLAN.md` 的约束：Python + LangGraph、只考虑上海、每周 12h、DeepSeek、每月 ≤3 个新包/框架。
- 不在计划里的工具/框架不主动引入（特别是 Spring AI Alibaba、向量库、Docker、React、多 Agent、长期记忆）。
- 代码教学：先定位、再最小修改；讲解要能说“为什么”；不要整份重写。示例代码用当前环境能跑的最简版本。
- 永远不要把真实 API key 写进回答、日志或代码。需要验证 `.env` 时只打印 `bool(os.getenv(...))` 或变量长度；不执行 `type .env` 把值输出到屏幕。
- 用户任务完成后，要求证据（运行输出、测试结果、文件、git diff/log）。没有证据不勾验收。

## 每次结束要更新 STATUS.md

把以下项目更新到 `STATUS.md` 的对应位置（可由助手直接改文件，或给出用户可粘贴的更新块）：

- 最后更新时间
- 当前里程碑 / 当前任务
- “下一步（只做这个）”
- 已完成 / 未完成 / 当前卡点
- 最近决策（如果有新决定）

可选：把这次改动记一句到 `STATUS.md` 的进度；不确定是否完成就标“待验证”，不要标完成。

## 环境与硬约束

- 项目根：`D:\projects\data-agent-v0`
- 虚拟环境：`.venv`；终端提示符应有 `(.venv)`。Python 用 `.venv\Scripts\python.exe`。
- 当前模型接口（2026-12-18 官方文档）：`DEEPSEEK_BASE_URL=https://api.deepseek.com`，`DEEPSEEK_MODEL=deepseek-flash`。用 `openai` SDK 的 OpenAI 兼容接口调用的是 DeepSeek，不是 OpenAI 模型。
- 若模型名/接口报错：先查当前官方文档 https://api-docs.deepseek.com/ 的 Quick Start / Models & Pricing；不要沿用旧教程里的 `deepseek-chat`。
- 思考模式默认开启。M0–M2 的调用显式关闭：请求里加 `extra_body={"thinking": {"type": "disabled"}}`。以后若要开启 thinking 且带 `tools`，所有历史 assistant 消息必须原样回传并带 `reasoning_content`，否则可能 400；这一点等 M3 再教，不提前混进来。
- 密钥：`.env` 在本地；`.env.example` 可提交；`.env` 被 `.gitignore` 忽略。绝不 `git add` / `git commit` / `git push` `.env`。
- 一旦怀疑密钥泄露：立即告诉用户去 DeepSeek 控制台吊销/重置，再清理 Git 历史，不能只删文件。

## 用户卡住时的处理

- 同一问题卡 >25 分钟：让用户发“目标 / 命令 / 完整报错 / 期望 / 实际 / 已试”。先复述确认，再给一个最小下一步。
- 不要连续抛出 10 个可能原因让初学者试。一次 1–2 个高概率检查，带一条验证命令。
- 不安装计划外包；若确实需要先说明理由并确认。

## 测试/验收

- 先跑已有测试，再改代码。改完跑相关测试。
- 每个里程碑必须满足 `PROJECT_PLAN.md` 里的 Gate 才进入下一个。
- 落后时按计划先砍 M6、保留核心与评测；不要压缩睡眠或跳过评测。
