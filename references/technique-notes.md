# Technique Notes — the underlying rules extracted from the sources

This file holds the *principles*, not the prompts. Every rule below was stated in a
source; nothing here is inferred or added. Rules are quoted verbatim where the source
wrote them as prose or a list. Source tags map to `references/source-index.md`.

Contents:
1. The realism formula for AI influencers (S03)
2. GPT Image 2 realism guide — composition, lighting, camera, face, hair, expression, clothes, background, colour, keywords (S10)
3. Universal realism add-ons (S01)
4. The "Don't Make It Look AI" block (S10)
5. Pro tips for GPT Image 2 (S10)
6. Mirror-selfie craft: the 5 non-negotiables, the 7 laws, the skeleton, the tech tag, the adaptation table (S09)
7. Image-to-image identity locks: Medium Lock, World Lock, The Ending, prompt order (S07)
8. Before-you-generate rules and common mistakes for medium transfer (S07)
9. Carousel sequencing (S07)
10. UGC video realism rules and conversion layers (S08)
11. The product-moment gesture table (S08)
12. Hook engineering + quality check (S08)
13. UGC production workflow and platform/model choices (S02)
14. The Soul 2.0 / GPT Image 2 two-step jersey workflow (S19)
15. Face-replacement lines for putting a real person into a prompt (S23, S24)
16. Camera-spec vocabulary used by the Soul 2.0 prompt family (S11, S12)
17. Negative-prompt vocabulary bank (all sources)

---

## 1. The Realism Formula For AI Influencers — [S03]

Verbatim from the source.

> Most people fail because creators accidentally optimise for beauty instead of reality.

*(Source line reads: "Most AI influencers fail because creators accidentally optimise for beauty instead of reality.")*

### 1. Destroy Perfection

Add:

- visible pores
- peach fuzz
- flyaway hairs
- subtle skin discoloration
- minor blemishes
- smile lines
- slight asymmetry
- realistic fingernails
- tiny freckles
- texture around eyes

Avoid:

- flawless skin
- perfectly symmetrical faces
- airbrushed makeup
- perfectly styled hair

### 2. Use Phone Camera Logic

The best AI influencer images feel like someone quickly grabbed their phone.

Add:

- slightly awkward framing
- cropped limbs
- imperfect composition
- accidental foreground objects
- depth of field from smartphone lenses
- natural camera angle

Avoid:

- fashion-magazine composition
- centred subjects
- perfect studio positioning

### 3. Shoot Tiny Details

Most people only look at the face.

Realistic creators zoom into:

- hands
- wrists
- fingernails
- shoes
- shoulders
- skin texture
- jewellery
- clothing fabric
- drinks
- table surfaces

These are the areas AI usually struggles with, so when they're done correctly, viewers assume the whole image is real.

### 4. Add Physical Evidence Of Being Human

Examples:

- condensation on a glass
- wrinkles in clothing
- slightly dirty shoes
- skin creases
- sun marks
- uneven tan
- hair caught in wind
- veins
- tiny scars
- stretched fabric

These details massively increase perceived realism.

### 5. Natural Lighting Wins

Use:

- bright daylight
- cloudy daylight
- golden hour
- window light
- harsh midday sun

Avoid:

- beauty lighting
- cinematic rim lights
- coloured lights
- dramatic studio setups

Most real influencers are photographed with terrible lighting.

### 6. Add Environment Imperfections

Instead of:

`luxury golf club terrace`

Use:

`luxury golf club terrace, slightly worn wicker chair, water spots on glass table, small scuffs on shoes, uneven shadows from afternoon sun`

Reality lives in the imperfections.

### 7. The Influencer Realism Stack

> I use some variation of:

```
ultra-realistic iPhone photo, candid off-guard moment, natural daylight, realistic skin texture, visible pores, peach fuzz, flyaway hairs, authentic imperfections, shallow depth of field, slight framing imperfections, smartphone camera processing, natural shadows, realistic fabric texture, lifestyle photography, not retouched, social media candid aesthetic
```

---

## 2. GPT Image 2 Guide — Ultra-Realistic Human Selfies — [S10]

Verbatim from the source.

### Why These Look Real

Almost every image shares these characteristics:

#### 1. Imperfect Selfie Composition

They are not professionally framed.

Instead:

- arm slightly visible
- camera held at eye level
- slight tilt
- casual framing
- natural crop
- selfie perspective

Avoid:

