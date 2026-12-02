---
name: lovin-visual-polish
description: Brian Lovin's rules for visual polish — align to key lines, give every text role its own style, let each color mean one thing, make interactive elements look interactive without hover (inputs vs dropdowns vs links), consolidate buttons and dialogs into systems, and tune warmth with radius, shadow, color and type size without moving anything. Use for visual polish passes, "make it feel more modern/approachable/less enterprise," design-system cleanup, list/sidebar/table refinement, or reviewing screenshots and CSS/Tailwind for visual inconsistency.
---

# Lovin: visual polish

Polish is about comprehension. Every visual property should tell the user two things: what kind of
thing this is, and whether they can act on it. "Having to hover over everything to know what's clickable
or not is bad design" (LACRM 05:43).

Citations point to [../SOURCES.md](../SOURCES.md). Values measured from his redesigns are in
[REFERENCE.md](REFERENCE.md).

**Respect the brand.** He won't redesign a product's "color schemes and typefaces"; he will "gently
recommend small tweaks" (Crit page). Mark any typeface or palette suggestion as *optional, to taste*.

## Questions he asks

- Where does my eye travel down this page? Does it go straight down or zig-zag?
- Does this element look like the kind of thing it is? Is this blue title clickable?
- Can I tell what's interactive without hovering?
- What does this color mean, and does it mean that everywhere?
- Is the base of this product approachable or enterprise? Which levers move it?
- If I toggle before and after, is it still recognizably the same product?

## Key lines

1. **Align content to key lines so the eye travels down one vertical.** Without them, "your eyes are
   constantly wiggling back and forth" (LACRM 04:21). In LACRM's final design, section icons share one
   column and titles and content share the next. Both lines continue through the history feed
   (LACRM 08:53).
2. **Snap nested levels to a fixed indent grid.** Use "a few pixel nudges" so every depth lines up
   (Outline 11:49). Hang disclosure chevrons in the gutter so the text column stays straight.
3. **Hang personal state and secondary affordances outside the title column.** Star, drag handle, and doc
   icon each get their own gutter column. Titles and metadata share one left edge (Outline 13:50–15:39).
4. **Give each kind of metadata a fixed column.** If metadata moves from row to row, the list is "very
   hard to scan aside from the title" (Outline 09:13).
5. **Keep the leading key line when accessories appear.** If a menu shows a ✓ on the selected item,
   indent the others so all labels still align (Placemark Notion).

## Typography

6. **Give every text role its own style.** Section headers must not look like their items (Outline 08:11)
   or like checkbox labels (Buttondown Notion). Separate roles with size, weight, and opacity. For
   example: header Medium 13 at 40% black, item Regular 15 at 100% (Outline inspector).
7. **Make weight and color agree.** A light-gray ID in a heavy weight sends two signals. Rank each row's
   text as primary, secondary, and tertiary, and style it to match (Buttondown Notion).
8. **Size type for the actual audience.** If users want larger text and more contrast, go up 1pt
   everywhere and darken the secondary and tertiary grays (LACRM 03:34, 07:49).
9. **Check heading tracking.** He flagged "a little bit too much letter spacing" (LACRM 04:16).
10. **Keep mono and sans in separate roles.** Mono is for values and code, sans for labels. A softer UI
    sans is optional, to taste (Placemark Notion).

## Color

11. **Give each color one meaning.** "Red is dangerous, purple is interactive, gray is disabled"
    (Placemark Notion). Never put the interactive color on inert text. A dialog title that is "big and
    bold and blue, but it's not interactive" breaks the rule (LACRM 01:41).
12. **Don't spread one accent across unrelated element types.** If titles, footers, sections, pills, and
    inputs are all blue, color stops conveying "what type of element does what thing" (LACRM 01:50).
13. **Never make an interactive control gray.** Gray links and gray checkbox accents read as disabled or
    locked (LACRM 06:10; Placemark Notion).
14. **Apply semantic color everywhere it belongs.**
    - Focus rings use the brand color.
    - Errors use the error color, never the brand color.
    - Destructive actions are red, including the menu entry that leads to them.
    - Danger zones should feel dangerous.
    (Placemark, Outline Notion.)
15. **Use color to tell look-alike groups and states apart.**
    - Two-tone colored nav icons sit beside monochrome action lists. "Here we have the monochrome, here
      we have the color. So these are clearly different things" (LACRM 08:13).
    - An active star is amber, not the gray every other icon uses (Outline 14:13).
16. **Encode type or location with color consistently.** LACRM uses yellow for notes, blue for tasks,
    orange for groups, green for leads, and red for issues, on every screen (LACRM 08:53).
