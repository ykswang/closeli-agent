# 设计文档

## 概述

AI Gateway 是一个高性能的 AI 模型网关服务，采用模块化架构设计，主要包含以下核心子系统：

1. **API 层**：提供 OpenAI 和 Anthropic 兼容的 HTTP API 接口
2. **路由层**：根据模型 ID 将请求路由到对应的后端服务
3. **转换层**：在不同 API 格式之间进行请求和响应的转换
4. **Skill 系统**：实现类似 Anthropic Agent Skills 的能力扩展架构
5. **认证层**：基于 API Key 的认证和配额管理
6. **可观测性层**：日志、指标、追踪

## 架构

```mermaid
graph TB
    subgraph "客户端"
        C1[OpenAI SDK]
        C2[Anthropic SDK]
    end

    subgraph "AI Gateway"
        subgraph "API 层"
            OA[OpenAI API Handler]
            AA[Anthropic API Handler]
            SA[Skill API Handler]
        end

        subgraph "认证层"
            AUTH[API Key Authenticator]
            QUOTA[Quota Manager]
        end

        subgraph "Skill 系统"
            SS[Skill Store]
            SM[Skill Matcher]
            SI[Skill Injector]
            STC[Skill Tool Converter]
            SE[Script Executor]
        end

        subgraph "转换层"
            RT[Request Transformer]
            RST[Response Transformer]
        end

        subgraph "路由层"
            MR[Model Router]
            LB[Load Balancer]
        end
    end

    subgraph "后端服务"
        B1[OpenAI]
        B2[Anthropic]
        B3[Azure OpenAI]
        B4[Qwen]
        B5[Minimax]
        B6[Kimi]
        B7[火山云]
        B8[Deepseek]
    end

    C1 --> OA
    C2 --> AA
    OA --> AUTH
    AA --> AUTH
    SA --> AUTH
    AUTH --> QUOTA
    QUOTA --> SM
    SM --> SI
    SI --> RT
    RT --> MR
    MR --> LB
    LB --> B1
    LB --> B2
    LB --> B3
    LB --> B4
    LB --> B5
    LB --> B6
    LB --> B7
    LB --> B8
    B1 --> RST
    B2 --> RST
    B3 --> RST
    B4 --> RST
    B5 --> RST
    B6 --> RST
    B7 --> RST
    B8 --> RST
```

## 组件与接口

### 1. API 层

#### OpenAI API Handler

处理 OpenAI 兼容的 API 请求。

```typescript
interface OpenAIRequest {
  model: string;
  messages: OpenAIMessage[];
  stream?: boolean;
  temperature?: number;
  max_tokens?: number;
  tools?: OpenAITool[];
  // ... 其他 OpenAI 参数
}

interface OpenAIMessage {
  role: 'system' | 'user' | 'assistant' | 'tool';
  content: string | OpenAIContentPart[];
  tool_calls?: OpenAIToolCall[];
  tool_call_id?: string;
}

interface OpenAIResponse {
  id: string;
  object: 'chat.completion';
  created: number;
  model: string;
  choices: OpenAIChoice[];
  usage: OpenAIUsage;
}
```

#### Anthropic API Handler

处理 Anthropic 兼容的 API 请求。

```typescript
interface AnthropicRequest {
  model: string;
  messages: AnthropicMessage[];
  max_tokens: number;
  stream?: boolean;
  system?: string;
  tools?: AnthropicTool[];
  // ... 其他 Anthropic 参数
}

interface AnthropicMessage {
  role: 'user' | 'assistant';
  content: string | AnthropicContentBlock[];
}

interface AnthropicResponse {
  id: string;
  type: 'message';
  role: 'assistant';
  content: AnthropicContentBlock[];
  model: string;
  stop_reason: string;
  usage: AnthropicUsage;
}
```

#### Skill API Handler

处理 Skill 管理相关的 API 请求，与 Anthropic Skills API 兼容。

**API 端点（兼容 Anthropic）：**

