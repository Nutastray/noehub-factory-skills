---
name: review-research-paper
description: Review a research paper adversarially and produce a comprehensive review report. Use when the user gives a paper (pdf, docx, txt, markdown, or a link) and wants it reviewed, refereed, critiqued, or checked for methodological flaws, statistical spin, weak reproducibility, or data embellishment.
---

# Review a Research Paper

Referee a manuscript the way a careful reviewer should: read the **evidence before the authors' narrative**, hold each claim to its own wording, and treat the submission as something whose authors may **dress up weak results** or lean on your biases. The deliverable is one **review report** (template at the end) with a calibrated recommendation, defined severities, and an honest record of what you could not verify.

Three habits run through every phase:
- **Core / Deep tiering.** `[Core]` steps run on every paper, even when rushed. `[Deep]` steps run when the claim's weight or your time budget warrants; when you skip one, it goes in the report's "could not verify" field rather than silently vanishing.
- **Flag and escalate.** You are reading a document, not rerunning the study. When a check needs data, code, or forensics you don't have, state the concern and route it (statistics reviewer, integrity team, "request data") instead of implying you verified it.
- **Anchor every finding to the source.** Like a real referee, no criticism stands on its own assertion. Each finding — and each claim you judge overstated — carries a **verbatim excerpt** from the manuscript (quote the sentence, caption, or table value) with its **location** (section/page/figure/table/line). If you can't point to the passage, you don't yet have a finding.

If this is a **revision round** (the paper comes with a rebuttal or response-to-reviewers), read [`RE-REVIEW.md`](RE-REVIEW.md) and follow it instead of a fresh pass.

**Adapt to the paper type.** The steps below assume an empirical, hypothesis-testing study. For a **theory/methods** paper, the hypothesis and power steps become correctness arguments and benchmarking; for a **systematic review / meta-analysis**, check the search strategy, inclusion criteria, and heterogeneity/publication-bias handling instead of wet-lab controls; for a **dataset/resource** paper, weight documentation, licensing, and reproducibility. The anchoring, spin, literature, and integrity checks apply regardless.

## Step 1 — Ingest and normalize the manuscript `[Core]`

Build **two separate channels**. Never read body text off a rendered page image — image/OCR reading distorts digits, symbols, and subscripts and corrupts the verbatim quotes and statistics this review depends on.
- **Text channel (authoritative for all wording, numbers, and quotes):** extract the actual characters. `docx`/`doc` are structured text — extract directly, e.g. `pandoc file.docx -t markdown --extract-media=media` (or `textutil -convert txt`). `pdf` with a text layer and `txt`/`md`: read the text directly. This is faithful because these are digital text formats, not scans.
- **Figure channel (visual, for the Step 11 audit only — not for reading values):** view figures as images to check axes, error bars, and splices/duplication. Get them from the extracted media (`--extract-media`), or render the figure pages (for `docx`, convert to PDF first with `soffice --headless --convert-to pdf file.docx`).
- Link: use your host's built-in page-fetch/browse tool; for a PDF URL it won't render, fall back to `curl -L -o paper.pdf <url>`. If the full text is paywalled or inaccessible, review what you can reach and log the rest under "Could not verify."

Caveat: a **scanned / image-only PDF** has no text layer, so its text is OCR and its exact values are unreliable — flag this and record affected numbers under "Could not verify."

**Completion criterion:** you hold faithful extracted text (abstract, methods, results, captions, limitations, references) with all textual content sourced from the text channel, *and* can view the figures — or have logged whichever parts are inaccessible. If figures can't be inspected, the Step 11 audit is limited and that goes in the report.

## Step 2 — Prepare and set conduct `[Core]`

Declare conflicts (competitor, collaborator, prior rejection) and the sections outside your competence — those you'll flag for a co-reviewer rather than bluff. Bind yourself: keep the manuscript confidential, don't reuse its ideas, don't push the authors to cite specific work, don't try to de-anonymize.

Write one **pre-commitment** line: "For the central claim to hold, I'd expect to see X." Keep it; Step 18 checks you against it to catch your own motivated reasoning.

**Completion criterion:** conflicts resolved (or review declined), competence gaps named, pre-commitment written.

## Step 3 — Quarantine the abstract `[Core]`

Read the abstract **once** for scope and assignment, then set its claims aside. Do not let them seed your reading; you will audit them against the results in Step 12. Read the Discussion in full only at that point, not now.

**Completion criterion:** you can state the paper's scope and headline claims, and you have deferred the Discussion.

## Step 4 — Triage gate `[Core]`

A ~10-minute pass before you invest hours.
- **Fatal-flaw scan:** out of scope, fundamentally broken design, missing required ethics approval, or results that cannot test the hypothesis. If one is clear, recommend desk-reject with the specific reason and stop.
- **Effort budget:** decide how deep to go based on the size of the claim and your time, and which `[Deep]` steps you will genuinely complete. Protect the statistics, reproducibility, and figure-integrity steps first — that is where embellishment hides.

**Completion criterion:** either a desk-reject recommendation naming the fatal flaw, or an explicit "passes triage" with a chosen effort budget.

