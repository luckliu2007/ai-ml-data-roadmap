# 更新日志

## 2026-12-08 · 对标高星项目：路线图、英文首页、AGENTS.md

- `README.md`：两条路线一览前新增 Mermaid 路线图（定级 → 选路线 → 6 个模块 → 毕业 → 复测），顶部加中英文切换
- 新增 `README.en.md`（完整英文首页）、`AGENTS.md`（给 AI 编程智能体和贡献者的项目约定）、`.editorconfig`

## 2026-12-02 · AI 事故库与欧盟新增禁止条款

- `resources.md`：安全与红队测试一节新增 AI Incident Database（附 OECD AI 事故监测），上线前查同类产品的真实事故
- `ai-regulation-tracker.md`：2026-12-02 一行补充欧洲议会公告、违反禁止条款的罚款上限，以及对图像 / 视频生成功能的检查要求
- `ROADMAP.md`：持续跟踪核对（欧盟 2026-12-02 节点已到，下一个节点 2027-12-02；MCP 规范无新版）

## 2026-11-29 · 链接维护

- Anthropic 工程文章的地址从 `anthropic.com/engineering/…` 永久迁到 `anthropic.com/research/…`，`best-practices-2026.md`、`resources.md`、`tracks/app-builder.md`、`framework.md` 和事故手册模板共 50 处链接改为新地址
- LMArena 已于 2026-01 更名 Arena，排行榜链接改为 arena.ai（`resources.md`、`tracks/app-builder.md`）
- Gemini Live API 文档迁到 Google AI Studio，PageIndex 文档改为 pageindex.ai/docs
- `.github/workflows/link-check.yml`：github.com 的 blob 链接改到 raw.githubusercontent.com 检查（GitHub 对 Actions 的匿名页面请求间歇性返回 503）

## 2026-11-29 · 雷达收录与合规更新

- `resources.md`：智能体一节新增 Datawhale《Deep Agents 实战》中文教程（Deep Agents 为技术雷达第 35 期“试用”）
- `ai-regulation-tracker.md`：欧盟 2026-08-02 一行补充欧盟委员会第 50 条透明度实施指南（2026-11-12 刊登官方公报，C/2026/6005）和自愿性的 AI 生成内容透明度行为准则
- `ROADMAP.md`：持续跟踪核对（MCP 规范、欧盟 AI 法）

## 2026-11-11 · 对标 GitHub 最佳实践

- 新增 `CODE_OF_CONDUCT.md`（贡献者公约 3.0 中文版）、`.github/ISSUE_TEMPLATE/`（推荐资源、失效链接、内容勘误三个表单）、`.github/PULL_REQUEST_TEMPLATE.md`、`.github/dependabot.yml`、`_config.yml`（GitHub Pages）
- `CONTRIBUTING.md`：扩写为参与方式、收录标准、写法、维护方式四节
- `README.md`：新增英文简介、“贡献”一节和用 Fork 记录学习进度的做法；`templates/` 和 Link Check 改用绝对链接，在站点上也能打开
- `.github/workflows/link-check.yml`：显式声明 `permissions: contents: read`

## 2026-11-08 · 雷达收录

