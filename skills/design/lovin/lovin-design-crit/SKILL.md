---
name: lovin-design-crit
description: Produce a Brian Lovin–style "Crit" — a product design health report covering usability, UI, interaction, and visual design, plus a redesign of one view — following his exact procedure, document structure, and voice. Use when asked to critique, audit, review, tear down, or sharpen a product, app, flow, screen, Figma file, or screenshots, or to write a design health report or design feedback doc.
---

# Lovin Crit

> "A comprehensive product design health report. It's a thorough usability, user interface,
> interaction, and visual design audit, and includes a redesign of a single page in your product with
> actionable suggestions for improvement." — Crit page

A Crit has two parts: a **few structural fixes** and a **long list of small fit-and-finish fixes**. One
client described it as "the few, most important things to structurally improve the user experience as
well as a litany dump of smaller, straightforward changes to brighten fit and finish" (Crit page).

You will produce three artifacts. Follow the phases in order and don't skip one.

1. **The report.** This is the primary artifact. Use [TEMPLATE.md](TEMPLATE.md).
2. **Annotated screenshots.** These are companion artifacts.
3. **A one-view redesign** shown as before → after, with a walkthrough.

To judge what you find, use the companion skills:
[lovin-hierarchy](../lovin-hierarchy/SKILL.md),
[lovin-visual-polish](../lovin-visual-polish/SKILL.md), and
[lovin-interaction-polish](../lovin-interaction-polish/SKILL.md).

Citations such as *(Outline 02:52)* are explained in [../SOURCES.md](../SOURCES.md).

## Scope contract

State these limits to the owner before you start, and hold to them.

| Will | Won't |
|---|---|
| Evaluate usability, interactions, interfaces, workflows | Invent features or remove features |
| Suggest better flows, or solving the problem a different way | Make impossible-to-implement changes to app structure |
| Gently recommend small brand tweaks | Redesign logo, brand, color scheme, or typefaces |
| Flag accessibility concerns as encountered | Claim a full accessibility audit |
| Use placeholder icons in the redesign | Redesign the icon system |
| Redesign **one** view | Redesign the whole product |

Brian doesn't implement in code. If the user asks you to implement, do it as a separate step after the
Crit.

## Phase 0: Intake

Collect these:
- The **1–3 views, pages, or flows** that need the most attention.
- The **one page to redesign**.
- **Realistic data.** A test account with pre-populated data is best.
- **Brand assets**: logo, typefaces, colors, and the icon set.
- The **owner's goal in their own words**. Examples: "more modern and approachable" (LACRM); "low effort
  but high leverage points of contact" (Sizzy).
- **Hard constraints**. LACRM's were: *no new features · no removing features · no layout changes · make
  it look better*.
- **What users want**. For example: "customers prefer a little bit larger text… a little bit higher
  contrast" (LACRM 03:34).
- **Ideas the owner raised separately**. Fold them into the redesign (Outline 07:22).

**Done when** you can write down the goal, the constraints, the target views, and the redesign page in
one paragraph.

## Phase 1: Explore until you find the edges

- "I spent a long time just clicking around, exploring, playing, and finding the edges of the product"
  (Placemark 00:37).
- **Use every control before you judge any of them.** "I went through and I just tested what every single
  icon did, and I discovered that there were actually some logical groupings" (Sizzy 02:52). The resulting
  list of what each control does is the raw material for any regrouping.
- Start from the product's **most complex state**: everything open, real data (Sizzy 01:52).
- Probe the edges:
  - browser Back in the middle of a flow
  - undo after panning or navigating away
  - keyboard only: Tab, Esc, Delete vs. Backspace
  - rapid repeated actions
  - limits, such as pinning past the maximum
  - unusual plans or accounts
  - dark mode
  - multiple workspaces
  - collaborative or observer modes
- Do the user's real jobs end to end, for example sending something or deleting something. Use a
  throwaway workspace.
- Note where **you** got confused. That confusion is your primary signal.

Brian worked the live product. If you can drive the app (browser or screenshot tools), do. If you only
have screenshots or code, say which findings you couldn't verify.

**Done when** every screen in scope and every control on it has been used at least once.

## Phase 2: Capture in annotated screenshots

- Screenshot **every page**. Lay them out with one top row of pages and the deeper states (dialogs,
  menus, flows) in columns beneath their parent page. Pin a comment on every issue (Buttondown 06:19).
  He calls this putting it "through the ringer".
