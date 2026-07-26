---
name: text-to-image-prompt-archive
description: >
  A verbatim archive of 210+ text-to-image and image-to-image prompts, prompt formulas
  and technique rules, extracted from 25 published prompt libraries (Google Docs, Notion
  pages, Drive PDFs) covering AI-influencer realism, UGC selfies, mirror selfies, flash
  and nightlife photography, editorial street candids, travel and vacation lifestyle,
  macro detail shots, streetwear/football-jersey styling, Higgsfield Soul 2.0
  technical+HEX prompts, male lifestyle portraits, artistic medium transfer (30
  image-to-image style blocks), and product UGC video briefs. Every prompt is stored
  exactly as published, tagged with its source URL, type, style category and target
  model. Use this when writing, editing, critiquing or sourcing prompts for photoreal
  human imagery, AI-character content, identity-preserving image edits, or UGC ad
  creative.
when_to_trigger: >
  Trigger when the user asks for an image prompt, asks to make an AI image look real or
  "less AI", asks how to preserve a face across generations, wants a negative prompt,
  wants a mirror selfie / UGC selfie / influencer / travel / flash / editorial-street
  prompt, wants to restyle an existing portrait into a material or a world, wants a
  product UGC ad brief or Seedance/Creatify script, or names any of: GPT Image 2, Nano
  Banana 2, Higgsfield Soul 2.0, Seedance 2.0, Midjourney, Flux, Arcads, Creatify.
license: Archive of third-party published material; see references/source-index.md for provenance.
---

# Text-to-Image & Image-to-Image Prompt Archive

An **archive, not a rewrite.** Every prompt here is stored exactly as it was published,
including source typos, OCR artefacts, uppercase formatting and mid-sentence truncations.
Nothing has been paraphrased, tidied, shortened or invented. When you serve a prompt from
this archive, serve it as written — if you want to change it, say that you are changing
it.

- **25 of 26 source links read in full.** 1 is logged as unreadable with the full list of access attempts.
- **~212 unique prompt entries** across 11 style files, plus formulas, locks, add-ons and negative-prompt banks in the technique notes.
- **Every entry carries:** source tag → URL, type, style category, target model (or "unspecified"), and its paired negative prompt where the source supplied one.

---

## Pick a file

| If the user wants… | Open |
|---|---|
| A phone-camera selfie that reads as a real camera roll — cars, gyms, hallways, stairwells, convenience stores, bedrooms, rooftops, extreme close-ups | `references/style-ugc-selfie-realism.md` (25) |
| Hard on-camera flash, neon nightlife, Y2K point-and-shoot, party photography, night pool | `references/style-flash-and-nightlife.md` (13) |
| Street-style, transit, restaurant, "caught mid-moment" editorial-candid frames; overhead fisheye selfies | `references/style-editorial-candid-street.md` (16) |
| Mirror selfies — a complete 30-prompt character system across four emotional registers | `references/style-mirror-selfie.md` (30 + 2 cross-refs) |
| Beach, resort, alpine, ski, desert, poolside, holiday lifestyle | `references/style-travel-and-vacation.md` (48) |
| Macro / texture / body-part crops — hands, shoulders, shoes, gloves, skin | `references/style-influencer-detail-shots.md` (9) |
| Turning an existing portrait into a material or a world (stained glass, marquetry, Risograph, Celestial Renaissance…) | `references/style-artistic-medium-transfer.md` (30) |
| Oversized retro football jerseys as luxury streetwear; branded-garment fidelity | `references/style-streetwear-football-jersey.md` (8) |
| Prompts with an explicit technical spine — kelvin, focal length, ISO, shutter, subject distances, locked HEX palettes | `references/style-soul-2-technical-hex.md` (17) |
| Third-person male lifestyle portraits — café, city, coastal, ship deck | `references/style-male-self-portraits.md` (8) |
| Product advertising — UGC master prompts, hook generators, 5-beat video briefs, a worked Seedance ad | `references/style-product-ugc-ads.md` (8) |
| **The rules** — why any of this works: lighting, composition, camera language, texture, identity locks, realism add-ons, negative-prompt banks | `references/technique-notes.md` |
| **Worked examples** — input idea → assembled final prompt, ten of them | `examples/prompt-examples.md` |
| **Provenance** — which link gave which prompt, what was merged, what was unreadable | `references/source-index.md` |

---

## Routing by task, not by category

**"Make this look real / less AI."**
→ `technique-notes.md` §1 (Realism Formula: destroy perfection, phone-camera logic, tiny
details, physical evidence, natural light, environment imperfections, the Realism Stack)
and §2 (GPT Image 2 realism guide). Then §3 for the two universal realism add-ons and §4
for the "Don't Make It Look AI" block — these are paste-on-the-end fixes.

**"Keep my face / my character's face the same."**
→ Three different mechanisms, pick by job:
- Editing one photo into a new medium or world → `technique-notes.md` §7 (Medium Lock, World Lock, The Ending) and the Lock→Style→Ending order.
- Building a recurring AI character → `technique-notes.md` §6 (the reference owns identity; never write face/body descriptors).
- Dropping a real person into an existing prompt → `technique-notes.md` §15 (three face-replacement lines).

**"Write me a negative prompt."**
→ `technique-notes.md` §17 has five complete banks. Prefer the one attached to the actual
prompt you're using — most entries in the style files carry their own.

