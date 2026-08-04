# Noehub Factory Skills

Agent skills following the [Agent Skills standard](https://agentskills.dev) (`SKILL.md`), compatible with Claude Code, Codex, and Cursor.

## Skills

- **[technical-design](./skills/technical-design/SKILL.md)** — Build a technical design from product requirements through a staged, gated pipeline: Requirements → Scale → Entities → APIs → High-level Design → Deep Dive. Each stage produces one artifact and ends on a checkable gate; technical selections follow an ADR-style criteria-first protocol; a clean-room subagent reviews the finished design for requirement alignment.
- **[adversarial-review](./skills/adversarial-review/SKILL.md)** — Adversarial review that exposes fragility in an artifact before reality does. Four modes match the artifact type (ideas, systems, documents, theories); a universal eight-step protocol steelmans the artifact, extracts load-bearing assumptions, hunts disconfirming evidence, and converts every criticism into a test, revision, or decision constraint.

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
