<p align="center">
  <img src="https://raw.githubusercontent.com/de5peratee/de5peratee/39db8cc/assets/banner.svg" alt="Kirill Shevelev" width="100%" />
</p>

# Kirill Shevelev

PHP/Laravel backend engineer. I built an internal RAG workflow in n8n; I build LLM chat backends on the side: streaming, memory, provider selection. Remote, UTC+3.

At ItPelag I reworked an event pipeline on Laravel, PostgreSQL and RabbitMQ. In load-test measurements, throughput improved 3.7-4.7x and PostgreSQL writes per event dropped about 13x. I also worked on the backend of a multimodal LLM knowledge base (Laravel Octane, Typesense, OpenAPI, Prometheus and Grafana) and built a RAG workflow in n8n for an internal news knowledge base. I built a load-test harness.

### Projects

| Project | What it is | Stack |
|---|---|---|
| [AiChat](https://github.com/de5peratee/AiChat) | Laravel microservice monorepo, tests across seven services, 65 smoke checks. Streaming, pins and summaries for memory, moderation, provider selection. | Laravel, Reverb, PostgreSQL, Redis, Vue 3 |
| [Litcoms](https://litcoms.ru) (commercial, private code) | Platform where authors publish comics: PDF and cover upload, moderation with age ratings, subscriptions. 102 tests, MoonShine admin. | Laravel, MoonShine, MySQL, S3 |
| [FootballFantasy](https://github.com/de5peratee/FootballFantasy) | Tournaments, drafts, player comparison. | Laravel, MySQL, Blade |

### Notes from building AiChat

- Provider calls have timeouts, retries and a circuit breaker. Provider errors are handled and surfaced.
- Memory is pins plus rolling summaries. The pgvector table is a stub; retrieval is not built yet.
- The gateway has an OpenAPI spec and a smoke script with 65 checks.
- Specs and tickets are in the repo. I use AI to draft; I review and verify.

### Currently

Currently building AiChat; next are latency and cost benchmarks.

Open to remote Middle/Middle+ backend roles with LLM integration work.

[Portfolio](https://de5perate.ru/) · [LinkedIn](https://www.linkedin.com/in/kirillshevelev/) · [Telegram](https://t.me/de5perate) · [Email](mailto:de5perate@mail.ru)
