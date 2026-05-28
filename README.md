# claude-skills

[Claude Code](https://claude.com/claude-code) skills I've built. Each one is a small bundle of instructions (markdown + supporting files) that teaches Claude how to handle a recurring task.

## What's in here

| Skill | Purpose |
|---|---|
| [`product-os`](skills/product-os/) | A product decision operating system. Auto-triggers on critique requests ("review this flow", "pressure test this idea"), strategic decisions ("should we build X", "help me decide between A and B"), and pasted product artifacts (Figma links, PRDs, screenshots). Scales effort across 5 modes — from a 4-bullet gut check up to a 16-phase deep audit — and ends every response with a clear decision, not a hedged "it depends". |

## Using a skill

Skills install per-developer, not into the repos they're used in.

**One-time setup:**

```bash
git clone https://github.com/raphael007-fig/claude-skills.git ~/code/claude-skills
```

**In each repo you want to use a skill in:**

1. Add `.claude/skills` to `.gitignore`.
2. Symlink the skill into the target repo, e.g.:
   ```bash
   mkdir -p /path/to/target-repo/.claude/skills
   ln -s ~/code/claude-skills/skills/product-os /path/to/target-repo/.claude/skills/product-os
   ```
3. Inside Claude Code, the skill auto-triggers based on its description — no command to remember.

**To update:**

```bash
cd ~/code/claude-skills && git pull
```

See the [Claude Code skills docs](https://docs.claude.com/en/docs/claude-code/skills) for the full skill format.

## product-os — operating modes

| Mode | When | Output shape |
|------|------|--------------|
| **Lightweight** | Tactical micro-decisions, fast iteration | 4 bullets: opportunity, risk, next move, what NOT to overthink |
| **Rapid** | Quick critique, fast prioritization | Domain + 3–5 prioritized findings + recommendation |
| **Standard** | Real flow / PRD / design review | What's working + prioritized risks + strategic note + ship decision |
| **Deep Audit** | High-stakes, complex, adaptive products | 16-phase sequence (menu, not checklist) |
| **Defense** | Design crit / interview / stakeholder prep | Attack/defense Q&A + conviction line |

Design notes that govern the skill:
- **Match effort to stakes.** Over-auditing small decisions kills momentum; under-auditing big ones ships credibility-breaking work.
- **Clarity beats theater.** Prioritized findings > bloated essays. Sharp insights > recursive critique loops.
- **Protect conviction.** Great products often exclude some users intentionally. Don't critique originality out of the product.
- **Allow "do not build this"** as a valid conclusion at any mode.

## Status

v0.1.0 — draft. Built but not yet through the full eval loop. Feedback welcome.