| 方法 | 端点 | 描述 |
|------|------|------|
| POST | `/v1/skills` | 创建 Skill |
| GET | `/v1/skills` | 列出 Skill |
| GET | `/v1/skills/{skill_id}` | 获取 Skill 详情 |
| DELETE | `/v1/skills/{skill_id}` | 删除 Skill |
| GET | `/v1/skills/{skill_id}/executions` | 获取执行记录（扩展） |
| GET | `/v1/skills/{skill_id}/executions/{execution_id}` | 获取执行日志（扩展） |

**请求头（兼容 Anthropic）：**
- `x-api-key`: API Key（必需）
- `anthropic-version`: API 版本，如 `2023-06-01`（必需）
- `anthropic-beta`: Beta 功能标识，如 `skills-2025-10-02`（可选）

```typescript
// 创建 Skill 请求（POST /v1/skills）
// Content-Type: multipart/form-data
interface CreateSkillRequest {
  display_title?: string;  // 显示标题
  files: File[];           // 文件列表，必须包含 SKILL.md
}

// Skill 响应对象（兼容 Anthropic）
interface SkillResponse {
  id: string;                    // 唯一标识，格式如 "skill_01AbCdEfGhIjKlMnOpQrStUv"
  type: 'skill';                 // 对象类型，固定为 "skill"
  display_title: string | null;  // 显示标题
  source: 'custom' | 'anthropic'; // 来源，用户创建为 "custom"
  latest_version: string | null; // 最新版本标识
  created_at: string;            // ISO 8601 时间戳
  updated_at: string;            // ISO 8601 时间戳
}

// 列出 Skill 响应（GET /v1/skills）
interface ListSkillsResponse {
  data: SkillResponse[];
  has_more: boolean;
  next_page?: string;  // 分页游标
}

// 删除 Skill 响应（DELETE /v1/skills/{skill_id}）
interface DeleteSkillResponse {
  id: string;
  type: 'skill_deleted';
}

// 扩展：执行记录响应（GET /v1/skills/{skill_id}/executions）
interface ListExecutionsResponse {
  data: ExecutionRecord[];
  has_more: boolean;
  next_page?: string;
}

interface SkillAPI {
  // 创建 Skill（兼容 Anthropic POST /v1/skills）
  createSkill(apiKey: string, displayTitle: string | null, files: File[]): Promise<SkillResponse>;
  
  // 列出 Skill（兼容 Anthropic GET /v1/skills）
  listSkills(apiKey: string, source?: string, cursor?: string): Promise<ListSkillsResponse>;
  
  // 获取 Skill 详情（兼容 Anthropic GET /v1/skills/{skill_id}）
  getSkill(apiKey: string, skillId: string): Promise<SkillResponse>;
  
  // 删除 Skill（兼容 Anthropic DELETE /v1/skills/{skill_id}）
  deleteSkill(apiKey: string, skillId: string): Promise<DeleteSkillResponse>;
  
  // 扩展：获取执行记录
  getExecutionRecords(apiKey: string, skillId: string, filter: ExecutionFilter): Promise<ListExecutionsResponse>;
  
  // 扩展：获取执行日志
  getExecutionLog(apiKey: string, skillId: string, executionId: string): Promise<ExecutionLog>;
}
```

### 2. 认证层

#### API Key Authenticator

```typescript
interface APIKeyConfig {
  key: string;           // API Key 值
  name: string;          // 用户名称标识
  models: string[];      // 可访问的模型列表，空数组表示全部
  tokenLimit: number;    // Token 使用限制
  quotaPeriod: 'daily' | 'weekly' | 'monthly';  // 配额周期
  enabled: boolean;      // 是否启用
}

interface APIKeyAuthenticator {
  // 验证 API Key
  authenticate(key: string): Promise<APIKeyConfig | null>;
  
  // 检查模型访问权限
  canAccessModel(key: string, model: string): boolean;
}
```

#### Quota Manager

