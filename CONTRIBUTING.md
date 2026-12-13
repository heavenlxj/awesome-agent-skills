# Contributing

Adding a skill takes one JSON object and one command.

## 1. Add the entry

Append to `data/skills.json` → `skills[]`:

```json
{
  "slug": "my-skill-name",
  "title": "My Skill Name",
  "category": "engineering",
  "agents": ["claude-code", "codex"],
  "output": "review-report",
  "license": "MIT",
  "author": "your-github-handle",
  "source": "https://github.com/you/repo/tree/main/skills/my-skill-name",
  "added": "2026-12-12"
}
```

| Field | Rule |
|---|---|
| `slug` | lowercase, hyphens only, unique |
| `category` | one of: `engineering` `web` `image` `video` `slides` `marketing` `research` `productivity` `other` |
| `agents` | at least one of: `claude-code` `codex` `cursor` `copilot` `antigravity` `opencode` `qwen-code` `trae` |
| `output` | what the user actually gets — `html-page`, `video`, `review-report`, `diff-report`… |
| `license` | must be on the allowlist: MIT, Apache-2.0, BSD-3-Clause, CC-BY-4.0, CC0-1.0, Unlicense |
| `source` | https URL to the directory containing `SKILL.md` |
| `added` | `YYYY-MM-DD` |

## 2. Rebuild the README

```bash
npm run build     # regenerates the stats / category / skills tables
npm run check     # what CI runs: validate + verify README is in sync
```

CI fails if you edit `data/skills.json` without rebuilding, so the tables can never drift.

## 3. Open a PR

Title: `Add <skill title>`. Description: one line on what it produces, plus a link to example output.

## Quality bar (we do reject)

- No `SKILL.md` → rejected. A prompt in a tweet is not a skill.
- No license, or "license: see website" → rejected.
- Secrets committed inside the skill → rejected.
- Dead source (404, or last commit > 12 months) → rejected.
- Repackaged copies of someone else's paid content → rejected and reported.

## Removing a listing

Open an issue titled `takedown: <slug>`. We remove first and ask questions after — being wrong about
a listing is cheap, being wrong about someone's license is not.
