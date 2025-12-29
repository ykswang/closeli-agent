# 需求文档

## 简介

AI Gateway 是一个统一的 AI 模型网关服务，对外提供 OpenAI 和 Anthropic 兼容的 API 接口，对内根据请求的模型 ID 参数智能路由到配置的后端大模型。

本服务自主实现类似 Anthropic Agent Skills 的能力架构：用户可以上传 Skill 包（包含 SKILL.md 和相关资源），服务负责 Skill 的存储、匹配和按需注入。当请求到达时，服务根据用户消息内容智能匹配相关 Skill，将 Skill 指令注入到系统提示词中，并将 Skill 中的脚本转换为 tools 提供给后端模型调用。

## 术语表

- **AI_Gateway**: 本服务的核心组件，负责接收外部请求并路由到相应的后端模型
- **Backend_Provider**: 后端大模型提供商，如 OpenAI、Anthropic、Azure OpenAI 等
- **Model_Router**: 模型路由器，根据请求中的模型 ID 决定转发到哪个后端
- **Skill**: 技能单元，一个包含 SKILL.md 和可选资源文件的目录结构，用于扩展模型能力
- **SKILL.md**: Skill 的核心文件，包含 YAML frontmatter（name、description）和 Markdown 格式的指令内容
- **Skill_Store**: 技能存储，负责 Skill 的持久化存储和版本管理
- **Skill_Matcher**: 技能匹配器，根据用户消息内容匹配相关的 Skill
- **Skill_Injector**: 技能注入器，将匹配的 Skill 内容注入到请求的系统提示词中
- **Skill_Tool_Converter**: 技能工具转换器，将 Skill 中的脚本转换为 tools 定义
- **Progressive_Disclosure**: 渐进式披露，Skill 加载的核心设计原则，按需逐层加载内容
- **Request_Transformer**: 请求转换器，将不同格式的请求转换为后端所需格式
- **Response_Transformer**: 响应转换器，将后端响应转换为客户端期望的格式
- **API_Key**: API 密钥，用于认证 API 请求的凭证，通过配置文件管理
- **Token_Quota**: Token 配额，每个 API Key 在指定周期内可使用的 token 数量限制
- **Quota_Period**: 配额周期，token 限制的刷新周期，支持日、周、月

## 需求

### 需求 1：OpenAI 兼容接口

**用户故事：** 作为开发者，我希望使用 OpenAI SDK 调用本服务，以便无缝迁移现有的 OpenAI 应用。

#### 验收标准

1. WHEN 客户端发送 `/v1/chat/completions` 请求 THEN AI_Gateway SHALL 接受并处理该请求
2. WHEN 客户端发送 `/v1/completions` 请求 THEN AI_Gateway SHALL 接受并处理该请求
3. WHEN 客户端发送 `/v1/models` 请求 THEN AI_Gateway SHALL 返回可用模型列表
4. WHEN 请求包含 `stream: true` 参数 THEN AI_Gateway SHALL 以 SSE 格式返回流式响应
5. WHEN 请求包含有效的 API Key THEN AI_Gateway SHALL 验证并授权该请求
6. IF 请求格式不符合 OpenAI API 规范 THEN AI_Gateway SHALL 返回符合 OpenAI 错误格式的错误响应

### 需求 2：Anthropic 兼容接口

**用户故事：** 作为开发者，我希望使用 Anthropic SDK 调用本服务，以便无缝迁移现有的 Anthropic 应用。

#### 验收标准

1. WHEN 客户端发送 `/v1/messages` 请求 THEN AI_Gateway SHALL 接受并处理该请求
2. WHEN 请求包含 `stream: true` 参数 THEN AI_Gateway SHALL 以 SSE 格式返回流式响应
3. WHEN 请求包含 `x-api-key` 头 THEN AI_Gateway SHALL 验证并授权该请求
4. WHEN 请求包含 `tools` 参数 THEN AI_Gateway SHALL 正确处理工具调用
5. IF 请求格式不符合 Anthropic API 规范 THEN AI_Gateway SHALL 返回符合 Anthropic 错误格式的错误响应

