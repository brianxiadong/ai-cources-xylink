# AI 培训大纲（贯穿案例版）

- 课程主题：模型蒸馏、微调、智能体、RAG、提示词、上下文工程、Function Call、MCP
- 教学策略：用一个真实业务案例贯穿，确保产品、研发、数据、运营、安全等岗位都能轻松理解与上手
- 贯穿案例：企业知识库与工单助手（面向客服与内部知识库）

## 1. 课程目标
- 掌握从需求到上线的 AI 应用全流程方法论
- 理解并能落地：提示词与上下文工程、RAG、Function Call、MCP、智能体编排、微调与蒸馏
- 建立评估与治理意识：质量、安全、成本、可维护性

## 2. 适用人群与角色映射
- 产品/运营：需求拆解、用例设计、评估指标、上线策略
- 研发/架构：接口设计、工具化、平台接入、MCP/Function Call 实现
- 数据/算法：数据治理、RAG 检索优化、微调、蒸馏与模型选择
- 安全/合规：数据与权限边界、审计与安全基线、红队评测

## 3. 贯穿案例简介：企业知识库与工单助手
- 业务目标：
  - 为客服与内部员工提供问答与流程自动化（创建/查询工单、查询库存、预约回访等）
- 技术目标：
  - RAG 连接企业知识库（FAQ、规范、SOP）
  - Function Call/MCP 调用企业系统（工单、CRM、库存、日历）
  - 智能体编排任务（多步对话与工具协同）
  - 按需进行微调与蒸馏，提升效果与降低成本

## 4. 课程结构（建议 2 天）
- Day 1：提示词与上下文工程 → RAG → Function Call → MCP
- Day 2：智能体编排 → 评估与安全 → 部署与监控 → 微调与蒸馏

---

## 5. 提示词与上下文工程（Prompt & Context Engineering）
- 学习目标：能设计稳健的提示词模板与上下文组织策略
- 通俗解释：像给“超级助理”下清晰的指令与输入包，把规则、示例、任务目标一起喂给它
- 关键概念：系统提示、Few-shot、思维链（CoT）、角色与边界、输入长度与压缩、模版化
- 与案例的连接：为“工单助手”设计对话风格、容错提示、关键信息抽取模板
- 实操：
  - 设计一个“问题澄清—检索—工具调用—总结”的提示词框架
  - 编写可参数化的提示词模板（支持不同渠道/角色）
- 交付物：提示词文档 + 可复用的模板片段

### 参考与框架
- LangChain PromptTemplate（GitHub）：https://github.com/langchain-ai/langchain
- LlamaIndex Prompt 工程（GitHub）：https://github.com/run-llama/llama_index
- Guidance（结构化提示编排）：https://github.com/guidance-ai/guidance
- PromptFlow（评估与工作流）：https://github.com/microsoft/promptflow
- Promptfoo（提示词测试/回归）：https://github.com/promptfoo/promptfoo

## 6. RAG（检索增强生成）
- 学习目标：让模型“带上企业知识”，回答更精准可溯源
- 通俗解释：先在知识库里找到相关内容，再让模型基于这些材料作答
- 关键概念：分块与清洗、嵌入向量、召回与重排、检索器选择、引用与格式化
- 与案例的连接：接入企业 FAQ/SOP 文档，回答“工单流程”“退换政策”等问题
- 实操：
  - 选择嵌入模型与分块策略（滑窗/层级 chunking）
  - 配置检索器（BM25/向量检索/混合检索）与重排（Cross-Encoder）
  - 设计“带引用”的回答格式
- 交付物：RAG 管线示意图 + 检索评测报告（Recall/Precision、MRR、nDCG）

### 参考与框架
- LangChain RAG（GitHub）：https://github.com/langchain-ai/langchain
- LlamaIndex（GitHub）：https://github.com/run-llama/llama_index
- Haystack（GitHub）：https://github.com/deepset-ai/haystack
- 向量数据库：FAISS https://github.com/facebookresearch/faiss | Milvus https://github.com/milvus-io/milvus | Weaviate https://github.com/weaviate/weaviate | Vespa https://github.com/vespa-engine/vespa | ElasticSearch https://github.com/elastic/elasticsearch | OpenSearch https://github.com/opensearch-project/OpenSearch | Pinecone 文档 https://docs.pinecone.io
- 重排/交叉编码器：sentence-transformers https://github.com/UKPLab/sentence-transformers | BGE/FlagEmbedding（含 reranker）https://github.com/FlagOpen/FlagEmbedding | Cohere Rerank 文档 https://docs.cohere.com/docs/rerank

