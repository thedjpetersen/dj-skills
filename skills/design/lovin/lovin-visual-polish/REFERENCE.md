# Measured specs from the redesigns

Values marked **inspector** were read from Figma's inspector on screen. Others are estimates from
1080p video (relative measurements) or pixel samples from compressed frames (≈ hue family, not tokens).
Use them as starting points, not as a design system.

## Outline sidebar (inspector unless noted)

| Token | Value |
|---|---|
| Font | Inter |
| Sidebar item | Regular 15, #000 100%, auto line-height, 0% tracking |
| Section label ("Starred", "Collections") | Medium 13, #000 @ **40%**, no disclosure triangle (collapse control appears on hover, right) |
| Row height | ≈32px (group 128 = 4 rows; text y 7, h 18) |
| Text key line | x 36 top-level; ≈44 nested (derived) |
| Section/group inset | x 8, width 246–254 |
| Space above section label | ≈24px |
| Selected row | fill #E1E3E5, rounded, starting at the item's text key line |
| Secondary icon / chevron | #2B2F35 @ 50% |
| Neutrals | black at reduced opacity, not separate grey hexes |
| Hovered sub-control | its own small rounded-square fill, separate from row hover |
| Counts | plain gray number, right-aligned (replacing dark filled badge) |

Home list row anatomy (left→right): drag handle ⠿ (outside hover bg, on hover) · star gutter (amber when
starred, outline on hover) · doc icon column (own hover box) · title + `Collection / path · Edited 2h`
(collection name in collection color, path gray, time lighter gray) · right column: task-progress ring,
viewer avatars, ···.

## Less Annoying CRM final pass (relative / sampled)

| Element | Value |
|---|---|
| Type | +1pt across the board (text widths ≈+8–13%); secondary/tertiary grays darker |
| Contacts row pitch | 67 → 79 px (video px) |
| Nav item pitch | 43 → 47 px (video px) |
| Surface stack | page ≈#F0F2F4 · sidebar ≈#FCFCFC · cards #FFF · inputs ≈#FCFCFC |
| Text input | near-white fill, hairline border, subtle **inset** shadow |
| Select / dropdown | #FFF, border, subtle **outer** drop shadow |
| Link color | blue for every interactive text (+ Add another, Show resolved, emails, Edit) |
| Primary commit | solid green (≈#0BAC61) "Create contact", right-aligned with bordered "Cancel" |
| Destructive | red "Delete" in the same dialog anatomy |
| Nav icons | two-tone: saturated stroke + light tint of same hue, one hue per section |
| Active nav | light wash pill + subtle shadow, label near-black, icon keeps color |
| Attachment types | note yellow · task blue · group orange · sales lead green · customer issue red; glyph inside tinted circle |
| Meta line | `Actor verb object · time`, time in tertiary gray; dates `Today · Monday, February 21st` |
| Dialog | left-aligned dark title, × at right, hairline under header and above footer |
| Info hint | light-blue callout with ⓘ and bold key names (replacing a black banner) |

## Placemark editor (inspector for frame; rest sampled)

- Palette in the after: one `Brand/Purple` (≈#923AF3) + #EBEBEB, #FFFFFF, #000 @ 60%.
- Active tool: solid brand-purple square; everything else neutral.
- Bands separated by hairlines (≈#DADADA) rather than fills.
- Zebra rows ≈#FEFEFE / #FCFCFC, header ≈#F9F9F9, gridlines ≈#EEEEEE.
- Mono for property keys (gray) and values (dark); sans for headers.
- Chevrons as the single disclosure affordance (replacing gear and `>`).
- Radius guidance (Notion): `rounded-sm` (2px) feels "prickly"; try `rounded`; `rounded-md`+ "too bubbly".

## Buttondown nav (sampled)

- Primary tab active: solid near-black pill (#020202) + white semibold text; inactive: mid-gray text, no
  container. Sub-tab active: pale gray pill (#F3F3F3) + dark text.
- One saturated button: blue `+ New email` (≈#015DFE), fully rounded, plus icon.
- Popover menus: white, soft shadow, small radius, icon + label rows, dividers between groups, ✓ for
  selected; Log out in red (≈#B10B1C) after a divider.

## Sizzy toolbar (sampled)

- Buttons: gray filled squares → white rounded chips, 1px light border, light shadow; related controls
  fused into one bordered group with internal dividers.
- Canvas ≈#F5F5F5 so device frames are the darkest objects; optional slightly darker (≈#F7–F9) primary
  toolbar vs white secondary toolbar for tier contrast.
- Segmented control for exclusive modes: gray track, selected item raised white.
- Active rail item: purple edge + white background continuous with its panel ("unfolds" into content).
- Modal mode exit: a saturated pink-red `Exit Studio` (≈#FE4468) on dark chrome.
