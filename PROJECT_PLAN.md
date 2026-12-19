# DataPilot-Lite 项目主计划

> 版本 v1.0 · 2026-12-19  
> 仓库：<https://github.com/chenshi796/data-agent-v0>  
> 这份文件是**唯一的主线**。迷路、隔了很久、或换新对话时：先读本文件 + `STATUS.md`，再看 `git status`。  
> 进度只记在 `STATUS.md`；本文件只放稳定计划，不记临时进度。

## 0. 一句话目标

到 **2027-02-28**，用 Python + LangGraph 做出一个可演示、可评测、能讲清楚的数据分析 Agent：用户用自然语言问 Olist 电商数据库的业务问题，Agent 自己查表结构、生成只读 SQL、执行、检查结果并给出有依据的结论。

这不是“再多学一个框架”。最终要留下：**一个 GitHub 仓库 + 一份评测报告 + 一个 3 分钟 demo + 一段简历经历 + 一套面试答法。**

## 1. 约束与选择（已定，不再反复纠结）

- **身份**：2028 届，双非本科大三，上海对外经贸大学，数据科学与大数据技术。
- **城市**：只考虑上海。
- **时间**：每周学习投入 12h；寒假 2027-01-05 至 02-28 可全职实习；开学后每周可实习 3 天。计划从 2026-12-18 到 2027-02-28。
- **目标**：寒假/春季先拿一份上海的数据分析、数据运营或数据开发类实习保底；长期往 AI 应用开发 / 数据分析 Agent 走。**现在就用旧简历继续投数据岗，不拿没项目的简历投 Agent 岗。**
- **基础**：Python、SQL 基础；做过 pandas 11.9 万条酒店订单分析、随机森林预警（召回 66.4%→88.4%）、PyTorch 序列推荐；Excel/Tableau/Matplotlib；雅思 7.0。**Agent 工程 0 基础。**
- **预算**：AI API 月预算 ≤ 500 元；国内支付；本周只用 DeepSeek。
- **已定技术栈**：Python + LangGraph。**不学 Spring AI Alibaba Graph，不走 Java 主线。**
- **模型（2026-12-18 查官方文档）**：`base_url=https://api.deepseek.com`，模型 `deepseek-flash`。旧教程里的 `deepseek-chat` 已不是当前文档模型；调用失败先查官方文档，不照旧教程。
- **思考模式**：DeepSeek 默认开启 thinking（effort high）。M0–M2 为了先学懂 loop，每次请求显式关闭：`extra_body={"thinking": {"type": "disabled"}}`。以后若启用 thinking 且带 `tools`，必须把完整 assistant 消息连同 `reasoning_content` 回传（见 DeepSeek 官方思考模式文档），否则可能 400；不要提前混进来。
- **工具节奏**：每周新引入的包或框架 ≤ 3 个；能用标准库就先不用库。
- **不在这场主线里**：微调、论文复现、自研 Agent 框架、Dify/Coze、向量数据库、复杂前端、Docker/K8s、Spring。除第 6 节“选做”外，不碰多 Agent 和长期记忆。

## 2. 最终交付物（Definition of Done）

- [ ] 公开 GitHub 仓库 `chenshi796/data-agent-v0`，有清晰的提交历史，能看出从裸 loop 到 LangGraph 的演进。
- [ ] Agent 能完成多步数据分析任务：查表结构 → 生成 SQL → 安全校验 → 执行 → 自查/重试 → 回答并给依据。
- [ ] SQL 安全边界：只读连接、仅允许查询、表白名单、结果行数上限、可审计的日志。
- [ ] 一个 60–100 条的固定评测集，一份 `evals/report.md`，包含准确率、失败分类、token 与耗时。
- [ ] README：为什么这样架构、如何安装运行、示例、评测结果、已知限制。
- [ ] 一个 3 分钟 demo 视频或 GIF：至少展示一次多步问答、一次错误修正、一次人工确认。
- [ ] 简历 AI 版（一页）+ 3 分钟项目讲述 + 面试题问答。
- [ ] 仓库中从来没有出现过真实 API key。

## 3. 里程碑总览

