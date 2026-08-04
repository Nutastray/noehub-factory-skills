---
name: technical-design
description: Build a technical design from product requirements through a staged, gated pipeline. Use when the user wants a technical design or design doc produced from a PRD or feature description.
---

# Technical Design

Turn a product requirement into a technical design through six staged artifacts — Requirements → Scale → Entities → APIs → High-level Design → Deep Dive. Each stage writes one file into the design folder and ends on a **gate** — a checkable criterion that catches drift before it corrupts downstream stages. A failed gate means revise the artifact with the failure as feedback, then re-run the gate (two retries, then surface the problem to the user).

## Setup

Pick the design folder: match where the repo already keeps design docs; when there is no convention, use `docs/design/<feature-slug>/`.

## Stages

Run in order. Artifact templates are in [TEMPLATES.md](TEMPLATES.md) — follow them so downstream stages can consume each file reliably.

### 1. `requirements.md` — the one human gate

Functional requirements, non-functional requirements (NFRs), and an explicit out-of-scope list.

- Gate: every functional requirement is user-observable and testable; every NFR carries a numeric target; out-of-scope is non-empty (an empty list means scope was never questioned).
- **Stop here and get the user's approval before continuing.** An error at this stage corrupts every later artifact — this is the highest-leverage review point. Apply corrections, then run the remaining stages unattended.

### 2. `scale.md`

Load estimates and the architecture they force.

- Gate: every estimate shows its arithmetic; every derived consequence (sharding, caching, queues, CDN) names the number that forces it.

### 3. `entities.md`

The data vocabulary: entities, fields with types, relationships with cardinality.

- Gate: every noun in the functional requirements maps to an entity or is listed as deliberately excluded.

### 4. `apis.md`

Interface contracts — verbs over the nouns from stage 3.

- Gate: every functional requirement is served by at least one API; every API references only entities defined in `entities.md`.

### 5. `high-level.md`

Components with responsibilities, plus a mermaid sequence diagram for each of the 2–3 most critical user journeys.

- Gate: every API is owned by exactly one component; every diagram uses only listed components.

### 6. `deep-dive.md`

Coverage must be enumerable before it is checkable, so this stage runs in two passes.

First build the **concern inventory** — the exhaustive list of points needing special attention, drawn from three sources: every NFR from `requirements.md`; every consequence from `scale.md`; and the cross-cutting checklist in [DEEPDIVE.md](DEEPDIVE.md) applied to each journey in `high-level.md`, keeping every item that plausibly bites this design.

Then resolve each concern: a section with the bottleneck, the chosen fix, and the trade-off against a rejected alternative — or a one-line dismissal stating why it does not apply here.

- Gate: the inventory lists its three sources; every NFR and scale consequence appears in it; every inventory item has a section or a dismissal; every section names a rejected alternative and why it lost.

## Technical selection

Wherever a stage picks among viable technologies or approaches — datastore, queue, cache, search index, consistency mechanism, core algorithm — that is a **selection point**: run the protocol in [SELECTION.md](SELECTION.md) and record the result as a `D-n` entry in `decisions.md` (template in [TEMPLATES.md](TEMPLATES.md)) at the moment the stage makes it.

- Gate (checked with stages 5 and 6): every technology named in `high-level.md` or `deep-dive.md` cites a `D-n`; every criterion in `decisions.md` traces to a requirement ID or `scale.md` number.

## Reconciliation

Deep dives reveal upstream drift — an entity missing a field, an API missing pagination. After stage 6, run one reconciliation pass: read all six artifacts, list every cross-file inconsistency, patch the upstream files, and re-run the gates of every patched stage. One pass, two at most.

## Independent review

The gates above are self-checks, and the author's blind spots pass their own gates. After reconciliation, delegate an alignment review to a **clean-room** subagent: it sees only what you hand it, so anything that exists only in the author's head surfaces as a finding. Hand it exactly three things — the reviewer brief in [REVIEW.md](REVIEW.md) verbatim, the cross-cutting checklist in [DEEPDIVE.md](DEEPDIVE.md) verbatim, and the design folder path.

Triage its findings: fix every finding that traces to a requirement (re-running the gates of patched stages); record findings that are judgment calls in the README's open questions rather than churning the design. One re-review after fixes; a second round of major findings goes to the user.

## Finish

Write `README.md` in the design folder: the artifacts in reading order, then the open questions the design leaves for the user. Report the folder path, the review verdict, and the open questions as your final message.
