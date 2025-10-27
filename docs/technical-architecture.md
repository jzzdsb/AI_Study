# 技术架构说明

## 总体架构
- 客户端：React + MUI 单页应用，搭配 React Query 管理数据请求、Zustand 管理本地流程状态。
- 服务端：Spring Boot 微服务集群（Spring Cloud Alibaba 全家桶），提供 REST/gRPC API 并通过 Spring Cloud Gateway 聚合，对接消息队列与任务调度。
- 数据层：PostgreSQL 持久化业务数据，向量数据库（如 Milvus / pgvector）存储用户私有知识片段，对象存储保留原始文件。
- AI 能力：首阶段统一接入 DeepSeek 模型，结合自建嵌入模型完成提示词工程、上下文拼装与记忆服务；后续待业务流程成熟后再逐步扩展至其他大模型。

## 客户端架构
- 路由结构：`/onboarding`（十步法）、`/library`（资料库）、`/study`（PQ4R）、`/assessment`（测评）、`/dashboard`（仪表盘）。
- UI 组件：MUI + 自定义复合组件（步骤导航、资料卡、阶段时间线、问答面板）。
- 状态管理：
  - React Query：处理服务端数据获取、缓存与重试。
  - Zustand：管理 PQ4R 阶段状态、临时答案与上传进度。
- 通信：与服务端通过 HTTPS API 交互；测评与对话模块视需求采用 SSE/WebSocket。

## 后端架构
- **网关层**：Spring Cloud Gateway 统一路由鉴权、限流熔断；Nacos 做服务发现与配置管理。
- **业务服务**（Spring Boot + Spring Cloud）：
  - Auth Service：最简用户名/密码认证、Token 管理、权限扩展预留。
  - Plan Service：十步法与学习计划管理。
  - Content Service：资料推荐、用户上传、解析任务状态。
  - Study Service：PQ4R 阶段记录、笔记、AI 提示。
  - Assessment Service：测评生成、评分、学习建议。
  - Knowledge Service：知识图谱节点/边维护、掌握度计算。
- **支撑组件**：
  - Spring Cloud Stream + RocketMQ 处理文档解析与 AI 调用异步任务。
  - Spring Cloud Task/SchedulerX 运行定时任务（复习提醒、数据同步）。
  - Spring Cloud Sentinel 负责流控、熔断与监控告警。

## 数据与存储
- PostgreSQL：用户、计划、阶段、测评等核心关系型数据。
- 向量数据库（Milvus/pgvector）：存储资料分块与用户知识嵌入，分命名空间隔离用户数据。
- 对象存储（OSS/S3 兼容）：保存原始文档、附件、音视频等。
- Redis：缓存热数据（提示词模板、阶段状态、登录会话），并用于分布式锁。

## AI 工作流
1. **目标澄清**：收集十步法答案 → Prompt 构造 → 调用 DeepSeek 生成学习目标摘要与推荐问题 → 写回 Plan Service。
2. **资料推荐**：
   - Knowledge Service 检索知识图谱和公共库候选资料。
   - Content Service 调用 DeepSeek 重新排序并返回推荐列表及理由。
   - 记录用户选择/拒绝作为反馈信号。
3. **资料入库**：
   - 上传触发 RocketMQ 消息，Document Pipeline 微服务解析、分块、生成嵌入。
   - 将向量写入用户命名空间，更新知识图谱节点。
4. **PQ4R 辅助**：
   - Study Service 根据阶段与知识节点生成提示词、提问与反思建议，交给 DeepSeek 输出引导内容。
   - 汇总用户笔记，形成阶段总结。
5. **AI 测评**：
   - Assessment Service 汇总 PQ4R 结果与资料上下文生成测评问题。
   - 调用 DeepSeek 评估用户回答并给出评分、解析与下一步学习建议。
   - 更新掌握度、错题本与复习计划，并记录可供模型调优的上下文。

## 安全与合规（最小方案）
- 数据隔离：向量库按用户命名空间隔离，避免交叉泄露。
- 基础审计：记录关键操作日志（上传、测评、计划更新）。
- PII 管理：最小化采集，仅存储认证所需邮箱；其余敏感字段加密存放。
- 服务安全：网关层校验 Token，内部服务使用 Spring Security + Nacos 配置敏感参数。

## 开发与测试流程
- 前端：React Testing Library + Playwright（关键流程）。
- 后端：JUnit5 + Spring Boot Test、MockMVC、Testcontainers（PostgreSQL、Milvus）。
- 集成测试：使用 WireMock 模拟 DeepSeek，RocketMQ 测试集群验证异步流程。
- CI/CD：GitHub Actions / Jenkins 构建，E2E 环节在预发环境验证。
- 发布节奏：MVP 阶段采用手动部署 + 演示环境；核心功能稳定后再引入自动化部署。