- centered fashion poses
- studio composition
- symmetrical framing

Real people don't pose perfectly.

### Lighting

This is the biggest reason they feel authentic.

Instead of dramatic cinematic lighting, they use real environmental light.

Examples:

**Golden Hour** — Soft sunlight / Warm skin / Long shadows / Natural highlights

**Window Light** — Diffused sunlight / Indoor café lighting

**Café Shade** — Sunlight mixed with shade / Very realistic skin

**Restaurant Lights** — Warm practical bulbs / Natural ambience

**Bathroom Ceiling Lights** — Simple overhead LEDs / Slight shadows / Nothing dramatic

### Camera Style

Prompt GPT Image 2 like this:

```
Shot on an iPhone 16 Pro front camera.
Natural selfie.
Slight handheld framing.
Wide selfie lens.
No professional camera look.
Natural HDR.
```

Avoid mentioning:

- RED Camera
- Sony A7
- Canon R5

Those immediately create a professional look instead of an everyday selfie.

### Facial Details

The biggest realism comes from not over-perfecting the face.

Use descriptions like:

- natural skin texture
- visible pores
- tiny facial imperfections
- subtle under-eye texture
- realistic eyelashes
- natural eyebrows
- light peach fuzz
- realistic lips
- soft skin shine
- natural blush
- believable facial proportions

Avoid:

- doll skin
- porcelain skin
- flawless beauty
- airbrushed

### Hair

Hair should never look salon-perfect.

Instead:

- messy bun
- loose strands
- flyaway hairs
- slightly messy curls
- natural volume
- wind-blown hair
- imperfect fringe

These tiny imperfections sell realism.

### Expression

Almost every reference uses:

Neutral smile / Tiny smile / Relaxed lips / Looking away / Soft eye contact / Half smile

Not exaggerated.

### Clothes

Simple everyday outfits.

Female

- white summer dress
- knit sweater
- oversized hoodie
- casual tank top

Male

- black t-shirt
- linen shirt
- white shirt
- casual black button-up

No luxury fashion styling.

### Background

The background is always believable.

Examples:

**Café** — Plants / Coffee cups / People / Wood furniture / Warm lights

**Beach Restaurant** — Ocean / Sunset / Drinks / People dining

**Bathroom** — Mirror / Tiles / LED lights / Nothing fancy

**Restaurant** — Dinner / Wine glasses / Friends / Warm ambience

### Color Palette

Warm / Cream / Brown / Golden / Olive / Natural white / Soft blacks

### GPT Image 2 Keywords

These work extremely well:

```
ultra realistic
casual selfie
front camera
iPhone selfie
natural HDR
soft sunlight
real skin texture
visible pores
natural lighting
warm tones
slightly imperfect
handheld framing
candid
everyday photography
Instagram aesthetic
authentic
lifestyle photography
effortless
unfiltered realism
```

---

## 3. Universal realism add-ons — [S01]

The source doc contains two of these, worded differently, in two different sections.
Both are preserved verbatim and separately. They are not interchangeable — the first is
shorter and Instagram-framed; the second is longer and selfie-framed.

### Add-on A — "Universal realism add-on"

> Add this to the end of any prompt when you want it to feel more real:

```
Make it look like an ordinary real iPhone photo uploaded to Instagram, imperfect framing, visible pores, flyaway hairs, natural facial asymmetry, slight motion blur, phone HDR, compression artifacts, uneven lighting, no beauty retouching, no professional studio setup, no cinematic colour grading.
```

### Add-on B — "Universal realism add-on for all of them"

> Add this to the end of each prompt if your generator keeps making them too polished:

```
Real iPhone front camera photo, slight lens distortion, imperfect framing, casual arm-length selfie, harsh natural light or direct phone flash, visible pores, real skin texture, flyaway hairs, tiny blemishes, natural asymmetry, mild compression, slight noise in shadows, unedited Instagram photo, not cinematic, not a studio photoshoot, not airbrushed, not perfect.
```

---

## 4. The "Don't Make It Look AI" Block — [S10]

> Add this block to the end of any prompt:

```
Do not create an AI-generated look.
Avoid plastic skin, over-retouching, beauty filters, exaggerated sharpness, unrealistic symmetry, perfect facial proportions, studio lighting, cinematic color grading, fantasy aesthetics or fashion editorial styling.
Prioritize authentic smartphone photography, natural imperfections, believable lighting, realistic skin texture, casual composition and genuine human realism.
```