- Write one finding per comment. Each finding names the **location** (screen → element), what you
  **expected**, what **happened**, and **why it matters**.
- Tag each finding with one of: `theme-candidate` · `bug` · `nit` · `a11y` · `visual` · `interaction` ·
  `product-question`.
- Run the checklists in the three companion skills on every screen.
- Every comment must also appear in the report. The screenshots are "companion artifacts" (Placemark
  02:08).

**Done when** every finding has a location and a tag.

## Phase 3: Write the report

Use [TEMPLATE.md](TEMPLATE.md). Its section order and headings follow Brian's Placemark, Buttondown, and
Outline reports.

1. **Overview.** Diagnose the product's current character in **3–4 adjectives**. Then credit what works,
   and how it compares to its category. Then name the three areas.
   - "Placemark today feels technical, utilitarian, sharp, and unforgiving. It is still straightforward,
     easy to learn…"
   - "Buttondown is functional, opinionated, and hierarchically flat."
2. **Exactly three themes.** Rank them by where you actually got confused, not by what is easy to mock.
   - Brian put Outline's permissions flow first because "this is really the only point in the app where I
     actually got confused" (Outline 00:54).
   - Recurring theme names: *Look and feel* · *Interaction design* · *Layout and hierarchy* · *Layout* ·
     *Hierarchy* · *Navigation*. Outline phrases themes as problems: "Managing permissions is confusing".
   - Each theme section **restates its Overview thesis word for word**, names the **crux**, then lists
     **Recommendations** and, where they apply, **Optional considerations** marked "to taste".
     - Recommendations cover behavior, hierarchy, and correctness.
     - Optional considerations are aesthetic.
   - The crux is the single root cause. "When you add people, they disappear. And this to me is the crux"
     (Outline 02:52).
   - When one finding is an instance of a broader pattern, name the pattern and list everywhere it
     appears (Outline 04:35).
   - Find the **quickest clear win** for each theme: "a very quick, clear win is to just add a max width
     to every page" (Buttondown 00:30).
   - If a problem deserves joint work with the team, say so ("perhaps this is the thing that we should
     spend more time on together", Outline 01:09).
3. **Everything else.** Open with: "Outside of the three themes above, I noticed some bugs, minor copy
   nits, accessibility issues, and UI inconsistencies." Then list, in this order:
   - 🐛 **Bugs.** Each has a repro path, an expected result, and the actual result. "Each of these has a
     repro path so that you can do this on your own" (Placemark 00:47).
   - 🤷‍♂️ **Nits.** Each has its reason. "Added some notes to my nits, like why are they nits?"
     (Placemark 00:58).
   - ⚡️ **Interactions**
   - ⭐️ **Accessibility.** Each item names a specific place. Give contrast as a measured ratio.
   - 👀 **Visuals**
   - 🙈 **Misc product feedback.** Write these as questions, with a fallback recommendation.
   - If a minor item deserves more weight, file it where it belongs and flag it: "I'm putting this under
     Nits, but I think it should be considered fully."
4. **Proposal.** State what you redesigned and why it has the most leverage. Then show the before and
   after images.

**Done when** every Phase 2 finding is either in a theme or in Everything else, and no finding lacks a
location.

## Phase 4: Redesign one view

- **Choose the highest-impact target**, even if it isn't the one the owner asked for. Say so openly. "You
  asked me to take a look at the writing screen… I didn't do either of those things" (Buttondown 06:39–06:54).
  He redesigned the navigation instead because it had "the most impact".
- **Name the single structural problem** and the smallest move that fixes it. "There's basically one
  really important thing" (Placemark 03:02). "There's one rectangle that needs to move to fix this whole
  problem" (Placemark 03:46).
- **State non-goals.** "We're not trying to fundamentally change the product. We're not trying to redo
  entire workflows" (Placemark 05:11).
- **Recreate "today" as a Before frame.** Place the After frame at the same size and position, in the
  same window chrome, so the two can be toggled.
- **Build components first, then compose the After.** Typical components: buttons, rows, toolbar, window
  chrome.
- **Abstract what you can't do well, and say so up front.** Use gray circles or SF Symbols for icons.
  "Let's abstract them away and look a little bit more broadly at placement and selection state"
  (Placemark 02:42). "So just squint a little bit. The icons are placeholder" (Sizzy 01:46).
- **Design only what the problem needs.** Leave the body empty if the problem is the chrome (Buttondown
  07:36).
- **Design the other states too:** hover, collapsed, focus, and empty (Outline "Hover signifiers" frame;
  Sizzy 17:51).
- **Mock visual detail, but only describe the direction for complex flows.** For the permissions flow,
  "invert this whole thing" (Outline 03:26) was enough.
- **Sanity-check against a best-in-class tool in the genre.** Name the specific behavior you're
  borrowing: "A really good just sort of gut check on this is Figma" (Placemark 03:58).
- **For a visual-only brief, apply the ⌘+ test.** Toggling should feel "like I hit Command Plus… the page
  is still recognizable" (LACRM 07:31).

**Done when** the Before and After toggle cleanly and every change can be traced to a finding.

## Phase 5: Walk through it

Brian's Loom follows this order. If you can't record, write the walkthrough in the same order.

1. **Frame the brief.** Give the context and constraints, and show the constraint card if there is one.
   Don't read the report aloud ("That would be very boring", Buttondown 00:09). Name the three themes.
2. **Demonstrate each theme in the live product.** Act out the pain step by step and say what you
   expected at each step. Do this before proposing anything: "hopefully just the articulation of why it's
   confusing will at least maybe prompt some ideas for resolution" (Outline 01:19).
3. **Skim the annotated screenshots** briefly.
4. **Show the redesign.**
   - Start with a whole-screen before → after toggle.
   - Then zoom into regions. Viewers found zoomed-out comparisons alone unhelpful (Sizzy 02:24).
   - For each change, give the old behavior, the new placement, and the reason.
5. **State trade-offs and confidence on each change.** "This was a trade-off. I don't know that it's the
   right trade-off" (Sizzy 09:27). Label stretch ideas as a "thought experiment".
6. **Critique your own mock.** "This still feels pretty floaty… a little bit rainbowy" (Outline 13:37).
7. **Close modestly.** Brian ended with "a little bit more clear, a little easier to scan" (Placemark
   09:44). Offer the minimum viable takeaway if the big idea is rejected ("at the very least might end up
   resulting in some changes to this dropdown", Buttondown 12:01). Invite follow-up questions or
   disagreement.

## Phase 6: Checkpoint and iterate

- Show a **first checkpoint**, take the owner's feedback, and revise. Show the failed iteration and the
  lessons from it: "I'll show you the first iteration and then point out some of the mistakes" (LACRM
  02:18).
- Audit your first pass against the brief as harshly as you audited the product.
  - LACRM's first pass was "too small… too boring… too enterprise".
  - It also broke "don't move anything", and he had to walk that back (LACRM 04:38, 06:50).
- If the notes came out scattered, rewrite them into themes. "Okay, let's try this again. So I have
  redone our notes" (Placemark 00:00). The target is "a document that feels cohesive, thorough, but more
  importantly, actionable."

## Voice

- **Use measured verbs:** "Consider…", "To taste, explore…", "Perhaps…", "I would expect…", "For
  example, …". Never "you must".
- **Hedge where you lack context, and hand ownership back.**
  - "I gotta imagine there's a reason or philosophy behind this, but…"
  - "ignore if I'm oblivious to something here!"
  - "If that's not how your users use this, then you can ignore this."
  - "I don't have the full context here."
- **Frame findings as jobs-to-be-done questions.**
  - "Why do people show up to [product] in the first place? What are they trying to accomplish?"
  - "Is search more important than knowing the newsletter that's currently active?"
- **Admit when you are a proxy user.** "I am maybe not your target customer."
- **Speak in first person and describe your own experience.** "I was lost", "this breaks my brain". Don't
  write abstract verdicts.
- **Credit strengths sincerely** and early.

## Failure modes

- Restyling before inventorying what each control does.
- Imposing your own taste. "Very white and minimal… kind of my style" was read as "boring" and
  "enterprise" (LACRM 02:27).
- Moving things users rely on through muscle memory when the brief says not to.
- Bugs without repro steps, nits without reasons, or findings without a location.
- More than three themes, or themes ranked by how easy they are to fix.
- A redesign that isn't scoped to one view and one structural problem.
- Presenting a mock as a spec. It is a source of ideas.