### 需求 3：后端服务配置

**用户故事：** 作为运维人员，我希望通过配置文件添加和管理后端大模型服务，以便灵活接入多个提供商。

#### 验收标准

1. THE AI_Gateway SHALL 支持通过配置文件添加后端服务
2. THE AI_Gateway SHALL 支持以下后端提供商：OpenAI、Anthropic、Azure OpenAI、Qwen（通义千问）、Minimax、Kimi（月之暗面）、火山云（字节跳动）、Deepseek
3. WHEN 配置后端服务 THEN AI_Gateway SHALL 支持设置 API 端点、API Key、超时时间等参数
4. WHEN 配置后端服务 THEN AI_Gateway SHALL 支持设置该后端提供的模型列表
5. WHEN 配置文件更新 THEN AI_Gateway SHALL 支持热加载新的后端配置
6. FOR ALL 后端配置，序列化后再反序列化 SHALL 产生等价的配置对象（往返一致性）

### 需求 4：模型路由

**用户故事：** 作为运维人员，我希望通过配置文件定义模型到后端的映射关系，以便灵活管理多个后端提供商。

#### 验收标准

1. WHEN 请求中的模型 ID 在配置中存在 THEN Model_Router SHALL 将请求转发到对应的后端
2. WHEN 请求中的模型 ID 在配置中不存在 THEN Model_Router SHALL 返回模型不存在的错误
3. WHEN 配置文件更新 THEN AI_Gateway SHALL 支持热加载新配置
4. WHEN 同一模型 ID 配置了多个后端 THEN Model_Router SHALL 支持负载均衡策略
5. WHEN 后端服务不可用 THEN Model_Router SHALL 支持故障转移到备用后端

### 需求 5：请求转换

**用户故事：** 作为系统，我需要将不同格式的请求转换为后端所需的格式，以便正确调用各种后端模型。

#### 验收标准

1. WHEN 收到 OpenAI 格式请求且目标后端为 Anthropic THEN Request_Transformer SHALL 将请求转换为 Anthropic 格式
2. WHEN 收到 Anthropic 格式请求且目标后端为 OpenAI THEN Request_Transformer SHALL 将请求转换为 OpenAI 格式
3. WHEN 请求包含系统消息 THEN Request_Transformer SHALL 根据目标后端正确处理系统消息
4. WHEN 请求包含多模态内容（图片等） THEN Request_Transformer SHALL 正确转换多模态格式
5. FOR ALL 有效的请求格式，转换后再转换回来 SHALL 保持语义等价（往返一致性）

### 需求 6：响应转换

**用户故事：** 作为系统，我需要将后端响应转换为客户端期望的格式，以便保持 API 兼容性。

#### 验收标准

1. WHEN 后端返回 Anthropic 格式响应且客户端期望 OpenAI 格式 THEN Response_Transformer SHALL 转换为 OpenAI 格式
2. WHEN 后端返回 OpenAI 格式响应且客户端期望 Anthropic 格式 THEN Response_Transformer SHALL 转换为 Anthropic 格式
3. WHEN 后端返回流式响应 THEN Response_Transformer SHALL 正确转换每个流式事件
4. WHEN 后端返回工具调用响应 THEN Response_Transformer SHALL 正确转换工具调用格式
5. FOR ALL 有效的响应格式，转换后再转换回来 SHALL 保持语义等价（往返一致性）

### 需求 7：Skill 存储与管理

**用户故事：** 作为开发者，我希望上传自定义 Skill 到服务，以便扩展 AI 模型的能力。

#### 验收标准