---

## 5. Pro Tips for GPT Image 2 — [S10]

- **Lead with identity preservation:** Start prompts with "Use my uploaded photo as the identity reference. Preserve my facial identity exactly."
- **Think like a real photo:** Describe a believable moment ("waiting for coffee," "on vacation at sunset," "late-night dinner with friends") rather than just a location.
- **Keep prompts grounded:** Mention realistic lighting, everyday environments, and smartphone capture instead of cinematic terms.
- **Small imperfections add realism:** Flyaway hairs, slight shadows, visible pores, and casual framing make images feel far more authentic than perfectly polished portraits.
- **Avoid overloading style keywords:** Too many "ultra-detailed, masterpiece, award-winning" phrases often push the result toward an artificial editorial look. Focus on realism instead.

---

## 6. Mirror-Selfie Craft — [S09]

### Why the Mirror Selfie Is the Master Skill

> Before a campaign. Before a microdrama. Before a single story goes up — there's the mirror selfie.
>
> It is the most underrated frame in the entire AI-character pipeline, and here's the truth nobody tells you: the mirror selfie is preproduction. It's your casting call, your wardrobe test, and your location scout collapsed into one image. If your character can hold a believable mirror selfie — phone in hand, real room behind her, an outfit that says something — then she can hold anything. A brand campaign. A three-part story. A 15-second microdrama. The mirror selfie is where her world becomes real.
>
> Master each set below, and you stop guessing. You build a character who exists in rooms, wears specific things, and looks like she was caught mid-life — not generated. That believability is the whole game, and it is what secures you while everyone else is still posting plastic AI faces.

> The one idea to take from this whole guide: Realism doesn't come from a better model. It comes from a specific room, a real outfit, a phone you can name, and one tiny imperfection. That's it. That's the craft.

### What's Inside — the four registers

| # | Set | What You'll Master | Best For |
|---|-----|--------------------|----------|
| A | Y2K & Branded Nostalgia | High-personality, era-driven character looks | Campaigns · feed identity |
| B | Designer & Editorial Locations | Cinematic "caught in a moment" frames | Microdramas · story openers |
| C | Model-Off-Duty | Clean luxury-influencer feed energy | Campaigns · grid |
| D | Everyday & Relatable | The candid daily-life register | Stories · UGC · day-in-the-life |

> Each set teaches a different emotional register. Own all four and you can shoot any character, any campaign, any format.

### Before You Generate — The 5 Non-Negotiables

> **1. One Reference Image** — A single photo that defines your character's face. Every prompt opens with `the woman from the reference image` — and that's the only identity marker you ever write.
>
> **2. Let the Reference Own the Face AND the Body** — Never describe her face, hair, skin, or body shape. The reference carries all of it. The second you add physical descriptors, you fight the reference and the output drifts into generic AI — the exact "tell" you're trying to kill.
>
> **3. Name the Phone** — The phone is the genre. It's visible in her hand and in the reflection — and you name it in detail: a black iPhone 17 Pro, triple-camera array catching the light. "A phone" is a render. A named phone is real.
>
> **4. Build a Real Room** — Not "a bathroom" — a specific, inhabited room. A Sephora bag on the counter. A laundry pile. Fairy lights. Real life lives in the background.
>
> **5. Add One Imperfection** — A fingerprint smudge on the glass. A blown highlight. A slight tilt. One flaw per image is the switch that flips "AI render" into "she took this in ten seconds."

### The 7 Laws of a Believable Mirror Selfie

| # | Law | Why It Matters |
|---|-----|----------------|
| 1 | The reference owns identity | No face/body descriptors — protects fidelity, kills the AI look |
| 2 | The phone is visible & named | Black iPhone 17 Pro in hand + reflection = the format signature |
| 3 | Manufactured casualness | Off-centre, slight tilt, relaxed pose — perfect-but-effortless |
| 4 | Phone-camera light only | Window light or warm bulbs — never DSLR, studio, or bokeh language |
| 5 | One imperfection | Smudge, glare, blown window — the realism trigger |
| 6 | Specific styling + props | Named garments + real clutter = a character with a life |
| 7 | Pick an expression register | Neutral · soft pout · obscured-by-phone · knowing half-smile |

### The Prompt Skeleton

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

### The Tech Tag — paste it on every prompt

