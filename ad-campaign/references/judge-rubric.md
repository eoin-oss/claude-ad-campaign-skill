# Judge rubric — accept/reject every render

Every image gets Read with vision and a written verdict in `judgement-log.md`. No image ships unlooked-at. Don't make the human the only filter — this rubric is the filter; they veto, they don't QA.

## The 7 criteria

| # | Criterion | The question | FAIL looks like |
|---|---|---|---|
| 1 | **Text accuracy** | Is every quoted string rendered exactly — spelling, casing, punctuation? | Any misspelled/missing/extra word in hook, support, CTA or footer |
| 2 | **Instant read** | Does the concept land in under a second at thumbnail size? | You have to study it; the metaphor needs explaining |
| 3 | **Who-is-this-for** | Does the visual world code an audience without naming it? | Generic office-stock nothingness |
| 4 | **No slop** | Zero AI tells? | Gibberish background text, warped anatomy, melted objects, plastic skin |
| 5 | **Brand world** | Correct base grade, single accent colour, correct type classes, one light source? | Wrong palette, multiple accent colours, gradient backdrops; **grimy/filthy set — dirt, mud, stains, crusted objects, decay (hard FAIL: premium-worn ≠ filthy)** |
| 6 | **Slap factor** | Would the brand owner stop scrolling? Premium poster or filler? | "Fine" is a FLAG; boring is a FAIL |
| 7 | **Craft** | Composition, lighting, believable physical detail? | Impossible shadows, floating type, cheap render feel |

**Calibration notes:** (1) Grime is a FAIL, not a FLAG — renders that technically pass every other criterion still get rejected by humans as "too filthy looking". Aged/patina/worn = premium; dirt/mud/stains/crusted = rejected. (2) Daytime scenes are VALID brand world — don't mark a daylit set down for not being night; the day/night mix is deliberate.

## Verdicts

- Per criterion: **PASS / FLAG / FAIL**.
- **Accept = zero FAIL and ≤1 FLAG.** Log every verdict WITH reasons — the log is the audit trail and next campaign's training data.
- **Tiebreak (binding for any executor model): uncertain between FLAG and FAIL → FLAG.** FAIL is reserved for defects a scrolling human would catch: wrong words, broken anatomy, gibberish text, off-palette, boring. Over-rejecting burns credits faster than under-rejecting burns quality — the FLAG log catches drift.
- Reject → regen max 2 rounds (tweak the SLOT that failed — scene detail or scene-guard — never the frozen blocks; don't reroll blind). Still failing → cut the concept; 29 great ads beat 30 with a forced one.
- **Stop-loss: if >20% of a wave FAILs, STOP generating.** That's a systemic problem (template drift, model change, wrong copy) — reassess with the user before spending another credit. Individual regens can't fix a systemic miss.

## Credit discipline — the ignore list

Set-level nits that are LOGGED but NEVER regenned (invisible at delivery size or covered by platform UI):

- Apostrophe glyphs vary curly/straight between renders
- CTA pill drifts bottom-center ↔ bottom-left
- Footer hugs the extreme bottom edge (by design — 4:5 crops trim the TOP; story chrome covers it)
- Diegetic real-world signage in scene (e.g. an EXIT sign on a stage) — natural, on-concept
- Tiny illegible maker's marks/engravings — within the "no readable text" spirit
- Single-word weight drift in the mono support line (one word renders bolder) — model-random, invisible at delivery size

If a nit is only visible above delivery size, it does not cost 7 credits. Only regen what a scrolling human would catch.

## Failure modes → fixes

| Symptom | Cause | Fix |
|---|---|---|
| HTTP 502 in CLI output / HTML in the JSON file | API hiccup | Re-run the same command; no prompt change |
| `status: failed`, empty `result_url` (twice) | Content filter | De-brand the object noun ("whiskey cask" → "oak barrel aging cellar") |
| curl "blank argument" | Empty result_url | Inspect JSON before downloading |
| Session expired | Auth TTL | `higgsfield auth login`, surface the device-flow URL to the user |
| Readable gibberish on props | Missing scene-guard | Add "…must be illegible blur" for that surface + keep the closing no-other-text clause |
| Blank glaring screen in scene | Model dodges screen content | Prompt the screen as "dim abstract glow" or angle it away |

## Log format

```markdown
### {id} ({concept}) — ACCEPT ✓ / REJECT ✗
{One-to-three sentences: what lands, any FLAG + why it's acceptable, crop/placement notes.}
```

End every round with running totals; end the campaign with a final tally table + credit spend (`higgsfield account status` before/after).