## 7. Function Call（工具调用）
- 学习目标：把“对话”连到企业系统，执行真实动作
- 通俗解释：模型按约定的“函数签名”输出参数，由后端去调用真实 API
- 关键概念：函数/工具描述、参数模式（JSON Schema）、安全白名单与幂等、错误恢复
- 与案例的连接：创建/查询工单、查询库存、预约回访、发送通知
- 实操：
  - 设计函数签名与参数校验
  - 实现带重试与超时的工具调用适配层
  - 记录调用日志与审计字段
- 交付物：函数声明清单 + 安全与审计策略

### 参考与框架
- OpenAI Function Calling 文档：https://platform.openai.com/docs/guides/function-calling
- Anthropic Tool Use 文档：https://docs.anthropic.com/claude/docs/tool-use
- Google Gemini Function Calling 文档：https://ai.google.dev/gemini-api/docs/function-calling
- Mistral Functions 文档：https://docs.mistral.ai/guides/function_calling/
- LangChain Tools（GitHub）：https://github.com/langchain-ai/langchain
- JSON Schema 规范：https://json-schema.org/

## 8. MCP（Model Context Protocol）
- 学习目标：标准化地把模型接入工具与数据源，解耦、可扩展
- 通俗解释：像“USB 协议”一样，给模型接上多种能力端口（文件、数据库、服务）
- 关键概念：MCP 服务器、资源/工具接口、权限与会话、跨模型兼容
- 与案例的连接：暴露“工单系统/CRM/库存/日历”为 MCP 工具，统一接入
- 实操：
  - 选用/搭建 MCP 服务器，注册资源与工具
  - 设计权限策略与审计
  - 与对话编排层联动（优先选择 MCP 工具）
- 交付物：MCP 架构图 + 工具清单与权限矩阵

### 参考与框架
- Model Context Protocol（GitHub 组织）：https://github.com/modelcontextprotocol
- MCP 官方站点与规范：https://modelcontextprotocol.io/

## 9. 智能体（Agent）编排
- 学习目标：让模型在多步任务中自主选择检索与工具
- 通俗解释：把任务拆成步骤，模型像“项目经理”调度各工具完成目标
- 关键概念：任务分解、计划与反思、记忆与状态、并发与回退、可观测性
- 与案例的连接：复杂工单处理（澄清问题→查询→创建→通知→总结）
- 实操：
  - 设计“计划-执行-反思”循环与中止条件
  - 实现多工具协同与错误恢复策略
  - 可视化轨迹（steps、tools、latency、errors）
- 交付物：Agent 流程图 + 轨迹日志样例

### 参考与框架
- LangGraph（多智能体/状态机编排）：https://github.com/langchain-ai/langgraph
- LangChain Agents（GitHub）：https://github.com/langchain-ai/langchain
- Microsoft AutoGen（多智能体协作）：https://github.com/microsoft/autogen
- CrewAI（面向业务的多代理）：https://github.com/joaomdmoura/crewai
- OpenAI Swarm（轻量级多代理）：https://github.com/openai/swarm
- TaskWeaver（基于工具的任务分解）：https://github.com/microsoft/TaskWeaver

## 10. 评估、监控与安全治理
- 学习目标：建立可度量、可追踪、可回归的质量体系与安全防护
- 指标体系：任务成功率、引用正确率、工具调用成功率、时延、成本、用户满意度
- 安全治理：越权防护、敏感信息屏蔽、提示注入与数据投毒、审计与留痕
- 与案例的连接：对“工单助手”的端到端评估与红队测试
- 交付物：评估指标表 + 安全检查清单 + 报告模版

### 参考与框架
- RAG 评估：Ragas https://github.com/explodinggradients/ragas | Promptfoo https://github.com/promptfoo/promptfoo
- 可观测与日志：LangFuse https://github.com/langfuse/langfuse | Arize Phoenix https://github.com/Arize-ai/phoenix | OpenTelemetry（Python）https://github.com/open-telemetry/opentelemetry-python
- 安全与护栏：NVIDIA NeMo Guardrails https://github.com/NVIDIA/NeMo-Guardrails | Guardrails AI https://github.com/guardrails-ai/guardrails

## 11. 部署与运维监控 (LLMOps)
- 学习目标：稳定上线、降本增效、可观测与回滚
- 部署要点：灰度与 A/B、配额与熔断、缓存与批量、冷启动与预热
- 运维监控：调用轨迹、错误榜单、成本仪表盘、质量报警、数据闭环
- 交付物：上线手册 + 仪表盘指标清单

### 参考与框架
- 推理服务与加速：vLLM https://github.com/vllm-project/vllm | llama.cpp https://github.com/ggerganov/llama.cpp
- 服务编排：Ray Serve https://github.com/ray-project/ray | LangServe https://github.com/langchain-ai/langserve | FastAPI https://github.com/tiangolo/fastapi
- 监控与可观测：LangFuse https://github.com/langfuse/langfuse | OpenTelemetry（Python）https://github.com/open-telemetry/opentelemetry-python