```
Authentic smartphone photograph, real mirror selfie on a black iPhone 17 Pro, the iPhone visible in hand and its reflection, 2K resolution, no studio lighting, no DSLR, candid off-duty UGC quality, casual off-centre composition, subject sharp.
```

### How to Adapt Any Prompt for YOUR Character

> You don't rewrite — you swap. Keep the skeleton and the anchor, change the variables:

| Swap This | For Something Like |
|-----------|--------------------|
| The outfit | Your character's era / aesthetic (streetwear, old-money, soft-girl) |
| The room | A location from your character's world |
| The light | Morning window / warm evening / harsh flash |
| The expression | Neutral / pout / obscured / knowing |
| The imperfection | A different one each time — never repeat in a set |

> Customize: Keep `the woman from the reference image` and `black iPhone 17 Pro` exactly as written in every prompt. Those two phrases are the load-bearing walls — everything else is yours to move.

### Take It Beyond the Still — Campaigns, Microdramas, Stories

| Format | How the Mirror Selfie Feeds It |
|--------|-------------------------------|
| Campaign | The mirror selfie is your hero still + your wardrobe lock. Generate the look, then build the campaign around the world it establishes. |
| Microdrama | Use it as the opening establishing frame — then animate it into motion. The room and outfit are already locked, so the scene stays consistent. |
| Story sequence | Shoot 3–5 mirror selfies in the same room across a "day" (morning robe → going-out fit → late-night). Post as a sequential story — instant narrative. |
| Reels / hooks | Animate the still into a 2–3 second motion opener. The candid mirror energy stops the scroll harder than any polished shot. |

> Master move: Lock ONE room and shoot a full set across moods and times of day. You're not making images — you're building a character who lives somewhere. That's what people follow.

---

## 7. Image-to-Image Identity Locks — [S07]

The system in one line, per the source: **Lock, style, ending.**

> The order matters. Lock first, style second, ending last. The model weighs the front and the back of a prompt more heavily than the middle, so the identity rules sit at the front and the protection rules sit at the back.

There are two locks. Families One and Two use the Medium Lock. Family Three uses the World Lock.

### Medium Lock — for Families One and Two (Handcrafted Materials, Design Movements & Print)

```
Use the uploaded image as the exact identity reference. Preserve the person's face, facial structure, hairstyle, skin tone, expression, body proportions, clothing, pose, camera angle, framing, lighting, background, and every object exactly as they appear. Never change the identity or composition. Only transform the visual medium into the requested art form. The result should look like the exact same photograph recreated entirely in that medium.
```

### World Lock — for Family Three (Editorial Worlds)

```
Use the uploaded image as the exact identity reference. The portrait itself stays completely unchanged: face, facial structure, hairstyle, skin tone, expression, body proportions, clothing, pose, camera angle, framing, and lighting all remain exactly as they appear. Do not restyle, repaint, or reinterpret the person. Only the surrounding space changes. Build the requested world around the portrait so the portrait remains the clear focal point.
```

### The Ending — paste after every style block

```
Do not alter the person's identity, facial features, hairstyle, expression, clothing, pose, lighting, camera angle, or framing. Do not add or remove objects on the person. Preserve the original composition exactly while accurately reproducing the textures, depth, craftsmanship, and material properties of the requested treatment. High detail, high fidelity to the source photograph.
```

### The three families

| Family | What It Does | Feel |
|--------|--------------|------|
| Handcrafted Materials | Rebuilds the photo out of a real material | Tactile, collectible |
| Design Movements & Print | Runs the photo through a print or design language | Graphic, editorial |
| Editorial Worlds | Keeps the photo untouched and builds a world around it | Cinematic, museum |

> Most people use AI to make a new picture.
>
> This is the opposite. You keep the photo you already have, and you only change what it is made of.
>
> Same face. Same pose. Same light. But now it is cut paper, or stained glass, or wood, or a page from an old star map.
>
> That one shift is why these images get saved and shared. The person is still recognisable, so it feels personal. The medium is unexpected, so it feels rare.

---

## 8. Before You Generate + Common Mistakes (medium transfer) — [S07]

### Before You Generate

> **1. One good reference photo** — Clear face, good light, one person. Front or three quarter angle works best. Blurry or dark photos fall apart in every style.
>
> **2. Pick the family first, not the style** — Decide if you want a material, a print look, or a world. Then pick the style inside it.
>
> **3. Always paste the lock** — The lock is the part that keeps the face the same. Skip it and the model gives you a stranger.
>
> **4. Run the same photo through several styles** — One photo plus ten prompts is a full carousel. That is the whole content strategy.

