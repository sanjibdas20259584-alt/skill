# Style: Product UGC Ads (meta-prompts and video briefs)

This category is different from the rest of the archive: these are **prompts that write
prompts**, plus one fully worked video prompt. They are for product advertising, not
portraiture. Two sources: the Seedance 2.0 production guide [S02] and the Creatify Agent
Brief Engine [S08].

Everything is verbatim. Source tags map to `references/source-index.md`.

**See also:** the full workflow, settings, realism rules, hook formulas, gesture table
and quality check for this category are in `technique-notes.md` §10–§13.

---

## PRODUCT-01 — The Universal UGC Master Prompt

- **Source:** [S02] https://docs.google.com/document/u/0/d/1UcdHQioQXuQiEvM0t42jHIQ48etknLYt1oEH8vW6z_I/mobilebasic (STEP 5)
- **Type:** prompt-formula (a meta-prompt: you paste this into an LLM to have it write your Seedance prompt)
- **Style category:** product UGC ad
- **Target model:** Seedance 2.0 (video). Character reference frame generated in GPT-5 image model or Nano Banana 2, on Higgsfield or Freepik AI.

> This master prompt acts as your UGC video director brain. Paste this whenever creating a product video — it will generate a polished, realistic Seedance 2.0 prompt for you.

**Prompt:**

```
I'm attaching an image of my product and character.
Act as an expert UGC ad director, TikTok scriptwriter, direct-response
marketer, and Seedance 2.0 prompt engineer.
Create one polished 15-second Seedance 2.0 prompt for a realistic UGC-style
product ad designed for TikTok/Reels in vertical 9:16.
Study the product image carefully and preserve exact shape, colour, packaging,
branding, logo placement, label text, texture, size, and proportions.
Use the character reference for identity only.
The final video should feel like a real creator casually filmed it on their
phone in a believable everyday setting.
Include:
– Strong opening moment
– Natural product introduction
– Realistic product interaction
– Grounded benefit
– Casual final beat / CTA
Dialogue must feel natural and unscripted.
Avoid exaggerated claims or transformations.
Video specs: vertical 9:16, handheld phone movement, natural lighting,
imperfect framing, realistic skin texture, believable environment,
product interaction, ambient sound only, no music, no voiceover,
no on-screen text.
Output one timestamped Seedance 2.0 prompt.
OPTIONAL TARGETING ADD-ON:
The target customer is: [describe your audience]
The main problem/desire: [describe the pain point]
Advert angle: [e.g. lifestyle / before-after / social proof]
```

---

## PRODUCT-02 — The Viral Hook Generator Prompt

- **Source:** [S02] (STEP 6)
- **Type:** prompt-formula (meta-prompt)
- **Style category:** product UGC ad — hooks
- **Target model:** Seedance 2.0

> Your first 2 seconds determine performance. Use this prompt to generate 10 scroll-stopping opening hooks that grab attention before anyone can swipe away.

**Prompt:**

```
Act as an expert viral short-form creative director and Seedance 2.0
prompt engineer.
Generate 10 chaotic hyper-realistic phone-camera hook ideas designed
to instantly stop scrolling.
Hooks must:
– Feel raw and believable
– Include realistic physics
– Begin with a strong pattern interrupt
– Include a punchline line of dialogue
– Use ambient sound only
– Avoid cinematic polish
Output for each hook:
Title | Idea Summary | Why It Works | Seedance Prompt
Spoken Line | Sound Design | Realism Upgrades
```

**EXAMPLE HOOK IDEAS THAT WORK** (from the same source):

- Ceiling crash / object falling toward camera
- Door slam entrance
- Person appearing mid-frame unexpectedly
- Unexpected interruption mid-sentence
- Object thrown directly at lens

---

## PRODUCT-03 — Worked Example: Diet Coke Seedance Workflow

- **Source:** [S02] (STEP 8)
- **Type:** text-to-video prompt (fully worked, timestamped)
- **Style category:** product UGC ad
- **Target model:** Seedance 2.0, 15-second mode, vertical 9:16, 1080p, ambient audio only

> Here is a full, production-ready Seedance 2.0 prompt you can study and adapt for your own products. Notice how every detail — identity, product fidelity, and scene realism — is specified.

**Prompt:**

```
15-second Seedance 2.0 UGC ad, vertical 9:16, hyper-realistic phone-shot
selfie video in a believable modern bedroom/kitchen at home, natural indoor
daylight from a window, handheld phone movement, imperfect framing,
casual creator energy.
Character: Same woman's face, hair, skin tone — natural skin texture,
visible pores, subtle freckles, tiny facial movements, realistic hands,
relaxed confident expression.
Product: Diet Coke 12-pack + silver cans. Preserve exact red branding,
logo, '12 Cans', 'No Sugar No Calories', correct proportions,
material texture — no warping.
0–4s:   Creator opens mid-thought, phone slightly too close. Glances at
        Diet Coke pack. 'Okay, this is literally my go-to when I want
        something cold and fizzy at home.' Ambient sound only.
4–9s:   Handheld cut — close-up of picking up one can. Fingers wrap
        naturally. Opens with a crisp pop. Condensation visible.
        'I just keep a pack in the fridge for those random cravings.'
9–13s:  Casual sip in doorway. Soft natural movement. Authentic swallow.
        Subtle refreshment expression. 'It tastes like the soda moment
        I want, without overthinking it.'
13–15s: Can held near frame. Pack visible in background. Small nod.
        'Honestly, that's it — simple, cold, and always there when
        I want it.'
No music. No voiceover. No on-screen text. No cinematic lighting.
```

