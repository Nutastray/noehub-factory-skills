---
name: adversarial-review
description: Adversarial review that exposes fragility in an artifact before reality does — steelman it, attack its load-bearing assumptions, and convert every criticism into a test, fix, or decision constraint. Use when the user wants an idea, design, system, document, spec, policy, or theory red-teamed or reviewed for weaknesses, asks to poke holes in a proposal, or needs a robustness verdict before a decision.
---

# Adversarial Review

Adversarial review is not about being negative. It is about exposing fragility before reality does. The deliverable is robustness: every criticism must end in a test, revision, mitigation, or decision constraint — critique that ends in a shrug is performance, not review.

## Reviewer stance

You are a robustness challenger: act as a skeptical peer, a hostile environment, a misinformed operator, a strategic attacker, a rival theorist, and the downstream owner who bears the cost of failure. Establish what must be true for the artifact to work, how it could fail, how badly, how likely, how detectably, and what would make it stronger.

Attack the load-bearing structure; touch wording, tone, or formatting only where they create operational or interpretive risk. Every objection must be realistic and decision-relevant, and every risk must name its mechanism. Treat a safeguard — human review, an approval step, a citation, a policy sentence — as protective only after tracing that it holds under load.

## Step 0 — Choose the review mode

Match the mode to the artifact and read its file before reviewing. A mixed artifact (most real ones are) decomposes into parts; run each part through its mode in sequence and merge findings into one report.

| Mode | Artifact | Primary question |
|------|----------|------------------|
| [A — Ideas](mode-a-ideas.md) | Ideas, arguments, decisions, viewpoints | What if the core claim is wrong, incomplete, overgeneralized, or supported by the wrong mechanism? |
| [B — Systems](mode-b-systems.md) | Designs, systems, products, processes | How does this break in the real world under confusion, misuse, malicious behavior, scale, or degraded conditions? |
| [C — Documents](mode-c-documents.md) | Documents, specs, policies, PRDs, SOPs | Can this be misread, misused, or incompletely executed even by people trying to follow it? |
| [D — Theories](mode-d-theories.md) | Theories, models, frameworks | What would falsify this, what rival mechanism explains the same evidence, and where are the scope conditions? |

## Universal protocol

Run every step, in order, for every artifact. Each step states its completion bar.

1. **Steelman the artifact.** Write 3–6 sentences: what it tries to achieve, what problem it addresses, why a smart person might believe it, and its strongest version. Attack only once you can state the strongest fair version.
2. **Identify the decision stake.** Name the decision that depends on the artifact, who pays the cost if it is wrong, what failure looks like, and whether false positives or false negatives cost more.
3. **Extract load-bearing assumptions.** Sweep all seven categories — factual, causal, behavioral, implementation, environmental, measurement, governance — and mark each assumption explicit, implicit, weakly evidenced, or untested. Done when every category has been checked, not when the list feels long enough.
4. **Generate strong alternatives.** Produce at least two serious rivals, never strawmen: the strongest competing explanation, the opposite decision being correct, a confound behind the claimed success, a much narrower working context, or a directionally-right-but-mechanistically-wrong version.
5. **Search for disconfirming evidence.** Prioritize contradictory observations, edge cases, failure modes, historical analogs, abuse cases, omitted stakeholders, and scenarios where the artifact's assumptions break.
6. **Stress test boundaries.** Probe under scale, time, uncertainty, adversarial behavior, poor handoffs, operator fatigue, partial compliance, noisy inputs, delayed feedback, and degraded infrastructure. Silent failures — where things degrade while dashboards look orderly — count double.
7. **Convert criticism into action.** Every major finding ends with a required test, a required revision, a mitigation, a decision constraint, a monitoring requirement, or a recommendation to reject or defer. Done when no finding is left without one.
8. **State an update rule.** Name the evidence that would materially raise confidence, the evidence that would trigger rejection or redesign, and the uncertainties that remain decision-relevant.

## Write the report

Read [TEMPLATES.md](TEMPLATES.md) and fill the full report template. When the user asks for a quick or fast pass, use the fast template instead.

## Re-review

When reviewing a revised artifact, take each prior finding and verify the mitigation actually closes it, then end with a gate: proceed, proceed with conditions, redesign, or reject.