### How To Run This In Arcads AI With GPT Image 2

> Any Arcads subscription includes around 100 image generations every day. That is enough to run all thirty prompts and still have room to redo the ones you like. There is no free tier for this, so if you are not on a plan yet, start with the lowest one and see whether the daily allowance earns its keep.
>
> GPT Image 2 is the right model for this job because it follows written instructions closely and holds on to the reference image instead of drifting.

| # | Step | What To Do |
|---|------|------------|
| 1 | Open Arcads | Go to app.arcads.ai and log in. Free account is fine. |
| 2 | Start an image generation | Open the image tool and start a new generation. |
| 3 | Pick GPT Image 2 | Choose GPT Image 2 as the model. Do not use a video model here. |
| 4 | Upload your photo | Add your reference photo. This is your source of truth. |
| 5 | Build the prompt | Paste the Lock, then the Style Block, then the Ending. In that order. |
| 6 | Set the ratio | 4:5 for Instagram feed. 1:1 if you are building a grid. |
| 7 | Generate | Give it one run first. Read the result before you spend more credits. |
| 8 | Fix, do not restart | If the face drifted, re-paste the lock. If the material looks flat, add "visible depth and real shadows" to the end. |
| 9 | Download and label | Save each one with the style name so your carousel order stays clean. |

### Common Mistakes

| Mistake | Why It Ruins It |
|---------|-----------------|
| Skipping the lock | You get a different person in a nice style. Useless. |
| Writing "in the style of" and nothing else | The model guesses. Guessing looks generic. |
| Using a dark or blurry reference | Every material needs edges to follow. No edges, no craft. |
| Mixing two families in one prompt | Material and world fight each other. Pick one. |
| Running all thirty before checking one | You burn the daily free credits on the same mistake thirty times. |
| Posting them in written order | Two paper styles back to back kills the swipe. |

> The real idea here is not thirty styles. It is one question: what world does this portrait live in? Once you start asking that instead of "what filter should I use", you stop making edits and start making art direction.

---

## 9. Carousel Order That Actually Works — [S07]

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

---

## 10. UGC Video Realism Rules + Conversion Layers — [S08]

### The five things that matter most

> 1. Lock two assets. One clean product image + one avatar you reuse — never swapped mid-batch.
> 2. Consistency has one formula: same product image + same avatar + same brief structure. Change one, you lose the look.
> 3. The brief is the weapon, Creatify is the tool. Set the Master Context once — don't re-roll generations hoping for better.
> 4. Realism is restraint. One quiet mood, one slow product move. Over-animation is the #1 tell that an ad is AI.
> 5. Run the 5-point Quality Check before you generate. A clean brief makes a good ad inevitable.

### Layer 1 — Conversion principles

| Principle | What It Means For Your Brief |
|-----------|------------------------------|
| Performance creative (Dara Denney) | Every hook carries a real, specific number. Know why an ad would fail before launch — then fix it in the brief. Scene order follows conversion logic, not aesthetics. |
| Hook engineering (Savannah Sanchez) | The hook lands before the viewer finishes the first line — it's 80% of the ad. For mass audiences, remove shame first, then land the point. The CTA is the next logical step, never a hard sell. |
| Conversion data (Motion) | Second-person "you" hooks pull far more engagement than first-person claims — put "you" in the first four words. Native iPhone-style ads out-watch polished production. |

### Layer 2 — Realism rules (any product)

| # | Rule | What It Means |
|---|------|---------------|
| 1 | Starve the motion | Less movement, not more detail. Quiet shoulders, small head moves. Only the camera and one product gesture move. Over-animation is the #1 tell. |
| 2 | Vibe first, 2–3 reactions max | Set one mood, then add at most 2–3 tiny real reactions tied to words — a breath, a brow lift, a half-smile. Never a stack of facial commands. |
| 3 | The camera is a hand | The frame floats because someone holds a phone. Faint handheld drift on every frame. Avoid smooth gimbal and stabilized footage. |
| 4 | Skin is the content | Real pores, a little shine, a few flyaway hairs. Say it out loud so the render doesn't smooth the face to plastic. |
| 5 | Real rooms, real light | Bathroom, car, sunlit bedroom, kitchen counter — real reflections, soft window or overhead light. Studio seamless looks like an ad, which looks AI. |

