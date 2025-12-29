# 实现计划：AI Gateway

## 概述

使用 Rust 实现 AI Gateway 服务，采用 Axum 作为 Web 框架，tokio 作为异步运行时。实现一个统一的 AI 模型网关，支持 OpenAI 和 Anthropic 兼容接口，并提供 Skill 系统扩展能力。

## 任务

- [ ] 1. 项目初始化与基础架构
  - [ ] 1.1 创建 Rust 项目结构
    - 使用 Cargo 创建工作空间
    - 配置依赖：axum, tokio, serde, serde_yaml, tracing, tracing-subscriber
    - 创建模块目录结构：src/api, src/auth, src/skill, src/transform, src/router, src/backend, src/config
    - _Requirements: 14.1, 15.1_

  - [ ] 1.2 实现配置管理模块
    - 定义配置数据结构（ServerConfig, BackendConfig, APIKeyConfig, SkillConfig, ObservabilityConfig）
    - 实现 YAML 配置文件解析（使用 serde_yaml）
    - 实现环境变量覆盖（支持 ${VAR_NAME} 语法）
    - 实现配置验证（必填字段、格式校验）
    - _Requirements: 3.1, 3.3, 3.4, 15.1, 15.2, 15.4_

  - [ ]* 1.3 编写配置往返一致性属性测试
    - **Property 4: 配置往返一致性**
    - 使用 proptest 生成随机配置对象
    - 验证序列化后再反序列化产生等价对象
    - **Validates: Requirements 3.6, 15.5**

- [ ] 2. 认证与配额管理
  - [ ] 2.1 实现 API Key 认证器
    - 从配置加载 API Key 列表到内存
    - 实现 authenticate(key: &str) -> Option<APIKeyConfig>
    - 实现 can_access_model(key: &str, model: &str) -> bool
    - 支持 OpenAI 风格（Authorization: Bearer xxx）
    - 支持 Anthropic 风格（x-api-key: xxx）
    - _Requirements: 1.5, 2.3, 13.1, 13.2, 13.3, 13.5_

  - [ ] 2.2 实现配额管理器
    - 实现 token 使用量跟踪（使用 HashMap 存储）
    - 实现 check_quota(api_key: &str, estimated_tokens: u64) -> bool
    - 实现 record_usage(api_key: &str, tokens: u64)
    - 实现周期重置逻辑（日/周/月）
    - _Requirements: 12.4, 12.5, 12.7, 12.8_

  - [ ]* 2.3 编写认证与配额属性测试
    - **Property 8: API Key 认证正确性**
    - **Property 9: 模型访问权限正确性**
    - **Property 10: Token 配额执行正确性**
    - 使用 proptest 生成随机 API Key 和请求组合
    - **Validates: Requirements 13.1, 13.2, 13.3, 13.5, 12.7, 12.8**

- [ ] 3. Checkpoint - 确保认证模块测试通过
  - 运行 cargo test 确保所有测试通过
  - 如有问题请询问用户

