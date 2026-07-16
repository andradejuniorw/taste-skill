# CLAUDE.md

Guidance for AI assistants (Claude Code, Codex, Cursor, Copilot) working in this repository.

## What this repo is

**Taste Skill** is a collection of portable **Agent Skills** - self-contained
`SKILL.md` instruction files that upgrade AI-built frontends past generic,
templated "slop." It is a **content repository, not a software project**: there
is no application to run, no package to build, and no test suite. The deliverable
is the prose inside each `SKILL.md`. Editing those files well IS the work.

Skills fall into two families:

- **Implementation skills** output code (React/Vue/Svelte/vanilla) - e.g.
  `taste-skill`, `redesign-skill`, `minimalist-skill`, `brutalist-skill`.
- **Image-generation skills** output reference images only, no code - the three
  `imagegen-*` skills and `brandkit`.

Skills are consumed via the [`npx skills add`](https://github.com/vercel-labs/agent-skills)
CLI, or by copying a `SKILL.md` into a project or pasting it into an agent
conversation. They are framework-agnostic.

## Repository layout

```
skills/                  # All installable skills (npx scans THIS folder)
  <skill-folder>/
    SKILL.md             # The skill itself: YAML frontmatter + markdown body
  stitch-skill/
    DESIGN.md            # Extra: Stitch's exportable design-system format
  llms.txt               # One-line index of every skill (keep in sync)
research/                # Background writing that informs the skills
  laziness/              # "LLM Laziness" study: root-causes / findings / remediation
examples/                # Rendered output screenshots (.webp) referenced by README
assets/                  # Banner + logo images for the README
.github/
  copilot-instructions.md  # Global "anti-slop" rules Copilot auto-loads
  FUNDING.yml
skill.sh                 # Local bash registry: install-name -> SKILL.md path
README.md                # Human-facing catalog and install docs
CHANGELOG.md             # SemVer-ish history (taste-skill is the versioned unit)
LICENSE                  # MIT
```

There is no `package.json`, lockfile, CI build, or linter. Do not add a build
toolchain unless explicitly asked.

## The skills

| Folder | Install name (`--skill`) | Output |
| --- | --- | --- |
| `taste-skill` | `design-taste-frontend` | Code - **default**, v2 experimental |
| `taste-skill-v1` | `design-taste-frontend-v1` | Code - preserved original v1 |
| `gpt-tasteskill` | `gpt-taste` | Code - stricter GPT/Codex variant |
| `image-to-code-skill` | `image-to-code` | Code - generate refs, then implement |
| `redesign-skill` | `redesign-existing-projects` | Code - audit-first redesigns |
| `soft-skill` | `high-end-visual-design` | Code - soft/premium look |
| `output-skill` | `full-output-enforcement` | Behavior - bans truncation/placeholders |
| `minimalist-skill` | `minimalist-ui` | Code - editorial/Notion/Linear |
| `brutalist-skill` | `industrial-brutalist-ui` | Code - Swiss/mechanical |
| `stitch-skill` | `stitch-design-taste` | Code - Google Stitch compatible |
| `imagegen-frontend-web` | `imagegen-frontend-web` | Images only - website comps |
| `imagegen-frontend-mobile` | `imagegen-frontend-mobile` | Images only - mobile screens |
| `brandkit` | `brandkit` | Images only - brand boards |

## Critical convention: folder name != install name

The value users pass to `npx skills add --skill "<x>"` is the **`name:` field in
the `SKILL.md` frontmatter**, NOT the folder name. For example the folder
`taste-skill` installs as `design-taste-frontend`. This distinction is the single
most common source of confusion (see README commit history, issue #28).

When you touch a skill's identity, these must stay consistent:

1. `skills/<folder>/SKILL.md` frontmatter `name:`
2. `skill.sh` registry entry
3. `skills/llms.txt` line
4. The README `## Skills` table (Install name column)

## SKILL.md anatomy

Every skill file is:

```markdown
---
name: <install-name>
description: <one dense paragraph the agent uses to decide when to load this skill>
---

# <Title>

...markdown body: rules, tables, dials, code skeletons, pre-flight checks...
```

Frontmatter carries only `name` and `description`. The `description` is
load-bearing - agents route on it, so make it specific and keyword-rich rather
than vague. Bodies range from ~50 lines (`output-skill`) to ~1200 lines
(`taste-skill`, the flagship, which uses numbered sections `## 0` … `## 14` plus
appendices).

The flagship `taste-skill` is built around three **dials** set per project:
`DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY` (1-10 each). Never rename
these or invent aliases like `LAYOUT_VARIANCE` - other sections cross-reference
the exact names.

## House style (applies to skill content AND your own edits)

These rules come from `.github/copilot-instructions.md` and the skills
themselves. Follow them when writing or editing skill prose:

- **Hard em-dash ban.** No `—` characters anywhere in skill content. Use a hyphen
  (`-`) or restructure. This is the most-violated and most-enforced rule in the
  repo (see CHANGELOG: em-dashes were purged 177 -> 6, the remainder being
  intentional references to the rule). This CLAUDE.md follows the same rule.
- **No placeholders.** No `// TODO: implement`, no truncated code, no "rest stays
  the same." Ship complete implementations. `output-skill` exists solely to
  enforce this.
- **Anti-slop defaults.** Skills should steer agents away from AI tells: purple
  gradients, centered hero over dark mesh, three equal feature cards, generic
  glassmorphism, Inter + slate-900, linear easing. Motion should use spring
  physics, not linear.
- **Prefer official design systems** over reinvented CSS when a brief calls for
  Material / Fluent / Carbon / Polaris / GOV.UK / USWDS / Radix / shadcn / etc.

## Making changes

- **Adding a skill:** create `skills/<folder>/SKILL.md` with valid frontmatter,
  then register it in all four places listed under "folder name != install name."
  `npx skills add` discovers it automatically once it lives under `skills/`.
- **Editing an existing skill:** edit its `SKILL.md` in place. If the change is
  user-visible behavior or identity, update `README.md`, `llms.txt`, and
  `CHANGELOG.md` to match.
- **Versioning:** `taste-skill` is the versioned unit. `CHANGELOG.md` tracks its
  history (SemVer-ish: experimental pre-releases iterate freely, stable releases
  lock the API). v2 is the current experimental default; v1 is frozen in
  `taste-skill-v1` for backward compatibility - do not fold v1-specific changes
  back into it casually.
- **Research:** `research/` is reference material. It informs skill rules but is
  not installed. Cite it when a rule needs justification.

## Verifying your work

There is nothing to compile or test. Instead:

1. Confirm frontmatter is valid YAML with both `name` and `description`.
2. Confirm the `name:` matches `skill.sh`, `llms.txt`, and the README table.
3. Grep for stray em-dashes in any file you edited: `grep -n '—' <file>`.
4. Read the prose back as if you were the consuming agent - is every rule
   actionable and unambiguous?

`skill.sh` is a convenience lookup, not a validator:
`source ./skill.sh <install-name>` prints the path to that skill's `SKILL.md`.

## Commits & PRs

Commit messages follow Conventional Commits with a scope, matching existing
history:

- `feat(skill): ...`, `fix(stitch-skill): ...`, `docs(readme): ...`,
  `skills(imagegen-frontend-web): ...`

Keep PRs focused on one skill or concern. When a change alters a skill's install
name, description, or capability, update the README table, `llms.txt`, and
`CHANGELOG.md` in the same PR so the catalog never drifts from reality.