> The shortcut: when in doubt, do less. One quiet mood + one slow product move beats a busy performance every time.

### Steps inside Creatify Agent

| # | Step | What You Do |
|---|------|-------------|
| 1 | Set the context once | At session start, paste the Master Context block. It locks who the product is for and how every ad sounds — so nothing drifts. |
| 2 | Lock your assets | Load the same product image + same avatar. Keep the AVATAR and VISUAL STYLE lines identical across the batch — only the script changes. |
| 3 | Build the brief | Use the hook formula + the 5-beat script. Pick one product gesture. Write the caption and comment CTA. |
| 4 | Quality check, then generate | 5 fast checks below. Fix any fail before you hit run. |

> You need two things ready: 1) a clean, well-lit product image, and 2) one avatar / AI character you reuse. Same product image + same avatar + same brief structure = the same look every run.

---

## 11. The Product Moment — Pick One Gesture — [S08]

> Never stack two. A real person shows a product once, deliberately — fast or repeated handling reads as AI flailing.

| Move | What Happens | Use For |
|------|--------------|---------|
| Bring-to-lens | Product rises from below, slowing as it nears | Any hero reveal |
| Quarter-turn | One slow rotation so the label catches light | Premium packaging |
| Label-to-camera | Front squared to lens, held | When the brand must read |
| Apply-and-pause | One dab / spritz / use, then stillness | Anything applied |
| Hold-beside-face | Held still beside the face, both in focus | The classic hero frame |

---

## 12. Hook Engineering + Quality Check — [S08]

### The Hook — Write Three

> The first line is 80% of the ad. Open with "you/your," include a real number, land the point before the line ends, plain enough for a 15-year-old.

| Hook | Pattern & Example |
|------|-------------------|
| A — Relief First | Remove the shame, then land the point. "You're not bad at [thing] — you just never had [the simple fix]." |
| B — Direct Accusation | Blunt, second-person, money or time pain. "You're wasting [X hours / $X] on [the old way]." |
| C — Curiosity Gap | A counterintuitive line that forces the swipe. "The reason [common belief] is actually backwards." |

> Customize: drop a real number into every hook — "3 minutes," "$29," "twice as fast." Vague hooks don't convert.

### Quality Check — Run Before You Generate

| Check | Pass Condition |
|-------|----------------|
| Second-person | "You / Your" in the first 4 words of every hook |
| Number | A real, specific number in every hook |
| Plain English | A 15-year-old understands every word |
| Frame-one | The hook lands before the first line ends |
| CTA | Feels like a tip, not a trap |

> Tip vs trap: "Comment AI and I'll send you the brief" = tip. "Comment YES for access" = trap. Rewrite traps.

### Caption rules

> Caption rules: line 1 is the hook, short paragraphs, one idea each, conversational like texting a smart friend, CTA on the last line, no hashtags in the body.

> Customize: keyword connects to the product or outcome. Deliverable is specific — "the exact brief," "the full workflow," never "a guide." Say "and I'll send you," never "to receive."

---

## 13. UGC Production Workflow — Seedance 2.0 Method — [S02]

### What the guide teaches

> How to generate consistent AI characters for UGC ads
> The exact Seedance 2.0 settings for hyper-realistic output
> Copy-paste master prompts for any product category
> The viral hook formula that stops the scroll in 2 seconds
> How to scale to 15–30 unique videos from one product

### STEP 1 — Choose Your AI Platform

> Start inside an AI creation platform. Your goal in this step is to generate a consistent reference character and product frame — think of it as your casting and prop preparation phase.

RECOMMENDED PLATFORMS: Higgsfield · Freepik AI
WHY THESE PLATFORMS: Consistent character output · High realism & skin fidelity · Reliable product rendering

### STEP 2 — Generate the Reference Character (First Frame)

> Go to the Image Model section of your platform. Use one of the recommended models below — these currently produce the strongest human realism and skin texture fidelity.

RECOMMENDED IMAGE MODELS:
- GPT-5 image model
- Nano Banana 2

WHAT TO CREATE:
- Influencer-style selfie frame
- Natural indoor environment
- Believable lighting
- Realistic expression
- Visible pores / micro-imperfections
- Natural hair physics

> Important Rule: Use this image ONLY for identity consistency — not scene composition. This image becomes your identity anchor for the video model.

### STEP 3 — Prepare the Product Reference Image

