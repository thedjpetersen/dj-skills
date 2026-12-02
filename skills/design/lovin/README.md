# Lovin design-sharpening skills

Canonical skills distilled from Brian Lovin's **Crit** series: how to critique and polish a product UI
the way he does. Built from the videos (frame-by-frame + dual-model transcripts) and his written
critiques — see [SOURCES.md](SOURCES.md).

| Skill | Use it for |
|---|---|
| [lovin-design-crit](lovin-design-crit/SKILL.md) | **Entry point.** His Crit procedure: scope contract → intake → explore to the edges → annotated screenshots → report (Overview, three themes, Everything else) → one-view redesign → walkthrough → checkpoint. [TEMPLATE.md](lovin-design-crit/TEMPLATE.md) reproduces his report structure. |
| [lovin-hierarchy](lovin-hierarchy/SKILL.md) | Scope & containment, control placement, toolbar regrouping, navigation by jobs-to-be-done, context visibility, layout width & rhythm. |
| [lovin-visual-polish](lovin-visual-polish/SKILL.md) | Key lines, type roles, one-meaning color, signifiers (input vs. dropdown), button/dialog systems, warmth via radius/shadow/color/type. Measured specs in [REFERENCE.md](lovin-visual-polish/REFERENCE.md). |
| [lovin-interaction-polish](lovin-interaction-polish/SKILL.md) | Discrete targets & hover signifiers, oriented/additive flows, in-context dialogs, destructive actions, never dropping input, feedback & errors, fewer clicks, keyboard/focus. |

## The ideas in one screen

1. **Find the edges first.** Use every screen and every control before redesigning anything.
2. **Three themes, ranked by real confusion**; recommendations vs. "to taste"; every bug has a repro path,
   every nit has a reason.
3. **Scope is shown by containment.** One bounding box per scope; panels end where their influence ends;
   look for the one rectangle that fixes everything.
4. **Put things next to what they act on**, and weight them by how often the job happens.
5. **Always show where I am** — workspace, mode, step in a flow — especially before irreversible actions.
6. **Key lines.** One left edge, fixed metadata columns, accessories in the gutter.
7. **One color, one meaning.** Interactive color never on inert things; gray reads as disabled; red is
   danger.
8. **Interactive things look interactive without hover**, and different controls look different.
9. **Every nested action gets its own target.** The more specific target wins.
10. **Never drop user input; keep people in context;** show what you're about to destroy.

## Install

Symlink the skills you want into your agent's skills directory, e.g. for Claude Code:

```sh
for s in lovin-design-crit lovin-hierarchy lovin-visual-polish lovin-interaction-polish; do
  ln -s "$PWD/skills/design/lovin/$s" ~/.claude/skills/$s
done
```

`SOURCES.md` is referenced by relative path (`../SOURCES.md`); symlinking keeps those links working.
