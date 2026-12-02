---
name: lovin-hierarchy
description: Brian Lovin's rules for structure — make each control's scope obvious through containment, place actions next to what they act on, regroup overloaded toolbars by function, weight navigation by users' jobs-to-be-done, keep the current workspace/mode visible, and fix page width and section rhythm. Use when reviewing or redesigning layout, navigation, sidebars, toolbars, headers, settings, or information architecture, or when a UI feels cluttered, flat, or hard to scan.
---

# Lovin: hierarchy, scope, and navigation

The test for every control is whether its position tells you what it affects. Brian's goal: "It's really
clear what is affecting what, what is a parent of what… what is a sibling of what" (Placemark 03:02).

Citations point to [../SOURCES.md](../SOURCES.md). Worked before → after cases are in
[EXAMPLES.md](EXAMPLES.md).

## Questions he asks

- What is a parent of what, and what is a sibling of what?
- Does this panel affect anything above it or beside it? If not, why does it extend there?
- Why do people show up here in the first place? What are they trying to accomplish?
- Is this control really more important than everything else on the page? Its size, position, and
  placement claim that it is.
- Which newsletter, workspace, or project am I acting in right now? Can I tell without visiting Settings?
- If I'm going to click, what will it do?

## Scope and containment

1. **Give each scope its own bounding box.** App/account, document, editor, and canvas each get a
   separate bar or region. "These two things apply at different scopes, but they're placed in the same
   bounding box" (Placemark 03:25).
2. **End a panel where its influence ends.** A properties panel that only affects the canvas starts
   below the toolbar, not at the top of the window (Placemark 04:10).
3. **Look for the one-rectangle fix before redesigning piecemeal.** "There's one rectangle that needs to
   move to fix this whole problem" (Placemark 03:46).
4. **Don't seat a parent among its children.** Sizzy's project owns the notes and to-dos, yet it sat in
   the same row as them, "looking like a sibling." Lift it to where it scopes everything else
   (Sizzy 04:15).
5. **Put the scoping context first, at the top left.** It is "the first thing you see to provide context
   for all the controls that will come later" (Sizzy 04:34).
6. **Split identities into separate controls.**
   - Put the org or workspace switcher at the top and the user's menu (profile, billing, log out) in the
     avatar or the footer.
   - An entry point must land where its label says. Outline's combined cell opened *personal* settings
     (Outline 10:38).

## Placement

7. **Put each control next to the object it acts on.**
   - Back/forward goes beside the URL. Near the traffic lights it read as app navigation (Sizzy 04:55).
   - Undo/redo goes in the editor toolbar. In the app menu it sat next to Open and Export (Placemark
     06:38).
   - Load simulation goes beside the URL, because it answers "How do I want this specific URL to load?"
     (Sizzy 08:18).
   - Per-record actions must not look like global navigation (LACRM 03:45).
8. **Place actions at the workflow step where people need them.** Import and paste belong next to
   "Create map" on the index page, not inside an editor the user has already opened (Placemark Notion).
9. **Take settings out of content panels.** "Kill the visual tab" moved per-map settings into the
   Menu (Placemark 04:23–07:27).
10. **Strip each input back to its own concern.** The URL field went from ten inline icons to two
    (Sizzy 05:32).
11. **Borrow conventions from the platform and the category.** Bookmarks sit near the URL, as in a
    browser. On macOS, settings and help live in the menu bar (Sizzy 05:55, 08:35).

## Toolbars

12. **Inventory first, then regroup by function.** The logical groups are already there, hidden in the
    clutter (Sizzy 02:52).
13. **Give each region one job.**
    - Top toolbar: app-level controls and navigation.
    - Second toolbar: how the canvas looks.
    - Side rail: dev tools and plugins.
    (Sizzy 03:31, 06:04.)
14. **Order toolbars by persistence.** Persistent primary modes go on the left, selection-dependent
    actions in the center, and persistent secondary actions on the right (Placemark 06:25).
15. **Make the current mode readable at a glance.** Give the active tool a solid brand-colored state
    (Placemark 06:07).
16. **Fuse related controls into one bordered group.** Examples: back/forward, the three URL-loading
    dropdowns, help with settings. Visually couple any control that changes another, such as a
    search-mode dropdown touching its input (Sizzy; Placemark Notion).
