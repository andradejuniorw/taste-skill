# CLAUDE.md

Guidance for Claude Code when working **on this repository**. This is a repo of
agent instructions, so most changes here are prose edits to Markdown, not code.

## What this repo is

Taste Skill is a collection of portable **Agent Skills** that upgrade AI-built
interfaces: stronger layout, typography, motion, and spacing instead of
boilerplate-looking UIs. Some skills output code, others output only reference
images. They install via `npx skills add`, which scans the `skills/` folder.

Public repo, MIT licensed, with outside contributors. Treat every file as
user-facing documentation.

## Layout

```
skills/<skill-name>/SKILL.md   the 13 skills; each is one self-contained prompt
skills/stitch-skill/DESIGN.md  extra artifact: the DESIGN.md format that skill exports
skills/llms.txt                one-line summary per skill, machine-readable index
skill.sh                       bash registry mapping install alias -> SKILL.md path
README.md                      install instructions + the two skill tables
CHANGELOG.md                   SemVer-ish; experimental pre-releases iterate freely
research/laziness/             notes on LLM laziness (root-causes/, remediation/, findings/)
examples/, assets/             webp/png images referenced by the README
.github/copilot-instructions.md  same house style, addressed to GitHub Copilot
```

## SKILL.md contract

Every `skills/*/SKILL.md` opens with YAML frontmatter holding exactly two keys:

```yaml
---
name: design-taste-frontend
description: Anti-slop frontend skill for landing pages, portfolios, and redesigns...
---
```

`name` is the **install name** passed to `--skill`, and it is deliberately not
the folder name (folder `taste-skill` installs as `design-taste-frontend`).
`description` is long and keyword-dense on purpose: it is what an agent reads to
decide whether to load the skill. Body sections are numbered (`## 1.`, `### 9.G`)
so the prose can cross-reference itself.

Use `skills/taste-skill/SKILL.md` as the reference implementation.

## Adding or renaming a skill

A new skill is not done until all five touchpoints agree:

1. `skills/<folder>/SKILL.md` with valid frontmatter
2. `skill.sh` registry entry
3. `skills/llms.txt` one-line summary
4. `README.md` row in the implementation **or** image-generation table
5. `CHANGELOG.md` entry under `[Unreleased]`

Never change an existing `name:` without a CHANGELOG note. Install names are a
public API; `taste-skill-v1` exists solely because v1 had to stay reachable.

## House writing style

These rules govern both the UI the skills produce and the prose in this repo.
Full text in `.github/copilot-instructions.md`.

- **No generic UI.** No default SaaS templates. High contrast, strong
  typographic hierarchy, exact alignment.
- **Premium whitespace.** Proportional `clamp()` spacing over rigid padding.
- **Cinematic motion.** Never linear easing. Spring physics, e.g. `stiffness: 100, damping: 20`.
- **Complete implementation.** No placeholders, no `// TODO: add actual code here`.
- **No em-dashes.** `skills/taste-skill/SKILL.md` §9.G bans `—` outright and the
  README holds zero. Write hyphens. Legacy skills still carry some; do not add more.

## Commits

Conventional Commits with a scope, matching the existing log:

```
feat(skill): round-5 hardening from test-13/14/15
fix(stitch-skill): correct dead Google Stitch prerequisite link
docs(readme): add install name column so --skill matches frontmatter name
skills(imagegen-frontend-web): one image per section, composition variety
```

## Cautions

- Skill bodies are tuned against real test runs. Prefer sharpening an existing
  rule over adding a competing one; contradictory rules are worse than none.
- Do not rewrite a skill wholesale on a small request.
- The sponsor list and the crypto disclaimer in the README are maintained by the
  owner. Leave them alone unless asked.
