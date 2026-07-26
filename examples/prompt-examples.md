# Worked Examples — input idea → final prompt

Curated end-to-end examples pulled **directly from the sources**. Each one shows a
starting intent and the exact assembled prompt the source published for it. Nothing here
is invented; where a source didn't state an intent in words, the intent line is a plain
restatement of the source's own section heading and is marked as such.

Source tags map to `references/source-index.md`.

---

## Example 1 — Image-to-image: one portrait → stained glass

**The one fully assembled prompt the source publishes**, under its own heading
"What A Finished Prompt Looks Like". This is the canonical demonstration of the
Lock → Style → Ending order.

- **Source:** [S07] https://trusted-impulse-8a0.notion.site/30-Visual-Language-Prompts-One-Portrait-Thirty-Worlds-3a87fe3e7f3d8106b293ffe171b250aa
- **Input idea:** you have one clear portrait photo; you want the same photograph rebuilt entirely out of stained glass, with the face unchanged.
- **Type:** image-to-image
- **Target model:** GPT Image 2 (in Arcads AI), 4:5 for feed or 1:1 for grid

The source's framing:

> Here is one fully assembled, so you can see the shape before you build your own.

**Final prompt (all three parts, in order):**

> Use the uploaded image as the exact identity reference. Preserve the person's face, facial structure, hairstyle, skin tone, expression, body proportions, clothing, pose, camera angle, framing, lighting, background, and every object exactly as they appear. Never change the identity or composition. Only transform the visual medium into the requested art form. The result should look like the exact same photograph recreated entirely in that medium.
>
> Recreate the photograph as an elaborate stained glass window. Individual pieces of coloured glass joined with lead came, luminous transmitted light, cathedral craftsmanship, rich jewel tones, textured glass surfaces, and authentic handcrafted imperfections.
>
> Do not alter the person's identity, facial features, hairstyle, expression, clothing, pose, lighting, camera angle, or framing. Do not add or remove objects on the person. Preserve the original composition exactly while accurately reproducing the textures, depth, craftsmanship, and material properties of the requested treatment. High detail, high fidelity to the source photograph.

**Why this shape:**

> That is the whole system. Lock, style, ending. Every one of the thirty below slots into the middle.

To swap in any of the other 29 treatments, replace only the middle paragraph with a
style block from `references/style-artistic-medium-transfer.md`. Use the **Medium Lock**
(above) for Families One and Two; swap in the **World Lock** for Family Three.

---

## Example 2 — Product video: product photo + avatar → 15-second Seedance UGC ad

The archive's most complete "brief in, prompt out" worked example: a meta-prompt, the
workflow that surrounds it, and the finished output prompt for a real product.

- **Source:** [S02] https://docs.google.com/document/u/0/d/1UcdHQioQXuQiEvM0t42jHIQ48etknLYt1oEH8vW6z_I/mobilebasic
- **Input idea:** you have a Diet Coke 12-pack and a locked AI character; you want a 15-second TikTok/Reels UGC ad that reads as a real creator filming at home.
- **Type:** technique-explainer → prompt-formula → text-to-video prompt
- **Target model:** reference frame on **GPT-5 image model or Nano Banana 2** (via Higgsfield or Freepik AI); video on **Seedance 2.0**

### Step A — the settings the source specifies

| Setting | Value |
|---------|-------|
| Format | Vertical 9:16 or 16:9 |
| Duration | 15 seconds |
| Style | Hyper-realistic |
| Resolution | 1080p |
| Audio | Ambient only |

Plus the identity rule: *"Use this image ONLY for identity consistency — not scene composition. This image becomes your identity anchor for the video model."*

### Step B — the meta-prompt you paste (abridged pointer)

The full **Universal UGC Master Prompt** is in
`references/style-product-ugc-ads.md` § PRODUCT-01. It instructs the model to
"Act as an expert UGC ad director, TikTok scriptwriter, direct-response marketer, and
Seedance 2.0 prompt engineer" and to "Output one timestamped Seedance 2.0 prompt."