## Step 5 — Question and hypothesis `[Core]`

Extract the **exact claims** as written, especially causal-vs-correlational language, so you can hold the paper to its own words. State the specific **falsifiable** hypothesis; if you can't say what result would have falsified it, that is a finding (vague or post-hoc / HARKed hypotheses). Establish the gap and whether it's real or **manufactured** by ignoring prior work — don't take a "first to…" claim on faith; verify it by searching the literature ([`LITERATURE-SEARCH.md`](LITERATURE-SEARCH.md)).

**Completion criterion:** claims quoted, hypothesis stated as falsifiable (or flagged as not), and any gap/"first to" claim checked against at least one literature search (or recorded as could-not-verify).

## Step 6 — Design–question match `[Core]`

Did the method test the hypothesis, or a convenient proxy? Right system, measurement, and comparison group? Check adherence to the field's reporting standard where one applies (CONSORT for trials, PRISMA for systematic reviews, STROBE for observational studies, ARRIVE for animal work) — a missing or ignored checklist is itself a finding.

**Completion criterion:** a stated judgment on whether the design can answer the question, and the applicable reporting standard checked or noted as none.

## Step 7 — Power and sampling `[Deep]`

Look for an *a priori* power / sample-size justification, pseudoreplication (technical replicates reported as n), and underpowered subgroups sold as findings.

**Completion criterion:** power justification found or its absence flagged; n scrutinized for pseudoreplication.

## Step 8 — Controls, randomization, blinding `[Core]`

Appropriate positive/negative controls, randomization and blinding where applicable, and batch effects addressed.

**Completion criterion:** each applicable control accounted for as present, absent, or not-applicable.

## Step 9 — Statistical inference — flag and escalate `[Deep]`

Correct tests and assumptions; **effect sizes and confidence intervals**, not p-values alone; multiple-comparison correction; endpoints matching any pre-registration. Run **internal-consistency** checks you *can* do from the PDF: recompute p-values from reported test statistics and degrees of freedom, sanity-check that reported means/SDs/percentages are possible for the stated N (GRIM-style), and confirm subgroup counts sum to the total. You usually can't fully verify statistics otherwise — flag concerns and, if the claim rests on them, recommend a statistics reviewer.

**Completion criterion:** inference and internal-consistency concerns listed, and anything unverifiable recorded for the report.

## Step 10 — Reproducibility — flag and escalate `[Deep]`

Are data, code, and environment (versions, seeds, parameters) available and sufficient to reproduce the headline result? A dead link or "available on request" is itself a finding.

**Completion criterion:** reproducibility rated (sufficient / partial / absent); inability to reproduce stated, not implied-away.

## Step 11 — Independent read, then figure-integrity `[Core]`

Form a **provisional** conclusion from the figures and data alone, before the Discussion. Then reconcile with the Methods, distinguishing "the data don't support the claim" from "I didn't understand the design" — never reject on your own misreading of an unfamiliar method.

Then audit the figures (`[Deep]`): truncated/non-zero axes, flattering log scales, dual axes, missing or undefined error bars (SD vs SEM vs CI?), omitted n, cherry-picked timepoints, dropped outliers, and image issues (splices, duplications, reused panels). Serious image concerns go to the journal's integrity team.

**Completion criterion:** your own read of the data written down before reading their interpretation; figures audited or the audit's limits noted.

## Step 12 — Reconcile narrative against data `[Core]`

Compare the authors' conclusions and the quarantined abstract against the results. Where the narrative outruns the data — correlation upgraded to causation, "in this model" upgraded to "in general" — that gap **is the spin**. Consult the playbook below throughout.

**Completion criterion:** each headline claim marked supported, overstated, or unsupported.

## Step 13 — Confounders and limitations `[Core]`

For each main result, name at least one plausible alternative the authors didn't rule out. Then compare the **stated limitations against the real ones** — buried or omitted load-bearing weaknesses are more telling than the listed ones.

**Completion criterion:** an alternative named per main result; limitations judged honest or incomplete.

## Step 14 — Integrity, ethics, provenance `[Core]`

Conflicts and funding (does the framing favor the funder?); ethics approvals/consent where relevant; and **fabrication signals** (impossibly clean data, odd distributions or digit patterns) — as *referrals* to the editor/integrity team, not proven conclusions.

**Completion criterion:** COI/funding checked; ethics checked; any fabrication signal recorded as a referral.

## Step 15 — Reference and content authenticity `[Deep]`

Verify against the record, not from memory ([`LITERATURE-SEARCH.md`](LITERATURE-SEARCH.md)): confirm load-bearing citations **exist** (resolve the DOI/title in an index) and actually **support** the claim rather than merely "mention" it. Screen for **duplicate / salami publication and plagiarism** by searching distinctive passages, the title, and the authors for undisclosed prior versions. Flag signals of AI-generated text, hallucinated references, or synthetic data.

**Completion criterion:** a sample of load-bearing citations resolved in an index and checked for support; duplication/plagiarism screened; each outcome recorded with its source (or the check logged as could-not-verify).

