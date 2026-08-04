# Artifact templates

Each template is the contract the next stage consumes. Keep the headings and ID schemes exactly — the gates cross-reference them.

## requirements.md

```markdown
# Requirements — <feature>

## Functional
- FR-1: <user-observable behaviour>
- FR-2: ...

## Non-functional
- NFR-1: <quality> — <numeric target> (e.g. p99 read latency < 200ms at 10k QPS)
- NFR-2: ...

## Out of scope
- <excluded capability, and why>
```

## scale.md

```markdown
# Scale — <feature>

## Estimates
| Metric | Value | Arithmetic |
|---|---|---|
| Write QPS (peak) | ... | <DAU × actions ÷ seconds × peak factor> |
| Read QPS (peak) | ... | ... |
| Storage @ 1yr | ... | <rows × bytes × retention> |
| Read/write ratio | ... | ... |

## Consequences
- <forced choice, e.g. "shard by user_id"> — forced by <metric above>
```

## entities.md

```markdown
# Entities — <feature>

## <EntityName>
| Field | Type | Notes |
|---|---|---|

Relationships: <EntityName> 1—N <Other> (<owning side>)
Covers: FR-1, FR-3

## Excluded nouns
- <noun from requirements> — <why it is not an entity>
```

## apis.md

```markdown
# APIs — <feature>

## <METHOD> /path
- Serves: FR-1
- Auth: <requirement>
- Request: <shape, referencing entity fields>
- Response: <shape>
- Pagination: <scheme, or "none — bounded result">
- Errors: <cases>
```

## high-level.md

```markdown
# High-level design — <feature>

## Components
- <Component>: <responsibility>. Owns: <METHOD> /path, ...

## Journey: <name>
​```mermaid
sequenceDiagram
  ...
​```
```

## decisions.md

```markdown
# Decisions — <feature>

## D-1: <slot, e.g. "Primary datastore">

Criteria (fixed before candidates):
| # | Criterion | Traces to | Hard/Soft |
|---|---|---|---|
| 1 | <e.g. sustains 5k write QPS at p99 < 50ms> | scale.md / NFR-2 | Hard |

Candidates: <A (incumbent)>, <B>, <C>

| Criterion | A | B | C |
|---|---|---|---|
| 1 | <fact — source> | ... | ... |

Decision: <X> over <runner-up> because <criterion #>, accepting <cost>.
```

## deep-dive.md

```markdown
# Deep dive — <feature>

## Concern inventory
| ID | Concern | Source | Resolution |
|---|---|---|---|
| C-1 | <concern> | NFR-1 / scale.md / checklist:<category> × <journey> | §C-1 / dismissed: <one line> |

## C-1: <concern> (NFR-1)
- Bottleneck: <where the high-level design misses the target, with the number>
- Fix: <chosen approach>
- Rejected: <alternative> — <why it lost>
```
