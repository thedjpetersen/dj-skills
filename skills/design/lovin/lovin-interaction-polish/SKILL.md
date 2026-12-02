---
name: lovin-interaction-polish
description: Brian Lovin's rules for interaction design — give every nested action its own target and hover signifier, keep multi-step flows oriented and additive, keep dialogs in context, make destructive actions feel dangerous and recoverable, never drop user input, put feedback and errors near their source, and cut clicks with inline creation and sensible defaults. Use when reviewing or building flows, dialogs, list rows with inline actions, sidebars, forms, toasts, permissions or wizard flows, or keyboard/focus behavior, or when users get lost, mis-click, or lose work.
---

# Lovin: interaction polish

Every interaction has to pass two tests: **do I know what will happen before I click**, and **do I know
what happened after**?

Brian found most of the room for improvement "on the nitpicking side of things" (Outline). Citations
point to [../SOURCES.md](../SOURCES.md).

## Questions he asks

- Where am I in the stack? What's going to happen when I hit Back?
- I just added this. Where did it go?
- Is this a discrete action, or part of the row?
- Is this click doing two things at once?
- Can I see the thing I'm about to destroy?
- Did that action change something I can't see?

## Targets and hover

1. **Give every nested action its own target and its own hover state.** A disclosure triangle that shares
   its row's bounding box "doesn't feel like a discrete action" (Outline 05:16). The hovered sub-control
   gets its own rounded background, as in Notion's sidebar.
2. **Let the most specific target win.** Clicking ··· must not also navigate: "now it's doing two things
   at once" (Outline 06:54).
3. **Hide controls that can't work yet, and reveal them when their precondition is met.** History ···
   should appear only after navigating to that revision (Outline 07:11). Sort options should appear only
   inside an expanded collection (Outline Notion).
4. **Don't signal hover only by changing an icon's opacity.** It doesn't say whether the icon or the row is
   the target. Use a background or a clear bounding box (Outline 06:31).
5. **Give reordering its own affordance.** Put a drag handle outside the target that navigates or
   modifies, and show a grab cursor (Outline 15:39).
6. **Make click targets do what they look like they do.** A title opens its item. A tag edits it or
   filters by it. Neither should just select the row (Buttondown Notion).
7. **Promote easter eggs that users value into first-class elements**, with a bounding box and a hover
   state. In Outline, an emoji at the start of a title became the document icon (Outline 07:47).

## Flows and orientation

8. **In multi-step flows, favor orientation over minimalism.** Stacked full-screen dialogs left Brian
   having "totally lost my point of view on where I am" (Outline 02:25). Combine the steps, or stack the
   dialogs so the user can see them.
9. **Make Back and Done predictable.** "What's gonna happen when I hit back" (Outline 02:25).
10. **Keep add flows additive.** Added items appear in place and stay there. In Outline they vanished and
    only showed up one level back, which Brian called the crux (Outline 02:52).
11. **List existing entities where users expect them.** Don't hide them behind a separate add step
    (Outline 01:56).
12. **Keep the user in context.** Show dialogs over the current page on a semi-transparent scrim, not as a
    full-screen takeover. This matters most for delete, move, and permissions (Outline 04:03).
13. **Don't make users manage windows.** Bring secondary content into the main window by extending a
    pattern the product already has, such as tabs (Sizzy 15:49).
14. **Give popovers one predictable behavior.** They shouldn't sometimes hide the working UI ("jarring
    hide-show"). Items of one kind, like plugins, share one container (Sizzy 11:10).
15. **Keep users oriented after changes.** Undo restores the viewport to the restored item, as Figma does.
    "Zoom to" highlights its target (Placemark Notion).
16. **Don't shift the layout when selection or bulk-edit controls appear** (Buttondown Notion).
17. **Expand downward.** Accordion rules that make the list jump around are disorienting (Outline Notion).
18. **Let anything that opens a panel also close it** (Outline Notion).

## Destructive actions and data safety

19. **Make destructive actions look dangerous.**
    - Tint them red, including the menu entry that leads to them.
    - Danger zones should feel dangerous.
    - Ask how prominent a rarely used danger zone deserves to be.
    (Placemark Notion.)