### Step C — the finished prompt it produces

> 15-second Seedance 2.0 UGC ad, vertical 9:16, hyper-realistic phone-shot
> selfie video in a believable modern bedroom/kitchen at home, natural indoor
> daylight from a window, handheld phone movement, imperfect framing,
> casual creator energy.
> Character: Same woman's face, hair, skin tone — natural skin texture,
> visible pores, subtle freckles, tiny facial movements, realistic hands,
> relaxed confident expression.
> Product: Diet Coke 12-pack + silver cans. Preserve exact red branding,
> logo, '12 Cans', 'No Sugar No Calories', correct proportions,
> material texture — no warping.
> 0–4s:   Creator opens mid-thought, phone slightly too close. Glances at
>         Diet Coke pack. 'Okay, this is literally my go-to when I want
>         something cold and fizzy at home.' Ambient sound only.
> 4–9s:   Handheld cut — close-up of picking up one can. Fingers wrap
>         naturally. Opens with a crisp pop. Condensation visible.
>         'I just keep a pack in the fridge for those random cravings.'
> 9–13s:  Casual sip in doorway. Soft natural movement. Authentic swallow.
>         Subtle refreshment expression. 'It tastes like the soda moment
>         I want, without overthinking it.'
> 13–15s: Can held near frame. Pack visible in background. Small nod.
>         'Honestly, that's it — simple, cold, and always there when
>         I want it.'
> No music. No voiceover. No on-screen text. No cinematic lighting.

The source's own note on what to study here:

> Notice how every detail — identity, product fidelity, and scene realism — is specified.

---

## Example 3 — Character portrait: reference photo → believable mirror selfie

The mirror-selfie system published as skeleton + tech tag, then a real prompt built on
exactly that skeleton. This is the clearest "here's the formula, here's the formula
applied" pair in the archive.

- **Source:** [S09] https://trusted-impulse-8a0.notion.site/Mirror-Selfie-Mastery-Almost-Human-Vol-1-3867fe3e7f3d81558bfadd5c0eabd659
- **Input idea:** you have one reference photo defining your AI character's face; you want a Y2K-register mirror selfie that reads as preproduction — casting, wardrobe test and location scout in one frame.
- **Type:** text-to-image driven by a locked identity reference
- **Target model:** unspecified (the *phone in the image* is named, not the generator)

### The skeleton the source gives you

```
[Phone-camera mirror-selfie opener] of the woman from the reference image,
seen as a reflection in a [type of mirror] →
[outfit — specific, named items] →
[pose + the black iPhone 17 Pro — where it is, what it's doing] →
[the room — specific, inhabited, real props] →
[light + time of day] →
[expression register] →
[one imperfection] →
[the authenticity tag]
```

### The tech tag that closes every prompt

> Authentic smartphone photograph, real mirror selfie on a black iPhone 17 Pro, the iPhone visible in hand and its reflection, 2K resolution, no studio lighting, no DSLR, candid off-duty UGC quality, casual off-centre composition, subject sharp.

### The skeleton filled in — "01 — Velour & vanity"

> Tight close-up mirror selfie on a black iPhone 17 Pro of the woman from the reference image, chest-up in a bathroom vanity mirror — she wears a baby pink velour zip-up hoodie with a small embroidered crest at the chest, a tiny rhinestone choker, hoop earrings, and a chunky digital sports watch on her wrist, the black iPhone 17 Pro raised close to her face.A cluttered real-girl bathroom, a beauty-store bag and perfumes on the counter, warm bulb lighting. Expression unbothered, lips slightly parted, eyes half-lidded into the lens. Cropped tight so her face and collarbone fill the shot, background shallow and warm. Authentic smartphone photograph, real mirror selfie on a black iPhone 17 Pro, the iPhone visible in hand and its reflection, 2K resolution, no studio lighting, no DSLR, candid off-duty UGC quality, casual off-centre composition, subject sharp.