- [ ] 4. 请求/响应转换层
  - [ ] 4.1 定义统一请求/响应数据结构
    - 定义 UnifiedRequest（model, messages, system_prompt, tools, stream, max_tokens, temperature）
    - 定义 UnifiedResponse（id, model, content, tool_calls, usage, stop_reason）
    - 定义 UnifiedMessage（role, content, tool_calls, tool_call_id）
    - 定义 ToolDefinition、ToolCall 等辅助结构
    - _Requirements: 5.1, 5.2, 6.1, 6.2_

  - [ ] 4.2 实现 OpenAI 格式转换器
    - 实现 from_openai(request: OpenAIRequest) -> UnifiedRequest
    - 实现 to_openai(request: &UnifiedRequest) -> OpenAIRequest
    - 实现 from_openai_response(response: OpenAIResponse) -> UnifiedResponse
    - 实现 to_openai_response(response: &UnifiedResponse) -> OpenAIResponse
    - 处理系统消息（OpenAI 使用 role: system）
    - 处理多模态内容（图片 URL 和 base64）
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [ ] 4.3 实现 Anthropic 格式转换器
    - 实现 from_anthropic(request: AnthropicRequest) -> UnifiedRequest
    - 实现 to_anthropic(request: &UnifiedRequest) -> AnthropicRequest
    - 实现 from_anthropic_response(response: AnthropicResponse) -> UnifiedResponse
    - 实现 to_anthropic_response(response: &UnifiedResponse) -> AnthropicResponse
    - 处理系统消息（Anthropic 使用独立 system 字段）
    - 处理多模态内容（Anthropic 的 content blocks）
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [ ]* 4.4 编写请求转换往返一致性属性测试
    - **Property 1: 请求格式转换往返一致性**
    - 使用 proptest 生成随机有效请求
    - 验证 OpenAI -> Unified -> OpenAI 语义等价
    - 验证 Anthropic -> Unified -> Anthropic 语义等价
    - **Validates: Requirements 5.5**

  - [ ]* 4.5 编写响应转换往返一致性属性测试
    - **Property 2: 响应格式转换往返一致性**
    - 使用 proptest 生成随机有效响应
    - 验证响应格式转换的往返一致性
    - **Validates: Requirements 6.5**

- [ ] 5. 模型路由层
  - [ ] 5.1 实现模型路由器
    - 从配置加载后端服务列表
    - 实现 get_backend(model_id: &str) -> Option<BackendConfig>
    - 实现 get_available_models() -> Vec<String>
    - 构建模型 ID 到后端的映射表
    - _Requirements: 3.2, 4.1, 4.2_

  - [ ] 5.2 实现负载均衡器
    - 实现轮询负载均衡（Round Robin）
    - 实现 select(backends: &[BackendConfig]) -> &BackendConfig
    - 实现 mark_unhealthy(backend: &BackendConfig)
    - 实现 mark_healthy(backend: &BackendConfig)
    - 实现故障转移逻辑
    - _Requirements: 4.4, 4.5_

  - [ ]* 5.3 编写模型路由属性测试
    - **Property 7: 模型路由正确性**
    - 验证存在的模型正确路由到对应后端
    - 验证不存在的模型返回错误
    - **Validates: Requirements 4.1, 4.2**

- [ ] 6. Checkpoint - 确保转换和路由模块测试通过
  - 运行 cargo test 确保所有测试通过
  - 如有问题请询问用户

- [ ] 7. 后端客户端实现
  - [ ] 7.1 定义后端客户端 trait
    - 定义 BackendClient trait（send_request, send_stream_request）
    - 定义通用的 HTTP 客户端配置
    - _Requirements: 3.2, 3.3_

  - [ ] 7.2 实现 OpenAI 后端客户端
    - 实现 OpenAIClient struct
    - 实现请求发送（POST /v1/chat/completions）
    - 实现流式响应处理（SSE 解析）
    - 实现错误处理和重试逻辑
    - _Requirements: 3.2, 3.3_

  - [ ] 7.3 实现 Anthropic 后端客户端
    - 实现 AnthropicClient struct
    - 实现请求发送（POST /v1/messages）
    - 实现流式响应处理（SSE 解析）
    - 实现错误处理和重试逻辑
    - _Requirements: 3.2, 3.3_

  - [ ] 7.4 实现其他后端客户端
    - Azure OpenAI（复用 OpenAI 客户端，调整端点格式）
    - Qwen、Minimax、Kimi、火山云、Deepseek（大部分兼容 OpenAI API）
    - 实现后端工厂方法 create_client(provider: &str) -> Box<dyn BackendClient>
    - _Requirements: 3.2_