20. **Keep destructive actions away from the pointer.** Put them last in a dropdown, farthest from where
    the menu opens. Never place them between two editing tools (Placemark Notion).
21. **Confirm destructive actions**, unless they are only "semi-destructive" because ⌘Z can restore them
    (Placemark Notion).
22. **Show the thing being destroyed.** "It's not really enough to just bold the title" (Outline 04:25).
    LACRM's delete dialog includes a preview card of the contact.
23. **Never drop user input.**
    - Switching templates over typed text, or restoring an old version over unsaved text, must ask for
      confirmation first.
    - It should also offer undo, or record a history event like "Brian Lovin restored previous version"
      (Outline Notion).
24. **Make cancel mean cancel.** Backing out of a creation flow must not create the object anyway
    (Placemark Notion).

## Feedback and errors

25. **Give feedback when an action changes something out of view.** Use a toast, or draw attention to
    the panel that changed (Placemark Notion).
26. **Make errors look like errors, and show them near their source.**
    - Outline's error toast is a black chip in the bottom-left corner, identical to its success toast and
      far from the field that caused it (Outline Notion).
    - Alternatively, move required fields into the creation dialog so the error can't happen (Buttondown
      Notion).
27. **Show the result of an edit where the edit was made.** Mode toggles like "All / Form" hide the
    outcome; use one surface instead (Placemark 09:09).

## Fewer steps

28. **Edit in place.** Click the title to get an input, and blur to save. Don't make users click the
    title, then an edit icon, then confirm (Placemark Notion).
29. **Create inline.** Add a trailing placeholder row that auto-appends, so data can be entered without a
    mouse. Keep a bulk form for adding many at once (Placemark 09:09).
30. **Replace a single-item dropdown with the action itself** (Buttondown Notion).
31. **Infer intent.** Clicking a tag in a table filters the table by that tag (Buttondown Notion).
32. **Prefill sensible defaults.** For example, schedule for "tomorrow at the same time as my previous
    email" (Buttondown Notion).
33. **Don't make users leave a mode for a frequent adjacent task** (Sizzy 19:51).
34. **Consolidate duplicate entry points, and teach the shortcut.** Search should open the ⌘K palette
    (Outline Notion).

## Keyboard, focus, and accessibility

35. **Make every interactive element reachable with Tab and give it a visible focus state.** The first
    focus in a dialog is usually its dismiss button (Buttondown, Placemark Notion).
36. **Keep focus inside an editor** when Tab or ⇧Tab is pressed too many times (Outline Notion).
37. **Wrap each checkbox in its label** so the label toggles it (Buttondown Notion).
38. **Measure contrast in context.** Check hover-revealed icons against their hover backgrounds (a star
    measured 1.58:1), and check tiny glyphs like ⌘ and ⇧ (Outline Notion).
39. **Stop the app's keyboard events from reaching the browser.** ⌘Z must not reopen a closed tab
    (Placemark Notion).
40. **Document power gestures, and show shortcuts as consistent chips** (Placemark Notion).

## Audit

```
- [ ] Every inline action (expand, star, ···, icon, drag) has its own target and hover background
- [ ] Inner clicks never trigger the parent; unusable controls are hidden
- [ ] Multi-step flows show the user's position; Back and Done are predictable
- [ ] Added items appear in place and stay; existing entities are listed where expected
- [ ] Dialogs sit over a scrim and show what they act on
- [ ] No layout shift on select; expansions push content down; toggles reverse
- [ ] Destructive actions are red, far from the pointer, confirmed or undoable, and show the object
- [ ] No path silently discards typed input; cancel never creates
- [ ] Changes out of view give feedback; errors look like errors and sit by their source
- [ ] One-step edits, inline creation, and sensible defaults where possible
- [ ] Full Tab reachability, visible focus, checkboxes wrapped in labels, AA contrast in hover states
```

Report each finding as: **interaction → expected → actual → rule # → fix**. Bugs also get a repro path:
`step → step → step. I would expect X.` When two fixes are reasonable, give both and say when each fits.
Outline's history menu got two options: its own target, or reveal it only after navigating (Outline
06:54).