```typescript
interface QuotaManager {
  // 检查配额
  checkQuota(apiKey: string, estimatedTokens: number): Promise<boolean>;
  
  // 记录使用量
  recordUsage(apiKey: string, tokens: number): Promise<void>;
  
  // 获取当前使用量
  getUsage(apiKey: string): Promise<QuotaUsage>;
  
  // 重置配额（周期结束时）
  resetQuota(apiKey: string): Promise<void>;
}

interface QuotaUsage {
  used: number;
  limit: number;
  period: 'daily' | 'weekly' | 'monthly';
  resetAt: Date;
}
```

### 3. Skill 系统

#### Skill Store

```typescript
// 内部存储的 Skill 元数据
interface SkillMetadata {
  id: string;                    // 格式: "skill_" + 随机字符串
  displayTitle: string | null;   // 显示标题
  name: string;                  // 从 SKILL.md frontmatter 提取
  description: string;           // 从 SKILL.md frontmatter 提取
  source: 'custom';              // 用户创建的 Skill
  latestVersion: string | null;  // 最新版本标识
  ownerId: string;               // API Key
  createdAt: Date;
  updatedAt: Date;
}

// Skill 详情（包含内容）
interface SkillDetail extends SkillMetadata {
  content: string;       // SKILL.md 完整内容
  resources: string[];   // 资源文件列表
  scripts: ScriptInfo[]; // 脚本信息
}

// 脚本信息
interface ScriptInfo {
  name: string;
  path: string;
  type: 'python' | 'bash';
  parameters: ParameterSchema[];
}

// 参数 Schema
interface ParameterSchema {
  name: string;
  type: 'string' | 'number' | 'boolean' | 'object' | 'array';
  description: string;
  required: boolean;
}

interface SkillStore {
  // 存储 Skill
  save(ownerId: string, displayTitle: string | null, files: Buffer[]): Promise<SkillMetadata>;
  
  // 列出 Skill（支持分页）
  list(ownerId: string, cursor?: string, limit?: number): Promise<{
    data: SkillMetadata[];
    hasMore: boolean;
    nextCursor?: string;
  }>;
  
  // 获取 Skill
  get(ownerId: string, skillId: string): Promise<SkillDetail | null>;
  
  // 删除 Skill
  delete(ownerId: string, skillId: string): Promise<boolean>;
  
  // 获取所有 Skill 元数据（用于匹配，内部使用）
  getAllMetadata(): Promise<SkillMetadata[]>;
  
  // 转换为 Anthropic 兼容的响应格式
  toResponse(metadata: SkillMetadata): SkillResponse;
}
```

#### Skill Matcher

```typescript
interface SkillMatcher {
  // 匹配 Skill
  match(
    userMessage: string,
    availableSkills: SkillMetadata[],
    explicitSkillIds?: string[]
  ): Promise<SkillMetadata[]>;
  
  // 配置
  setMaxMatches(max: number): void;
  setBlacklist(skillIds: string[]): void;
}
```

#### Skill Injector

```typescript
interface SkillInjector {
  // 注入 Skill 到请求
  inject(
    request: UnifiedRequest,
    skills: SkillDetail[]
  ): Promise<UnifiedRequest>;
  
  // 预加载元数据
  preloadMetadata(): Promise<void>;
}
```

#### Skill Tool Converter

```typescript
interface ToolDefinition {
  name: string;
  description: string;
  parameters: JSONSchema;
}

interface SkillToolConverter {
  // 将脚本转换为 Tool 定义
  convert(scripts: ScriptInfo[]): ToolDefinition[];
  
  // 生成 OpenAI 格式的 Tool
  toOpenAITool(tool: ToolDefinition): OpenAITool;
  
  // 生成 Anthropic 格式的 Tool
  toAnthropicTool(tool: ToolDefinition): AnthropicTool;
}
```

#### Script Executor

```typescript
interface ExecutionResult {
  success: boolean;
  output: string;
  error?: string;
  executionTime: number;
}

interface ScriptExecutor {
  // 执行脚本
  execute(
    script: ScriptInfo,
    parameters: Record<string, unknown>,
    timeout: number
  ): Promise<ExecutionResult>;
}
```

### 4. 转换层

#### Request Transformer

