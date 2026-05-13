# Requirements

1. **Reliability:** Handling model timeouts, retries, failed tool calls, partial responses.
2. **Data modeling:** How to store users, conversations, messages, documents, embeddings, tool results.
3. **Indexes and retrieval:** Especially relevant for RAG: vector indexes, keyword search, metadata filters.
4. **Queues and streams:** Useful for document ingestion, embedding generation, background jobs, notifications.
5. **Consistency:** Important when the bot updates external systems, uses tools, or needs correct state.

### Key Concerns

- Conversation history
- User accounts
- Document upload / retrieval
- Vector search / RAG
- Async processing
- Tool calls
- Audit logs
- Multi-tenant data
- Retries, queues, or streaming responses

---

## Target Architecture

```
React app
 → Cognito auth
 → API Gateway / AppSync
 → Lambda or ECS backend
 → Bedrock AgentCore Runtime
 → AgentCore Memory
 → AgentCore Gateway tools
 → Bedrock model
 → Knowledge Base / vector store
 → DynamoDB / Aurora for app data
 → S3 for files
 → CloudWatch / X-Ray / Bedrock observability
```

> **AgentCore** is meant for production agents with runtime hosting, memory, tool integration, identity, and observability.

---

## Build Plan

### 1. Start with the chatbot shell

**Use:**
- React + Vite or Next.js
- AWS Amplify Hosting or CloudFront + S3
- Cognito for login
- Chat UI with streaming responses

> ⚠️ Do not let React call Bedrock directly. Put a backend between the browser and AWS services.

### 2. Create the backend API

Use one of these:

| Option | When to use |
|--------|-------------|
| API Gateway + Lambda | Simple serverless |
| AppSync | Subscriptions / real-time GraphQL |
| ECS/Fargate | Long-running agent behavior |

The backend should handle:
- Auth validation
- Request throttling
- Conversation ID / session ID
- Calls to AgentCore
- Audit logging
- Error handling

### 3. Define the agent

Use **AgentCore Runtime** for the deployed agent. The agent should own:
- System instructions
- Model selection
- Tool routing
- Session handling
- Response formatting

> Bedrock Agents can orchestrate foundation models, APIs, data sources, and conversations.

### 4. Add memory

Use **AgentCore Memory** for conversation context and long-term user memory. It supports:
- Short-term multi-turn context
- Long-term memory across sessions

> ⚠️ Still store important application records yourself in DynamoDB/Aurora. Do not treat LLM memory as your source of truth.

### 5. Add RAG

For uploaded docs:

1. Upload file → S3
2. S3 event → Lambda / Step Functions
3. Extract text → chunk → embed
4. Store vectors → Bedrock Knowledge Base / OpenSearch Serverless
5. Agent queries knowledge base

> AWS's Bedrock Knowledge Bases pattern commonly uses OpenSearch Serverless as the vector store.

### 6. Add tools through AgentCore Gateway

Use **AgentCore Gateway** for tools like:
- Query database
- Create ticket
- Call internal API
- Send email
- Run Lambda function

> Gateway exposes APIs/Lambdas/services as MCP-compatible tools for agents.

### 7. Secure it properly

**Minimum security plan:**
- Cognito for users
- IAM least privilege
- AgentCore Identity for agent-to-tool access
- Per-user/tenant authorization checks
- No raw credentials in prompts
- Log redaction for sensitive data

> AgentCore Identity is designed for agent authentication, authorization, credentials, and audit trails.

### 8. Add observability and evaluation

**Track:**
- User prompt
- Selected tools
- Model response
- Latency
- Token usage
- Failed tool calls
- Hallucination reports
- Retrieval quality

Use CloudWatch plus AgentCore observability/evaluations where possible.

---

## MVP Version

For the first version, build:

- [x] React + Cognito
- [x] API Gateway + Lambda
- [x] Bedrock model call
- [x] DynamoDB conversations
- [x] S3 uploads
- [x] Bedrock Knowledge Base
- [x] Basic AgentCore Runtime agent

Then add AgentCore Memory, Gateway tools, and evaluations after the basic chat/RAG flow works.