## 12. 微调（Fine-tuning）
- 学习目标：针对企业场景提升风格一致性与结构化输出稳定性
- 通俗解释：给模型“补课”，让它更懂你家的说法和格式
- 关键概念：数据选择与标注、指令微调、格式与约束、过拟合与泛化、成本评估
- 与案例的连接：工单分类、槽位抽取、结构化摘要（固定表格/JSON）
- 实操：
  - 构建高质量指令数据（正负样例、边界用例）
  - 训练/对比不同基座与超参，产出效果报告
- 交付物：微调数据卡 + 对比评测表

### 参考与框架
- HuggingFace Transformers：https://github.com/huggingface/transformers
- PEFT（LoRA/QLoRA 等参数高效微调）：https://github.com/huggingface/peft
- TRL（强化学习/指令微调）：https://github.com/huggingface/trl
- LoRA 原始实现（Microsoft）：https://github.com/microsoft/LoRA
- OpenAI Fine-tuning 文档：https://platform.openai.com/docs/guides/fine-tuning

### 方法谱系与数据类型
- 方法谱系：
  - 监督式微调（SFT）：基于输入-输出对，提升指令跟随与格式一致性
  - 强化学习微调（RLHF/RLAIF）：基于“奖励模型/人工或AI偏好”，常用 PPO、KTO 等优化
  - 偏好优化（DPO/ORPO 等）：不训练奖励模型，直接用成对偏好进行策略优化
- 数据类型：
  - 指令数据（SFT）
  - 偏好数据（优/劣回答对，DPO/ORPO）
  - 评分数据（奖励模型训练，RLHF）

### 进一步参考
- RL4LMs（强化学习训练框架）：https://github.com/allenai/RL4LMs
- DPO 在 TRL 的实现：https://github.com/huggingface/trl
- ORPO 资料综述（社区汇总）：https://github.com/topics/orpo

## 13. 模型蒸馏（Distillation）
- 学习目标：用小模型复现大模型能力，降低推理成本
- 通俗解释：让“大老师”教“小学生”，小模型学会关键技能
- 关键概念：教师-学生、软标签/硬标签、知识迁移、离线/在线蒸馏、失真与校准
- 与案例的连接：把复杂分类/抽取任务蒸馏到小模型，用于高并发场景
- 实操：
  - 设计蒸馏数据生成与过滤流程（Teacher inference → 质量筛选）
  - 评估学生模型在特定任务上的表现与成本收益
- 交付物：蒸馏流程图 + ROI 报告

### 参考与框架
- Transformers 蒸馏示例（DistilBERT）：https://github.com/huggingface/transformers/tree/main/examples/research_projects/distillation
- TinyLlama（轻量级 LLM）：https://github.com/jzhang38/TinyLlama
- Self-Instruct（数据生成/教师信号）：https://github.com/yizhongw/self-instruct
- LMFlow（指令调优/蒸馏流程）：https://github.com/OptimalScale/LMFlow
- Papers with Code（知识蒸馏综览）：https://paperswithcode.com/task/knowledge-distillation

## 14. 实战验收与分角色作业
- 产品/运营：编写 20 条高价值对话用例与评估标准
- 研发/架构：完成 Function Call/MCP 集成与错误恢复
- 数据/算法：完成 RAG 管线调优与一次微调或蒸馏实验
- 安全/合规：完成红队测试与审计策略落地
- 团队联合演示：从提问到工单闭环的端到端 Demo

## 15. 附录：模板与清单
- 提示词模板：系统提示、Few-shot、错误恢复
- RAG 清单：分块、嵌入、检索器、重排、引用格式
- Function Call 清单：签名、参数校验、幂等与重试、审计
- MCP 清单：工具注册、权限矩阵、会话策略
- Agent 清单：步骤编排、中止条件、日志字段
- 微调/蒸馏数据卡：来源、清洗、标注、评测
- 评估指标表：任务成功率、引用正确率、工具调用成功率、延迟、成本

---

## 贯穿案例示例剧情（摘要）
- 用户：如何升级售后工单并通知客户？
- 助手：澄清与抽取关键信息（提示词/上下文工程）→ 检索企业 SOP（RAG 引用）→ 选择“创建并升级工单”工具（Function Call/MCP）→ 调度多步流程（Agent）→ 若输出格式不稳定则用微调提升一致性→ 为高并发场景将抽取任务蒸馏到小模型 → 产出含引用与操作记录的总结与通知

> 备注：本大纲可按企业自有系统与合规要求进行裁剪扩展