```typescript
interface UnifiedRequest {
  model: string;
  messages: UnifiedMessage[];
  systemPrompt?: string;
  tools?: ToolDefinition[];
  stream: boolean;
  maxTokens?: number;
  temperature?: number;
}

interface RequestTransformer {
  // OpenAI -> 统一格式
  fromOpenAI(request: OpenAIRequest): UnifiedRequest;
  
  // Anthropic -> 统一格式
  fromAnthropic(request: AnthropicRequest): UnifiedRequest;
  
  // 统一格式 -> OpenAI
  toOpenAI(request: UnifiedRequest): OpenAIRequest;
  
  // 统一格式 -> Anthropic
  toAnthropic(request: UnifiedRequest): AnthropicRequest;
  
  // 统一格式 -> 其他后端格式
  toBackend(request: UnifiedRequest, provider: BackendProvider): unknown;
}
```

#### Response Transformer

```typescript
interface UnifiedResponse {
  id: string;
  model: string;
  content: string;
  toolCalls?: ToolCall[];
  usage: {
    inputTokens: number;
    outputTokens: number;
  };
  stopReason: string;
}

interface ResponseTransformer {
  // 后端响应 -> 统一格式
  fromBackend(response: unknown, provider: BackendProvider): UnifiedResponse;
  
  // 统一格式 -> OpenAI
  toOpenAI(response: UnifiedResponse): OpenAIResponse;
  
  // 统一格式 -> Anthropic
  toAnthropic(response: UnifiedResponse): AnthropicResponse;
}
```

### 5. 路由层

#### Model Router

```typescript
interface BackendConfig {
  provider: BackendProvider;
  endpoint: string;
  apiKey: string;
  timeout: number;
  models: string[];
}

type BackendProvider = 
  | 'openai' 
  | 'anthropic' 
  | 'azure-openai' 
  | 'qwen' 
  | 'minimax' 
  | 'kimi' 
  | 'volcengine' 
  | 'deepseek';

interface ModelRouter {
  // 获取模型对应的后端
  getBackend(modelId: string): BackendConfig | null;
  
  // 获取所有可用模型
  getAvailableModels(): string[];
  
  // 热加载配置
  reloadConfig(): Promise<void>;
}
```

#### Load Balancer

```typescript
interface LoadBalancer {
  // 选择后端实例
  select(backends: BackendConfig[]): BackendConfig;
  
  // 标记后端不可用
  markUnhealthy(backend: BackendConfig): void;
  
  // 标记后端恢复
  markHealthy(backend: BackendConfig): void;
}
```

## 数据模型

### 配置文件结构

```yaml
# config.yaml
server:
  port: 8080
  host: "0.0.0.0"

# 后端服务配置
backends:
  - name: openai-primary
    provider: openai
    endpoint: "https://api.openai.com/v1"
    apiKey: "${OPENAI_API_KEY}"
    timeout: 60000
    models:
      - gpt-4
      - gpt-4-turbo
      - gpt-3.5-turbo

  - name: anthropic-primary
    provider: anthropic
    endpoint: "https://api.anthropic.com"
    apiKey: "${ANTHROPIC_API_KEY}"
    timeout: 60000
    models:
      - claude-3-opus
      - claude-3-sonnet
      - claude-3-haiku

  - name: deepseek
    provider: deepseek
    endpoint: "https://api.deepseek.com/v1"
    apiKey: "${DEEPSEEK_API_KEY}"
    timeout: 60000
    models:
      - deepseek-chat
      - deepseek-coder

# API Key 配置
apiKeys:
  - key: "sk-xxx-user1"
    name: "用户1"
    models: []  # 空数组表示可访问所有模型
    tokenLimit: 1000000
    quotaPeriod: monthly
    enabled: true

  - key: "sk-xxx-user2"
    name: "用户2"
    models:
      - gpt-3.5-turbo
      - claude-3-haiku
    tokenLimit: 100000
    quotaPeriod: daily
    enabled: true

# Skill 配置
skills:
  storePath: "./data/skills"
  maxMatchCount: 5
  blacklist: []

# 可观测性配置
observability:
  logging:
    level: info
    format: json
  metrics:
    enabled: true
    port: 9090
  tracing:
    enabled: true
    endpoint: "http://jaeger:14268/api/traces"
```

