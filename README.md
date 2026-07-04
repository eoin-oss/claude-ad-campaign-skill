# ad-campaign

A skill for [Claude Code](https://claude.com/claude-code). Hand Claude your brand and it plans, generates, judges and packages a full paid-social ad campaign — feed masters plus 3-frame story sequences — end to end: copy matrix → frozen prompt template → direction gate → batch generation → vision judge loop → launch package with captions.

Built from a real 30-ad campaign that shipped **75/75 accepted at ~7.5 credits per asset**, then re-validated cold on a smaller model with zero improvisation. The trick is front-loading the judgment: copy is judged as text before it costs credits as pixels, and every image is judged with eyes — against a written rubric — before it's called done.

## What's in it

```
ad-campaign/
  SKILL.md                        the pipeline (8 steps, intake → honest report)
  references/
    prompt-template.md            the frozen prompt template + clause-by-clause WHY
    judge-rubric.md               7 criteria, accept thresholds, regen policy, ignore-list
```

This is a **blank template** — the brand is parameterized. You fill five slots once (background hex, text hex, one accent hex, CTA label, footer line) and the frozen template becomes *your* frozen template.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- The [Higgsfield](https://higgsfield.ai) CLI, authenticated, with credits (images are generated with `gpt_image_2` at ~7 credits each at 2k/high)

## Install

```bash
git clone https://github.com/eoin-oss/claude-ad-campaign-skill.git
cp -r claude-ad-campaign-skill/ad-campaign ~/.claude/skills/ad-campaign
```

## Use

```
build me an ad campaign for <brand>: 30 masters + a story sequence per angle
```

Claude will ask for (or default) the campaign variables, have you fill the brand kit, write every ad as a copy-matrix row first, render a 2–3 image direction gate for your sign-off, then batch the rest — judging every render against the rubric and packaging the accepted set per-angle with caption packs.

## How it works

1. **Intake** — lock volume, placements, CTA register, budget. All defaults are stated and veto-able.
2. **Brand kit** — five slots, filled once, then frozen.
3. **Copy matrix** — every ad is a row (angle · hook · key · support · world) and gets voice-checked as text, where iteration is free.
4. **Prompts from a frozen template** — only the scene and the copy change per ad; identical fixed clauses are what make 30 ads read as one campaign.
5. **Direction gate** — 2–3 renders across the distinct visual modes before the batch spend is unlocked.
6. **Generate + judge loop** — every image is read with vision and scored on 7 criteria (text accuracy, instant read, who-is-this-for, no slop, brand world, slap factor, craft). Accept = zero FAIL, ≤1 FLAG. Failed concepts get 2 regen rounds, then they're cut, not forced.
7. **Package** — per-angle folders with masters, sequences and captions, plus an honest report: every flag surfaced, credit spend before/after.

## Why

Volume image generation fails in two boring ways: you burn credits iterating on copy that was never good as *text*, and you ship renders nobody actually looked at. This pipeline moves all the cheap judgment before the spend and makes the expensive judgment (eyes on every image, written verdicts) non-optional. The rubric — not your patience — is the quality filter.

## License

MIT — free to use, adapt, and share.

---

Built by Eoin Wells — [@ewells___](https://www.instagram.com/ewells___/).
