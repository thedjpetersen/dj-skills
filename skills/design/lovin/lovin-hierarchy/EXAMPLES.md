# Worked examples (from the Crit videos)

Values are as observed on screen; hex colors sampled from compressed video are approximate.

## Placemark map editor — scope via containment

| Before | After |
|---|---|
| One top row mixing `← ≡ Menu`, doc title, `Feedback`, avatar. Properties sidebar ran full window height, its tabs level with the Menu row. | Three bands: **file chrome** (Menu · "org / Untitled" breadcrumb · help, Feedback, avatar) / **editor toolbar** / **canvas + sidebar**, sidebar starting *below* the toolbar. Hairline separators, not fills, divide bands. |
| Toolbar: draw tools, then multiselect + trash + ruler, then search; undo/redo hidden in Menu. | Left: 5 persistent tool modes, active one solid brand purple. Center: 3 selection-dependent actions. Right: search, undo, redo. |
| Feature / Table / Visual text tabs (selected = black, others light gray). | Two-cell segmented tab bar (Visual tab removed → its settings moved to Menu). Selected cell white and continuous with the panel. |
| Properties table in a fixed box with internal scroll; All/Form mode toggle; Export always open. | Full-bleed table that fills the panel, subtle zebra rows, trailing `New / Value` placeholder row for inline entry; Export and GeoJSON collapsed at the bottom. |

## Buttondown — navigation by jobs-to-be-done

Before: one low-contrast hamburger dropdown (Writing / Management / Settings / Miscellany), a full-width
search bar on every page, no indicator of the active newsletter, landing on a blank composer.

After (header as left / center / right slots):
- **Left = context:** avatar menu (Account settings, Billing, Support, Docs, —, Log out in red) and a
  newsletter button with chevron (switcher with ✓ on active, + Add another, —, newsletter settings,
  Share & embed, Design, Memberships, Developers).
- **Center = where:** tabs `Writing` · `Subscribers` (active = black pill, white text). Sub-tabs centered on a
  second row: Drafts · Scheduled · Sent (lifecycle order); All · Tags · Rules · Memberships.
- **Right = actions:** search as a round icon button; one blue `+ New email`.
- Land on Writing → Drafts. Composer gets a focused shell: `← Write` left, `Review and send` right.
- Renames to trim words: "Your archives" → Sent, "Paid subscriptions" → Memberships, "Programming" →
  Developers.

## Sizzy — regrouping an overloaded toolbar

~30 identical gray-square icons in one bar plus ten icons inside the URL field became:
- **Top toolbar (app + navigation):** project chip `☁ │ briOS ▾` first, bookmarks ▾, `‹ ›` fused beside
  the URL, URL field reduced to QR · ••• · favicon + domain · reload, a fused trio of scroll-sync / network
  / performance dropdowns, a labeled `Studio` button, help + settings fused at the far right.
- **Second toolbar (canvas display only):** sidebar toggle, `Presets ▾`, layout segmented control,
  `Edit devices` · alignment ▾, arrange ▾, device ▾, screenshot, drawing mode, `100% ▾`.
- **Right rail:** devtools icons, divider, plugins; selected plugin renders inside the devtools panel.
- **Left sidebar:** Notes and Tasks as accordion sections (header + muted count + chevron).
- **Tab row:** documentation URLs become tabs next to device tabs, replacing a pop-out window.
- Photo Studio keeps the same two-tier structure and the URL bar; capture actions get labels.

## Outline — identity split

`Workspace ▾ / BRIAN LOVIN` merged in one cell that opened *personal* settings → org header (logo +
"Outline ▾") at top for org settings, and a user footer row (avatar, name, ···) at the bottom for
profile, billing and log out; "Settings" removed from the nav list.
