# dj-skills

Personal collection of agent skills for Claude Code and other agents.

## Layout

Each skill lives in its own folder under `skills/`:

```
skills/
  <skill-name>/
    SKILL.md        # frontmatter (name, description) + instructions
    ...             # optional scripts, references, assets
```

## Usage

Symlink or copy a skill folder into `~/.claude/skills/` (or a project's `.claude/skills/`) to make it available.