- [ ] 8. API 层实现
  - [ ] 8.1 实现 OpenAI 兼容 API
    - 实现 POST /v1/chat/completions 端点
    - 实现 POST /v1/completions 端点
    - 实现 GET /v1/models 端点
    - 实现流式响应（SSE 格式，data: {...}\n\n）
    - 集成认证中间件
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_

  - [ ] 8.2 实现 Anthropic 兼容 API
    - 实现 POST /v1/messages 端点
    - 实现流式响应（SSE 格式）
    - 处理工具调用（tools 参数）
    - 集成认证中间件（x-api-key 头）
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_

  - [ ]* 8.3 编写流式响应和错误格式属性测试
    - **Property 17: 流式响应格式正确性**
    - **Property 18: 错误响应格式正确性**
    - 验证 SSE 格式符合规范
    - 验证错误响应符合 OpenAI/Anthropic 格式
    - **Validates: Requirements 1.4, 1.6, 2.2, 2.5**

- [ ] 9. Checkpoint - 确保 API 层测试通过
  - 运行 cargo test 确保所有测试通过
  - 如有问题请询问用户

- [ ] 10. Skill 存储与管理
  - [ ] 10.1 实现 Skill 存储
    - 实现文件系统存储（按 API Key 分目录）
    - 实现 SKILL.md 解析（YAML frontmatter 提取 name, description）
    - 实现 save(owner_id, display_title, files) -> SkillMetadata
    - 实现 list(owner_id, cursor, limit) -> ListResult
    - 实现 get(owner_id, skill_id) -> Option<SkillDetail>
    - 实现 delete(owner_id, skill_id) -> bool
    - 实现版本管理（同名 Skill 创建新版本）
    - _Requirements: 7.1, 7.2, 7.3, 7.7_

  - [ ] 10.2 实现 Skill API（兼容 Anthropic）
    - 实现 POST /v1/skills（创建，multipart/form-data）
    - 实现 GET /v1/skills（列表，支持分页）
    - 实现 GET /v1/skills/{skill_id}（详情）
    - 实现 DELETE /v1/skills/{skill_id}（删除）
    - 实现权限隔离（每个 API Key 只能访问自己的 Skill）
    - 支持 anthropic-version 和 anthropic-beta 头
    - _Requirements: 7.4, 7.5, 7.6, 7.8_

  - [ ]* 10.3 编写 Skill 存储属性测试
    - **Property 3: Skill 包往返一致性**
    - **Property 5: API Key 权限隔离**
    - **Property 11: SKILL.md 验证正确性**
    - **Property 12: Skill 版本管理正确性**
    - 验证上传后下载得到等价内容
    - 验证不同 API Key 之间的隔离
    - **Validates: Requirements 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 7.8, 7.9**

- [ ] 11. Skill 匹配与注入
  - [ ] 11.1 实现 Skill 匹配器
    - 实现基于关键词的语义匹配（description 与用户消息）
    - 实现 match(user_message, available_skills, explicit_ids) -> Vec<SkillMetadata>
    - 实现相关度排序
    - 实现显式指定 Skill（优先使用）
    - 实现黑名单过滤
    - 实现最大匹配数量限制
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5, 9.6_

  - [ ] 11.2 实现 Skill 注入器
    - 实现元数据预加载（启动时加载所有 Skill 的 name 和 description）
    - 实现 inject(request, skills) -> UnifiedRequest
    - 实现系统提示词注入（合并 Skill 指令）
    - 实现资源文件按需加载
    - 实现多 Skill 优先级合并
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5_

  - [ ]* 11.3 编写 Skill 匹配属性测试
    - **Property 13: Skill 匹配数量限制**
    - **Property 14: Skill 黑名单排除**
    - 验证返回数量不超过配置限制
    - 验证黑名单 Skill 被排除
    - **Validates: Requirements 9.5, 9.6**

