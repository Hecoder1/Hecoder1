![你好，我是 Hecoder1，专注 Java 后端与大模型应用开发。](./assets/backend.svg)

[English](./README.md) · [公开仓库](https://github.com/Hecoder1?tab=repositories) · [开源 PR](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AHecoder1+-user%3AHecoder1&type=pullrequests)

我主要做 **Java 后端和大模型应用开发**，尤其关注 **流式响应中断、工具调用权限和模型输出校验**。我愿意认领相关的 Spring Boot 任务，帮忙复现问题、修复接口或补充回归测试。欢迎在 Issue 里提及 `@Hecoder1`。

## 开源贡献与作品

**[spring-check #192](https://github.com/Siddardha-CH/spring-check/pull/192) · Spring Boot 配置检查**

我提交了一条 Java 检查规则，能定位到 `.properties` 文件里开启 Bean 覆盖的具体行。为了避免误报，我为注释、跨行属性值和测试资源补了用例，并在 JDK 17 和 21 上跑过测试。

[原始 Issue](https://github.com/Siddardha-CH/spring-check/issues/114) · [实现和测试](https://github.com/Siddardha-CH/spring-check/pull/192/files)

**[TracePin](https://github.com/Hecoder1/TracePin) · 日志定位与 DeepSeek 辅助诊断**

TracePin 先在浏览器里分析日志，用户确认后才把脱敏片段发给 DeepSeek。如果模型引用了片段里不存在的行号，服务端就会拒绝这次回答，页面仍保留本地报告。

[Redis 示例](https://tracepin.pages.dev/) · [日志脱敏](https://github.com/Hecoder1/TracePin/blob/4f5c7338ddbcab70ee7fd73f2dec66c00b7b26ff/server/redact.mjs) · [模型输出校验](https://github.com/Hecoder1/TracePin/blob/4f5c7338ddbcab70ee7fd73f2dec66c00b7b26ff/server/ai.mjs#L66-L76) · [回归测试](https://github.com/Hecoder1/TracePin/blob/4f5c7338ddbcab70ee7fd73f2dec66c00b7b26ff/tests/ai.test.mjs#L220-L239)

**[Dev Toolbox](https://github.com/Hecoder1/Dev-Toolbox) · 离线接口调试工具箱**

我写了一个 [JSON 对比算法](https://github.com/Hecoder1/Dev-Toolbox/blob/5b8e5e1355b99caf39cb59afaaf582c686a238ab/src/features/json-diff/utils.ts#L62-L138)，可以在浏览器里对比两次接口响应。打开[示例数据](https://hecoder1.github.io/Dev-Toolbox/#/json-diff)，按 `$.limits` 过滤，就能看到两个类型发生变化的字段。 [单元测试](https://github.com/Hecoder1/Dev-Toolbox/blob/5b8e5e1355b99caf39cb59afaaf582c686a238ab/src/features/json-diff/utils.test.ts)

## Java 后端与大模型应用项目

这两个项目都使用了 AI 辅助编程，源码目前保存在私有仓库，尚未完成部署。

### ChargeCloud Ops · 多租户充电桩运营与智能巡检平台

- **工具调用权限**　FastAPI 智能体沿用当前用户的权限调用 Spring Cloud 服务。它可以拟定批量处置方案，只有租户管理员确认后，系统才会向充电桩下发指令。
- **租户隔离**　我用 MyBatis-Plus 将查询范围限制在当前租户，并分别测试了通过网关和直连下游服务时的跨租户访问。

### 智面领航 · AI 流式模拟面试与刷题平台

- **流式中断**　用户点停止时，前端会通知 Spring Boot 后端关闭上游模型流。实时 SSE 响应和后台评分各用独立的线程池，避免评分任务挤占对话资源。
- **MySQL 深分页**　在 100,006 行题库的测试中，改用延迟关联后，第 9,500 页的平均查询耗时从 **294 ms 降到 14.41 ms**，同时保留了直接跳页的能力。

## 常用技术

| 方向 | 技术与工具 |
| :--- | :--- |
| 后端开发 | Java 17/21 · Spring Boot · Spring Cloud Alibaba · MyBatis-Plus · MySQL · Redis |
| 大模型应用 | Python · FastAPI · DeepSeek API · SSE 流式响应 · 工具调用 · 结构化输出 |
| 测试与交付 | JUnit · pytest · Playwright · Docker · GitHub Actions |
