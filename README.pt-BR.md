<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg?v=436b542">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg?v=436b542">
  <img alt="Vinicius Noma — Software Engineer · Backend · Payments · Distributed Systems" src="assets/banner-dark.svg?v=436b542" width="100%">
</picture>

<p align="right"><sub><a href="https://github.com/ViniciusNoma">English</a> &nbsp;·&nbsp; <b>Português</b></sub></p>

Full Stack Software Engineer com foco em **backend** e **mais de 6 anos** de experiência. Construo **sistemas de pagamento**: microsserviços em **Node.js / NestJS / TypeScript** com mensageria orientada a eventos, PostgreSQL e Redis, com atenção a idempotência, integração com provedores e segurança de dados de cartão. Ultimamente tenho construído em **Go**.

Português (nativo) · Japonês (fluente, JLPT N1) · Inglês (C1) · Remoto a partir do Brasil (GMT-3)

[LinkedIn](https://www.linkedin.com/in/vinicius-yukio-noma/) &nbsp;·&nbsp; [Índice de conceitos](concepts.pt-BR.md)

### Projeto em destaque

| Projeto | O que explorar |
| --- | --- |
| [**go-s3-upload-api**](https://github.com/ViniciusNoma/go-s3-upload-api#readme) · Go | API de upload de arquivos em storage compatível com S3, construída com Clean Architecture e TDD. Comece pela [suíte de contrato do storage](https://github.com/ViniciusNoma/go-s3-upload-api/tree/main/internal/storagetest), que roda contra o fake em memória e contra um S3 real; depois veja o [caso de uso de upload multipart](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/multipart.go) e os [testes de contrato do OpenAPI](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/contract_test.go). |

### Do meu trabalho

O código é privado; os resultados, não.

- **Pagamentos · Z.ro Global Payments:** microsserviços de pay-in, payout, tarifas e liquidação de uma PayFac multi-país (6 países da LatAm, mais de 20 métodos de pagamento locais); idempotência com locks distribuídos e proteção contra replay; checkout embedável white label usado por ~20 clientes, com integração média de 4 dias.
- **EdTech · StartSe:** reescrevi a emissão de certificados de mais de 20 s para **400 ms**, com incidentes **90%** menores; coloquei em produção um chatbot de atendimento com LLM, RAG e guardrails que reduziu os tickets de suporte em **73%**.

### Explore por conceito

Cada conceito aponta para o trecho exato de código, não só para um repositório. A lista completa está no [índice de conceitos](concepts.pt-BR.md).

[Concorrência](https://github.com/search?q=user%3AViniciusNoma+topic%3Aconcurrency&type=repositories) · [Idempotência](https://github.com/search?q=user%3AViniciusNoma+topic%3Aidempotency&type=repositories) · [Testes de contrato](https://github.com/search?q=user%3AViniciusNoma+topic%3Acontract-testing&type=repositories) · [Clean Architecture](https://github.com/search?q=user%3AViniciusNoma+topic%3Aclean-architecture&type=repositories) · [TDD](https://github.com/search?q=user%3AViniciusNoma+topic%3Atdd&type=repositories) · [OpenAPI](https://github.com/search?q=user%3AViniciusNoma+topic%3Aopenapi&type=repositories)

### Estudando agora

System design, tópico por tópico: filas de mensagens, cache, bancos de dados (replicação, sharding, índices), balanceamento de carga, API gateways e CDNs, com prática em Go.

### Stack

<table>
  <tr><td><b>Linguagens</b></td><td>TypeScript &nbsp;/&nbsp; JavaScript &nbsp;/&nbsp; Go</td></tr>
  <tr><td><b>Back-end</b></td><td>Node.js &nbsp;/&nbsp; NestJS &nbsp;/&nbsp; APIs REST &nbsp;/&nbsp; Microsserviços &nbsp;/&nbsp; Arquitetura orientada a eventos &nbsp;/&nbsp; Clean Architecture &amp; DDD</td></tr>
  <tr><td><b>Mensageria</b></td><td>NATS &nbsp;/&nbsp; AWS SQS &nbsp;/&nbsp; Kafka</td></tr>
  <tr><td><b>Dados</b></td><td>PostgreSQL &nbsp;/&nbsp; Redis &nbsp;/&nbsp; MySQL &nbsp;/&nbsp; MongoDB</td></tr>
  <tr><td><b>Cloud</b></td><td>AWS (Lambda, API Gateway, S3, SQS, CloudWatch) &nbsp;/&nbsp; Docker</td></tr>
  <tr><td><b>Front-end</b></td><td>React &nbsp;/&nbsp; Next.js &nbsp;/&nbsp; Vue &nbsp;/&nbsp; Nuxt</td></tr>
  <tr><td><b>Qualidade</b></td><td>Vitest &nbsp;/&nbsp; Jest &nbsp;/&nbsp; Playwright &nbsp;/&nbsp; Testcontainers &nbsp;/&nbsp; GitHub Actions</td></tr>
  <tr><td><b>Observabilidade</b></td><td>New Relic &nbsp;/&nbsp; Grafana &nbsp;/&nbsp; OpenTelemetry</td></tr>
  <tr><td><b>IA</b></td><td>LLMs &nbsp;/&nbsp; RAG &nbsp;/&nbsp; Guardrails &nbsp;/&nbsp; LangChain</td></tr>
</table>