### Mapping it back to the skeleton

| Skeleton slot | What it became |
|---------------|----------------|
| Phone-camera mirror-selfie opener | "Tight close-up mirror selfie on a black iPhone 17 Pro" |
| of the woman from the reference image | *unchanged — load-bearing phrase* |
| type of mirror | "a bathroom vanity mirror" |
| outfit — specific, named items | baby pink velour zip-up hoodie w/ embroidered crest, rhinestone choker, hoop earrings, chunky digital sports watch |
| pose + the black iPhone 17 Pro | "the black iPhone 17 Pro raised close to her face" |
| the room — specific, inhabited | "A cluttered real-girl bathroom, a beauty-store bag and perfumes on the counter" |
| light + time of day | "warm bulb lighting" |
| expression register | "unbothered, lips slightly parted, eyes half-lidded into the lens" |
| one imperfection | the tight, background-shallow crop; clutter on the counter |
| the authenticity tag | the full tech tag, verbatim |

### How to adapt it (the source's swap table)

| Swap This | For Something Like |
|-----------|--------------------|
| The outfit | Your character's era / aesthetic (streetwear, old-money, soft-girl) |
| The room | A location from your character's world |
| The light | Morning window / warm evening / harsh flash |
| The expression | Neutral / pout / obscured / knowing |
| The imperfection | A different one each time — never repeat in a set |

> Customize: Keep `the woman from the reference image` and `black iPhone 17 Pro` exactly as written in every prompt. Those two phrases are the load-bearing walls — everything else is yours to move.

---

## Example 4 — Your own face → an everyday café selfie

The GPT Image 2 guide's two-layer approach: a reusable universal template, then a
scene-specific prompt in the same voice.

- **Source:** [S10] https://docs.google.com/document/u/0/d/1SWdyPy2SgI-lvjAaFL-xR2cZW3V_9bjlrdc2xWv-cEA/mobilebasic
- **Input idea:** put your own face into a believable everyday photo rather than an AI portrait.
- **Type:** image-to-image (identity reference)
- **Target model:** GPT Image 2

### 4a — the Universal Prompt Template (use when you have no specific scene)

> Use my uploaded photo as the identity reference.
>
> Create an ultra-realistic casual iPhone selfie while preserving my facial identity exactly.
>
> It should look like a genuine everyday Instagram selfie rather than an AI-generated portrait.
>
> Natural skin texture with visible pores, subtle imperfections, realistic eyes, natural eyebrows, soft lip texture, tiny flyaway hairs and authentic facial proportions.
>
> Shot on an iPhone 16 Pro front camera with slight handheld framing, natural HDR and realistic smartphone lens characteristics.
>
> Use soft environmental lighting with warm natural colors, believable shadows and authentic highlights.
>
> The composition should feel spontaneous and effortless, not professionally posed.
>
> Avoid beauty filters, plastic skin, over-sharpening, excessive symmetry, studio lighting or unrealistic perfection.

### 4b — the same idea, committed to one scene

> Use my uploaded image as the identity reference.
>
> Create a realistic iPhone selfie while sitting outside a cozy European café during golden hour.
>
> Warm sunlight falls naturally across my face while people enjoy coffee in the background.
>
> Wooden tables, flowers, café signage, pastries inside the shop and soft bokeh create an authentic lifestyle atmosphere.
>
> Natural skin texture, visible pores, loose hair strands, realistic HDR, casual expression and effortless Instagram aesthetic.
>
> The selfie should feel like a real vacation photo taken by a friend or by myself.

### 4c — the block to bolt on if it still looks AI

> Do not create an AI-generated look.
> Avoid plastic skin, over-retouching, beauty filters, exaggerated sharpness, unrealistic symmetry, perfect facial proportions, studio lighting, cinematic color grading, fantasy aesthetics or fashion editorial styling.
> Prioritize authentic smartphone photography, natural imperfections, believable lighting, realistic skin texture, casual composition and genuine human realism.

