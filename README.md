![Hi, I'm Hecoder1. Java backend and LLM applications.](./assets/backend.svg)

[简体中文](./README.zh-CN.md) · [Repositories](https://github.com/Hecoder1?tab=repositories) · [Upstream PRs](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AHecoder1+-user%3AHecoder1&type=pullrequests)

I build **Java backends for LLM applications**. I’m happy to take on Spring Boot issues involving **stream cancellation, tool permissions, or model output validation**. Tag `@Hecoder1` if you need help reproducing a bug or adding a regression test.

## Open source

**[spring-check #192](https://github.com/Siddardha-CH/spring-check/pull/192) · Spring Boot config checks**

I submitted a Java rule that flags the line where a `.properties` file enables bean overriding. I added tests for comments, multiline values, and test resources, then ran the suite on JDK 17 and 21.

[Issue #114](https://github.com/Siddardha-CH/spring-check/issues/114) · [Code and tests](https://github.com/Siddardha-CH/spring-check/pull/192/files)

**[TracePin](https://github.com/Hecoder1/TracePin) · Log analysis with DeepSeek**

TracePin analyzes logs locally. With your approval, it sends a redacted excerpt to DeepSeek. If the model cites a line outside that excerpt, the server rejects the answer and you keep the local report.

[Redis demo](https://tracepin.pages.dev/) · [Redaction](https://github.com/Hecoder1/TracePin/blob/4f5c7338ddbcab70ee7fd73f2dec66c00b7b26ff/server/redact.mjs) · [Validation code](https://github.com/Hecoder1/TracePin/blob/4f5c7338ddbcab70ee7fd73f2dec66c00b7b26ff/server/ai.mjs#L66-L76) · [Tests](https://github.com/Hecoder1/TracePin/blob/4f5c7338ddbcab70ee7fd73f2dec66c00b7b26ff/tests/ai.test.mjs#L220-L239)

**[Dev Toolbox](https://github.com/Hecoder1/Dev-Toolbox) · Offline API tools**

I wrote a [JSON diff algorithm](https://github.com/Hecoder1/Dev-Toolbox/blob/5b8e5e1355b99caf39cb59afaaf582c686a238ab/src/features/json-diff/utils.ts#L62-L138) to compare API responses locally. Filter the [sample diff](https://hecoder1.github.io/Dev-Toolbox/#/json-diff) by `$.limits` to see two fields that changed type. [Unit tests](https://github.com/Hecoder1/Dev-Toolbox/blob/5b8e5e1355b99caf39cb59afaaf582c686a238ab/src/features/json-diff/utils.test.ts)

## Java & LLM projects

I built both projects with AI coding assistance. The repositories are private and deployment is still in progress.

### ChargeCloud Ops · EV charging operations

- **Tool permissions** — The FastAPI agent calls Spring Cloud services with the current user’s permissions. A tenant administrator must confirm a batch action before the system sends commands to charging stations.
- **Tenant isolation** — I used MyBatis-Plus to scope queries to the current tenant and tested cross-tenant access through the gateway and downstream services.

### Interview Pilot · AI mock interviews

- **Stream cancellation** — When a user clicks Stop, the browser signals the Spring Boot backend to close the upstream model stream. Separate thread pools handle live SSE responses and background scoring.
- **MySQL pagination** — In my 100,006-row test, a deferred join cut the average query time for page 9,500 from **294 ms to 14.41 ms** while keeping direct page jumps.

## Tools I use

| Area | Technologies |
| :--- | :--- |
| Backend | Java 17/21 · Spring Boot · Spring Cloud Alibaba · MyBatis-Plus · MySQL · Redis |
| LLM applications | Python · FastAPI · DeepSeek API · SSE · Tool calling · Structured outputs |
| Testing & delivery | JUnit · pytest · Playwright · Docker · GitHub Actions |
