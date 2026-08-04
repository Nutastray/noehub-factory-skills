# Mode C — Documents, Specs, Policies, PRDs, SOPs

For requirements documents, design docs, technical specs, policy docs, standard operating procedures, evaluation plans, and governance documents.

**Primary question:** Can this document be misread, misused, incompletely executed, or operationally fail even if people try to follow it?

**Methods to draw on:** Key Assumptions Check, premortem, threat modeling of document use, adversarial ambiguity testing.

## Attack vectors

- ambiguity — two reasonable readers interpret it differently
- contradiction
- incompleteness — exceptions and dependencies left unhandled
- missing ownership — no named role, no backup, no channel
- undefined thresholds and missing acceptance criteria
- untestable language — terms with no metric or observable
- escalation gaps — no timeout, no path when the owner is unresponsive
- unauditable execution — compliance cannot be verified after the fact

## Procedure

1. Define the document's operational role and the actions or decisions it must support.
2. Attack ambiguity, contradiction, and incompleteness in every critical section.
3. Attack unowned decisions, undefined thresholds, and unverifiable language.
4. Simulate stressed execution: a tired operator at 2 a.m. under time pressure — can they act correctly?
5. Simulate hostile interpretation: how would someone gaming the document read it?
6. Rewrite the critical sections that fail, anchoring classification, timing, roles, channels, and no-response behavior.

Key probes: Is every critical term defined? Are thresholds measurable? Is ownership explicit with a backup? Can the document be audited after the fact? Which dependencies are assumed but never named?

## Worked example: incident response SOP

**Artifact text:** "Escalate major incidents promptly to the appropriate lead."

**Problems:** "major" is undefined; "promptly" is not measurable; "appropriate lead" is role-ambiguous; no backup owner, channel, timeout, or no-response path; no classification source referenced.

**Failure scenario:** At 2:10 a.m., an engineer sees elevated error rates but is unsure whether it qualifies as "major." They post in team chat, assume someone else will page the lead, and wait. Customer impact grows. Afterward, everyone agrees the SOP was followed "reasonably" — yet the system failed because the document never specified trigger conditions or ownership.

**Strong rewrite:** "If an incident is classified as Sev-1 or Sev-2, page the on-call incident commander within 10 minutes of classification using PagerDuty and post the incident link in #incident-response. If there is no acknowledgment within 5 minutes, page the backup commander and notify the duty manager."

**Why stronger:** classification is anchored, timing is measurable, roles are explicit, channels are specified, no-response behavior is defined.

## Worked example: untestable requirement

**Artifact text:** "The system should provide a fast and intuitive onboarding experience for new users."

**Problems:** "fast" has no metric, "intuitive" is subjective, "new users" is unsegmented, no baseline, no success event, no acknowledged tradeoff. Design, legal, support, and engineering will each optimize a different reading; onboarding completion can rise while activation quality falls because users skipped necessary configuration.

**Strong rewrite:** "For first-time individual users, the onboarding flow should enable account creation, consent, and first successful task completion in under 4 minutes median time, with at least 80% completion and less than 5% support-contact rate within 7 days." Then ask the follow-on adversarial question: does faster onboarding introduce downstream problems like poor setup, invalid permissions, or later churn?