| 里程碑 | 时间 | 预算 | 主题 | 过关线（Gate） |
|---|---|---:|---|---|
| **M0** | 12/18–12/24（W1） | 12h | 不依赖框架的 agent loop | 第一周验收清单全部打勾 |
| **M1** | 12/25–1/07（W2–W3） | 24h | 数据分析 MVP（Olist + SQL 工具） | 30 条题能端到端跑，有基线报告 |
| **M2** | 1/08–1/21（W4–W5） | 24h | 上下文、短期记忆、ReAct vs Plan-and-Execute | 同一评测集上的对比表 |
| **M3** | 1/22–2/04（W6–W7） | 24h | 迁移到 LangGraph：状态、检查点、人工审批 | 可恢复、可审批、可追踪 |
| **M4** | 2/05–2/18（W8–W9） | 24h | 最终评测 + 产品化 + README/demo | 60–100 条报告；按 README 可复现 |
| **M5** | 2/19–2/28（W10+缓冲） | 12h+ | 简历、投递、模拟面试 | 能脱稿讲清项目并开始投递 |
| **M6（选做）** | 完成 M4 之后，或 3 月后 | 另算 | 长期记忆、多 Agent | 同一评测集有对比结论 |

**顺序规则**：前一里程碑的 Gate 没达到，就不开下一个。落后时：**先砍 M6，再砍 M4 的非必要包装，绝不跳过评测。** 期末、春节占用时间就顺延，不增加每周 12h 总量。

## 4. 每个里程碑做什么

### M0 · 裸 loop 起跑（W1，12h）

**目的**：亲手实现一次 agent loop，知道模型、工具调用、终止条件、失败处理分别是谁的责任。

- 产出：`hello_llm.py`、`create_demo_db.py` + `demo.db`、`tools.py`、`agent.py`、`tests/`、`evals/`、`README.md`、`NOTES.md`。
- 核心：`messages + tools → 模型 → tool_calls → 校验参数 → 执行工具 → 追加 role=tool 结果（带 tool_call_id）→ 再调模型 → 直到无工具调用或 max_steps=5`。
- 两个工具：`list_tables()`、`run_sql(sql)`（只读）。
- 验收：见附录 A 的“第一周验收清单”。
- 明确不做：LangGraph、Olist、长期记忆、UI、向量库。

### M1 · 数据分析 MVP（W2–W3，24h）

**目的**：把 loop 从玩具数据库接到真实一点的业务数据上，得到第一版可评测的 MVP。

- 数据：首选公开的 Olist 电商多表数据；如果拿不到，可用类似公开多表业务数据，在 README 写清替代理由。**原始 CSV 不进 Git**。
- `scripts/build_db.py`：把 CSV 加载到 `data/olist.db`；写 `data/dictionary.md`，用几句话说明每张表的业务含义、主外键、时间字段。
- 工具升级：`list_tables`、`search_schema(question)`（先用关键词匹配表名/列名/描述，**不上向量库**）、`run_sql(sql)`（只读、仅 SELECT、表名白名单、结果行数上限）。
- 系统提示：先看表结构再写 SQL，不许猜列名；不能确认时先查。
- 建 20–30 条评测：问题 + 标准结果（或标准 SQL）+ 标签（聚合、连接、时间过滤、歧义）。
- 基线：跑通 `evals/run_eval.py`，记录准确率、平均 token、平均耗时。
- Gate：30 条题可端到端运行；每条有可回放的运行轨迹；能说出失败主要发生在 schema 检索、SQL 生成、SQL 执行还是总结环节。
- 明确不做：Plan-and-Execute、LangGraph、多 Agent、长期记忆、界面。

### M2 · 上下文、短期记忆与两种范式（W4–W5，24h）

**W4 · 上下文管理 / 短期记忆**

- 给每段对话一个 `thread_id`；把 messages、当前计划、工具结果保存到本地 SQLite 或 JSON，进程重启后还能接着聊。
- 显式做 token 预算：系统提示 + 工具定义 + 历史消息 + 检索到的表结构 + 工具结果各占多少；历史太长时先裁剪、再摘要，并记录什么时候触发。
- 为学习目的把摘要阈值调小（例如 2000–4000 tokens），确保真的能触发一次摘要，而不是永远用不到。
- 测试：多轮追问（“那去年呢？”“按州拆开看？”）能理解上下文；重启后仍能继续。
- 这一阶段**自己写状态保存**，先不用 LangGraph checkpointer。

**W5 · 范式对比**

