# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this repo is

**Taste Skill** is a collection of portable **Agent Skills** ("anti-slop" frontend design instructions) distributed as Markdown. It ships 13 skills that steer coding agents (Claude Code, Codex, Cursor, Copilot) and image generators toward premium-looking UI instead of generic AI boilerplate.

Site: [tasteskill.dev](https://tasteskill.dev) · License: MIT © Leonxlnx

**This is a prompt-engineering content repo, not a software project.** Critical consequences:

- There is **no `package.json`, no build step, no test suite, no CI** (`.github/workflows/` does not exist).
- The deliverable is Markdown prose. "Correctness" means an agent reading the file behaves better, which is verified by **manual production testing**, not automated assertions.
- Do not add tooling, linters, or a build pipeline unless explicitly asked. Do not scaffold a Node project here.

## Repository layout

```
skills/                     # every skill lives here (npx skills add scans this folder)
  <skill-folder>/SKILL.md   # the skill itself, YAML frontmatter + Markdown body
  stitch-skill/DESIGN.md    # extra: example DESIGN.md export format for Google Stitch
  llms.txt                  # one-line summary per skill (machine-readable index)
skill.sh                    # bash helper: maps a short key -> SKILL.md path
research/                   # background writing that justifies the rules
  laziness/                 # root-causes/, remediation/, findings/
.github/
  copilot-instructions.md   # GitHub Copilot auto-reads this; repo-wide anti-slop rules
  FUNDING.yml
assets/, examples/          # README banner, logo, screenshots of output
README.md, CHANGELOG.md, LICENSE
```

## The skill catalog

Two classes of skill, and the distinction matters:

- **Implementation skills** output code.
- **Image-generation skills** output reference images only and must never write code.

**The folder name is not the install name.** The install name is the `name:` field in the SKILL.md frontmatter, and it is what users pass to `--skill`. Keep this table in mind when editing:

| Folder | Install name (`name:` in frontmatter) | `skill.sh` key | Class |
| --- | --- | --- | --- |
| `taste-skill` | `design-taste-frontend` | `taste-skill` | code (default, v2 experimental) |
| `taste-skill-v1` | `design-taste-frontend-v1` | `taste-skill-v1` | code (legacy, frozen) |
| `gpt-tasteskill` | `gpt-taste` | `gpt-taste` | code |
| `image-to-code-skill` | `image-to-code` | `image-to-code-skill` | code + images |
| `redesign-skill` | `redesign-existing-projects` | `redesign-skill` | code |
| `soft-skill` | `high-end-visual-design` | `soft-skill` | code |
| `minimalist-skill` | `minimalist-ui` | `minimalist-skill` | code |
| `brutalist-skill` | `industrial-brutalist-ui` | `brutalist-skill` | code |
| `output-skill` | `full-output-enforcement` | `output-skill` | behavioral |
| `stitch-skill` | `stitch-design-taste` | `stitch-skill` | code (Google Stitch) |
| `imagegen-frontend-web` | `imagegen-frontend-web` | same | images only |
| `imagegen-frontend-mobile` | `imagegen-frontend-mobile` | same | images only |
| `brandkit` | `brandkit` | same | images only |

Note the `gpt-tasteskill` folder / `gpt-taste` key mismatch. It is intentional and load-bearing; do not "fix" it.

### Versioning of the flagship skill

`skills/taste-skill/` is **v2 (experimental)** and is the default install. `skills/taste-skill-v1/` preserves the original v1 verbatim for backward compatibility.

- v1 is **frozen**. Do not add rules, tighten bans, or "improve" it. Its entire purpose is byte-stable behavior.
- v2 iterates freely until v2.0.0 stable. Breaking changes (renaming the install name, removing sections) get batched and called out in `CHANGELOG.md`.

## Adding or renaming a skill: keep four places in sync

A new skill or a renamed install name touches **four** registries. Missing one silently breaks discovery:

1. `skills/<folder>/SKILL.md` - the frontmatter `name:` and `description:`.
2. `skill.sh` - add an entry to the `SKILLS` associative array.
3. `skills/llms.txt` - add a one-line `<key>: <summary>` row (keyed by `skill.sh` key, not install name).
4. `README.md` - add a row to the correct table (implementation vs. image-generation), plus a bullet in the "Which one should I use?" section.

Then note the change in `CHANGELOG.md`.

There is no automated check for drift between these four. Verify by hand.

## SKILL.md anatomy

Every skill is frontmatter + Markdown body:

```markdown
---
name: design-taste-frontend
description: Anti-slop frontend skill for landing pages, portfolios, and redesigns. ...
---

# Skill Title
...
```

Frontmatter rules:

- Exactly two keys: `name` and `description`. Nothing else.
- `description` is the **trigger surface**. An agent decides whether to load the skill from this text alone. Write it dense with concrete trigger words and hard constraints (e.g. "This skill generates images only. It does not write code."). Long descriptions are normal and correct here; several run 4+ lines.
- `name` must match what the README and `llms.txt` claim.

Body conventions vary by size. The flagship `skills/taste-skill/SKILL.md` (~1200 lines) is the reference architecture:

- Numbered top-level sections `## 0.` through `## 14.`, subsections `### 4.7`, then `# APPENDICES` with `## Appendix A/B/C`.
- Sections are **cross-referenced by number** ("see Section 11", "Section 9.G"). Renumbering a section means updating every reference to it. Prefer appending over renumbering.
- Ends with `## 14. FINAL PRE-FLIGHT CHECK`, a long `- [ ]` checklist the agent must run before shipping. New hard rules should generally gain a matching checklist line.
- Global config variables are exact names: `DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY` (baseline `8 / 6 / 4`). Never invent aliases like `LAYOUT_VARIANCE` or `ANIM_LEVEL`.

Smaller skills (`output-skill` at 49 lines, `minimalist-skill` at 85) use plain unnumbered headings. Match the file you are editing rather than imposing the flagship structure on a short skill.

### The Block Library is a contract, not code

`skills/taste-skill/SKILL.md` §12 specifies a `skills/taste-skill/blocks/<category>/<name>.md` tree with required frontmatter (`dial_compatibility`, `when_to_use`, `not_for`, `stack`) and eight required body sections.

**That directory does not exist yet.** §12 is a schema awaiting implementations. If you add blocks, follow the schema exactly: one block per file, standalone, and each must pass the §14 pre-flight check. Do not freelance a different shape.

## Writing style rules for this repo

These are enforced in the *content*, and the repo's own prose follows them too:

- **No em-dashes (`—`).** Use a hyphen (`-`) or restructure. This is the single most-emphasized rule in the flagship skill (§9.G) and was purged repo-wide (177 → 6 in one commit). The few survivors in `taste-skill/SKILL.md` are intentional quotations of the banned character inside the rule itself. Older skills (`stitch-skill`, `imagegen-frontend-web`) still carry em-dashes and have not been swept yet; do not introduce new ones.
- Write **hard, mechanical, checkable rules**, not vibes. "Navigation on ONE line at desktop, height ≤ 80px" beats "keep nav tidy." Prefer countable thresholds an agent can self-audit.
- State bans as bans, with the concrete failing example inline (`00 / INDEX`, `Field study no. 12 · Ines Caetano`, `Quietly in use at`). The specific example is what makes the ban stick.
- Label honestly. When a skill approximates something proprietary (see Appendix C, Apple Liquid Glass), say it is an approximation rather than implying an official package exists.
- Ground claims in real sources. Appendix A holds real install commands, Appendix B real canonical doc links. Do not invent package names or versions.

## Development workflow

There is nothing to install, build, or run. Editing is direct.

Inspect a skill path via the helper. Note `skill.sh` is committed mode `644`, so it is **not executable**. Invoke it through bash (or `source` it, as its own usage string suggests):

```bash
bash skill.sh                 # usage + list of the 13 available keys
bash skill.sh taste-skill     # -> skills/taste-skill/SKILL.md
```

How users consume the repo (useful context when editing):

```bash
npx skills add https://github.com/Leonxlnx/taste-skill                                # all skills
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend" # one, by install name
```

Skills can also be copied into a project or pasted straight into a ChatGPT / Codex conversation, so **each SKILL.md must stand alone**. Never make one skill depend on another file in this repo being present.

### How changes get validated

The real loop is empirical, and the commit history shows it: build pages with a candidate skill across several models, collect the recurring failure modes ("Tells"), then harden the skill against them. Commits like `feat(skill): round-5 hardening from test-13/14/15 + test-16/17/18 (all Opus 4.7)` are the pattern.

When you tighten a rule, prefer to say *what production failure motivated it*. `CHANGELOG.md` documents rationale, not just the diff, and that convention is worth preserving.

## Commit and PR conventions

Conventional Commits with a scope naming the touched area:

```
feat(skill): round-5 hardening from test-13/14/15 + test-16/17/18
fix(stitch-skill): correct dead Google Stitch prerequisite link
docs(readme): add install name column so --skill matches frontmatter name (fixes #28)
skills(imagegen-frontend-web): hard ban on default left-text / right-image hero
docs: rebrand v1.5 -> v2 (experimental) across CHANGELOG, README, llms.txt
```

Observed scopes: `feat(skill)`, `fix(<skill-folder>)`, `docs(readme)`, `docs`, and `skills(<skill-folder>)` for rule changes inside a specific skill. Use `->` rather than `→` or an em-dash in subjects.

Work lands via pull request against `main`.

## Things to be careful about

- **Do not edit `skills/taste-skill-v1/`.** It is a compatibility snapshot.
- **Do not renumber flagship sections.** Cross-references are by number and break silently.
- **Do not add em-dashes** anywhere, including commit messages and README prose.
- **Do not let an image-generation skill start emitting code**, or vice versa. The class boundary is stated in each description and users rely on it.
- **Do not add build tooling** to a Markdown-only repo.
- Respect §13 **OUT OF SCOPE** in the flagship skill: dashboards, data tables, multi-step forms, code editors, native mobile, and realtime collab UIs are deliberately excluded. Do not quietly expand scope into them.
- `README.md` carries a sponsor list and a crypto disclaimer. Leave both intact when editing surrounding sections.

## Companion repository

This session may also mount `andradejuniorw/claude`, which currently contains only a stub `README.md`. It has no code to document; all substantive work belongs in `taste-skill`.