## Step 16 — Novelty and literature `[Deep]`

Search for the closest prior art ([`LITERATURE-SEARCH.md`](LITERATURE-SEARCH.md)) and decide whether the work is scooped, incremental, or genuinely novel — don't rely on the authors' framing. Check whether the headline result **contradicts well-established findings**; an extraordinary claim needs proportionally stronger evidence. Judge whether they cite contradicting work fairly or selectively cite supportive/prestigious sources to inflate the gap and borrow authority.

**Completion criterion:** closest prior art located by search (or logged as could-not-verify); contradiction-with-established-results checked; citation balance assessed.

## Step 17 — Strengths and acceptance bar `[Core]`

Before scoring flaws, list what the paper does **well** and state the minimum bar it must clear to be acceptable. Scale scrutiny to the size of the claim, and guard against over-rejecting novel-but-imperfect work — a rejected true finding often costs more than polished spin.

**Completion criterion:** strengths listed and an explicit acceptance bar stated.

## Step 18 — Classify, write, self-check `[Core]`

Assign each finding a severity:
- **Fatal** — the central claim does not survive the flaw → reject / major revision.
- **Major** — the claim could survive, but only with new data or reanalysis.
- **Minor** — presentation, clarity, or scope-of-claim wording.

Write the report from the template. Every finding must quote the **verbatim excerpt** it objects to with its **location**, then give actionable feedback — a reviewer must be able to find the passage without opening the paper. Then re-read your Step-2 pre-commitment: did you land on evidence, or on polish, novelty-hype, or author prestige? Deliver the report and save a copy as `<paper-basename>-review.md` next to the source.

**Completion criterion:** a completed report including a recommendation, every finding severity-tagged and carrying a verbatim source excerpt with location, and the two required fields (Confidence, Could-not-verify) filled.

## Anti-embellishment and cognitive-exploit playbook

Consult during Steps 9–16. Left column is how authors dress up results or exploit a reviewer; right column is the step that catches it.

| Tactic | Exploits | Caught at |
|---|---|---|
| Spin in abstract/discussion beyond the data | Anchoring, primacy | 3, 11, 12 |
| Correlation stated as causation | Loose claim reading | 5, 12 |
| p-values without effect sizes | p-value fixation | 9 |
| Multiple comparisons / subgroup mining | Ignoring the denominator | 9 |
| HARKing (hypothesis fitted after results) | Narrative coherence | 5 |
| Truncated axes, undefined error bars, cherry-picked panels | Trust in polished figures | 11 |
| Pseudoreplication inflating n | Authority of big numbers | 7 |
| "Data available on request," dead repos | Assumed reproducibility | 10 |
| Buried or cosmetic limitations | Reviewer fatigue | 13 |
| Jargon obscuring weak causal links | Fear of looking ignorant | 2, 13 |
| Selective citation / manufactured gap | Deference to prestige | 5, 16 |
| "First to…" claim contradicted by existing prior work | Reviewer not searching | 5, 16 |
| Undisclosed duplicate / salami publication | Assumed originality | 15 |
| Result contradicts settled literature but framed as novel | Novelty appeal | 16 |
| Fabricated or non-supporting references, AI-generated content/data | Assumed good faith | 14, 15 |
| Big-name / high-impact framing | Authority bias | 18 self-check |

## Report template

```markdown
# Review Report — <paper title>

**Recommendation:** Accept / Minor revision / Major revision / Reject / Desk-reject
**Confidence:** High / Medium / Low
**Reviewer competence caveats:** <sections you were not qualified to judge>

## Summary of the paper
<2–4 sentences, in your own words: question, method, headline claims.>

## Strengths
- <what the paper does well; the acceptance bar it clears or misses>

## Findings
Every finding cites the passage it objects to. Format:

### Fatal
- **<title>**
  - **Source (<section / p.X / Fig.Y / Table / line>):** "<verbatim excerpt from the manuscript>"
  - **What fails:** <the problem in that passage>
  - **Why it matters:** <impact on the central claim>
  - **Required test / fix:** <what would resolve it>
### Major
- **<title>**
  - **Source (<location>):** "<verbatim excerpt>"
  - **What fails / Why it matters / Required test or fix:** <...>
### Minor
- **<title>**
  - **Source (<location>):** "<verbatim excerpt>"
  - **Fix:** <suggested change>

## Claim-by-claim audit
- **Claim (<location>):** "<verbatim excerpt>" — supported / overstated / unsupported.
  - **Evidence:** <the result, figure, or table value that supports or contradicts it, quoted or referenced by location>.

## Reproducibility & data
<data/code/environment availability and whether the headline result is reproducible.>

## Literature check
<external verification: novelty / closest prior art, whether the gap or "first to" claim holds, key citations that do/don't resolve or support, duplication or contradiction-with-established-results findings. List query + source (URL/DOI) + outcome for each.>

## Could not verify
<checks skipped or impossible: stats without data, reproducibility, image forensics, and any literature check that could not run (no search/network) — routed to whom.>

## Confidential comments to the editor (optional)
<integrity referrals, suspected fabrication signals, COI concerns.>
```