- 把现有 ReAct 式 loop 保留为基线；新增开关或函数实现 Plan-and-Execute：先输出结构化计划 → 逐步执行 → 失败后最多重规划 2 次。
- SQL 自修复：执行报错或结果为空时，把错误信息交回模型，最多重试 2 次，超过就如实失败。
- 扩到 30–50 条评测；同一固定评测集上比较：
  - 成功率（执行结果是否一致）
  - 平均模型调用次数
  - 平均 token / 估算成本
  - 平均耗时
- 产出：`evals/compare_react_vs_plan.md`，写清哪种题变好、哪种变差、以后默认用哪种。
- Gate：有一张真实测出来的对比表，不是“感觉 Plan 更高级”。
- 不做：多 Agent、长期记忆、LangGraph。

### M3 · LangGraph 迁移（W6–W7，24h）

**W6 · 最小图**

- 只学需要的：State schema、节点（node）、普通边/条件边、`compile`、`invoke` / `stream`。
- 把当前 loop 改写成图：至少包含 `agent` 调用模型、`tools` 执行工具、条件路由、终止节点。
- 跑同一批评测，和 M2 的结果对比，验证行为没有退化。
- 锁定 `langgraph` 版本并写进 `requirements.txt`；以当前官方文档为准，不抄旧博客 API。

**W7 · 持久化与人工审批**

- 用 checkpointer 保存 state；用 `thread_id` 续聊；进程重启后可恢复。
- 在 `run_sql` 前加入一个需要人工审批的分支（例如影响行数估计大或包含敏感表），用 interrupt 暂停、确认后恢复。
- 失败重试形成闭环但要有上限：SQL 失败 → 修正节点 → 再试（最多 2 次）→ 仍失败则解释原因。
- README 加：状态如何流动的架构图；每一步如何追踪。
- Gate：重启恢复、暂停/恢复、失败重试都实际演练过；同一评测集结果仍在。

### M4 · 评测与产品化（W8–W9，24h）

**W8 · 认真做一次评测**

- 扩到 60–100 条，覆盖：单表聚合、多表连接、时间过滤、分组对比、模糊需求、转义/注入用例。
- 固定测试集；不要为了让结果好看而改标准答案。新增题或修 bug 时记录变化。
- 指标：执行准确率（结果集是否一致）、工具错误率、平均 token/成本、P50 与 P95 延迟；失败按类型分类。
- 产出 `evals/report.md`：指标表 + 5 个典型 badcase + 下一步改进。
- 同一集上对比 ReAct 和 Plan-and-Execute，决定最终默认模式。

**W9 · 最小产品化**

- 用 FastAPI 包一个 `POST /ask` 接口（请求带 `thread_id` 和问题；返回回答、SQL、运行轨迹）；配一个最简单的静态 HTML 页面（不学 React/Vue）。若时间不够，改用 Streamlit 也可，但只选一种。
- README 收尾：项目背景、架构图、安装、运行命令、示例问题、评测结果、已知限制、下一步。
- 录 3 分钟 demo：一次复杂问题、一次失败自修复、一次人工确认/恢复。
- 重写简历里的项目描述（数字只用评测里真实的）。
- 可选：Dockerfile 和 Docker Compose；时间不够就直接砍。
- W9 结束后功能冻结，只修 bug。

### M5 · 求职输出（W10 + 2/26–2/28 缓冲，12h+）

- 两个简历版本：数据分析/运营版（已有）和 AI 应用开发版（新增项目）。
- GitHub 个人主页把 `data-agent-v0` 置顶；简介写清技术栈。
- 写 15–20 个面试问题的答案：为什么需要 loop、为什么停、上下文超了怎么办、ReAct vs Plan-Execute 的实测结论、SQL 如何防注入、评测怎么防止自欺欺人、LangGraph 的 checkpointer/interrupt 是什么。
- 3 分钟和 5 分钟两个版本的项目讲述；录音或找同学模拟提问。
- 每周仍留 1h 投递：上海数据分析/数据运营保底 + 上海 AI 应用开发实习；每次精投 5–8 个。
- Gate：不看稿能讲清楚项目；能展示 repo、评测结果和 demo；能回答“为什么不用多 Agent”。

### M6（选做）· V1.1：长期记忆 + 多 Agent