17. **Add a splash of color, not a rainbow.** Stripping all color reads as "boring" and "enterprise"
    (LACRM 03:06). Too many hues read as "rainbowy" (Outline 14:02). One saturated accent in the chrome
    is often enough.

## Signifiers

18. **Make interactive objects visibly bounded without hover.** Use cards and chips for things you can
    act on, and plain text for things you can't (LACRM 05:24–08:43).
19. **Give different controls different signifiers.** A dropdown is white and raised with an outer shadow;
    it "pops off the page." A text input is bordered and near-white with an inset shadow, so it "feels
    pushed in." Never give both the same fill (LACRM 09:31–09:52).
20. **Put a chevron on every menu trigger, and on nothing else.** A stateful dropdown's icon must match
    the current selection (Sizzy; Buttondown Notion).
21. **Don't mix metaphors.** One button style can't both save and open a menu (LACRM 04:21). Elements that
    look the same must behave the same (Placemark Notion).
22. **Show selection with at least two cues**, such as color plus shape, so users "never [have] to like
    fumble or guess" (Placemark 07:27).
23. **Use one icon for one meaning, and make the icon reinforce its label.** Log out and Unsubscribe
    shouldn't share an icon (Buttondown Notion).
24. **Give recurring elements one visual language.** Use one tooltip style with one delay. Show keyboard
    shortcuts as chips with a border, a tinted background, and a mono face (Placemark 01:13).
25. **Make previews look like the real output**, not grayed out like a disabled state (Buttondown Notion).

## Systems

26. **Use four button styles: Primary, Secondary, Tertiary, and Danger.** Buttondown had nine.
27. **Use one dialog anatomy.** Header, body, and footer with fixed button placement, scaling from a large
    form down to a delete confirmation, so "the team doesn't have to… rebuild every dialog as one-offs"
    (LACRM 06:26). Lighter tasks get lighter containers.
28. **Render each object type with one vocabulary wherever it appears**: detail view, history, dialog,
    search, and feed. In mixed lists, add the one piece of context a single-object view doesn't need,
    such as which contact (LACRM 11:41).
29. **Make things of one kind look like one kind.** Pinned documents should use the document row, not a
    heavy card that clips their metadata (Outline 13:15).
30. **Match heights across interactive elements**: inputs, dropdowns, buttons, and nav items (Placemark
    Notion).
31. **Match density across surfaces.** Dialogs shouldn't be roomier than the rest of the app (Buttondown
    Notion).

## Warmth without moving anything

32. **Make it friendlier with corner radius, drop shadows, color, and type size** (LACRM 07:09). Sharp
    corners, small text, and no color read as cold and enterprise.
    - For a technical tool, move from 2px `rounded-sm` (which feels "prickly") to `rounded`.
    - `rounded-md` and up are "likely to feel too bubbly" (Placemark Notion).
33. **Keep surface steps readable.** If grays and washes are too close, foreground and background blur
    together (LACRM 03:25). When all-white chrome "blends together," separate the tiers with a tone
    step (Sizzy 20:46).
34. **Prefer hairlines and soft shadows to heavy fills.** A low-priority tip should be a light info
    callout, not a black banner (LACRM 10:35).
35. **Zebra-stripe dense tables subtly**, at about a 1% luminance step (Placemark 08:59).
36. **Keep the product's personality while tightening it.** The original "still feels approachable"
    (LACRM 02:56). Don't impose your own taste.
37. **Pass the ⌘+ test.** On a visual-only brief, toggling before and after should feel "like I hit
    Command Plus": same structure, better surface (LACRM 07:31).

## Audit

```
- [ ] Shared key lines: icon column + text column, holding across sections and feeds
- [ ] Nested indents sit on a grid; accessories hang in gutters; each metadata type has a fixed column
- [ ] Each text role has a distinct style; weight and color agree on importance
- [ ] Size and contrast suit the real audience; contrast meets WCAG AA
- [ ] Each hue has one meaning; the interactive color never appears on inert text; no gray interactive controls
- [ ] Focus = brand color, error = error color, destructive = red (including menu entry points)
- [ ] Interactive things are bounded and visible without hover
- [ ] Inputs (inset, bordered) look different from selects (raised, shadowed)
- [ ] Chevrons only on menu triggers; selection uses color + shape
- [ ] At most 4 button styles; one dialog anatomy; one tooltip style
- [ ] The same object type uses the same component everywhere
- [ ] Radius, shadow, color, and type fit the brand; the ⌘+ test passes
```

Report each finding as: **element → issue → rule # → concrete fix**. Include values (px, weight, opacity,
hex, Tailwind class) when you can measure them. In code, fix the token or component, not the single
instance.
