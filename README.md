<p align="center">
  <img src="https://raw.githubusercontent.com/de5peratee/de5peratee/39db8cc/assets/banner.svg" alt="Kirill Shevelev" width="100%" />
</p>

# Kirill Shevelev

Backend engineer building LLM systems in PHP/Laravel: retrieval, chat memory, provider routing. Remote, UTC+3. Open to Middle/Middle+ backend and AI roles.

At ItPelag I rewrote an event pipeline on Laravel, PostgreSQL and RabbitMQ: 3.7-4.7x throughput and about 13x fewer DB writes per event. I also built the backend for a multimodal-LLM knowledge base (Laravel Octane, Typesense, OpenAPI, Prometheus) and a PHP SDK plus load-test harness.

### Selected work

| Project | What it proves | Stack |
|---|---|---|
| [AiChat](https://github.com/de5peratee/AiChat) | 7-service LLM chat: streaming, layered memory, moderation, provider failover, one-command keyless demo | Laravel, Reverb, PostgreSQL/pgvector, Redis, Vue 3 |
| [Litcoms](https://litcoms.ru) (commercial, private code) | Full-cycle delivery for a comic center: brief, architecture, DB, catalog, subscriptions, moderation, multilingual, deployment | Laravel, MoonShine, MySQL, S3 |
| [FootballFantasy](https://github.com/de5peratee/FootballFantasy) | Domain modeling, auth, tournaments, drafts, player comparison | Laravel, MySQL, Blade |

### How I build LLM systems

- Provider calls have timeouts, retries and a circuit breaker; failures are observable.
- Memory is layered: pins, summaries, importance scoring, not just a growing transcript.
- Every service has a contract and a smoke path; 42 end-to-end checks run against the gateway.
- Specs and tickets live in the repo; AI drafts, I review and verify.

### Currently

Building AiChat. Next: publishing latency and cost benchmarks.

[Portfolio](https://de5perate.ru/) · [LinkedIn](https://www.linkedin.com/in/kirillshevelev/) · [Telegram](https://t.me/de5perate) · [Email](mailto:de5perate@mail.ru)