1. WHEN 用户上传 Skill 包（ZIP 格式，包含 SKILL.md） THEN Skill_Store SHALL 验证并存储该 Skill
2. WHEN Skill 包缺少 SKILL.md 文件 THEN Skill_Store SHALL 返回缺少必需文件的错误
3. WHEN SKILL.md 缺少 name 或 description 字段 THEN Skill_Store SHALL 返回 frontmatter 格式错误
4. WHEN 用户请求列出 Skill THEN Skill_Store SHALL 只返回该 API Key 拥有的 Skill 列表
5. WHEN 用户请求获取 Skill 详情 THEN Skill_Store SHALL 验证该 Skill 属于该 API Key 后返回内容
6. WHEN 用户请求删除 Skill THEN Skill_Store SHALL 验证该 Skill 属于该 API Key 后删除
7. WHEN 用户上传同名 Skill THEN Skill_Store SHALL 创建新版本而非覆盖
8. WHEN 用户尝试访问其他 API Key 的 Skill THEN Skill_Store SHALL 返回 403 权限错误
9. FOR ALL 有效的 Skill 包，上传后再下载 SHALL 得到等价的内容（往返一致性）

### 需求 8：Skill 执行记录与日志

**用户故事：** 作为开发者，我希望查看 Skill 的执行记录和日志，以便调试和监控 Skill 使用情况。

#### 验收标准

1. WHEN Skill 被加载使用 THEN AI_Gateway SHALL 记录执行记录（包含时间、请求 ID、Skill ID、API Key）
2. WHEN Skill 脚本被执行 THEN AI_Gateway SHALL 记录执行日志（包含输入参数、输出结果、执行时间）
3. WHEN 用户请求执行记录列表 THEN AI_Gateway SHALL 只返回该 API Key 相关的记录
4. WHEN 用户请求执行日志详情 THEN AI_Gateway SHALL 验证该记录属于该 API Key 后返回
5. WHEN 查询执行记录 THEN AI_Gateway SHALL 支持按时间范围、Skill ID 筛选
6. THE AI_Gateway SHALL 保留执行记录至少 30 天

### 需求 9：Skill 智能匹配

**用户故事：** 作为系统，我需要根据用户消息内容自动匹配相关 Skill，以便按需提供专业能力。

#### 验收标准

1. WHEN 请求到达时 THEN Skill_Matcher SHALL 根据用户消息内容与 Skill description 进行语义匹配
2. WHEN 匹配到相关 Skill THEN Skill_Matcher SHALL 返回按相关度排序的 Skill 列表
3. WHEN 请求显式指定 Skill ID 列表 THEN Skill_Matcher SHALL 优先使用指定的 Skill
4. WHEN 没有匹配到任何 Skill THEN Skill_Matcher SHALL 返回空列表，请求正常处理
5. WHEN 配置了 Skill 黑名单 THEN Skill_Matcher SHALL 排除黑名单中的 Skill
6. THE Skill_Matcher SHALL 支持配置最大匹配 Skill 数量限制

### 需求 10：Skill 渐进式加载与注入

**用户故事：** 作为系统，我需要按渐进式披露原则加载 Skill 内容，以便优化 token 使用效率。

#### 验收标准

1. WHEN 服务启动时 THEN Skill_Injector SHALL 预加载所有 Skill 的 name 和 description 元数据
2. WHEN Skill 被匹配选中 THEN Skill_Injector SHALL 加载该 Skill 的完整 SKILL.md 内容
3. WHEN SKILL.md 引用了其他资源文件 THEN Skill_Injector SHALL 按需加载这些资源
4. WHEN Skill 内容被加载 THEN Skill_Injector SHALL 将指令注入到系统提示词中
5. WHEN 多个 Skill 被加载 THEN Skill_Injector SHALL 按优先级顺序合并内容，避免冲突
6. WHILE Skill 被加载 THEN AI_Gateway SHALL 记录 Skill 使用情况和 token 消耗

### 需求 11：Skill 脚本转 Tools

**用户故事：** 作为系统，我需要将 Skill 中的脚本转换为 tools，以便模型可以执行这些脚本。

