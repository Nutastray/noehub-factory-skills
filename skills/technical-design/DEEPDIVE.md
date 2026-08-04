# Cross-cutting checklist

Apply each category to every journey in `high-level.md`. The question under each category is the probe: ask it of the journey, and any answer other than "nothing goes wrong" is a concern for the inventory. Dismissals happen later, in `deep-dive.md` — the inventory errs toward inclusion.

- **Concurrency** — two requests touch the same resource at once. Double-booking, duplicate submission, lost update, check-then-act races. Which step assumes it ran alone?
- **Idempotency** — the same request arrives twice (retry, double-click, replayed queue message). Which write is unsafe to repeat?
- **Failure handling** — a component in the journey is down or slow. Where do timeouts, retries, and fallbacks live, and what does the user see mid-failure?
- **Partial failure** — the journey writes to two places and dies in between. Which pairs of writes can disagree, and what reconciles them?
- **Consistency** — a read races a write. Where is stale data visible, and does any requirement forbid it there?
- **Hot spots** — load concentrates instead of spreading. Celebrity keys, thundering herds, cache stampedes, one shard taking the traffic. Which key gets hot when one item goes viral?
- **Security and abuse** — the caller is malicious. Authorization per API (not just authentication), rate limiting, input validation, enumeration of other users' resources.
- **Data lifecycle** — data ages. Retention, deletion (including user-requested), migration and backfill for the schema in `entities.md`.
- **Observability** — the design misbehaves in production. Which metric or alert catches each NFR being violated before users report it?