### SKILL.md 格式

```markdown
---
name: pdf-processor
description: 处理 PDF 文件，支持提取文本、表格和表单数据
---

# PDF 处理器

## 功能说明

本 Skill 提供 PDF 文件处理能力，包括：
- 提取 PDF 文本内容
- 提取 PDF 表格数据
- 填写 PDF 表单

## 使用方法

当用户需要处理 PDF 文件时，使用以下工具：

1. `extract_text` - 提取 PDF 文本
2. `extract_tables` - 提取 PDF 表格
3. `fill_form` - 填写 PDF 表单

## 注意事项

- 支持的 PDF 版本：1.4 及以上
- 最大文件大小：50MB
```

### 执行记录数据模型

```typescript
interface ExecutionRecord {
  id: string;
  apiKey: string;
  skillId: string;
  skillName: string;
  requestId: string;
  timestamp: Date;
  status: 'success' | 'failed';
}

interface ExecutionLog {
  recordId: string;
  scriptName: string;
  inputParameters: Record<string, unknown>;
  output: string;
  error?: string;
  executionTime: number;  // 毫秒
  timestamp: Date;
}
```



## 正确性属性

*正确性属性是系统在所有有效执行中应该保持为真的特征或行为——本质上是关于系统应该做什么的形式化陈述。属性作为人类可读规范和机器可验证正确性保证之间的桥梁。*

基于预分析，以下是经过冗余消除后的核心正确性属性：

### Property 1: 请求格式转换往返一致性

*For any* 有效的 OpenAI 或 Anthropic 格式请求，将其转换为统一格式后再转换回原格式，SHALL 产生语义等价的请求对象。

**Validates: Requirements 5.5**

### Property 2: 响应格式转换往返一致性

*For any* 有效的 OpenAI 或 Anthropic 格式响应，将其转换为统一格式后再转换回原格式，SHALL 产生语义等价的响应对象。

**Validates: Requirements 6.5**

### Property 3: Skill 包往返一致性

*For any* 有效的 Skill 包（包含 SKILL.md 和资源文件），上传后再下载 SHALL 得到等价的内容。

**Validates: Requirements 7.9**

### Property 4: 配置往返一致性

*For any* 有效的配置对象（后端配置、API Key 配置），序列化为 YAML 后再反序列化 SHALL 产生等价的配置对象。

**Validates: Requirements 3.6, 15.5**

### Property 5: API Key 权限隔离

*For any* API Key A 和 API Key B（A ≠ B），A 创建的 Skill 在 B 的列表、详情、删除请求中 SHALL 不可见或返回 403 错误。

**Validates: Requirements 7.4, 7.5, 7.6, 7.8**

### Property 6: 执行记录权限隔离

*For any* API Key A 和 API Key B（A ≠ B），A 的执行记录在 B 的查询请求中 SHALL 不可见。

**Validates: Requirements 8.3, 8.4**

### Property 7: 模型路由正确性

*For any* 请求中的模型 ID，如果该模型在配置中存在，Model_Router SHALL 将请求转发到配置中对应的后端；如果不存在，SHALL 返回模型不存在的错误。

**Validates: Requirements 4.1, 4.2**

### Property 8: API Key 认证正确性

*For any* API 请求，如果包含有效且启用的 API Key，SHALL 允许访问；如果 API Key 无效、缺失或被禁用，SHALL 返回 401 错误。

**Validates: Requirements 13.1, 13.2, 13.5**

### Property 9: 模型访问权限正确性

*For any* API Key 和模型 ID，如果 API Key 配置了特定模型列表且该模型不在列表中，SHALL 拒绝访问；如果模型列表为空（表示全部），SHALL 允许访问任何模型。

**Validates: Requirements 13.3**

### Property 10: Token 配额执行正确性