### The pro tip that governs 4a→4b

> **Think like a real photo:** Describe a believable moment ("waiting for coffee," "on vacation at sunset," "late-night dinner with friends") rather than just a location.

---

## Example 5 — One character + one location → a six-shot carousel

The "shoot tiny details" principle executed as a complete set: one hero frame plus five
macro crops of the same character in the same place. This is what the Realism Formula
looks like when it's actually run.

- **Source:** [S03] https://docs.google.com/document/u/0/d/1C8W0YYTzgqJkGm4-vqEVEE-0IUIU2PU25fgVq3Iff_g/mobilebasic
- **Input idea:** *(restating the source's own heading "GOLF GIRL:")* build a believable AI influencer post set from one character at a luxury golf club terrace.
- **Type:** text-to-image ×6
- **Target model:** unspecified

### Shot 1 — Hero

> Ultra-realistic iPhone photograph of a beautiful female golfer relaxing on an exclusive golf club terrace overlooking pristine green fairways, seated naturally in a woven wicker chair, legs crossed and dominating the foreground of the frame, white athletic golf skirt, navy sleeveless golf polo, realistic skin texture on legs with visible pores, subtle freckles, slight variations in skin tone, natural muscle definition, authentic daylight shadows, expensive golf course in background with soft depth of field, luxury country club atmosphere, casual off-guard posture, realistic hair movement from light breeze, imperfect smartphone framing, natural summer sunlight, high dynamic range, ultra detailed, genuine lifestyle photography, no glamour retouching, no studio lighting, no text, 4:5 aspect ratio

### Shot 2 — Hand Detail

> Extreme macro iPhone photo of a female golfer's hand resting casually on a linen-covered terrace table beside a glass of iced tea with condensation, natural fingernails without perfect manicure, realistic skin texture, visible knuckle wrinkles, subtle veins beneath skin, tiny dry patches around cuticles, authentic daylight reflections, shallow depth of field, golf course softly blurred in background, luxury golf club terrace setting, smartphone camera realism, highly detailed skin pores, realistic imperfections, no text

### Shot 3 — Face Texture Close-Up

> Ultra close-up iPhone photograph of the lower half of a young woman's face on a golf club terrace, visible pores, peach fuzz, natural skin texture, subtle smile lines, realistic cheek texture, individual flyaway hairs illuminated by sunlight, minimal makeup, authentic human imperfections, bright outdoor lighting, golf course softly blurred behind, shallow depth of field, smartphone photography aesthetic, hyper realistic skin detail, not retouched, no text

### Shot 4 — Leg & Shoe Detail

> Close-up iPhone photo of a female golfer's lower leg and white golf shoe resting beside a wicker terrace chair, visible skin texture, subtle freckles, natural pores, realistic shadows around ankle, slight dirt marks and wear on shoe, golf course visible in background with soft blur, natural sunlight, authentic country club atmosphere, candid smartphone photography, ultra realistic lifestyle detail, no text

### Shot 5 — Shoulder Detail

> Macro close-up photograph of a female golfer's shoulder and upper arm wearing a navy sleeveless golf polo, visible skin texture, tiny freckles, subtle sun exposure, natural peach fuzz illuminated by sunlight, realistic fabric texture and stitching, golf terrace background softly blurred, authentic daylight photography, smartphone camera realism, ultra detailed, no text

### Shot 6 — Golf Glove Detail

> Extreme close-up iPhone photo of a woman adjusting a white leather golf glove while seated on a luxury golf club terrace, visible veins in hands, realistic skin texture, natural fingernails, detailed leather wrinkles and stitching on glove, sunlight creating realistic highlights and shadows, wicker chair visible in background, golf course softly blurred, candid lifestyle photography, highly detailed, no text

### The principle this set is demonstrating

> Most people only look at the face.
>
> Realistic creators zoom into: hands / wrists / fingernails / shoes / shoulders / skin texture / jewellery / clothing fabric / drinks / table surfaces
>
> These are the areas AI usually struggles with, so when they're done correctly, viewers assume the whole image is real.

### The stack to append if any shot comes back too polished

> ultra-realistic iPhone photo, candid off-guard moment, natural daylight, realistic skin texture, visible pores, peach fuzz, flyaway hairs, authentic imperfections, shallow depth of field, slight framing imperfections, smartphone camera processing, natural shadows, realistic fabric texture, lifestyle photography, not retouched, social media candid aesthetic

---

## Example 6 — A campaign set from one location: the Desert Girl five-shot

Same principle as Example 5, but with negative prompts attached to every frame and a
deliberate CTA shot built in — showing how a set gets designed for a post, not just for
a look.

- **Source:** [S03]
- **Input idea:** *(restating the source's own heading "Desert Girl:")* a five-frame luxury desert resort content set — establishing shot, two detail shots, a face shot, and a CTA frame with headline space.
- **Type:** text-to-image ×5, each with its own negative prompt
- **Target model:** unspecified

The five frames, in the source's order, live in full at:

| # | Frame | Where it is in this archive |
|---|-------|------------------------------|
| 1 | Main establishing shot (9:16, walking the resort path at golden hour) | `references/style-travel-and-vacation.md` § TRAVEL-14 |
| 2 | Hand close-up with bag handle (macro, straw fibres) | `references/style-influencer-detail-shots.md` § DETAIL-01 |
| 3 | Face close-up realism shot (pores, peach fuzz, tiny blemishes) | `references/style-influencer-detail-shots.md` § DETAIL-02 |
| 4 | Hand and shoulder bag detail shot (linen + straw texture) | `references/style-influencer-detail-shots.md` § DETAIL-03 |
| 5 | High-angle CTA shot (negative space above for headline text) | `references/style-travel-and-vacation.md` § TRAVEL-15 |

**What makes this a design rather than five images** — frame 5's composition instruction,
verbatim:

> Vertical 9:16 framing, influencer positioned slightly below centre, with plenty of negative space above for headline text. The image should feel like high-performing social media content: clean, warm, approachable, premium, and believable

And every frame in the set carries its own targeted negative prompt rather than a
generic one — e.g. the hand shot guards specifically against hand failure:

> Over-smoothed skin, fake-looking nails, extra fingers, unnatural hand anatomy, shiny plastic bag texture, too much blur, overly dramatic lighting, artificial background, text distortion, clutter, CGI look.

while the overhead CTA shot guards against overhead-pose failure:

> Awkward overhead anatomy, distorted limbs, extra fingers, forced smile, fashion campaign stiffness, over-processed skin, flat resort background, fake desert plants, bad text layout, excessive sharpness, synthetic lighting, perfect CGI look.

---

## Example 7 — A prompt with a full technical spine (Soul 2.0 format)

Where the rest of the archive says "shot on iPhone," this format states kelvin, focal
length, aperture, ISO, shutter, both subject distances, and a locked hex palette. Useful
when you need repeatability across a batch.

- **Source:** [S11] https://app.notion.com/p/PROMPTS-PARA-SOUL-2-0-38baf84733ac80ca9159d363214d63cc
- **Input idea:** *(restating the source's own heading "Prompt natural — Soul 2.0")* a cosy indoor high-angle selfie with a fully specified camera and colour lock.
- **Type:** text-to-image
- **Target model:** Soul 2.0

**Final prompt:**

> High-angle vertical smartphone selfie portrait of a young woman reclining against decorative pillows, framed from the upper chest to the top of the beanie, face centered and close to camera, long dark brown hair falling over one shoulder, light green-grey eyes, thick defined eyebrows, glossy lips, calm serious direct gaze. She wears an oversized red crewneck sweatshirt and a knit beanie with a red folded cuff, a large white star on the front, and a grey-white camouflage pattern with red star motifs on the upper part. Background shows a navy pillow with a large silver star on the left and a red-brown patterned cushion on the right, creating a cozy indoor setting. Strong natural sunlight from the front-left at 5400K, high contrast, crisp highlights on skin, lips, hair and red fabric, with defined shadows under the beanie and across the face. Shot with a premium smartphone selfie look, 26mm lens, f/1.8, ISO 64, 1/1000s, lens-to-subject distance 0.45m, subject-to-background distance 0.35m, moderate depth of field with the face and beanie sharp and the pillows still readable. Preserve knit fibers, cotton texture, natural pores, glossy lip texture, fine hair strands, pillow fabric detail, slight smartphone compression and real sunlight imperfections. HEX VALUES: ["#d83a3a", "#b91f28", "#f1ece5", "#b8b9b3", "#6f736d", "#2d3448", "#8c5b4d", "#50302d", "#d9a18f"]. Photographic realism, no text.

**The reusable slots in this format** (see `references/technique-notes.md` §16 for the
full breakdown):

1. Framing verb + orientation
2. Subject + wardrobe
3. Background
4. Light direction + **colour temperature in kelvin**
5. `Shot with a premium smartphone selfie look, [focal]mm lens, f/[x], ISO [n], 1/[n]s`
6. **Two distances** — lens-to-subject and subject-to-background — which drive the DOF sentence
7. A `Preserve …` clause listing micro-textures
8. `HEX VALUES: [...]`
9. `Photographic realism, no text.`

---

## Example 8 — Putting a real person into a prompt written for someone else

Both futer.ai decks ship the same trick: a one-line prefix that converts any
text-to-image prompt in the deck into an identity-preserving image-to-image job.

- **Sources:** [S23] https://drive.google.com/file/d/1xcr6ncBAdnxAifIRXF_-LjnkA8dVgxE-/view and [S24] https://drive.google.com/file/d/1UvouHX3AvZgt6e10dnhJE3k1eYtGKUBs/view
- **Input idea:** you like a prompt but want your own face in it, with everything else held constant.
- **Type:** image-to-image
- **Target model:** GPT Image 2.0 or Nano Banana 2 ([S24]); GPT Image 2.0 / Midjourney / "any image generation tool" ([S23])

### The [S23] procedure, verbatim

> 1. Open GPT Image 2.0, Midjourney, or any image generation tool.
> 2. Upload a clear photo of your face.
> 3. Paste the replacement line at the top of any prompt below.
> 4. Generate. Your face. Their life.

**Replacement line [S23]:**

```
Use the face and likeness of the person in the uploaded photo. Replace the AI-generated subject with them. Keep all other elements — setting, lighting, outfit, pose, and composition — exactly as described in the prompt below.
```

**Replacement line [S24]:**

```
Use the face and likeness of the person in the uploaded photo. Replace the subject with them. Keep all other elements exactly as described below:
```

### Assembled example — the line + a prompt from the same deck

> Use the face and likeness of the person in the uploaded photo. Replace the AI-generated subject with them. Keep all other elements — setting, lighting, outfit, pose, and composition — exactly as described in the prompt below.
>
> A close-up selfie captures a young Caucasian woman, likely in her early 20s, lounging at a poolside under bright daylight. She is wearing a black halter-neck bikini top with a low neckline, accessorized by a thin gold necklace featuring a round pendant. Her wet, dark brown hair is tucked behind her ear, suggesting she recently swam. She dons oval-shaped, dark-tinted sunglasses with metallic rims, which are tilted down the bridge of her nose to reveal bold model-like features such as sculpted cheekbones, thick eyebrows, and dewy, sun-kissed skin. Her hand delicately rests under her chin, creating a casual and relaxed pose—nails painted dark, possibly black or navy. Behind her, the rectangular turquoise swimming pool sparkles in the strong direct sunlight, and tall palm trees, shrubbery, and clear blue skies fill the background, suggesting a summery, resort environment. The sunlit color palette is dominated by cyan blues, aquamarine, and the natural greens of trees, contrasted with her gold jewelry and dark swimwear. The image displays vibrant colors and sharp detail, with evidence of being taken on a high-resolution smartphone camera using a wide-angle lens at very close range, producing minimal bokeh and crisp shadows, resulting in a casual, summery, and playful atmosphere.

*(Prompt body = [S23] PROMPT 03, archived at `references/style-travel-and-vacation.md` § TRAVEL-38.)*

---

## Example 9 — Branded garment fidelity: base image → jersey swap

A two-model workflow, stated by the source as the only way it gets official kit right.

- **Source:** [S19] https://drive.google.com/file/d/1g2wP-8c7bEPMiqCz6dFH5GCm2Gpe8A8j/view
- **Input idea:** a streetwear portrait wearing an authentic retro national-team jersey, with the crest and manufacturer logo rendered correctly.
- **Type:** text-to-image (base) → image-to-image (garment swap)
- **Target model:** Soul 2.0 → GPT Image 2

### The workflow, verbatim

> I GENERATE THE BASE IMAGES IN SOUL 2.0 AND THEN USE GPT IMAGE 2 TO SWAP IN THE OFFICIAL JERSEYS. I ALWAYS GO FOR A RETRO, OVERSIZED FIT.
>
> ALL YOU NEED TO DO IS PROMPT IT TO REPLACE THE SHIRTS WITH THE AUTHENTIC RETRO, OVERSIZED [COUNTRY] JERSEYS. SOUL WILL NEVER GIVE YOU THE OFFICIAL GEAR, WHICH IS WHY I RELY ON GPT IMAGE 2 FOR THAT PART.

### The clause that does the heavy lifting on step two

From the Argentina prompt in the sibling deck [S18]:

> THE SHIRT SHOULD LOOK LIKE A REAL ARGENTINA FOOTBALL JERSEY, WITH ACCURATE COLORS, CLEAN EMBROIDERED EMBLEMS, REALISTIC STITCHING, NATURAL FABRIC TEXTURE, SOFT WRINKLES, AND A SLIGHTLY HEAVY RETRO SPORTSWEAR DRAPE. AVOID FAKE LETTERS, MISSPELLED TEXT, DISTORTED BADGES, OR UNREADABLE LOGO TEXT. THE CREST AND LOGO MUST LOOK CLEAN, SHARP, AND NATURALLY INTEGRATED INTO THE JERSEY.

### A full base prompt to run it against

The complete Norway-jersey boutique mirror selfie is at
`references/style-streetwear-football-jersey.md` § JERSEY-05, and the Mexico sidewalk
selfie at § JERSEY-06. All eight prompts in that file are built for this two-step.

---

## Example 10 — Sequencing a set for posting

Not a prompt — a publishing decision the source treats as part of the craft. Included
because it's the piece most people skip.

- **Source:** [S07]
- **Input idea:** you've generated ten medium-transfer images from one portrait. What order do you post them in?

> Do not post them in the order they are written. Post them so each swipe feels different from the last.

| Slide | Style | Why Here |
|-------|-------|----------|
| 1 | Stained Glass | Loudest, most colour, stops the scroll |
| 2 | Celestial Renaissance | Big emotional jump, sets the ceiling |
| 3 | Paper Quilling | Texture reward after two flat slides |
| 4 | Cyanotype | Cools the eye down |
| 5 | Ceramic Mosaic | Back to texture, different material |
| 6 | Museum Restoration | Concept slide, people read it |
| 7 | Marquetry | Warm, quiet, expensive |
| 8 | Risograph | Print energy, colour shift |
| 9 | Embroidery | Softest texture in the set |
| 10 | Enamel Pin | Simplified punchline, ends clean |

And the failure mode it prevents:

> Posting them in written order → Two paper styles back to back kills the swipe.

The equivalent move for character work, from [S09]:

> Master move: Lock ONE room and shoot a full set across moods and times of day. You're not making images — you're building a character who lives somewhere. That's what people follow.
