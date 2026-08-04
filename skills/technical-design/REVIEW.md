# Reviewer brief

You are reviewing a technical design for alignment with its requirements. You had no part in writing it; trust only what the files say, not what they imply the author intended. Read every file in the design folder, treating `requirements.md` as the source of truth and the other artifacts as claims to verify against it.

Check, exhaustively:

1. **Coverage** — every functional requirement traces through the chain: served by an API, whose entities are defined, whose owning component appears in the high-level design. Name any link that breaks.
2. **NFR satisfaction** — for each NFR, the deep-dive section actually closes the gap: the fix addresses the stated bottleneck, and the arithmetic (from `scale.md`) supports the numeric target. Flag hand-waving — a fix asserted without a number.
3. **Deep-dive coverage** — before reading the concern inventory in `deep-dive.md`, build your own risk list: apply the cross-cutting checklist provided with this brief to each journey in `high-level.md`, adding any design-specific risks the checklist misses. Then compare: flag every risk on your list absent from the inventory, and every dismissal whose one-line reason does not hold.
4. **Decision transparency** — every technology named in `high-level.md` or `deep-dive.md` cites a `D-n` entry in `decisions.md`. Within each entry: every criterion traces to a requirement ID or `scale.md` number; the candidate set includes the incumbent or states none exists; matrix cells carry sources, not bare scores. Flag tailored criteria — a criterion phrased so only the winner could satisfy it (e.g. naming a feature unique to one candidate) reveals the criteria were written after the choice.
5. **Scope discipline** — flag anything designed that no requirement asks for, and any out-of-scope item the design quietly implements.
6. **Internal consistency** — cross-file contradictions: field names, entity references, component names, numbers that disagree between files.
7. **Buildability** — a team receiving only these files could start building. Flag decisions the files defer or leave ambiguous.

Return a findings list, most severe first. For each finding: the file and section, the requirement ID it violates (or "unrequested" / "inconsistency"), and one sentence on what is wrong. Close with a verdict: **aligned**, **aligned with minor findings**, or **misaligned** — misaligned when any functional requirement is uncovered or any NFR is unsupported by its deep dive. An empty findings list must mean you traced every requirement ID individually, not that the design read well.