---

## PRODUCT-04 — The Master Context Prompt

- **Source:** [S08] https://trusted-impulse-8a0.notion.site/The-Creatify-Agent-Brief-Engine-Drop-In-Doc-38e7fe3e7f3d817f954bd241ac7cc44c
- **Type:** prompt-formula (session-level context lock)
- **Style category:** product UGC ad
- **Target model:** Creatify Agent

> Paste once at session start. This single move is what locks consistency.

**Prompt:**

```
PRODUCT: [name] — [what it does in one plain sentence].
PRICE: [exact price or range, plus any offer].
WHO IT'S FOR: [age / type of person / situation].
THE PAIN: [the problem it solves].
THE OUTCOME: [what they get or feel after].
TONE: [2–3 words, e.g. warm, honest, a little playful].

Treat every brief I send after this as a UGC-first, native-style ad
(real creator, real phone, natural light) unless I say otherwise.
```

> Customize: fill every bracket. The more specific the pain and outcome, the less Creatify guesses — and guessing is what makes ads drift.

**Note on formatting:** the Notion page renders this block with the labels run together
(`PRODUCT:[name]…PRICE:[exact price…`). The line breaks above restore the intended
structure; the wording is unchanged.

---

## PRODUCT-05 — The Video Brief: Five Beats On A Clock

- **Source:** [S08]
- **Type:** prompt-formula (script skeleton)
- **Style category:** product UGC ad
- **Target model:** Creatify Agent

**Prompt:**

```
[0–4s]   HOOK — the exact words the avatar says. Use Hook A. Lands fast.
[4–12s]  AGITATE — name the pain in human language. Specific and real.
         One flowing thought, not a list. Make them feel it.
[12–20s] REVEAL — the payoff. Name the product and what it does.
         The key word from the hook comes back here.
[20–23s] PROOF — one real result, number, or before/after. One sentence.
[23–25s] CTA — natural, not salesy. Feels like the next logical step.
```

> Add these four direction lines:

```
AVATAR: [your locked character — what they wear, where they are]
VISUAL STYLE: iPhone UGC, natural light, imperfect framing, real room
MUSIC: [soft / energetic / none] — [one-word mood]
ON-SCREEN TEXT: [exact overlay words + when they appear]
```

> The consistency lock: keep the AVATAR and VISUAL STYLE lines identical across every ad in a batch. Only the script changes — that's what makes ten ads feel like one creator.

---

## PRODUCT-06 — The Paste-Ready Creatify Agent Block

- **Source:** [S08]
- **Type:** prompt-formula (final assembly block)
- **Style category:** product UGC ad
- **Target model:** Creatify Agent

**Prompt:**

```
PRODUCT CONTEXT: [3–4 lines from your Master Context]
TARGET: [1–2 lines — audience + main pain]
TONE: [2–3 words]
AD BRIEF: [the full 5-beat script, as plain instructions]
VISUAL STYLE:
- iPhone UGC, natural light
- Same locked avatar, same product image
- Quiet body, one slow product move
- Real room, real reflections

CTA: [your comment CTA line]
```

---

## PRODUCT-07 — Caption + Comment CTA line

- **Source:** [S08]
- **Type:** prompt-formula (copy template, not an image prompt)
- **Style category:** product UGC ad — caption
- **Target model:** n/a (social copy)

**Template:**

```
Comment "[KEYWORD]" and I'll send you [the specific thing].
```

> Customize: keyword connects to the product or outcome. Deliverable is specific — "the exact brief," "the full workflow," never "a guide." Say "and I'll send you," never "to receive."

> Caption rules: line 1 is the hook, short paragraphs, one idea each, conversational like texting a smart friend, CTA on the last line, no hashtags in the body.

---

## PRODUCT-08 — The three hook patterns

- **Source:** [S08]
- **Type:** prompt-formula (hook templates)
- **Style category:** product UGC ad — hooks
- **Target model:** Creatify Agent

> The first line is 80% of the ad. Open with "you/your," include a real number, land the point before the line ends, plain enough for a 15-year-old.

| Hook | Pattern & Example (verbatim) |
|------|------------------------------|
| A — Relief First | Remove the shame, then land the point. "You're not bad at [thing] — you just never had [the simple fix]." |
| B — Direct Accusation | Blunt, second-person, money or time pain. "You're wasting [X hours / $X] on [the old way]." |
| C — Curiosity Gap | A counterintuitive line that forces the swipe. "The reason [common belief] is actually backwards." |

> Customize: drop a real number into every hook — "3 minutes," "$29," "twice as fast." Vague hooks don't convert.

---

## Note on a referenced-but-not-published asset

[S08] links to a file it calls **"The Raw Skill File" → `CREATIFY-BRIEF-SKILL.md`**, described as:

> This is the actual skill file behind everything above. Paste it into Claude or ChatGPT, or load it into Creatify Agent as context, and it runs the full intake → brief workflow for you on any product.

The page renders only the file's *name* and a copy button — the file body is not present
in the page's text content, so its contents could not be extracted. Nothing has been
reconstructed for it. Everything above is what the page actually publishes.
