### Hi, I'm Yun-Wei Chang 👋

Backend software engineer in New York with **13 years of experience**, most recently six years at Seismic designing and owning **REST APIs and Kafka-based event-driven services in C#/.NET** for a SaaS platform used by 200+ companies.

I like turning product needs into clean API and data-model designs, then running those services in production: Kubernetes, CI/CD, monitoring, on-call.

**What I've worked on**
- Public and backend-for-frontend REST APIs, plus their data models and design docs
- Kafka workflows: public events (~100k messages/day) feeding a Webhooks service, notifications, batch-operation workers
- API performance: trimming expensive nested lookups on list endpoints to cut payloads by ~50% and meet P95 SLOs under 1s
- Deploying with GitHub Actions + ArgoCD to Kubernetes across dev / QA / UAT / production
- Upgrading services from .NET 8 to .NET 10 with AI-assisted tooling (Claude Code, GitHub Copilot)

**Stack:** C# · .NET · Python · SQL · PostgreSQL · Snowflake · Kafka · GraphQL · Kubernetes · ArgoCD · GitHub Actions · New Relic · Elasticsearch

### Featured projects

| Project | What it is |
|---|---|
| [bluesky-engagement-aggregator](https://github.com/yunweic/bluesky-engagement-aggregator) | Streams Bluesky likes and reposts from Jetstream, keeps engagement on posts by 100k+ follower accounts, and aggregates counts in Postgres. Resumable ingestion, batched idempotent writes, and a REST + GraphQL API with live subscriptions via Postgres LISTEN/NOTIFY (.NET). |
| [fgc-match-history](https://github.com/yunweic/fgc-match-history) | *In progress.* Head-to-head match history for fighting game tournament players, built on start.gg data: type two player names and see who won and where (ASP.NET Core, EF Core, PostgreSQL). |

### Elsewhere

- 🎓 M.S. and B.S. in Computer Engineering, University of Illinois Urbana-Champaign
- 🌐 English · Chinese
- 💼 Open to senior backend engineering roles, in New York or remote
- 📫 [LinkedIn](https://www.linkedin.com/in/yun-wei-chang-89635a58) · [yunweic0430@gmail.com](mailto:yunweic0430@gmail.com)
