# Text-to-Image & Image-to-Image Prompt Archive — AI Skill Package

A reusable AI Skill package archiving **~212 prompts, prompt formulas and technique
rules** extracted verbatim from 25 published prompt libraries (Google Docs, Notion pages,
Google Drive PDFs).

**Start at [`SKILL.md`](SKILL.md)** — it carries the frontmatter, the index of what's
inside, and the routing table for which reference file to open for which task.

## Structure

```
SKILL.md                                     frontmatter + index + routing
references/
  source-index.md                            all 26 source links, status, dedup log, unreadable log
  technique-notes.md                         17 sections of extracted principles and formulas
  style-ugc-selfie-realism.md                25 prompts
  style-flash-and-nightlife.md               13 prompts
  style-editorial-candid-street.md           16 prompts
  style-mirror-selfie.md                     30 prompts + skeleton + tech tag
  style-travel-and-vacation.md               48 prompts
  style-influencer-detail-shots.md            9 prompts
  style-artistic-medium-transfer.md          30 image-to-image style blocks + 2 locks + ending
  style-streetwear-football-jersey.md         8 prompts + two-model workflow
  style-soul-2-technical-hex.md              17 prompts (camera-spec / HEX-locked)
  style-male-self-portraits.md                8 prompts + face-replacement line
  style-product-ugc-ads.md                    8 meta-prompts, briefs, one worked video prompt
examples/
  prompt-examples.md                         10 worked examples: input idea → final prompt
```

## Archive principles

This is an **archive, not a rewrite**. Every prompt is stored exactly as published —
including source typos, OCR artefacts, uppercase formatting and mid-sentence truncations,
all flagged inline where they occur. Nothing was paraphrased, condensed or invented.

Every entry is tagged with:

- **source link** (via an `[S##]` tag resolved in `references/source-index.md`)
- **type** — text-to-image / image-to-image / prompt-formula / technique-explainer
- **style category**
- **target model** — or `unspecified` where the source didn't state one

Paired negative prompts are kept directly beneath the prompt they belong to.

## Source coverage

25 of 26 links were read in full, chunk by chunk to the last chunk. **One source (S14) is
access-restricted and could not be read**; six URL variants were attempted and the full
log is in the "Unreadable Sources" section of `references/source-index.md`. No content
was reconstructed or guessed for it.

Deduplication decisions — what was merged and what was deliberately kept as separate
variants — are logged in the same file.
