# Mode A — Ideas, Arguments, Decisions, Viewpoints

For strategy proposals, policy recommendations, product bets, decision memos, arguments, and viewpoints.

**Primary question:** What if the core claim is wrong, incomplete, overgeneralized, or supported by the wrong mechanism?

**Methods to draw on:** Devil's Advocacy, Key Assumptions Check, Analysis of Competing Hypotheses, Team A / Team B, adversarial collaboration.

## Attack vectors

- hidden assumptions
- weak causal inference — a trend mistaken for a mechanism
- omitted alternatives
- overclaiming — a conclusion stronger than the evidence supports
- vague or elastic terms
- false tradeoff framing — a tradeoff sold as a free improvement
- ignored incentives and second-order effects
- selection effects and base rates — a vocal subset mistaken for the population

## Procedure

1. State the thesis precisely, separating the claim from its evidence and from its claimed mechanism.
2. Extract hidden assumptions; name which premise does the most work and which is least supported.
3. Generate at least two strong alternatives, including the competing explanation that fits the same facts.
4. Identify disconfirming evidence and test whether the conclusion outruns the evidence.
5. Ask what would have to be true for the opposite conclusion to be correct.
6. State what evidence would change the conclusion.

## Worked example

**Artifact:** "We should centralize all product decisions under a single leadership committee to improve execution quality and alignment."

**Steelman:** The proposal assumes fragmentation and decision inconsistency are major sources of execution failure. Centralization could reduce duplicated effort, shorten disagreement cycles, and improve strategic coherence — especially in organizations with many cross-team dependencies, where a central body can reduce local optimization.

**Load-bearing assumptions:** execution problems are caused primarily by distributed decision-making; central leaders have enough local context; consistency benefits outweigh lost local adaptation; decision latency will not increase materially; teams will not disengage; the committee improves accountability rather than diffusing it.

**Strong alternatives:** (1) execution is weak because ownership boundaries are unclear, not because decision rights are distributed; (2) unstable roadmaps and misaligned incentives are the root cause, so centralization adds review cost without fixing anything; (3) better interfaces and escalation mechanisms would deliver the benefit without the bottleneck.

**Adversarial critique:** The proposal may attack the wrong layer of the problem, creating a new bottleneck while preserving the original failure. It offers no evidence that inconsistency is the dominant mechanism, and it frames a tradeoff as a free improvement: alignment may cost slower decisions, weaker experimentation, and reduced accountability at the edge. The most dangerous failure mode is **illusory clarity** — a silent failure where governance looks orderly because fewer decisions are contested openly, while throughput and quality decline as teams wait longer, adapt less, and escalate more.

**Required tests:** compare cycle time, escalation frequency, roadmap churn, and rework under current vs centralized processes; identify which decision categories truly require central coordination; pilot on one cross-functional area; measure whether teams stop surfacing dissent.

**Strong rewrite:** replace blanket centralization with a decision-rights matrix, explicit criteria for which decisions must be centralized, escalation SLAs, and a review checkpoint after one quarter.

**Weak review to avoid:** "This sounds too centralized and could hurt culture." — vague, names no mechanism of harm, gives no test and no alternative.
