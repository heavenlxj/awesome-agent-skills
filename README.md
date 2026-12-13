<div align="center">

# Awesome Agent Skills

**A curated list of installable, license-clear skills for Claude Code, Codex, Cursor and friends.**

<!-- BEGIN:STATS -->
**3** skills · **1** categories · **3** agents covered · last updated 2026-12-12
<!-- END:STATS -->

[Why this list](#why-this-list) · [Quick start](#quick-start) · [All skills](#all-skills) · [Submit a skill](#submit-a-skill) · [Ethics & licenses](#ethics--licenses)

</div>

---

## Why this list

Every agent-skill list on GitHub today has the same three problems:

1. **Links rot.** A "skill" is a blog post three months later — no SKILL.md, no version, no install path.
2. **Licenses are missing.** You can't put code in your repo if nobody said you could.
3. **Nobody says what it produces.** "AI skill for landing pages" tells you nothing — show me the output.

This list only accepts entries that pass a mechanical check: a real `SKILL.md`, an explicit license,
a maintained source, and a stated output. Everything here is validated by CI on every PR.

## Quick start

Skills are plain folders with a `SKILL.md`. Drop one into your agent's skills directory:

```bash
# Claude Code
git clone <skill-repo> ~/.claude/skills/<skill-name>

# Codex / Cursor / others: point your agent at the folder and ask it to read SKILL.md
```

Or browse the marketplace version with previews and live demos:
**[skillora.studio](https://skillora.studio)**

## Categories

<!-- BEGIN:CATEGORIES -->
| Category | Skills | Jump |
|---|---:|---|
| Engineering | 3 | [browse](#engineering) |
<!-- END:CATEGORIES -->

## All skills

<!-- BEGIN:SKILLS -->
### Engineering (3)

| Skill | Works with | Output | License |
|---|---|---|---|
| [API Contract Diff](https://github.com/heavenlxj/agent-skills-engineering/tree/main/skills/api-contract-diff) | Claude Code, Codex, Cursor | diff-report | MIT |
| [Flaky Test Triage](https://github.com/heavenlxj/agent-skills-engineering/tree/main/skills/flaky-test-triage) | Claude Code, Codex, Cursor | triage-report | MIT |
| [SQL Migration Review](https://github.com/heavenlxj/agent-skills-engineering/tree/main/skills/sql-migration-review) | Claude Code, Codex, Cursor | review-report | MIT |
<!-- END:SKILLS -->

## Submit a skill

Open a [new submission issue](../../issues/new?template=submit-skill.yml). To be merged, a skill must:

- [ ] Ship a `SKILL.md` with frontmatter (`name`, `description`) and concrete instructions
- [ ] Declare a license from our allowlist (MIT, Apache-2.0, BSD-3-Clause, CC-BY-4.0, CC0-1.0, Unlicense)
- [ ] Be installable without credentials baked in (secrets go in env vars, never in the skill)
- [ ] State what it outputs (a file, a report, a video, an HTML page…)
- [ ] Come from a maintained source (repo updated in the last 12 months)

No listing fees, no affiliate links, no "sponsored" slots. Ordering is by category, then title.

## Ethics & licenses

- This repo is an **index**, not a redistribution. Each skill stays in its own repo under its own license.
- We never re-host someone else's skill content. If a skill's license forbids redistribution, this list links to it and nothing more.
- The index data itself is CC-BY-4.0; the build scripts are MIT.
- Spotted a listing that violates a license? Open an issue with the word `takedown` — we remove first, discuss second.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Adding an entry = one JSON object + `npm run build` + PR.

## License

- Build scripts / CI: **MIT**
- `data/skills.json`: **CC-BY-4.0**
- Each linked skill: its own license (shown in the table)
