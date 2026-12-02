# Sources

These skills are distilled from Brian Lovin's public **Crit** series (2022): recorded product design
critiques of indie SaaS products, plus his written critique documents. Rules are paraphrased; short
quotes are attributed inline. All credit for the ideas belongs to Brian Lovin — see
[brianlovin.com/crit](https://brianlovin.com/crit).

Citations in the skills look like *(Outline 05:16)* or *(Placemark Notion)*.

| Short name | Video | Written critique |
|---|---|---|
| Placemark | [Crit: Tweaking Placemark's Map Editor](https://www.youtube.com/watch?v=reWeNx9KA_E) (10:02) | [Notion](https://brianlovin.notion.site/Placemark-ebe780d4707f436b9663f5f296d1bfc7) |
| Buttondown | [Crit: Redesigning Buttondown's Navigation](https://www.youtube.com/watch?v=PxufnL7shIc) (12:25) | [Notion](https://brianlovin.notion.site/Buttondown-e9f46bd7995c4d53ae0dd2eb2ff86fab) |
| Outline | [Crit: Polishing Outline's Sidebar](https://www.youtube.com/watch?v=UjG4lB2u-r4) (16:30) | [Notion](https://brianlovin.notion.site/Outline-3947b9c3b5ff44a38af8e6146e6eb0fa) |
| LACRM | [Crit: A Visual Overhaul of Less Annoying CRM](https://www.youtube.com/watch?v=x9KMAudQBjE) (12:41) | — |
| Sizzy | [Crit: Refactoring Sizzy's Toolbar](https://www.youtube.com/watch?v=WggOnKLnFe4) (22:25) | — |

| Crit page | — | [brianlovin.com/crit, 2022 snapshot](https://web.archive.org/web/2022/https://brianlovin.com/crit) — his definition of a Crit, scope (will / won't), client inputs, and client testimonials. The live page now 404s. |

To jump to a timestamp, append `&t=<seconds>s` to the video URL (e.g. Outline 05:16 →
`https://www.youtube.com/watch?v=UjG4lB2u-r4&t=316s`).

Playlist: <https://www.youtube.com/playlist?list=PLJu44Klx1pB_8GSOUeDNDllPICvMJKSut>. A sixth video in
the playlist is unavailable (removed after a copyright claim) and is not covered.

## Method

1. Downloaded the five available videos (1080p) and YouTube captions.
2. Transcribed audio with two local models — NVIDIA **Parakeet TDT 0.6B v2** (beam decoding, via
   `parakeet-mlx`) and **Whisper large-v3** (via `mlx-whisper`, vocabulary-primed) — and aligned them
   word-by-word; they agreed on 98–99% of words, and each disagreement was resolved from context.
3. Extracted ~1,550 scene-change frames, deduplicated with a perceptual hash to 346 settled keyframes,
   and pulled ~200 additional full-resolution frames/crops wherever narration referenced on-screen detail
   (Figma inspector values, before/after comparisons, hover states).
4. Fetched the three linked Notion critiques in full and cross-referenced them with the speech.
5. One analyst per video produced an evidence-backed analysis (every claim tied to a timestamp, frame, or
   Notion line); the skills were synthesized from those five analyses.
6. Recovered the archived Crit service page for the canonical scope and process framing.
7. Re-inspected the key evidence frames for every video directly (before/after chrome, Figma inspector
   values, input-vs-select crops, toolbar regroupings, permission-flow states) and re-verified 36
   quoted phrases and their timestamps against the transcripts.

Raw media, transcripts, frames and per-video analyses are kept locally (gitignored `.work/`), not
redistributed.
