# Crit report template

This template uses the section order, headings, and sentence patterns of Brian's published reports for
Placemark, Buttondown, and Outline. Replace each `<…>` placeholder.

Before you fill it in:
- Delete any empty section instead of padding it.
- Keep the emoji headings. They make the report easy to scan.

```markdown
# Crit · <Product>

## ✍️ Overview
<Product> today feels <adjective>, <adjective>, <adjective>, and <adjective>. It is still <what genuinely
works>, and <why that matters to its users / how it compares to the category>.

There are three areas where I think <Product> can improve:
1. **<Theme 1>** — <thesis: what's wrong, in the user's terms, and what fixing it unlocks>.
2. **<Theme 2>** — <thesis>.
3. **<Theme 3>** — <thesis>.

💬 **Annotated screenshots** — <link>. While the notes in this document are pretty thorough, there are
also comments on the screenshots; be sure to skim through both.
🎥 **Walkthrough** — <link>

### <emoji> <Theme 1>
<Restate the Theme 1 thesis from the Overview word for word. Then one or two sentences naming the crux.>

Recommendations
- <Imperative/“Consider…” recommendation, with the reason.>
  - For example, <screen → element → what happens today → what should happen>.
- <…>

Optional considerations
- To taste, explore <aesthetic change> — <the feel it should create>, <the bound not to cross, e.g.
  “rounded-md and above are likely to feel too bubbly”>.

### <emoji> <Theme 2>
<…same shape…>

### <emoji> <Theme 3>
<…same shape…>

## 🌎 Everything else
Outside of the three themes above, I noticed some bugs, minor copy nits, accessibility issues, and UI
inconsistencies.

🐛 Bugs
- <Symptom, one sentence.>
  - Repro: <step> → <step> → <step>. <What happens.>
  - I would expect <expected behavior>.

🤷‍♂️ Nits
- “<Current copy>” → “<Proposed copy>”
  - <Why: the rule behind it, e.g. “a login is a noun, but log in is a verb.”>

⚡️ Interaction design
- <Located interaction problem.> Consider <fix>. <Optional: “Or: <alternative>.”>

⭐️ Accessibility
- <Specific place>: <issue> (<contrast ratio, e.g. 1.58:1>). <Fix.>

👀 Visuals
- <Located inconsistency> — <system-level fix, e.g. “align on four button styles: Primary, Secondary,
  Tertiary, Danger.”>

🙈 Misc product feedback
- <Question about whether a concept/feature earns its place>? If not, <fallback placement/removal>.
- Parting thought: <one forward-looking question, e.g. “What would a <Product> dashboard look like?”>

## ✏️ <View> proposal
<Why this view (or system) is the highest-leverage redesign. If it differs from what was requested, say
so and why. State non-goals and placeholders: “Icons are placeholders.” “I ignore all of the body
content.”>

### Before
<image>

### After
<image>

| Element | Before | After | Why |
|---|---|---|---|
| <…> | <…> | <…> | <rule it applies> |

Trade-offs
- <Downside you accepted> — <why it's still worth it> — <confidence>.
- Thought experiment: <exploratory idea, explicitly not a recommendation>.
```

## Theme naming

These are the theme names he has actually used. Pick the ones that match what you found:

| Report | Themes |
|---|---|
| Placemark | ✨ Look and feel · ⚡️ Interaction design · ⛩ Layout and hierarchy |
| Buttondown | ✨ Layout · 🪜 Hierarchy · 🚸 Navigation |
| Outline | 1. Managing permissions is confusing · 2. Improve visual signifiers, key lines, and targets for discrete actions · 3. Dialogs take users out of context and break spatial awareness |

Outline's themes are written as problems, and each one uses a verb. Use that form when the problems are
specific.

## Severity ladder

| Tier | Use for | Pattern |
|---|---|---|
| Theme recommendation | Changes how the product is understood or navigated | "Consider…, because…" plus "For example, …" |
| Optional consideration | Aesthetic direction where taste can differ | "To taste, explore…" |
| Bug | Broken or contradictory behavior | Symptom, then "Repro:", then "I would expect…" |
| Nit | A small copy, label, or consistency fix | "Old" → "New", plus the reason |
| Interaction / Visual / A11y | A located polish issue | Location, then the problem, then the fix (or the fix plus "Or: …") |
| Product question | A concept that may be redundant or in the wrong place | A question, then "If not, …" |
| Thought experiment | An idea you haven't validated | "Just as a thought experiment…" |