*For any* API Key，当累计 token 使用量达到配置的限制时，SHALL 拒绝后续请求并返回限额错误；当配额周期结束时，SHALL 自动重置使用量。

**Validates: Requirements 12.7, 12.8**

### Property 11: SKILL.md 验证正确性

*For any* 上传的 Skill 包，如果缺少 SKILL.md 文件或 SKILL.md 缺少 name/description 字段，SHALL 返回相应的验证错误。

**Validates: Requirements 7.2, 7.3**

### Property 12: Skill 版本管理正确性

*For any* API Key 上传同名 Skill，SHALL 创建新版本而非覆盖旧版本，版本号递增。

**Validates: Requirements 7.7**

### Property 13: Skill 匹配数量限制

*For any* Skill 匹配请求，返回的匹配 Skill 数量 SHALL 不超过配置的最大匹配数量限制。

**Validates: Requirements 9.6**

### Property 14: Skill 黑名单排除

*For any* Skill 匹配请求，如果配置了黑名单，返回的匹配结果 SHALL 不包含黑名单中的 Skill。

**Validates: Requirements 9.5**

### Property 15: 脚本执行错误处理

*For any* Skill 脚本执行，如果执行超时或出错，SHALL 返回结构化的错误信息而非崩溃。

**Validates: Requirements 11.6**

### Property 16: 环境变量配置覆盖

*For any* 配置项，如果同时在配置文件和环境变量中定义，环境变量的值 SHALL 覆盖配置文件的值。

**Validates: Requirements 15.2**

### Property 17: 流式响应格式正确性

*For any* 包含 `stream: true` 的请求，响应 SHALL 以 SSE（Server-Sent Events）格式返回，每个事件符合对应 API 的流式响应规范。

**Validates: Requirements 1.4, 2.2**

### Property 18: 错误响应格式正确性

*For any* 无效的 OpenAI 格式请求，错误响应 SHALL 符合 OpenAI 错误格式；*For any* 无效的 Anthropic 格式请求，错误响应 SHALL 符合 Anthropic 错误格式。

**Validates: Requirements 1.6, 2.5**

## 错误处理

### 错误分类

| 错误类型 | HTTP 状态码 | 描述 |
|---------|------------|------|
| AuthenticationError | 401 | API Key 无效或缺失 |
| AuthorizationError | 403 | 无权访问资源（如其他用户的 Skill） |
| QuotaExceededError | 429 | Token 配额已用尽 |
| RateLimitError | 429 | 请求频率超限 |
| ModelNotFoundError | 404 | 请求的模型不存在 |
| SkillNotFoundError | 404 | 请求的 Skill 不存在 |
| ValidationError | 400 | 请求格式无效 |
| BackendError | 502 | 后端服务错误 |
| TimeoutError | 504 | 请求超时 |
| InternalError | 500 | 内部服务器错误 |

### OpenAI 错误格式

```json
{
  "error": {
    "message": "错误描述",
    "type": "invalid_request_error",
    "param": "model",
    "code": "model_not_found"
  }
}
```

### Anthropic 错误格式

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "错误描述"
  }
}
```

## 测试策略

### 双重测试方法

本项目采用单元测试和属性测试相结合的方法：

- **单元测试**：验证具体示例、边界情况和错误条件
- **属性测试**：验证所有输入上的通用属性

### 属性测试配置

- **测试框架**：fast-check（TypeScript）
- **最小迭代次数**：每个属性测试 100 次
- **标签格式**：`Feature: 2025-12-20-ai-gateway, Property {number}: {property_text}`

### 测试覆盖重点

1. **格式转换**：重点测试 OpenAI ↔ Anthropic 格式的往返一致性
2. **权限隔离**：重点测试 API Key 之间的 Skill 和执行记录隔离
3. **配额管理**：重点测试 token 限制和周期重置
4. **错误处理**：重点测试各种错误场景的响应格式

### 测试数据生成

使用 fast-check 生成器生成：
- 随机有效的 OpenAI/Anthropic 请求
- 随机有效的 SKILL.md 内容
- 随机有效的配置对象
- 随机 API Key 和权限组合
