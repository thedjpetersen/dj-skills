# dj-skills

Agent skills I use with Claude Code and other agents. Each skill is a folder containing a `SKILL.md`. The
agent reads the skill's `description` to decide when to load it, then follows the instructions inside.

## Quick start

```sh
git clone https://github.com/thedjpetersen/dj-skills.git ~/code/dj-skills
cd ~/code/dj-skills

# Install every skill (symlinks, so `git pull` updates them)
mkdir -p ~/.claude/skills
for dir in skills/*/*/*/; do
  ln -sfn "$PWD/$dir" ~/.claude/skills/"$(basename "$dir")"
done
```

Start a new Claude Code session afterwards. Skills load automatically when a request matches their
description, or you can invoke one by name, e.g. `/lovin-design-crit`.

To install a skill for a single project, link it into that project's `.claude/skills/` folder instead.

## Skills

### Design: Lovin

Design critique and polish skills distilled from Brian Lovin's **Crit** series: five recorded product
critiques plus his written reports, analyzed frame by frame and transcribed with two speech models. See
[skills/design/lovin](skills/design/lovin/README.md) for the full overview and
[SOURCES.md](skills/design/lovin/SOURCES.md) for provenance.

| Skill | What it does | Try asking |
|---|---|---|
| [`lovin-design-crit`](skills/design/lovin/lovin-design-crit/SKILL.md) | **Entry point.** Runs his full Crit: explore the product to its edges, write a design health report (Overview, three ranked themes, everything else), and redesign one view. | "Crit our onboarding flow" · "Write a design review of these screenshots" |
| [`lovin-hierarchy`](skills/design/lovin/lovin-hierarchy/SKILL.md) | Scope and containment, control placement, toolbar regrouping, navigation by jobs-to-be-done, page width and rhythm. | "This toolbar is cluttered, regroup it" · "Rethink our sidebar nav" |
| [`lovin-visual-polish`](skills/design/lovin/lovin-visual-polish/SKILL.md) | Key lines, type roles, one meaning per color, signifiers that work without hover, button and dialog systems, warmth. | "Make this feel less enterprise" · "Polish this list view's CSS" |
| [`lovin-interaction-polish`](skills/design/lovin/lovin-interaction-polish/SKILL.md) | Discrete click targets, oriented flows, in-context dialogs, safe destructive actions, feedback and errors, fewer clicks, keyboard. | "Review the delete flow" · "Why do users get lost in this wizard?" |

The skills cross-reference each other: the crit uses the other three skills to judge what it finds, and each
polish skill also works on its own for a focused pass.

## Layout

```
skills/
  <domain>/                 # e.g. design
    <collection>/           # e.g. lovin: one source or author
      README.md             # collection overview
      SOURCES.md            # where the material came from
      <skill-name>/
        SKILL.md            # frontmatter (name, description) + instructions
        ...                 # optional templates, references, examples
```

## Adding a skill

1. Create `skills/<domain>/<collection>/<skill-name>/SKILL.md`. The frontmatter `name` must match the
   folder name.
2. Write a `description` that says what the skill does **and** when to use it. This is the only text the
   agent sees before it decides to load the skill.
3. Keep `SKILL.md` focused. Move long references, templates, and examples into sibling files and link them.
4. Cite the source material in the collection's `SOURCES.md`.
5. Add the skill to the table above.

Working material such as downloaded media, transcripts, and frames goes in `.work/`, which is gitignored.