**只在 M4 完成且还有余力时做，或放到 2027 年 3 月以后。** 不准为了它牺牲核心评测或求职。

- **长期记忆**：SQLite 表 `user_preferences`；例如记住默认时间范围、指标口径；分“读取偏好”和“写入偏好”工具；要有来源与更新时间；能说清何时写、何时不写。用 5–10 组多轮对话测试偏好召回，不要只说“接了个向量库”。
- **多 Agent**：先试最小版——在 LangGraph 里加一个 SQL reviewer/critic 节点，对生成的 SQL 做检查；或拆 Planner / SQL Writer / Reviewer 角色。必须在同一 60–100 条评测集上和单 Agent 对比，只有提升才保留；如果没提升，把负结论写进 README，这本身也是加分项。
- Gate：同一评测集、同一模型、同口径的对比表；不能只放成功截图。

## 5. 评测协议（贯穿全项目）

每条用例建议：

```json
{"id": "q001", "question": "……", "gold_sql": "SELECT ...", "gold_result": "...", "tags": ["join", "date"]}
```

- 结果对比：把结果统一成字符串/结构，去掉浮点误差、无关的排序差异后比较；有 `ORDER BY` 的题才算顺序。
- 指标：
  - **执行准确率** = 结果与标准结果一致的题数 / 总题数
  - **工具调用成功率** = 成功的工具调用 / 全部工具调用
  - **P50 / P95 延迟** 与 **平均 token / 估算成本**
- 每个里程碑都重跑同一套固定评测；保存每次结果，不删除失败案例。
- 不用 LLM 主观打分代替可核对的结果；如果加 LLM judge，只作辅助并保留人工抽查。

## 6. 每周节奏与工作规则

- **开始一个工作时段**：读 `STATUS.md` → `git status` → 确认终端有 `(.venv)` → 只做 STATUS 里的“下一步”。
- **结束**：重跑相关测试 → 更新 `STATUS.md` → `git add`（确认没有 `.env`）→ `git commit` → `git push`。
- 每次专注 40–50 分钟，休息 10 分钟；同一问题卡超过 25 分钟，就停下来记录：目标、命令、完整报错、已试方法，发给教练，不要整份重写。
- 每周日 15 分钟复盘：本周完成、评测数字、最大卡点、下周第一步。写进 `STATUS.md`。
- 每周仍然只投入 12h：大概 8h 写代码、2h 评测/文档、1h 复盘/学习、1h 投递。时间不够先砍选做。
- 模型先用 DeepSeek；每周记录 token 用量。单次运行设置 `max_steps`，避免无限循环烧钱。
- 求职保底：每周花约 1h 投上海的数据分析/数据运营/数据开发日常实习；简历可实习时间按事实写：
  **2027-01-05–2027-02-28 可全职；2027-03 起每周 3 天，至 2027-06；意向城市上海。**
- 遇到付费内推、培训贷、收费“保 offer”一律不碰。

## 7. 新对话 / 隔了很久怎么恢复（重要）

**永远不用把整份计划重新贴一遍。** 新对话第一句就发：

```text
继续 DataPilot。先读 D:\projects\data-agent-v0\PROJECT_PLAN.md 和 STATUS.md，并运行 git status 看实际状态
（需要时再列目录/看测试）。按当前里程碑，只告诉我下一步这一小步；先问我最多 3 个缺失信息；给可执行命令和验收标准。
不要重新规划整个项目，不要引入计划外的框架。结束时更新 STATUS.md，或给我可直接粘贴的更新内容。
```

如果有报错，在下面附上：

```text
【我执行了】……
【期望】……
【实际】……
【完整报错】……
【已试过】……
```

每次完成一步，对教练说：

```text
【完成了】任务名
【证据】运行命令/输出、文件路径、评测数字
【卡点】无/……
```

教练收到“继续项目”后应该：先读 `PROJECT_PLAN.md` + `STATUS.md` + `git status`；判断当前里程碑；只教下一步；用户完成后更新 `STATUS.md`。  
`AGENTS.md` 里写了同一套规则，供任何接手这个项目的 AI 助手读取。

## 8. 文件地图

