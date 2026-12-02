<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg?v=436b542">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg?v=436b542">
  <img alt="Vinicius Noma — Software Engineer · Backend · Payments · Distributed Systems" src="assets/banner-dark.svg?v=436b542" width="100%">
</picture>

<p align="right"><sub><b>English</b> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português</a></sub></p>

Full Stack Software Engineer with a **backend** focus and **6+ years** of experience. I build **payment systems**: microservices in **Node.js / NestJS / TypeScript** with event-driven messaging, PostgreSQL and Redis, caring about idempotency, provider integrations and card data security. Lately I have been building in **Go**.

Portuguese (native) · Japanese (fluent, JLPT N1) · English (C1) · Remote from Brazil (GMT-3)

[LinkedIn](https://www.linkedin.com/in/vinicius-yukio-noma/) &nbsp;·&nbsp; [Concepts index](concepts.md)

### Featured project

| Project | What to explore |
| --- | --- |
| [**go-s3-upload-api**](https://github.com/ViniciusNoma/go-s3-upload-api#readme) · Go | File upload API on S3-compatible storage, built with Clean Architecture and TDD. Start with the [storage contract suite](https://github.com/ViniciusNoma/go-s3-upload-api/tree/main/internal/storagetest), which runs against both the in-memory fake and a real S3, then the [multipart upload use case](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/multipart.go) and the [OpenAPI contract tests](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/contract_test.go). |

### From my work

The code is private; the outcomes are not.

- **Payments · Z.ro Global Payments:** pay-in, payout, fees and settlement microservices for a multi-country PayFac (6 LatAm countries, 20+ local payment methods); idempotency with distributed locks and replay protection; an embeddable white-label checkout used by ~20 clients, integrated in 4 days on average.
- **EdTech · StartSe:** rewrote certificate issuing from over 20 s to **400 ms** with incidents down **90%**; shipped an LLM support chatbot with RAG and guardrails that cut support tickets by **73%**.

### Explore by concept

Each concept links to the exact code, not just to a repository. Full list in the [concepts index](concepts.md).

[Concurrency](https://github.com/search?q=user%3AViniciusNoma+topic%3Aconcurrency&type=repositories) · [Idempotency](https://github.com/search?q=user%3AViniciusNoma+topic%3Aidempotency&type=repositories) · [Contract testing](https://github.com/search?q=user%3AViniciusNoma+topic%3Acontract-testing&type=repositories) · [Clean Architecture](https://github.com/search?q=user%3AViniciusNoma+topic%3Aclean-architecture&type=repositories) · [TDD](https://github.com/search?q=user%3AViniciusNoma+topic%3Atdd&type=repositories) · [OpenAPI](https://github.com/search?q=user%3AViniciusNoma+topic%3Aopenapi&type=repositories)

### Studying now

System design, topic by topic: message queues, caching, databases (replication, sharding, indexes), load balancing, API gateways and CDNs, practiced in Go.

### Stack

<table>
  <tr><td><b>Languages</b></td><td>TypeScript &nbsp;/&nbsp; JavaScript &nbsp;/&nbsp; Go</td></tr>
  <tr><td><b>Back-end</b></td><td>Node.js &nbsp;/&nbsp; NestJS &nbsp;/&nbsp; REST APIs &nbsp;/&nbsp; Microservices &nbsp;/&nbsp; Event-driven architecture &nbsp;/&nbsp; Clean Architecture &amp; DDD</td></tr>
  <tr><td><b>Messaging</b></td><td>NATS &nbsp;/&nbsp; AWS SQS &nbsp;/&nbsp; Kafka</td></tr>
  <tr><td><b>Data</b></td><td>PostgreSQL &nbsp;/&nbsp; Redis &nbsp;/&nbsp; MySQL &nbsp;/&nbsp; MongoDB</td></tr>
  <tr><td><b>Cloud</b></td><td>AWS (Lambda, API Gateway, S3, SQS, CloudWatch) &nbsp;/&nbsp; Docker</td></tr>
  <tr><td><b>Front-end</b></td><td>React &nbsp;/&nbsp; Next.js &nbsp;/&nbsp; Vue &nbsp;/&nbsp; Nuxt</td></tr>
  <tr><td><b>Quality</b></td><td>Vitest &nbsp;/&nbsp; Jest &nbsp;/&nbsp; Playwright &nbsp;/&nbsp; Testcontainers &nbsp;/&nbsp; GitHub Actions</td></tr>
  <tr><td><b>Observability</b></td><td>New Relic &nbsp;/&nbsp; Grafana &nbsp;/&nbsp; OpenTelemetry</td></tr>
  <tr><td><b>AI</b></td><td>LLMs &nbsp;/&nbsp; RAG &nbsp;/&nbsp; Guardrails &nbsp;/&nbsp; LangChain</td></tr>
</table>