**"I need a whole set / carousel / campaign, not one image."**
→ `examples/prompt-examples.md` Examples 5 and 6 (one character + one location → six and
five frames), and Example 10 (posting order). Plus `technique-notes.md` §9.

**"Product ad."**
→ `style-product-ugc-ads.md` for the paste-ready blocks; `technique-notes.md` §10–§13 for
the realism rules, the one-gesture rule, hook patterns and pre-flight quality check.

**"Which model should this go to?"**
→ Every entry has a target model line. Most are `unspecified`. The ones that are stated:
GPT Image 2 / GPT Image 2.0 (S07, S10, S23, S24, S25, S26 and the jersey-swap step),
Nano Banana 2 (S02, S24), GPT-5 image model (S02), Higgsfield Soul 2.0 (S11–S13, S15–S22),
Seedance 2.0 (S02, video), Creatify Agent (S08, video), Midjourney (S23, named as an
alternative). `technique-notes.md` §2 also records which camera names to *avoid* naming.

---

## Non-negotiables when using this archive

1. **Don't rewrite source prompts.** If asked to improve one, produce the improvement as a clearly-labelled new variant next to the original, and never overwrite the archived text.
2. **Don't invent prompts** and attribute them to a source. If a needed prompt doesn't exist here, say so and write a new one labelled as new.
3. **Carry the source tag.** Whenever you hand a prompt to a user, include its `[S##]` and what it is, so provenance survives the copy-paste.
4. **Preserve the oddities.** Several entries contain source-side artefacts — a stray quote mark in DETAIL-01, a duplicated line in TRAVEL-24, prompts that end mid-sentence in TRAVEL-44 / TRAVEL-46 / JERSEY-08, an OCR-mangled hex tail in SOUL-09, an uppercase-only rendering across the Soul 2.0 PDFs. These are flagged inline. They are the record, not errors to fix.
5. **One source is unreadable.** S14 (`drive.google.com/file/d/1-fRC5eNsHBUekWbZ20yhrFNQhWpaL4Z3`) is an access-restricted PDF. Six URL variants were tried; all returned HTTP 500 or a sign-in wall. Nothing from it is reconstructed or guessed. Full attempt log in `references/source-index.md`.

---

## What's in the box

```
SKILL.md                                    ← you are here
references/
  source-index.md                           ← all 26 links, status, dedup log, unreadable log
  technique-notes.md                         ← 17 sections of extracted rules and formulas
  style-ugc-selfie-realism.md                ← 25 prompts
  style-flash-and-nightlife.md               ← 13 prompts
  style-editorial-candid-street.md           ← 16 prompts
  style-mirror-selfie.md                     ← 30 prompts + skeleton + tech tag
  style-travel-and-vacation.md               ← 48 prompts
  style-influencer-detail-shots.md           ←  9 prompts
  style-artistic-medium-transfer.md          ← 30 image-to-image style blocks + 2 locks + ending
  style-streetwear-football-jersey.md        ←  8 prompts + two-model workflow
  style-soul-2-technical-hex.md              ← 17 prompts (camera-spec and HEX-locked)
  style-male-self-portraits.md               ←  8 prompts + face-replacement line
  style-product-ugc-ads.md                   ←  8 meta-prompts, briefs and one worked video prompt
examples/
  prompt-examples.md                         ← 10 worked examples, input idea → final prompt
```

### technique-notes.md section map

| § | Contents | Source |
|---|----------|--------|
| 1 | The Realism Formula For AI Influencers — 7 rules incl. the Influencer Realism Stack | S03 |
| 2 | GPT Image 2 guide — composition, lighting, camera style, face, hair, expression, clothes, background, palette, keyword list | S10 |
| 3 | Two universal realism add-ons (both preserved separately) | S01 |
| 4 | The "Don't Make It Look AI" block | S10 |
| 5 | Pro tips for GPT Image 2 | S10 |
| 6 | Mirror-selfie craft — 5 non-negotiables, 7 laws, prompt skeleton, tech tag, swap table, format extensions | S09 |
| 7 | Image-to-image identity locks — Medium Lock, World Lock, The Ending, prompt ordering, the three families | S07 |
| 8 | Before-you-generate checklist, the 9-step Arcads run, common mistakes | S07 |
| 9 | Carousel sequencing that works | S07 |
| 10 | UGC video realism rules + the two conversion layers | S08 |
| 11 | The product-moment gesture table (never stack two) | S08 |
| 12 | Hook engineering + the 5-point pre-generation quality check | S08 |
| 13 | Seedance 2.0 production workflow, settings, 5-beat structure, scaling system | S02 |
| 14 | The Soul 2.0 → GPT Image 2 jersey-swap workflow | S19 |
| 15 | Three face-replacement / identity-preservation openers | S10, S23, S24 |
| 16 | Soul 2.0 camera-spec vocabulary, slot by slot | S11, S12 |
| 17 | Negative-prompt vocabulary bank — five complete sets | all |

---

## Coverage note

Prompt counts by source are in `references/source-index.md`. The archive is weighted
heavily toward photoreal human imagery on smartphone-camera logic, because that is what
the supplied libraries contain. There is exactly one non-photoreal family in here — the
30 artistic medium-transfer blocks in `style-artistic-medium-transfer.md` — and it is the
only pure image-to-image family. If a request falls outside these registers, say so
rather than stretching an archived prompt to cover it.
