## Yun-Wei Chang

Backend software engineer in New York, working mainly in C#/.NET and Python. For the past six years I designed and ran REST APIs and Kafka-based event-driven services for a SaaS platform. The repositories below are personal projects that show how I approach design problems outside of that work.

### Selected projects

#### [bluesky-engagement-aggregator](https://github.com/yunweic/bluesky-engagement-aggregator)

Reads Bluesky's live stream of likes and reposts and keeps per-post engagement counts for accounts with more than 100k followers.
- Resumes from a stored cursor after a restart. Replayed events and unlikes are matched by stored engagement keys, so reprocessing never double-counts.
- A bounded channel between the WebSocket reader and a batched, single-transaction writer gives backpressure.
- REST API with keyset pagination, plus GraphQL with live subscriptions driven by Postgres LISTEN/NOTIFY.

<sub>.NET · PostgreSQL · GraphQL · WebSocket</sub>

#### [fgc-match-history](https://github.com/yunweic/fgc-match-history) (in progress)

Head-to-head records for fighting game tournament players, built on start.gg data, for a commentator who has thirty seconds before a match starts.
- start.gg IDs are the primary keys, so ingestion is an idempotent upsert that can be safely re-run.
- Each matchup is stored as an ordered pair enforced by a check constraint, so a head-to-head is a single index lookup.
- A trigram index lets player search match partial names and typos.

<sub>ASP.NET Core · EF Core · PostgreSQL</sub>

### Contact

Open to senior backend engineering roles in New York or remote.

[LinkedIn](https://www.linkedin.com/in/yun-wei-chang-89635a58) · [yunweic0430@gmail.com](mailto:yunweic0430@gmail.com)