> Upload your product packaging to the platform. Seedance performs best when it receives a clean, undistorted product reference image.

WHAT TO UPLOAD: Packaging image / label · Branding & colors · Proportions & logo placement · Material texture

SEEDANCE WORKS BEST WHEN: Label edges are clearly visible · Logo is centered · Lighting is neutral · Packaging is undistorted

> Results You Can Expect: No warped branding · No floating products · No AI hallucinations · No incorrect proportions

### STEP 4 — Configure Seedance 2.0 Video Generator

> Open Seedance 2.0 in 15-second mode. Use these exact settings for the best hyper-realistic UGC output.

| Setting | Value |
|---------|-------|
| Format | Vertical 9:16 or 16:9 |
| Duration | 15 seconds |
| Style | Hyper-realistic |
| Resolution | 1080p |
| Audio | Ambient only |

### STEP 7 — Combine Hook + UGC Script

> Now combine your viral hook with the full UGC script. The final structure below keeps every video feeling real, unscripted, watchable, and algorithm-friendly.

| Time | Beat |
|------|------|
| 0 – 3s | Hook — Pattern interrupt that stops the scroll instantly |
| 3 – 6s | Problem / Observation — Relatable moment your audience recognises |
| 6 – 10s | Product Interaction — Natural, realistic handling of the product |
| 10 – 13s | Benefit Payoff — The result, stated casually without hype |
| 13 – 15s | Casual Closing Line — Relaxed CTA that feels unscripted |

### EXAMPLE HOOK IDEAS THAT WORK

- Ceiling crash / object falling toward camera
- Door slam entrance
- Person appearing mid-frame unexpectedly
- Unexpected interruption mid-sentence
- Object thrown directly at lens

> Why Hooks Matter: Use one hook at the beginning of every UGC ad to dramatically increase retention, watch-time, and algorithmic reach.

### Scale This Into a Repeatable System

> To mass-produce AI UGC ads at volume, build a modular content factory. Mix and match these components to generate 15–30 unique videos from a single product.

BUILD ONCE:
- 1 character identity pack
- 5 hook templates
- 10 product interaction scripts
- 3 lighting environments

OUTPUT MANY:
- Mix any hook + script + environment
- Each combo = unique video
- One product = 15–30 videos automatically
- Scale output without extra effort

> Most people watch AI content. A few learn to build it. The top 1% learn to scale with it.

---

## 14. The Soul 2.0 → GPT Image 2 jersey workflow — [S19]

Verbatim from the source:

> I GENERATE THE BASE IMAGES IN SOUL 2.0 AND THEN USE GPT IMAGE 2 TO SWAP IN THE OFFICIAL JERSEYS. I ALWAYS GO FOR A RETRO, OVERSIZED FIT.
>
> ALL YOU NEED TO DO IS PROMPT IT TO REPLACE THE SHIRTS WITH THE AUTHENTIC RETRO, OVERSIZED [COUNTRY] JERSEYS. SOUL WILL NEVER GIVE YOU THE OFFICIAL GEAR, WHICH IS WHY I RELY ON GPT IMAGE 2 FOR THAT PART.

---

## 15. Face-replacement lines (putting a real person into any prompt)

### From S23 — "REPLACEMENT LINE — paste this at the top of any prompt"

> **HOW TO PUT YOURSELF IN THESE IMAGES**
> 1. Open GPT Image 2.0, Midjourney, or any image generation tool.
> 2. Upload a clear photo of your face.
> 3. Paste the replacement line at the top of any prompt below.
> 4. Generate. Your face. Their life.

```
Use the face and likeness of the person in the uploaded photo. Replace the AI-generated subject with them. Keep all other elements — setting, lighting, outfit, pose, and composition — exactly as described in the prompt below.
```

### From S24 — "HOW TO PUT YOURSELF IN THIS IMAGE"

> 1. Upload your photo
> 2. Copy the line inside the box below
> 3. Paste it above any prompt from this deck
> 4. Generate with GPT Image 2.0 or Nano Banana 2

```
Use the face and likeness of the person in the uploaded photo. Replace the subject with them. Keep all other elements exactly as described below:
```

> Attach any slide from this deck as the reference image, then paste a prompt below the line above.

### From S10 — the identity-preservation opener

```
Use my uploaded photo as the identity reference.
Create an ultra-realistic casual iPhone selfie while preserving my facial identity exactly.
```

---

