# Spring AI Starter

基于 Java 17、Spring Boot 和 Spring AI 的大模型聊天项目。

## 环境要求

- JDK 17+
- Maven 3.9+
- OpenAI 兼容的大模型 API Key

## 配置

不要把密钥写入代码或提交到 Git。PowerShell 启动前设置：

```powershell
$env:OPENAI_API_KEY="your-api-key"
$env:OPENAI_CHAT_MODEL="gpt-4o-mini"
```

OpenAI 兼容服务可额外设置：

```powershell
$env:SPRING_AI_OPENAI_BASE_URL="https://your-provider.example/v1"
```

## 启动

```powershell
mvn spring-boot:run
```

## 调用接口

```powershell
Invoke-RestMethod -Uri http://localhost:8080/api/chat -Method Post -ContentType "application/json" -Body '{"message":"请用一句话介绍 Spring AI"}'
```

接口返回：

```json
{"answer":"..."}
```

## 项目结构

```text
src/main/java/com/yalo/ai/
├── SpringAiApplication.java
└── ChatController.java
```

当前接口使用 `ChatClient`，后续可以加入流式输出、会话记忆、工具调用和 RAG。
