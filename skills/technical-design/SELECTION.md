# Selection protocol

The ordering is the whole defence: each step is committed before the next begins, so the criteria stay independent of the candidates they will judge. When only one option satisfies a hard constraint, skip the protocol and record the decision with that one-line reason.

Run the steps in order, writing each into the `decisions.md` entry as you go:

1. **Criteria first.** Derive 3–6 decision criteria before naming any candidate. Each criterion traces to a requirement ID or a `scale.md` number and is marked **hard** (eliminates) or **soft** (compares). A criterion that traces to nothing is taste — drop it.
2. **Survey.** Assemble 2–4 genuine candidates. The incumbent — whatever the repo or team already runs for this slot — is always a candidate when one exists; new technology must beat it on a criterion, and operational familiarity counts in its favour. Where a candidate's capabilities exceed what you reliably know, verify against primary sources — official docs, published benchmarks — and delegate to the `research` skill when the survey is substantial. Every candidate must have a real path to winning; a candidate you can already argue against on every criterion is a strawman, so find a real one or record the selection as constraint-forced.
3. **Compare.** Fill the matrix: candidates × criteria, each cell a fact with its source. Hard criteria eliminate first; soft criteria decide among survivors.
4. **Decide.** One sentence: chose X over <runner-up> because <criterion>, accepting <cost>. A decision whose accepted cost is empty is under-analysed — every real choice gives something up.
