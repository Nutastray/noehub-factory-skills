# Adversarial Review Templates

Use the full report template by default. Use the fast template when the user asks for a quick pass.

## Full report template

```markdown
## Adversarial Review Report

**Artifact:**
[Name / owner / version / date]

**Artifact Type:**
[Idea / Design / Document / Theory / Mixed]

**Review Mode(s):**
[Mode A / B / C / D]

**Decision Context:**
[What decision depends on this artifact?]

**Steelman Summary:**
[3–6 sentence strongest fair summary]

**Robustness Verdict:**
[Not Robust / Conditionally Robust / Robust Under Stated Assumptions]

**Top-Line Judgment:**
[One short paragraph]

### Load-Bearing Assumptions

1. [Assumption]
2. [Assumption]
3. [Assumption]

### Strongest Alternatives or Rival Explanations

1. [Alternative]
2. [Alternative]

### Major Findings

**Finding 1**
- **Title:**
- **Severity:**
- **What fails:**
- **Why it matters:**
- **Failure path / rival explanation:**
- **Evidence or reasoning:**
- **Required test:**
- **Required fix / mitigation:**

[Repeat for each major finding]

### Boundary Conditions

- [Where the artifact may work]
- [Where it may fail]
- [What remains unknown]

### Required Before Approval

- [Test]
- [Revision]
- [Mitigation]

### Update Rule

I would become **more confident** if:
- [X]
- [Y]

I would recommend **rejection or redesign** if:
- [X]
- [Y]
```

## Fast template

```markdown
## Fast Adversarial Review

**Steelman:**
[Best short summary]

**Main Robustness Risk:**
[Most important issue]

**Why It Matters:**
[Downside]

**Failure Path / Rival Explanation:**
[Mechanism]

**Required Test or Evidence:**
[What would decide it]

**Recommendation:**
[Proceed / revise / redesign / reject]
```