17. **Keep most chrome icon-only, and label the few features that are important but buried.** Sizzy's
    only labeled buttons were the project and Studio (Sizzy 09:01).
18. **Remove stacked navigation layers** (tabs over a row over tabs). Go icon-only only if the product
    already does it somewhere and tooltips exist, and call it a trade-off (Sizzy 09:27–10:42).

## Navigation and jobs-to-be-done

19. **Weight each control by how often its job happens.** A full-width search bar on every page claims to
    be the most important thing, "and I'm not sure that's true" (Buttondown 02:41). Demote it to an icon
    that expands inline.
20. **Earn global persistence.** Persistent chrome should serve only the 1–2 most frequent jobs. Make an
    opinionated call and promote those to top-level tabs (Buttondown 08:43).
21. **Don't hide all navigation in one menu.** Needing two clicks for everything is tedious (Buttondown
    03:22).
22. **Group navigation by the user's mental model, not by implementation.**
    - Sent emails belong under Writing.
    - Sharing has nothing to do with subscribers.
    - Account items belong in one place.
    (Buttondown 03:54–04:40.)
    A good default grouping is core functionality, then user/account, then secondary items like docs,
    support, and feedback (Placemark Notion).
23. **Order sub-navigation by lifecycle.** Left to right is time: Drafts → Scheduled → Sent. Add counts so
    users can see where their work is (Buttondown 09:02).
24. **Provide one global primary action for the core creation job**, and allow only one primary per
    view. Buttondown got "+ New email" at the top right (Buttondown 10:18).
25. **Land users on their work in progress, not on a blank form** (Buttondown 10:37).
26. **Give focused tasks a focused shell.** Back and title on the left, the next step on the right, and
    no global navigation (Buttondown 11:23).
27. **Keep reference material beside the work.** Use a collapsible sidebar, not dropdowns the user has to
    reopen (Sizzy 13:40). Extend an existing pattern such as tabs rather than popping out a window
    (Sizzy 16:44).
28. **Keep positions stable across modes, and keep the controls each mode still needs.** Studio kept the
    URL bar (Sizzy 19:38–20:09).
29. **Lay out in reading order.** Context, then display, then reference, flowing from top left to bottom
    right (Sizzy 17:07).

## Context visibility

30. **Always show the current context, especially right before an irreversible action.** "Which
    newsletter am I sending this to?" (Buttondown 05:36).
    - The switcher marks the active item with a ✓.
    - Context ranks above search (Buttondown 05:58).
31. **Make context switches obvious.** When the sidebar becomes Settings, replace the profile with a plain
    "Settings" heading (Outline Notion).

## Layout and rhythm

32. **Set a max width.** Full-width layouts create dead space, very long lines, and rows whose data
    splits to opposite edges. Brian called it "a very quick, clear win" (Buttondown 00:30–01:12).
33. **Put more space between sections than within them.** With a uniform rhythm, you can't tell which
    heading a checkbox belongs to (Buttondown Notion).
34. **Fill free space instead of nesting scroll areas.**
    - The primary section fills the available height.
    - Secondary sections collapse at the bottom.
    - An expanded section takes only the space it needs.
    (Placemark 07:45–08:11.)
35. **Lay out similar components the same way across views.** If one table is full-bleed, the others
    should be too (Placemark 08:51).
36. **Expand downward.** The rest of the list must not jump (Outline Notion).

## Audit

```
- [ ] Every bar and panel holds exactly one scope; its extent matches what it affects
- [ ] Parent objects scope their children; context sits at the top left
- [ ] Every control sits beside its target; nothing implies the wrong scope
- [ ] Toolbar order: persistent left, contextual center, secondary right; active mode is unmistakable
- [ ] Related controls are fused or coupled; every menu trigger has a chevron
- [ ] Global chrome is the top 1–2 jobs plus one primary create action; rare tools are demoted
- [ ] Nav groups follow the user's mental model; sub-nav follows the lifecycle
- [ ] Landing shows work in progress; creation happens in a focused shell
- [ ] The current workspace is always visible, especially next to send/delete/publish
- [ ] Max width is set; section gaps are larger than gaps within sections
- [ ] No nested scroll beside unused space; positions are consistent across modes and views
```

Report each finding as: **element → current placement or scope → proposed placement → rule #**. For a
restructure, describe the new regions, and lead with the single structural move.
