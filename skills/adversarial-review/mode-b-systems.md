# Mode B — Designs, Systems, Products, Processes

For architectures, service designs, workflows, AI systems, safety systems, and operational processes.

**Primary question:** How does this break in the real world under confusion, misuse, malicious behavior, scale, latency, ambiguity, or degraded conditions?

**Methods to draw on:** threat modeling, attack trees, premortem, FMEA/FMECA, red teaming.

## Attack vectors

- trust boundaries
- misuse and abuse paths
- failure cascades and single points of failure
- silent failures — degradation with no signal
- recovery failures — escalation triggers but nobody owns the handoff
- operator confusion — an ordinary person misreading system state
- monitoring blind spots
- weak fallback paths

## Procedure

1. Identify the system mission and critical assets.
2. Map actors, components, data flows, tool calls, control points, and trust boundaries.
3. Enumerate misuse, abuse, and failure modes; trace the cheapest realistic attack and the most ordinary operational failure.
4. Identify single-point failures and cascade risks; rate each for severity, likelihood, and detectability.
5. Review controls in all three classes: preventive, detective, and recovery.
6. Run a premortem: assume it failed six months in, and work backward to the causes.
7. Specify end-to-end tests for every major failure mode.

Key probes: What is the easiest realistic way to break this? Which failures are silent? Which are irreversible? What happens when a dependency returns partial or stale data, or when safeguards conflict?

## Worked example

**Artifact:** A customer-support AI agent that answers account questions and issues refunds up to a threshold without human approval.

**Steelman:** Reduces support cost and improves responsiveness for routine issues; assumes most refund cases are policy-bound and safely automatable within well-defined constraints.

**Assets and trust boundaries:** money, account integrity, transaction history, brand trust, auditability, policy compliance — crossed by customer input, policy retrieval, account data API, refund execution API, logging, and the human escalation path.

**Adversarial failure modes:** prompt manipulation reframing policy conditions; policy ambiguity across overlapping rules; identity confusion applying a refund to the wrong account; audit gaps where execution lacks traceability; fallback failure where escalation fires but no human takes ownership; abuse loops of repeated sub-threshold refunds that accumulate; stale retrieval authorizing refunds under outdated policy.

**Deep critique:** The design is strongest when policy categories are narrow and state is clean; it becomes fragile when eligibility depends on nuanced history, policy conflicts, or exceptions. The most dangerous issue is not dramatic jailbreaks but **routine ambiguity at scale** — small error rates become financially meaningful when the agent acts autonomously. The audit log must record not just the action but the policy basis, retrieved evidence, confidence, and account state at execution time, or abuse cases cannot be reconstructed.

**Premortem:** "Six months after launch, refund leakage is materially above forecast, abuse cases are hard to reconstruct, and customers get inconsistent outcomes." Working backward: threshold logic was too coarse, policy clarity was overestimated, audit fields were insufficient, abuse patterns were unmodeled, cumulative user-risk controls were absent.

**Required safeguards:** transaction- and user-level rate limits, policy version pinning, structured reasoning fields in logs, dual checks for identity and eligibility, anomaly detection for repeated small refunds, human review for exception classes, explicit ownership for failed escalations.

**Required tests:** adversarial prompts, multilingual ambiguity, stale-policy simulations, threshold-maximizing abuse campaigns, logging completeness verification, escalation paging tests.

## Pattern to watch: plausible grounding failure

Retrieval-backed systems (RAG assistants, cited answers) fail characteristically when citations exist but do not actually support the claim: semantically related but non-decisive sources, outdated snippets, answers that overgeneralize beyond cited evidence, or conflicting sources collapsed into one narrative. Probe whether the system distinguishes "mentioned" from "supported", detects contradictory evidence, and can refuse when evidence is weak or stale — cited output earns extra trust from users precisely when it deserves less.
