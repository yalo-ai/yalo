# 3个月 AI 应用开发学习计划

适用对象：有 5 年 Java 后端经验，希望转型为 AI 应用开发工程师。

建议投入：每周 10～12 小时。

主项目：企业内部知识库与业务助手，支持文档问答、引用来源、数据库查询、业务工具调用、评测和部署。

## 技术主线

- Java 17+
- Spring Boot
- Spring AI 或 LangChain4j
- Python 基础
- PostgreSQL + pgvector
- Redis
- Docker
- 任意主流大模型 API

## 第 1 个月：大模型基础与简单应用

### 第 1 周：理解 AI 应用开发全貌

学习内容：

- 传统机器学习、深度学习和大语言模型的区别
- Token、上下文窗口、Embedding、向量相似度
- Transformer 和 Attention 的基本概念
- Prompt、System Message、Temperature
- 大模型 API 的基本调用方式
- JSON 输出和结构化结果

项目：实现一个 AI 文本助手，支持文本总结、改写、信息抽取、流式输出和 JSON 输出。

资料：

- [Hugging Face LLM/NLP Course](https://huggingface.co/docs/course/chapter1/1)
- [OpenAI Responses API](https://developers.openai.com/api/reference/responses/overview)
- [Spring AI Reference](https://docs.spring.io/spring-ai/reference/index.html)

产出：

- Spring Boot AI Demo
- API 调用说明
- Prompt 对比记录

### 第 2 周：Python 与 AI 常用工具

学习内容：

- Python 基础语法
- 虚拟环境和依赖管理
- requests、pydantic、FastAPI、asyncio
- numpy、pandas 和 Jupyter 基础

项目：实现一个 Python 文档处理服务，支持 Markdown、TXT、PDF 上传、文本提取、清理和 JSON 输出。

资料：

- [FastAPI 官方文档](https://fastapi.tiangolo.com/)
- [Python 官方教程](https://docs.python.org/3/tutorial/)
- [Pydantic 官方文档](https://docs.pydantic.dev/)

产出：

- FastAPI 文档处理接口
- Java 调用 Python 服务的示例
- Dockerfile

### 第 3 周：Prompt、结构化输出和函数调用

学习内容：

- Zero-shot 和 Few-shot Prompt
- 任务约束和输出格式
- Function Calling
- 工具参数校验
- 多轮对话上下文
- 防止模型编造内容

项目：开发业务工单助手，完成工单分类、字段提取、处理建议和模拟订单查询。

资料：

- [LangChain4j Get Started](https://docs.langchain4j.dev/get-started/)
- [Spring AI Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
- [OpenAI Responses API](https://developers.openai.com/api/reference/responses/overview)

产出：

- 结构化信息抽取接口
- 带工具调用的业务助手
- 至少 20 条测试样例

### 第 4 周：Embedding 与向量检索

学习内容：

- Embedding
- Cosine Similarity
- 文本分块
- Chunk Size 和 Overlap
- 向量数据库
- Metadata Filter
- 关键词检索和向量检索

项目：开始企业知识库助手，完成文档导入、切分、向量化、存储和相似度检索。

资料：

- [pgvector GitHub](https://github.com/pgvector/pgvector)
- [OpenAI Embeddings API](https://developers.openai.com/api/reference/resources/embeddings/methods/create)
- [Spring AI Vector Store](https://docs.spring.io/spring-ai/reference/api/vectordbs.html)

产出：

- 文档导入程序
- 向量表结构
- 相似度检索接口
- 10 个问题的检索记录

## 第 2 个月：RAG、Agent 和业务集成

### 第 5 周：完成基础 RAG

学习内容：

- RAG 标准流程
- 上下文拼接
- 来源引用
- Top-K 检索
- 检索不到内容时的处理
- Prompt Injection 基础防护

项目：实现知识库问答、来源引用、知识库外拒答和 Redis 会话历史。

资料：

- [Spring AI RAG](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html)
- [DeepLearning.AI RAG 课程](https://www.deeplearning.ai/short-courses/building-evaluating-advanced-rag/)
- [LangChain4j 文档](https://docs.langchain4j.dev/)

产出：

- 可运行的知识库问答服务
- 带来源引用的答案
- RAG 流程图

### 第 6 周：提高 RAG 检索质量

学习内容：

- 结构化切分
- Parent-Child Chunk
- Query Rewrite
- Multi-Query Retrieval
- Hybrid Search
- Rerank
- Metadata Filter
- 召回率和准确率

项目：增加部门、产品、时间过滤，组合关键词和向量检索，并对比不同分块策略。

资料：

- [Elasticsearch 向量搜索](https://www.elastic.co/guide/en/elasticsearch/reference/current/knn-search.html)
- [Qdrant Concepts](https://qdrant.tech/documentation/concepts/)
- [Spring AI RAG](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html)

产出：

- 至少三种检索策略对比
- 20～50 条问题测试集
- 检索效果记录表

### 第 7 周：Agent 和工具调用

学习内容：

- Agent 与普通对话的区别
- Tool Calling
- 工具定义和参数校验
- Agent 工作流
- 工具调用权限控制
- 最大调用次数和超时
- 固定工作流的适用场景

项目：让助手调用订单、客户、库存、工单和知识库工具。写操作需要人工确认，并记录调用日志。

资料：

- [LangChain4j Tools](https://docs.langchain4j.dev/tutorials/tools)
- [Spring AI Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)

产出：

- 可调用业务 API 的 Agent
- 工具权限设计
- 失败重试和超时处理

### 第 8 周：接入真实后端系统

学习内容：

- AI 服务接口抽象
- 同步和流式响应
- SSE 或 WebSocket
- Redis 会话记忆
- API 鉴权
- 数据脱敏
- 限流和模型降级

项目：将主项目改造成完整后端服务，加入用户登录、多租户知识库、会话管理、流式回答、文档权限和操作日志。

资料：

- [Spring Boot](https://docs.spring.io/spring-boot/index.html)
- [Spring Security](https://docs.spring.io/spring-security/reference/)
- [Docker Get Started](https://docs.docker.com/get-started/)

产出：

- 可部署的后端服务
- OpenAPI 文档
- Docker Compose 文件
- 基础权限模型

## 第 3 个月：评测、优化与作品集

### 第 9 周：AI 应用评测

学习内容：

- 问答正确性
- 检索相关性
- 忠实度和完整性
- 结构化输出正确率
- 延迟和 Token 成本
- 回归测试

项目：建立包含知识库问答、工具调用、拒答、越权和恶意 Prompt 的评测集。

资料：

- [Ragas](https://docs.ragas.io/)
- [DeepEval](https://deepeval.com/)
- [LangSmith Evaluation](https://docs.smith.langchain.com/evaluation)

产出：

- 自动化评测脚本
- 评测报告
- 失败案例分析

### 第 10 周：性能、成本和可靠性

学习内容：

- Token 成本估算
- Prompt 压缩
- 上下文裁剪
- 缓存
- 并发控制
- 重试、超时和熔断
- 模型降级
- 监控指标

项目：加入 Redis 缓存、Embedding 缓存、超时重试、Token 统计和压测。

资料：

- [Spring Boot Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Micrometer](https://docs.micrometer.io/micrometer/reference/)
- [OpenTelemetry](https://opentelemetry.io/docs/)

产出：

- 压测报告
- 成本分析表
- 监控指标报表

### 第 11 周：安全与生产化

学习内容：

- Prompt Injection
- 越权访问
- 数据泄露
- 敏感信息识别
- 工具调用安全
- 文件上传安全
- 审计日志
- 输出内容检测

项目：增加文档权限过滤、用户数据隔离、工具白名单、高风险操作确认、敏感字段脱敏和安全测试。

资料：

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [Spring Security](https://docs.spring.io/spring-security/reference/)

产出：

- AI 应用安全检查清单
- 10～20 个安全测试用例
- 审计日志设计

### 第 12 周：项目收尾与面试准备

学习内容：

- AI 应用系统设计
- RAG 常见问题
- Agent 适用场景
- Embedding 和向量库原理
- 模型选型
- 评测指标
- 成本优化
- AI 后端面试题

项目：完成最终版本并整理作品集。

最终项目建议包含：

- 用户登录
- 文档上传
- 文档解析
- 向量检索
- 带引用的问答
- 多轮会话
- 业务工具调用
- 权限控制
- 流式输出
- 评测脚本
- Docker 部署
- 监控和日志

资料：

- [Spring AI 示例项目](https://github.com/spring-projects/spring-ai-examples)
- [LangChain4j 示例项目](https://github.com/langchain4j/langchain4j-examples)
- [Hugging Face Course](https://huggingface.co/docs/course/chapter1/1)

## 每周时间安排

| 时间 | 内容 |
|---|---|
| 2 小时 | 阅读文档和理解概念 |
| 5～6 小时 | 编码和调试 |
| 2 小时 | 测试、评测和优化 |
| 1～2 小时 | 整理笔记、README 和架构图 |

建议比例：

- 20% 理论
- 60% 编码
- 20% 评测和总结

## 3 个月后的能力目标

- 使用 Java 接入大模型
- 使用 Spring AI 或 LangChain4j 开发 AI 应用
- 独立实现 RAG 知识库
- 设计向量检索和文档切分方案
- 开发带工具调用的 Agent
- 将 AI 接入现有业务系统
- 处理权限、限流、缓存、超时和降级
- 建立基础评测体系
- 评估效果、延迟和调用成本
- 将项目部署到测试或生产环境
- 解释 AI 应用的架构和技术取舍

## 推荐学习主线

```text
Spring Boot
→ Spring AI
→ PostgreSQL + pgvector
→ RAG
→ Tool Calling
→ Agent Workflow
→ Evaluation
→ Production Deployment
```

核心竞争力应当是 Java 工程能力加上 AI 应用落地能力，而不是记住某个框架的全部 API。