## 16. Camera-spec vocabulary used by the Soul 2.0 prompt family — [S11, S12]

The S11 prompts are built on an unusually explicit technical spine. The recurring
slots, as they appear verbatim in those prompts:

- **Framing verb + orientation:** `High-angle vertical smartphone selfie portrait…`, `Wide-angle vertical luxury travel selfie…`, `Tight vertical indoor fashion selfie portrait…`, `Vertical luxury street candid photo…`
- **Colour temperature in kelvin:** `Strong natural sunlight from the front-left at 5400K`, `Strong direct sunlight at 5700K`, `at 6200K`, `Mixed indoor lighting at 4300K`, `Strong direct sunlight at 5600K`, `Strong direct smartphone flash at 5600K`
- **Lens / exposure block:** `Shot with a premium smartphone selfie look, 26mm lens, f/1.8, ISO 64, 1/1000s` (and variants: `24mm … ISO 50, 1/1200s`, `24mm … ISO 32, 1/2000s`, `26mm … ISO 320, 1/100s`, `26mm … ISO 200, 1/60s`, `26mm … ISO 50, 1/1000s`)
- **Two distances:** `lens-to-subject distance 0.45m, subject-to-background distance 0.35m` — always stated as a pair, which is what drives the depth-of-field description that follows.
- **Depth-of-field sentence:** `moderate depth of field with the face and beanie sharp and the pillows still readable` / `deep smartphone depth of field with the subject sharp and the lake, mountains and boat deck clearly readable`
- **A "Preserve" clause** listing the micro-textures: `Preserve knit fibers, cotton texture, natural pores, glossy lip texture, fine hair strands, pillow fabric detail, slight smartphone compression and real sunlight imperfections.`
- **A HEX VALUES array** — a literal JSON-style list of 8–15 hex colours locking the palette.
- **A closing tag:** `Photographic realism, no text.`

The S12 / S13 / S15–S22 prompts drop the kelvin/ISO spine and instead run a
**descriptive-analysis** format: shot type → subject → wardrobe → environment →
lighting behaviour → colour palette → capture medium → mood, closing on a HEX VALUES
array. Both formats are preserved as written in `style-soul-2-technical-hex.md`.

---

## 17. Negative-prompt vocabulary bank

Compiled from the negative prompts that appear across the archive. Each line is a
verbatim negative prompt from a source; use them whole rather than cherry-picking, since
they were written as sets.

**Anti-polish / anti-studio set — [S01]**
```
studio lighting, perfect skin, airbrushed face, model photoshoot, fake AI skin, plastic texture, over-smoothed, cinematic portrait, professional camera, perfect symmetry, overly sharp, fantasy lighting, clean background, unrealistic eyes, waxy skin, deformed hands, extra fingers, text, watermark.
```

**Anti-glamour set — [S01]**
```
plastic skin, airbrushed face, studio lighting, perfect symmetry, fake influencer shoot, overly sharp, CGI, doll-like, waxy skin, smooth AI face, perfect hair, fantasy lighting, glamour retouching, unrealistic body proportions, over-polished skin.
```

**Notion spec-sheet standard negative — [S04, S05, S06]**
```
studio lighting, beauty retouching, airbrushed/plastic/CGI skin, perfect symmetry, DSLR bokeh, fashion editorial, glamour photoshoot, doll-like face, AI-generated look, cartoon/anime/3D render, overprocessed HDR, dramatic cinematic grading, distorted anatomy, extra fingers, unrealistic proportions
```

**Long-form GPT Image 2 negative — [S25, S26]**
```
CGI, 3D render, artificial skin, plastic skin texture, waxy complexion, beauty filter, airbrushed pores, excessive smoothing, over-retouched face, unrealistic symmetry, studio lighting, harsh flash, distorted anatomy, extra fingers, warped hands, bad nail proportions, blurry face, low resolution, overprocessed HDR, oversaturated colors, cartoon, anime, painting, fake bokeh, unnatural skin tone, heavy makeup, false lashes, text, watermark, logo, frame, artifacts.
```

**Anti-hand / anti-anatomy set for detail shots — [S03]**
```
Over-smoothed skin, fake-looking nails, extra fingers, unnatural hand anatomy, shiny plastic bag texture, too much blur, overly dramatic lighting, artificial background, text distortion, clutter, CGI look.
```

Full per-prompt negative prompts are stored beside their prompts in the style files —
this bank is a shortcut, not a replacement.
