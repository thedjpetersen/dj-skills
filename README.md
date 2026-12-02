# dj-skills

Personal collection of agent skills for Claude Code and other agents.

## Layout

Skills are grouped by domain. Each skill lives in its own folder with a `SKILL.md`:

```
skills/
  <domain>/
    <collection>/
      <skill-name>/
        SKILL.md        # frontmatter (name, description) + instructions
        ...             # optional references, templates, scripts
```

## Skills

### Design

- [`design/lovin`](skills/design/lovin/README.md) — design-sharpening skills distilled from Brian Lovin's
  Crit series:
  - `lovin-design-crit` — run a full product design critique (entry point)
  - `lovin-hierarchy` — scope, layout, navigation, toolbars
  - `lovin-visual-polish` — key lines, type, color semantics, signifiers, warmth
  - `lovin-interaction-polish` — targets, flows, dialogs, destructive actions, feedback

## Usage

Symlink or copy a skill folder (the one containing `SKILL.md`) into `~/.claude/skills/` (or a project's
`.claude/skills/`) to make it available.