- [ ] 12. Skill 脚本执行
  - [ ] 12.1 实现脚本解析器
    - 解析 Python 脚本（提取函数签名和文档字符串）
    - 解析 Bash 脚本（提取参数说明注释）
    - 提取参数 schema（name, type, description, required）
    - 生成 ToolDefinition
    - _Requirements: 11.1, 11.2, 11.3_

  - [ ] 12.2 实现脚本执行器
    - 实现沙箱执行环境（使用子进程隔离）
    - 实现 execute(script, parameters, timeout) -> ExecutionResult
    - 实现超时控制（使用 tokio::time::timeout）
    - 实现结果返回（stdout 捕获）
    - 实现错误处理（返回结构化错误信息）
    - _Requirements: 11.4, 11.5, 11.6_

  - [ ]* 12.3 编写脚本执行属性测试
    - **Property 15: 脚本执行错误处理**
    - 验证超时和错误返回结构化信息
    - **Validates: Requirements 11.6**

- [ ] 13. Skill 执行记录
  - [ ] 13.1 实现执行记录存储
    - 定义 ExecutionRecord 和 ExecutionLog 结构
    - 实现记录存储（文件系统或 SQLite）
    - 记录 Skill 加载（时间、请求 ID、Skill ID、API Key）
    - 记录脚本执行（输入参数、输出结果、执行时间）
    - 实现权限隔离（按 API Key 过滤）
    - 实现筛选查询（时间范围、Skill ID）
    - 实现 30 天保留策略
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6_

  - [ ] 13.2 实现执行记录 API
    - 实现 GET /v1/skills/{skill_id}/executions（列表）
    - 实现 GET /v1/skills/{skill_id}/executions/{execution_id}（详情）
    - 支持时间范围筛选参数
    - _Requirements: 8.3, 8.4, 8.5_

  - [ ]* 13.3 编写执行记录权限隔离属性测试
    - **Property 6: 执行记录权限隔离**
    - 验证不同 API Key 之间的记录隔离
    - **Validates: Requirements 8.3, 8.4**

- [ ] 14. Checkpoint - 确保 Skill 系统测试通过
  - 运行 cargo test 确保所有测试通过
  - 如有问题请询问用户

- [ ] 15. 可观测性
  - [ ] 15.1 实现日志记录
    - 使用 tracing 实现结构化日志
    - 配置 tracing-subscriber（JSON 格式输出）
    - 记录请求日志（请求 ID、模型、延迟、状态码）
    - 记录错误日志（错误类型、详细信息）
    - _Requirements: 14.1, 14.2_

  - [ ] 15.2 实现指标暴露
    - 实现 GET /metrics 端点（Prometheus 格式）
    - 记录请求计数（按模型、状态码分组）
    - 记录请求延迟直方图
    - 记录错误率
    - 记录 token 使用量
    - _Requirements: 14.3_

  - [ ] 15.3 实现健康检查
    - 实现 GET /health 端点
    - 检查后端服务连通性
    - 返回服务状态（healthy/unhealthy）
    - _Requirements: 14.5_

- [ ] 16. 配置热加载
  - [ ] 16.1 实现配置文件监听
    - 使用 notify 库监听配置文件变化
    - 实现热加载后端配置（不重启服务）
    - 实现热加载 API Key 配置
    - 实现热加载 Skill 配置
    - _Requirements: 3.5, 4.3, 12.6_

  - [ ]* 16.2 编写环境变量覆盖属性测试
    - **Property 16: 环境变量配置覆盖**
    - 验证环境变量值覆盖配置文件值
    - **Validates: Requirements 15.2**

- [ ] 17. 最终 Checkpoint
  - 运行 cargo test 确保所有测试通过
  - 运行 cargo clippy 检查代码质量
  - 验证所有功能正常工作
  - 如有问题请询问用户

## 注意事项

- 任务标记 `*` 的为可选测试任务，可跳过以加快 MVP 开发
- 每个属性测试引用设计文档中的属性编号
- Checkpoint 任务用于确保增量验证
- 属性测试使用 proptest 库（Rust 的属性测试框架）
- 代码文件单个不能超过 300 行，需要合理拆分模块
- 所有注释和文档使用中文