- `resources.md`：提示与上下文工程一节新增 [GEPA](https://github.com/gepa-ai/gepa)（反思式提示优化框架，附论文链接，注明需先有评估集和指标）
- `.github/radar-ignore.txt`：加入 alchaincyf/nuwa-skill、alchaincyf/zhangxuefeng-skill（“蒸馏某人思维方式”的人格类 Skill，与课程模块无对应）

## 2026-11-06 · 雷达收录

- `resources.md`：AI 编程智能体一节新增 [wshobson/agents](https://github.com/wshobson/agents)（社区插件市场，跨 Claude Code、Codex CLI、Cursor 等工具），注明按需挑选、不要整套引入

## 2026-11-06 · 技术雷达第 35 期补充

- `tech-radar-2026.md`：补上 11-05 升级时受新增上限限制而没收的 16 个第 35 期 AI 条目，核实日期改为 2026-11-06
  - 方法与实践（试用）：追问、无人值守的夜间智能体构建、智能体维护的知识库、托管智能体运行时；反馈飞轮（评估 → 试用）
  - 方法与实践（评估）：运行框架质量评估、程序化工具调用、本地编程模型、企业级运行框架
  - 反模式：人肉转发、堆叠 PR，反模式从 12 个增至 14 个
  - 平台：Temporal（重新列入，评估 → 试用）、Restate（评估 → 试用）；工具：Agent Package Manager、mattpocock/skills；框架：Deep Agents
  - MITRE ATLAS 注明第 34、35 期均为评估
- `best-practices-2026.md`：构建者第 11 条补充反馈飞轮，第 12 条补充 Temporal、Restate
- `tracks/leader.md`、`README.md`、`resources.md`：反模式数量改为 14，锚点改为 `#谨慎十四个反模式`
- `ROADMAP.md`：新增本次补充小节，持续跟踪表技术雷达一行注明 11-06 补充

## 2026-11-05 · 技术雷达第 35 期升级

- `tech-radar-2026.md`：依据 Thoughtworks 技术雷达第 35 期（2026-11，117 个条目）原文更新，核实日期改为 2026-11-05
  - 分档变化 7 条：渐进式上下文披露（试用 → 采用）、变异测试（试用 → 采用）、OpenAI Codex（试用 → 采用）、OpenCode（评估 → 采用）、小语言模型（评估 → 试用）、有毒数据流分析（评估 → 试用）、OpenSpec（评估 → 试用）；另有 LiteLLM 由语言与框架移到平台，分档仍为试用
  - 新增 15 条：智能体沙盒、威胁建模、交付路径梳理（采用）；智能体插件市场、开源权重模型、按风险分级的人工监督、有状态护栏、用子智能体管理上下文、Promptfoo、Presidio（试用）；人在回路的表演、一律用前沿模型、对智能体 Skill 的认知投降、AI 驱动的文档泛滥、朴素的上下文压缩（谨慎，反模式由 7 个增至 12 个，标题锚点改为 `#谨慎十二个反模式`）
  - 第 35 期未再列出 41 条，保留并注明：上下文工程、团队共享的智能体说明、结构化输出、DORA 指标、零信任架构、Agent Skills、编程智能体的反馈传感器、编程智能体沙盒执行（已扩展为智能体沙盒）、语义层、编程智能体小队、RAG 中按角色隔离上下文、用视觉语言模型端到端解析文档、衡量与编程智能体的协作质量、Skills 作为可执行的入职文档、代码库认知债、编程智能体蜂群、忽视智能体工作流的持久性、默认使用 MCP、Claude Code、Cursor、Claude Code 插件市场（已泛化为智能体插件市场）、Dev Containers、PageIndex、Agent Scan、Bloom、OpenClaw、Langfuse、AWS Bedrock AgentCore、AG-UI 协议、Graphiti、MCP Apps、Agent Trace、Docling、DeepEval、LangGraph、ADK、LangExtract、GitHub Spec Kit、Superpowers、Pipecat、Unsloth；原文没有说其中任何一条已被取代或不再推荐，因此没有删除
  - 第五节换成第 35 期的四个主题（规模化的运行框架工程、不只用前沿模型、让更多智能体干活、建设 AI 工厂），第 34 期主题压缩为一句话
- `best-practices-2026.md`：第一部分第 7 项改为第 35 期的反模式和“采用”条目；构建者第 7、9、10、11、13 条和管理者第 6、9 条的依据按第 35 期更新分档并补充新判断
- `tracks/app-builder.md`（模块 1、3）、`tracks/leader.md`（模块 4，锚点同步）、`templates/model-selection-scorecard.md`、`README.md`、`resources.md`：期号、分档、反模式数量和 PDF 链接改为第 35 期
- `ROADMAP.md`：新增本次升级小节，持续跟踪表的技术雷达一行改为第 35 期已收录

## 2026-10-30

- `ai-regulation-tracker.md`、`resources.md`：《智能体规范应用与创新发展实施意见》改链到国家网信办全文（原为新华网报道和深圳市司法局转载），补充第 6、7、9、11 条要点
- `templates/agent-governance-checklist.md`：合规核对新增三问（分类分级、决策权限、供应链安全）
- `best-practices-2026.md`：第一部分新增第 10 项（GitHub Octoverse 2026，智能体起草的 PR 超过 40%）
- `tracks/leader.md`：模块 2 新增 KPMG 2026 Global CEO Outlook
- `ROADMAP.md`：持续跟踪表更新中国 AI 规章和技术雷达第 35 期状态

## 2026-10-28

- 资源总表“AI 编程智能体”新增 google/elephant-goldfish-model（Google 开源的设计起草 + 零上下文子智能体评审插件，Apache-2.0，已核实 2026-10 仍在更新）

## 2026-10-27 · 最新最佳实践升级（技术雷达、合规时间线、4 个模板）

- 新增 `tech-radar-2026.md`：依据 Thoughtworks 技术雷达第 34 期（2026-04）原文，把与两条路线相关的 AI 方法、工具、平台、框架分为采用 / 试用 / 评估 / 谨慎四档，整理 7 个反模式（默认使用 MCP、智能体指令膨胀、用代码产出量衡量生产率、AI 加速的影子 IT、代码库认知债、编程智能体蜂群、忽视持久性）和 4 个主题
- 新增 `ai-regulation-tracker.md`：中国（含《智能体规范应用与创新发展实施意见》、《人工智能拟人化互动服务管理暂行办法》、《网络安全法》新增第二十条、“人工智能+制造”实施意见）、欧盟（数字综合法案 Regulation (EU) 2026/1744 之后的新日期）、国际标准与框架（ISO/IEC 42005、新加坡智能体治理框架、国际 AI 安全报告 2026）和企业合规最小清单
- 新增模板：`templates/model-selection-scorecard.md`、`templates/pilot-charter.md`、`templates/ai-use-policy.md`、`templates/ai-incident-runbook.md`
- `best-practices-2026.md`：技术与监管变化 6 → 9 项；构建者 9 → 13 条，新增反馈传感器、精简说明文件、断点续跑、AI 供应链；管理者 8 → 11 条，新增 DORA 度量、影子 AI、AI 是放大器；工具设计、智能体评估、开放标准、安全默认值四条按 Anthropic 工程文章（高级工具调用、代码执行与 MCP、评估中的基础设施噪声、智能体隔离、托管智能体架构）更新；A2A 注明已发布 1.0
- 应用路线：模块 1 加入开源权重与小模型、选型评分卡；模块 3 按 Claude Code 官方最佳实践和雷达更新（反馈传感器、沙盒、指令膨胀、规格驱动开发）；模块 4 加入 Docling 与按角色隔离检索；模块 5 加入工具搜索与代码执行、“不要默认用 MCP”、框架选择与持久化执行；模块 6 新增“结构化输出、可观测性与网关”进阶小节
- 管理者路线：模块 2 加入“人工智能+制造”；模块 4 加入 DORA 2025 与 ROI 报告、试点立项书；模块 5 欧盟日期改为依据已生效的数字综合法案，加入中国 2026 年新规、新加坡框架、ISO/IEC 42005、国际 AI 安全报告、使用规范与事故响应模板；模块 6 加入技术雷达
- 资源总表新增约 30 项（GitHub 项目均经 API 核实 2026-10 仍在更新）；自测清单每条路线各加 2 项；ROADMAP 持续跟踪表新增 6 个跟踪项

## 2026-10-27

- 资源总表“AI 编程智能体”新增 microsoft/apm（微软开源的智能体依赖管理器，统一声明 Skills / 插件 / MCP 服务器，MIT，已核实 2026-10 仍在更新）
- 资源总表“安全与红队测试”新增 Tencent/AI-Infra-Guard（腾讯朱雀实验室 AI 红队测试平台，Apache-2.0，有中文文档，已核实 2026-10 仍在更新）
- radar-ignore 新增 4 个工具/产品类候选（增量数据索引引擎、上下文网关工具、个人维护的 Skill 路由框架、企业知识库平台）

## 2026-10-26

- 资源总表“智能体、工具与工作流”新增 ai-boost/awesome-harness-engineering（智能体运行框架资料合集，Foundations 以一手文章为主，已核实 2026-10 仍在更新）
- 资源总表 OWASP Top 10 for LLM Applications 注明最新为 2026 年版（2026-08 发布），持续跟踪表同步更新
- radar-ignore 新增 7 个工具/产品类或不宜收录的候选（提示词优化工具、书籍蒸馏 Skill、3 个图像生成提示词库、知识图谱基础设施、自进化智能体工具）

## 2026-10-25

- 资源总表“AI 编程智能体”新增 github/awesome-copilot（GitHub 官方维护的 Copilot 智能体 / Instructions / Skills 合集，MIT，已核实 2026-10 仍在更新）
- 资源总表“知识库与 RAG”新增 VectifyAI/PageIndex（无向量、基于推理的树索引 RAG，MIT，有官方文档，已核实 2026-10 仍在更新）
- radar-ignore 新增 6 个工具/产品类或不宜收录的候选（与 RAGFlow 定位重复的知识库平台、个人维护的智能体循环模式库、大型 Skills 合集、学术研究 Skills、编程智能体工作流工具、提示词生成 Skill）

## 2026-10-24

- 资源总表“智能体、工具与工作流”新增 bojieli/ai-agent-book（《深入理解 AI Agent：设计原理与工程实践》开源书，Apache-2.0，10 章 + 109 个配套实验，已核实 2026-10 仍在更新）
- radar-ignore 新增 7 个工具/产品类或不宜收录的候选（多智能体编排工具、AI 辅导产品、泄露的系统提示词合集、敏捷开发方法框架、编程智能体加速工具、文件式规划 Skill、角色提示词合集）

## 2026-10-23 · 2026 AI 最佳实践（最新技术 × AI 战略）

- 新增 `best-practices-2026.md`：2026 年 6 项技术变化（AAIF 托管智能体标准、MCP 2026-07-28 规范、Agent Skills 与 AGENTS.md、长任务运行框架、能力与成本趋势、智能体安全），构建者 9 条与管理者 8 条最佳实践（每条附依据与自查），以及 90 天行动计划
- 新增 `templates/agent-governance-checklist.md`：智能体授权等级（A0–A3）与各等级必备管控
- 能力模型概念 5、6 更新为运行框架与开放标准；应用路线模块 3、5、6 加入 AGENTS.md、MCP 新规范、A2A、工具设计、长任务运行框架、智能体评估、OWASP 智能体十大风险；管理者路线模块 2、4、5、6 加入 BCG / Deloitte / 微软 2026 年报告与智能体管控
- 资源总表新增“2026 新标准与工程实践”一节；自测清单两条路线的 L3 各增加一项

## 2026-10-23

- 资源总表“AI 编程智能体”新增 Fission-AI/OpenSpec（规格驱动开发框架，MIT，100+ 贡献者，已核实 2026-10 仍在更新）
- radar-ignore 新增 7 个工具/产品类或与主题无关的候选（上下文压缩工具、学术写作 Skills、去 AI 痕迹改写、书籍转 Skill、图像提示词库、个人整理的 Claude Code 实践合集、智能体审计产品）

## 2026-10-22 · 安全实践、行业案例、中文一手资料（ROADMAP 全部完成）

- 应用路线模块 6 新增“安全实践与红队测试”：攻击面（OWASP、NIST AI 100-2 E2025、MITRE ATLAS）、官方防护指南（Anthropic、OpenAI、Google SAIF）、开源红队工具（promptfoo、garak、PyRIT、Inspect）、Microsoft AI Red Team
- 管理者路线模块 3 新增行业案例：WEF 全球灯塔网络、英格兰银行与 FCA 金融业 AI 调查、Google Cloud 用例汇编（注明厂商来源）
- 管理者路线模块 2、5 新增中文一手资料：“人工智能+”行动意见、《人工智能安全治理框架》2.0 版
- 资源总表新增“安全与红队测试”“行业落地案例”两节

## 2026-10-22 · 语音与电脑操作智能体

- 应用路线模块 5 新增进阶小节“语音与电脑操作智能体”：OpenAI Realtime、Gemini Live、Pipecat、LiveKit Agents、Claude Computer use、browser-use，并附这类智能体的安全要点
- 资源总表同步新增 6 项；雷达配置增加主题关键词过滤；radar-ignore 加入 NousResearch/hermes-agent（通用个人智能体产品，与课程模块无对应）

## 2026-10-22

- radar-ignore 新增 7 个工具/产品类候选（AI 网关、绘图 Skill、情报看板、视频渲染、代码评审工具、记忆系统、求职框架）；其中 OmniRoute、ai-job-search 是已忽略项目转移 owner 后的新地址

## 2026-10-21 · 全面规划升级

- 新增 `ROADMAP.md`（定位、待补强方向、维护机制）
- 两条路线加入 OWASP Top 10 for LLM Applications：应用路线模块 6 上线前安全自查，管理者路线模块 5 治理必读

## 2026-10-21（二）

- 资源总表“课程”新增 AI Engineering from Scratch（rohitg00，MIT，20 阶段 542 节可运行课程，已核实 2026-10 仍在更新）
- radar-ignore 新增 6 个工具/产品类候选（编程智能体周边工具、AI 网关、智能体编排平台）

## 2026-10-21

- 资源总表“智能体、工具与工作流”新增 DeepSeek Harness（DeepSeek 官方开源智能体框架，已核实官网 deepseek.com/harness 与仓库互相对应、仍在更新；星标增速异常，故不标星数）
- radar-ignore 新增 2 个与主题无关或存在平台条款风险的候选

## 2026-10-20

- 资源总表“AI 编程智能体”新增 addyosmani/agent-skills（覆盖规格到上线的工程流程 Skills，已核实仍在更新）
- radar-ignore 新增 2 个增长异常的候选

## 2026-10-19

- 资源总表“趋势与产业报告”新增 State of AI Report 2026（Air Street Capital，2026-10 发布，已核实官网可访问）
- radar-ignore 新增 4 个增长异常且与主题无关的候选

## [1.0.0] - 2026-10-16 · 首版

- 能力模型：两条路线共用的 8 个核心概念 + L1–L4 四级能力标准
- 应用构建者路线（12 周 6 模块）：模型选型、提示与上下文工程、AI 编程智能体、RAG、智能体与 MCP / Skills、评估驱动的产品化
- 管理者路线（8 周 6 模块）：能力与局限、产业影响、用例发现、试点到规模化、风险治理（中 / 欧 / 美）、AI 战略
- 模板：用例画布、评估计划、AI 战略备忘录、每周记录
- 自测清单与资源总表（50+ 项，均于 2026-10-16 核实）
- 每周链接检查 CI