#### 验收标准

1. WHEN Skill 包含 Python 或 Bash 脚本 THEN Skill_Tool_Converter SHALL 解析脚本并生成 tool 定义
2. WHEN 脚本包含参数说明注释 THEN Skill_Tool_Converter SHALL 提取参数 schema
3. WHEN 生成 tool 定义时 THEN Skill_Tool_Converter SHALL 生成符合 OpenAI/Anthropic tools 格式的定义
4. WHEN 模型调用 tool THEN AI_Gateway SHALL 在安全沙箱中执行对应脚本
5. WHEN 脚本执行完成 THEN AI_Gateway SHALL 将执行结果返回给模型
6. IF 脚本执行超时或出错 THEN AI_Gateway SHALL 返回结构化的错误信息

### 需求 12：API Key 配置管理

**用户故事：** 作为运维人员，我希望通过配置文件管理 API Key 及其权限，以便控制用户访问和资源使用。

#### 验收标准

1. THE AI_Gateway SHALL 支持在配置文件中定义 API Key 列表
2. WHEN 配置 API Key THEN AI_Gateway SHALL 支持设置用户名称标识
3. WHEN 配置 API Key THEN AI_Gateway SHALL 支持设置可访问的后端模型列表
4. WHEN 配置 API Key THEN AI_Gateway SHALL 支持设置 token 使用限制
5. WHEN 配置 token 限制 THEN AI_Gateway SHALL 支持按日、周、月周期刷新限制
6. WHEN 配置文件更新 THEN AI_Gateway SHALL 支持热加载新的 API Key 配置
7. WHEN API Key 达到 token 限制 THEN AI_Gateway SHALL 拒绝该 Key 的请求并返回限额错误
8. WHEN 限制周期结束 THEN AI_Gateway SHALL 自动重置该 Key 的 token 使用量

### 需求 13：API 认证与授权

**用户故事：** 作为系统，我需要验证 API 请求的身份和权限，以便保护服务安全。

#### 验收标准

1. WHEN 请求包含有效的 API Key THEN AI_Gateway SHALL 允许访问
2. WHEN 请求不包含 API Key 或 API Key 无效 THEN AI_Gateway SHALL 返回 401 错误
3. WHEN API Key 关联了特定模型权限 THEN AI_Gateway SHALL 只允许访问授权的模型
4. WHEN API Key 关联了速率限制 THEN AI_Gateway SHALL 执行速率限制策略
5. IF API Key 被禁用或过期 THEN AI_Gateway SHALL 拒绝该 Key 的所有请求
6. WHEN API Key 权限为 Restricted THEN AI_Gateway SHALL 按端点级别检查权限

### 需求 14：可观测性

**用户故事：** 作为运维人员，我希望监控服务运行状态，以便及时发现和解决问题。

#### 验收标准

1. WHEN 请求被处理 THEN AI_Gateway SHALL 记录请求日志（包含请求 ID、模型、延迟等）
2. WHEN 发生错误 THEN AI_Gateway SHALL 记录详细的错误信息
3. THE AI_Gateway SHALL 暴露 Prometheus 格式的指标端点
4. THE AI_Gateway SHALL 支持分布式追踪（OpenTelemetry）
5. WHEN 服务启动 THEN AI_Gateway SHALL 提供健康检查端点

### 需求 15：配置管理

**用户故事：** 作为运维人员，我希望通过配置文件管理服务行为，以便灵活部署和调整。

#### 验收标准

1. THE AI_Gateway SHALL 支持 YAML 格式的配置文件
2. THE AI_Gateway SHALL 支持环境变量覆盖配置
3. WHEN 配置文件包含敏感信息 THEN AI_Gateway SHALL 支持从密钥管理服务读取
4. WHEN 配置验证失败 THEN AI_Gateway SHALL 在启动时报告详细错误
5. FOR ALL 配置项，序列化后再反序列化 SHALL 产生等价的配置对象（往返一致性）
