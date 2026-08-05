# Noehub Factory Skills

Agent skills following the [Agent Skills standard](https://agentskills.dev) (`SKILL.md`), compatible with Claude Code, Codex, and Cursor.

## Skills

- **[technical-design](./skills/technical-design/SKILL.md)** — Go from product requirements to a design you can defend: every architectural decision traces back to a requirement, technology choices are justified against explicit criteria rather than habit, and misalignment is caught in review before any code is written. Under the hood: a staged, gated pipeline (Requirements → Scale → Entities → APIs → High-level Design → Deep Dive) with ADR-style selection and a clean-room review pass.
- **[adversarial-review](./skills/adversarial-review/SKILL.md)** — Learn how your idea, design, document, or theory fails before reality teaches you — and walk away with a plan, not a pile of criticism: every weakness comes with a severity, a failure mechanism, a test that would decide it, and a fix, ending in a robustness verdict for the decision at stake. Under the hood: four modes matched to the artifact type and a universal eight-step protocol, from steelman to update rule.
- **[review-research-paper](./skills/review-research-paper/SKILL.md)** — Referee a paper (pdf, docx, txt, markdown, or a link) the way a careful reviewer should: read the evidence before the authors' narrative, hold every claim to its own wording, and anchor each finding to a verbatim source excerpt — designed to catch data embellishment and reviewer-bias exploitation. Under the hood: a triage-gated pipeline with Core/Deep effort tiers, a literature-search layer for novelty and citation checks, defined severities, a strengths/acceptance-bar pass, and a revision-round loop, producing a comprehensive review report.

## Install

### skills.sh installer (Claude Code, Codex, Cursor, and other harnesses)

```bash
npx skills@latest add Nutastray/noehub-factory-skills
```

Pick the skills and the agents to install them on.

### Claude Code plugin

```
/plugin marketplace add Nutastray/noehub-factory-skills
/plugin install noehub-factory-skills@noehub
```

### Manual (local symlinks)

Each tool discovers skills in its home directory; symlink the skill folder into each:

```bash
ln -s "$(pwd)/skills/technical-design" ~/.claude/skills/technical-design   # Claude Code
ln -s "$(pwd)/skills/technical-design" ~/.codex/skills/technical-design    # Codex (Cursor also reads this)
ln -s "$(pwd)/skills/technical-design" ~/.agents/skills/technical-design   # Agent Skills standard dir
```

## Layout

```
skills/<skill-name>/
  SKILL.md            # entry point: frontmatter (name, description) + workflow
  *.md                # progressively disclosed reference files
  agents/openai.yaml  # Codex display metadata
.claude-plugin/       # Claude Code plugin + marketplace manifests
```
