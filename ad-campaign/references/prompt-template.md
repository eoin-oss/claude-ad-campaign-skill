# Prompt template — gpt_image_2 ad posters

The exact structure behind a 75/75-accepted campaign. Fixed blocks stay VERBATIM across the whole set — that's what makes 30 ads read as one campaign, not 30 ads. Only `{SCENE}`, `{hook}`, `{key}`, `{support}` change per ad.

**Two kinds of slots:**
- **Brand slots** — `{BG_HEX}` `{TEXT_HEX}` `{ACCENT_HEX}` `{CTA_TEXT}` `{FOOTER_TEXT}` — filled ONCE per brand (SKILL.md Step 1), then treated as frozen.
- **Per-ad slots** — `{SCENE}` `{hook}` `{key}` `{support}` + an optional `{SCENE-GUARD}` — the only things that change between ads.

**FROZEN:** every clause outside the slots is a frozen string — copy it character-for-character. Do not paraphrase, reorder, shorten or "improve" it, whatever model is executing. If a render fails judging, the fix is in a SLOT (scene detail, a scene-guard) — the fixed blocks never change without the user's sign-off.

**Grammatical slot rule:** `with the word "{key}"` becomes `with the words "{key}"` when the key is multi-word (e.g. "the book", "by hand"). This is the ONLY permitted flex in a frozen clause.

## Master (feed, 3:4)

```
Premium cinematic advertisement poster, vertical 3:4 composition. {SCENE — one long sentence: concrete nouns, one light source, one story beat.} Deep near-black grade ({BG_HEX}), subtle film grain, single-source cinematic lighting, editorial A24 poster aesthetic, photographic realism, premium print-ad quality. Headline in heavy lowercase grotesque sans-serif, off-white ({TEXT_HEX}), tight leading, large, stacked left-aligned in the upper third of the frame: "{hook}" — with the word "{key}" in {ACCENT_HEX}. Below it a small light monospaced support line in dimmed off-white: "{support}" Near the bottom of the frame a small rounded pill button in solid {ACCENT_HEX} containing the words "{CTA_TEXT}" in near-black lowercase. At the very bottom edge a tiny monospaced footer line in dim off-white: "{FOOTER_TEXT}". All text sharp and correctly spelled exactly as quoted, all text together occupying under 20 percent of the frame, all critical content inside the central 75 percent safe zone. {SCENE-GUARD if needed, e.g. "Handwriting on the paperwork must be illegible blur."} No other readable text anywhere, no watermark, no logo, no border.
```

## Why each clause exists

| Clause | Why |
|---|---|
| "Premium cinematic advertisement poster…" first | The model anchors on the opening noun phrase. "Poster" → deliberate typography; "photo" → text as afterthought. |
| `{SCENE}` one sentence | The main per-ad variable. The scene codes the audience — never name the niche in copy. |
| Brand block with hex codes | gpt_image_2 honours hex. Identical wording across the set = one campaign, not 30 ads. |
| "stacked left-aligned in the upper third" | Deterministic placement: the campaign look is headline-up, and the 4:5 top-trim crop rule DEPENDS on text living upper-third + bottom edge. Free-placement wording sends headlines wandering bottom-left. |
| Mono support line | Terminal texture = "working system" cue; contrast with the grotesque headline. |
| Solid accent pill "{CTA_TEXT}" | Assertive ad CTA (never the soft ask on paid). The only saturated block besides the keyword. |
| Footer at the extreme bottom edge | Survives the 4:5 top-trim; hides under platform chrome in stories. |
| "exactly as quoted" | Text accuracy is opt-in — quote every string and demand it verbatim. |
| "under 20 percent… central 75 percent safe zone" | Print-ad craft rules baked into the prompt. |
| Scene-guard "illegible blur" | Any surface that could sprout readable text (paper, screens, signs) gets explicitly blurred. |
| "No other readable text anywhere…" closer | Kills gibberish background text — the #1 AI slop tell. |

## Story twins — off by default

Don't produce 9:16 twins of the masters by default: if feed posts get reposted to stories anyway, twins double the credit spend for the same creative. If a one-off vertical is explicitly requested: `3:4` → `9:16`, headline `upper third` → `upper quarter with generous empty space above and below`, append `Composition leaves extra breathing room at the very top and bottom edges for platform interface elements.`, and re-stage the scene — never stretch.

## Sequence frames (3-frame story arc, 9:16)

- Open with: `Premium cinematic advertisement poster, vertical 9:16 composition, one frame of a three-frame Instagram story sequence.`
- **f1 hook / f2 turn: NO button** — copy + footer only. **f3 CTA: "a prominent rounded pill button"** (vs "small" on masters).
- Write scene continuity into the words: "The same workshop bench with the parcel now sealed…" — the model can't see f1, so f2/f3 prompts must carry the memory.
- Arc logic: f1 names the pain in their world → f2 twists the knife or flips the frame → f3 lands the promise + CTA.

## Scene formula (how to write {SCENE} without improvising)

One long sentence assembled as: **[shot type] + [concrete subject with 2–3 specific props] + [ONE light source] + [place/world cue]**.

- Shot types that work: overhead top-down · macro close-up · wide empty room · single object centered · hand + instrument.
- The scene codes the audience — pick the world from the copy-matrix row, never name it in copy.
- **Light: mix day and night across the set.** Night/single-lamp is one mode, not THE mode — daylight works inside a dark brand world (soft morning light through a window, bright overcast, low sun) because the frozen grade block keeps the palette. The after-hours beat is solid for pain-angle concepts; don't let it become every ad.
- **CLEAN SETS — grime is banned** (hard rule): no dirt, mud, stains, crusted/filthy objects, oily rags, mould, decay, squalor. Premium-worn is fine (aged brass, patina, worn oak, used tools); FILTHY is not — if a prop would look wrong in an A24 poster's art department, it doesn't go in the sentence. Say "clean workshop bench", "well-kept ledger" — never "grimy", "dirty", "stained", "muddy".
- BANNED: gradients, abstract 3D renders, floating UI, collages, more than one light source, readable surfaces without a blur-guard, anything that couldn't be photographed on a real set.
- Example scenes in the formula (one night, one day):
  - "Overhead top-down shot of a workshop bench covered in handwritten order slips, a brass hinge jig and a half-wrapped parcel, one warm task lamp pooling light in the darkness, late-evening maker's studio."
  - "Wide shot of an empty café dining room with chairs still upturned on the tables and a single order pad waiting on the counter, bright overcast morning light through the front glass, an hour before open."
- Keep every accepted scene sentence — your own corpus becomes the library you remix next campaign instead of inventing from zero.

Hook calibration (steal the cadence, not the words): "how many hours did admin eat this week?" · "closing time shouldn't mean paperwork time." · "your best work is stuck in a spreadsheet." · "the follow-up you forgot cost more than this ad." — short declaratives, lowercase, one twist, zero hype.

## Model facts (checked 2026-07)

- Ratios: 1:1, 4:3, 3:4, 16:9, 9:16, 3:2, 2:3 — **no 4:5**. Feed masters = 3:4 built for top-trim.
- 7 credits/image at quality high + 2k. `--wait --json` blocks until done.
- Content filter dislikes branded/alcohol nouns → de-brand the object ("whiskey cask" → "oak barrel aging cellar").
