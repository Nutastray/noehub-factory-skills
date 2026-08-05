# Literature Search

Several checks cannot be answered from memory — they need the external record. Use this whenever a step points here. **Never assert prior work, novelty, or a citation's validity from recall; search, then cite what you found.** Log every query and source so the finding is auditable, and quote the source passage when it decides a finding (same anchoring rule as the manuscript).

## Mechanism

Use your host agent's **built-in web search and page-browsing/fetch tools** (both Codex and Claude Code provide these) — search with the web-search tool, then open the result with the fetch/browse tool to read the actual source text. Do not shell out to raw APIs.

## Where to look, in order of trust

- **Crossref / a resolved DOI** (`https://doi.org/<DOI>`) — authoritative existence and real title/authors/year of a cited work.
- **OpenAlex / Semantic Scholar** — coverage, citation counts, and "cited-by / citing" relationships for prior art.
- **PubMed / Europe PMC** — biomedical; **arXiv** — preprints; use the field-appropriate index.
- **Google Scholar / general web search** — discovery of closest prior art and duplicate/overlapping text.

Browse these through the built-in tools: open a DOI or index page directly to confirm a reference, and read the cited source itself to judge support vs. mere mention. If the host has no web tool available, do not guess — record the check under **Could not verify** in the report and route it as "requires literature search."

## What to run for each check

- **Citation exists (Step 15):** look up each load-bearing reference by DOI or title. A reference that doesn't resolve is a hallucination/error finding.
- **Citation supports the claim (Step 15):** open the cited source and confirm it *supports* the sentence, not merely *mentions* the topic. Quote the relevant line from the source.
- **Manufactured gap (Step 5):** take any "first to / no prior work" assertion and search it directly. If contradicting prior work exists, the gap is overstated — quote the earlier work.
- **Novelty / prior art (Step 16):** search the core claim + method for the closest prior work; decide scooped, incremental, or genuinely novel.
- **Duplicate / salami publication & plagiarism (Step 15):** search distinctive sentences, the title, and the author list for prior versions. A preprint of the same work is fine; an *undisclosed* duplicate or self-plagiarized text block is a finding.
- **Contradiction with established results (Step 16):** search the headline result against the settled literature. A result that conflicts with well-replicated findings needs proportionally stronger evidence — flag if the paper doesn't provide it.

## Recording

For each check, keep: the **query**, the **source** (URL/DOI), and the **outcome** (confirmed / contradicted / not found). These populate the report's **Literature check** section and any finding's Source line.