| 文件 | 用途 |
|---|---|
| `PROJECT_PLAN.md` | 本文件：稳定主线、里程碑、验收 |
| `STATUS.md` | 当前进度、下一步、阻塞、最近决策（每次工作后更新） |
| `AGENTS.md` | 给 AI 助手/教练的接手规则 |
| `.gitignore` | 忽略 `.venv/`、`.env`、缓存 |
| `.env.example` | 变量名模板（可提交） |
| `.env` | 本机真实密钥（不提交） |
| `README.md` | 项目对外说明（M0 起草，M4 收尾） |
| `evals/` | 固定评测集、运行脚本、基线/报告 |
| `tests/` | pytest 单元测试 |

## 9. 参考资料（到对应里程碑才看）

- [Hello-Agents](https://github.com/datawhalechina/hello-agents)：第 4 章经典范式、第 6 章框架、第 8 章记忆、第 9 章上下文工程、第 12 章评测。**当字典按需读，不从头刷完。**
- [LangGraph](https://github.com/langchain-ai/langgraph)：M3 才开工；只看官方 quickstart、persistence、interrupt 两节。
- [Anthropic: Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)：建立“先简单，复杂要有收益”的判断力。
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)：M1 后再对照读它的 runner；本周不读。
- [DeepSeek API Docs](https://api-docs.deepseek.com/)：模型名、base URL 以这里当前为准。

---

## 附录 A：M0（第一周）任务单

> 日期是建议，不可改变总量 12h；有课/考试可平移，但不能跳过 D5 评测和 D6 README。

| 日 | 时长 | 任务 | 验收 |
|---|---:|---|---|
| D1 12/18 | 2h | GitHub 建仓库、本地 `.venv`、装 `openai` `python-dotenv` `pytest`、`.env`/`.env.example`/`.gitignore`、`hello_llm.py` 调通 DeepSeek | 拿到一次正常回答并打印 usage；`.env` 不出现在 `git status`；首次 push |
| D2 12/19 | 2h | `sqlite3` 建 `demo.db`：3 张表、二三十行；`tools.py`：`list_tables()`、`run_sql(sql)`（只读、仅查询、参数校验、JSON schema）；3 个 pytest | `pytest -q` 通过；手动调用两个工具成功；提交 |
| D3 12/20 | 2h | `agent.py` 裸 loop：`messages + tools → 模型 → tool_calls → 校验、执行、追加 tool 消息 → 再调模型`；`max_steps=5` | 一条提问能触发 ≥2 次工具调用并给出正确答案；终端可看完整轨迹 |
| D4 12/21 | 2h | 失败路径：未知工具、非法 JSON、缺参数、工具异常、超步数；日志 `runs.jsonl`（step、耗时、token、工具、参数、结果摘要）；失败测试 | 每种失败都能回模型修正或干净终止；不卡死；日志可复盘 |
| D5 12/22 | 1.5h | `evals/cases.jsonl` 6–8 条固定题；`evals/run_eval.py` 输出通过数、通过率、平均 token、平均耗时 | 产出并提交 `evals/baseline.md`；之后可重复跑 |
| D6 12/23–24 | 2.5h | 整理代码和 README：流程图、安装运行、已知限制；`NOTES.md` 10 行：“什么时候停、工具失败怎么办、有什么代价”；检查并 push | 新终端按 README 能跑；提交历史清晰；能 2 分钟脱稿讲 loop |

**第一周验收清单（全部打勾才过）**

- [ ] 一条提问触发 ≥2 次工具调用：`list_tables` → `run_sql` → 最终回答
- [ ] 消息结构正确：`user → assistant(tool_calls) → tool(tool_call_id) → assistant(final)`；带 `tool_calls` 的 assistant 消息原样保留
- [ ] 工具返回真实数据库结果，不是模型编的
- [ ] 非法参数、未知工具、工具异常、超步数都不会卡死
- [ ] JSONL 日志包含每步耗时、token、工具名、参数、结果摘要
- [ ] 6–8 条评测固定可重跑，有基线准确率、平均 token、平均耗时
- [ ] README 有流程图、运行方式、已知限制、`.env.example`
- [ ] 仓库中没有任何 API key
- [ ] 能脱稿讲清：loop 怎么工作、为什么不是一次 prompt、当前最大问题是什么

**第一周只新增**：`openai`、`python-dotenv`、`pytest`；SQLite 用标准库。**不装**其他包。

---

*修改本计划需同时更新版本号，并在 `STATUS.md` 的“决策记录”写一句原因。不要每天重写计划。*
