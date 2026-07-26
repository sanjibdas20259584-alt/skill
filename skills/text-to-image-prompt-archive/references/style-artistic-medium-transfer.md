# Style: Artistic Medium Transfer (image-to-image)

The only pure **image-to-image** style family in the archive. You keep an existing
portrait and change either what it is *made of* (Families One and Two) or the *world
around it* (Family Three). The person never changes.

**Source for everything in this file:** [S07]
https://trusted-impulse-8a0.notion.site/30-Visual-Language-Prompts-One-Portrait-Thirty-Worlds-3a87fe3e7f3d8106b293ffe171b250aa
By @core.aivision.

- **Type:** image-to-image (all 30)
- **Target model:** **GPT Image 2**, run in Arcads AI. The source states: "GPT Image 2 is the right model for this job because it follows written instructions closely and holds on to the reference image instead of drifting."
- **Ratio the source recommends:** "4:5 for Instagram feed. 1:1 if you are building a grid."

---

## How to assemble a prompt — non-negotiable

Every finished prompt is three parts in this order:

```
[ LOCK ]  →  [ STYLE BLOCK ]  →  [ THE ENDING ]
```

> The order matters. Lock first, style second, ending last. The model weighs the front and the back of a prompt more heavily than the middle, so the identity rules sit at the front and the protection rules sit at the back.

The two locks and the ending are reproduced verbatim below so this file is usable
standalone. They also appear in `technique-notes.md` §7 with the surrounding
explanation, and a fully assembled example is in `examples/prompt-examples.md`.

### Medium Lock — use with Family One and Family Two

> Use the uploaded image as the exact identity reference. Preserve the person's face, facial structure, hairstyle, skin tone, expression, body proportions, clothing, pose, camera angle, framing, lighting, background, and every object exactly as they appear. Never change the identity or composition. Only transform the visual medium into the requested art form. The result should look like the exact same photograph recreated entirely in that medium.

### World Lock — use with Family Three

> Use the uploaded image as the exact identity reference. The portrait itself stays completely unchanged: face, facial structure, hairstyle, skin tone, expression, body proportions, clothing, pose, camera angle, framing, and lighting all remain exactly as they appear. Do not restyle, repaint, or reinterpret the person. Only the surrounding space changes. Build the requested world around the portrait so the portrait remains the clear focal point.

### The Ending — paste after every style block

> Do not alter the person's identity, facial features, hairstyle, expression, clothing, pose, lighting, camera angle, or framing. Do not add or remove objects on the person. Preserve the original composition exactly while accurately reproducing the textures, depth, craftsmanship, and material properties of the requested treatment. High detail, high fidelity to the source photograph.

---

# 1️⃣ 🧵 Family One — Handcrafted Materials

> Ten prompts that rebuild the photo out of a real physical material. Use the Medium Lock.

## MEDIUM-01 — Stained Glass

> **Best for:** the opening slide. Most recognisable, most colour, strongest scroll stop.

**Style block:**

> Recreate the photograph as an elaborate stained glass window. Individual pieces of coloured glass joined with lead came, luminous transmitted light, cathedral craftsmanship, rich jewel tones, textured glass surfaces, and authentic handcrafted imperfections.

## MEDIUM-02 — Paper Quilling

> **Best for:** close crops. The coils read beautifully on a face.

**Style block:**

> Recreate the entire photograph using intricate paper quilling. Build every facial feature, clothing detail, and background from tightly rolled and carefully shaped paper strips. Layer hundreds of curled paper coils with realistic paper thickness, cast shadows, handcrafted precision, vibrant colour, and gallery quality paper art.

## MEDIUM-03 — Ceramic Mosaic

> **Best for:** wide shots. The tiny tiles need room to read.

**Style block:**

> Transform the portrait into a handcrafted ceramic mosaic. Thousands of individually placed glazed ceramic tesserae with varied sizes, natural grout lines, glossy reflections, subtle imperfections, Mediterranean craftsmanship, and rich colour variation.

## MEDIUM-04 — Marquetry

> **Best for:** warm, expensive, quiet. Great for men's portraits.

**Style block:**

> Recreate the portrait entirely from luxury wood veneer marquetry. Use precisely cut walnut, maple, oak, ebony, mahogany, and cherry veneers with natural wood grain, seamless joins, fine furniture craftsmanship, and museum quality woodworking.

## MEDIUM-05 — Embroidery

> **Best for:** soft, human, handmade. Reads as care.

**Style block:**

> Recreate the image entirely as detailed hand embroidery. Use satin stitch, chain stitch, French knots, long and short stitching, layered thread textures, realistic fabric weave, handcrafted textile artistry, and dimensional thread depth.

## MEDIUM-06 — Papercut

> **Best for:** clean silhouettes and strong shapes.

**Style block:**

> Transform the image into an intricate layered papercut artwork. Multiple stacked sheets of coloured paper with precision cut shapes, realistic paper edges, soft depth shadows, handcrafted composition, and dimensional relief,while preserving every detail of the original photograph.

## MEDIUM-07 — Textile Weaving

> **Best for:** a tapestry feel. Slow, rich, heirloom.

**Style block:**

> Recreate the portrait as an intricate woven textile tapestry. Build the entire image from interwoven warp and weft threads with visible textile structure, natural fibre texture, rich woven patterns, handcrafted loom craftsmanship, and museum quality fabric art.

## MEDIUM-08 — Intarsia

> **Best for:** carved depth. Heavier and more sculptural than marquetry.

**Style block:**

> Transform the image into traditional Italian intarsia wood inlay. Build the portrait using individually carved solid wood pieces of varying thickness, natural wood tones, sculpted depth, smooth craftsmanship, and realistic handcrafted woodworking texture.

## MEDIUM-09 — Felt Collage

> **Best for:** warm and friendly. The softest one in the set.

**Style block:**

> Transform the photograph into a handcrafted felt collage. Layer soft wool felt pieces with stitched edges, tactile fabric texture, subtle fibre fuzz, handmade cut shapes, visible stitching, and warm handcrafted craftsmanship.

## MEDIUM-10 — Enamel Pin

> **Best for:** the closing slide. Simplifies the face into a product, which lands as a punchline.

**Style block:**

> Transform the portrait into a premium collectible hard enamel pin. Bold metal outlines, smooth glossy enamel fills, polished gold metal borders, simplified premium iconography, and luxury product photography,while maintaining the exact likeness.

---

# 2️⃣ 🖨️ Family Two — Design Movements & Print

> Ten prompts that run the photo through a print process or a design language. Use the Medium Lock.

## MEDIUM-11 — Risograph

> **Best for:** indie magazine energy. The misregistration is the whole charm.

**Style block:**

> Transform the photograph into an authentic Japanese Risograph print. Use three to four fluorescent spot inks with visible grain, soy ink texture, subtle registration misalignment, paper fibres, imperfect ink coverage, and a contemporary editorial print aesthetic. Maintain the exact composition while making it feel like a premium independent design magazine.

## MEDIUM-12 — Swiss Grid

> **Best for:** calm, expensive minimalism. Excellent as a cover slide.

**Style block:**

> Recreate the image in the Swiss International Style. Clean grid based composition, minimalist geometry, generous negative space, precise alignment, a monochrome palette with one accent colour, crisp graphic forms, and timeless editorial design, preserving the original photo exactly.

## MEDIUM-13 — Memphis Style

> **Best for:** loud, playful, 1980s. Strong on a dark feed.

**Style block:**

> Transform the image into 1980s Memphis postmodern design. Bold geometric shapes, playful abstract patterns, vibrant pastel colours, terrazzo textures, squiggles, circles, and triangles,while preserving the exact portrait.

## MEDIUM-14 — Bauhaus

> **Best for:** clean modernist authority.

**Style block:**

> Recreate the photograph in the Bauhaus visual language. Functional geometric abstraction, circles, squares, and rectangles, primary colours, clean minimal composition, strong balance, and modernist design principles,while keeping the subject unchanged.

## MEDIUM-15 — Graphic Brutalism

> **Best for:** high contrast and aggression. Very strong as a thumbnail.

**Style block:**

> Transform the image into contemporary graphic brutalism. High contrast black and white, oversized bold layout structure, raw textures, harsh cropping aesthetics, a minimal palette, and experimental editorial composition.

## MEDIUM-16 — De Stijl

> **Best for:** clean, mathematical, instantly readable.

**Style block:**

> Transform the photograph into the De Stijl movement. Strict horizontal and vertical black lines, geometric segmentation, primary colours with white negative space, mathematical balance, and minimalist Dutch modernism,while preserving the original portrait.

## MEDIUM-17 — Constructivism

> **Best for:** poster energy. Reads as important.

**Style block:**

> Recreate the image as a Constructivist graphic poster. Strong diagonals, bold geometric composition, a red, black, cream, and white palette, vintage print texture, and dynamic visual hierarchy,while preserving the original photograph.

## MEDIUM-18 — Neo-Geo

> **Best for:** glossy, modern, gallery clean.

**Style block:**

> Transform the portrait into Neo-Geo contemporary art. Clean geometric abstraction, glossy gradients, sharp vector forms, bold colour blocking, minimalist luxury aesthetics, and gallery quality conceptual artwork,while maintaining the exact identity.

## MEDIUM-19 — Letterpress

> **Best for:** quiet luxury. The one that feels most like paper.

**Style block:**

> Transform the image into a handcrafted letterpress print. Deep embossed ink impression, cotton paper texture, subtle ink bleed, tactile print imperfections, monochrome elegance, and a premium artisanal printing aesthetic.

## MEDIUM-20 — Cyanotype

> **Best for:** old and archival. Beautiful on any face.

**Style block:**

> Transform the photograph into a traditional cyanotype print. Rich Prussian blue tones, white highlights, handmade paper texture, subtle chemical imperfections, a botanical print aesthetic, and museum quality photographic process,while preserving the original composition.

---

# 3️⃣ 🌍 Family Three — Editorial Worlds

> Ten prompts that leave the photo alone and build a world around it. Use the World Lock. This is the family that goes viral.

## MEDIUM-21 — Celestial Renaissance

> **Best for:** the single strongest one in the whole document.

**Style block:**

> Build a celestial Renaissance world around the portrait. The surrounding space fills with hand painted golden constellations, celestial maps, moon phases, floating clouds, antique astronomy illustrations, delicate butterflies, gold leaf accents, and soft oil painted texture. The portrait remains the focal point while the environment feels mythological and museum worthy.

## MEDIUM-22 — Botanical Archive

> **Best for:** soft, feminine, collectible.

**Style block:**

> Build a luxury botanical archive around the portrait. Surround it with pressed flowers, vintage herbarium labels, delicate botanical illustrations, handwritten scientific notes, wax seals, parchment textures, embossed paper, elegant serif lettering, and museum specimen aesthetics.

## MEDIUM-23 — Antique Astronomy

> **Best for:** a colder, more scientific version of Celestial Renaissance.

**Style block:**

> Present the portrait inside an antique celestial atlas. Add engraved planets, orbital diagrams, zodiac constellations, compass roses, celestial charts, mathematical annotations, faded parchment, gold foil detailing, and Renaissance scientific illustration.

## MEDIUM-24 — Washi Collage

> **Best for:** restraint. The quietest and most tasteful of the ten.

**Style block:**

> Surround the portrait with layered handmade washi paper, torn paper edges, gold leaf fragments, ink brush textures, calligraphic brush marks, minimalist composition, a muted natural palette, and handcrafted collage aesthetics.

## MEDIUM-25 — Fragrance Campaign

> **Best for:** brand work and client pitches.

**Style block:**

> Build a luxury fragrance campaign around the portrait. Elegant marble textures, flowing silk fabric, subtle vapour, floating glass reflections, gold foil lettering, premium editorial composition, and minimal luxury layout.

## MEDIUM-26 — Dream Atlas

> **Best for:** mystery. Reads like a page from someone's dream journal.

**Style block:**

> Present the portrait inside an imaginary dream atlas. Floating maps, handwritten celestial notes, antique diagrams, faded blueprints, surreal clouds, tiny stars, moon sketches, vintage paper textures, and mysterious navigation symbols.

## MEDIUM-27 — Museum Restoration

> **Best for:** the cleverest concept in the set. People stop to read the labels.

**Style block:**

> Present the portrait as a restored Old Master painting mid conservation. Visible restoration marks, cracked varnish, gold frame fragments, conservation labels, catalogue numbers, pigment analysis notes, archival stickers, and elegant gallery presentation.

## MEDIUM-28 — Alchemist's Notebook

> **Best for:** dark, moody, masculine.

**Style block:**

> Surround the portrait with alchemical symbols, handwritten formulas, geometric diagrams, planetary sigils, brass instruments, faded parchment, wax seals, gold ink, and mystical scientific illustration in a Renaissance notebook layout.

## MEDIUM-29 — Fashion Scrapbook

> **Best for:** studio and behind the scenes energy.

**Style block:**

> Build a premium fashion moodboard around the portrait. Layer torn magazine pages, editorial lettering, printed colour swatch chips, stitching samples, handwritten notes, tape, paper clips, luxury fabric swatches, contact sheets, and production sketches.

## MEDIUM-30 — Rococo Dream

> **Best for:** the closing slide. Pure fantasy, pure save bait.

**Style block:**

> Build an ethereal Rococo fantasy around the portrait. Soft painted clouds, floating ribbons, decorative cherub inspired ornaments, pastel skies, gold flourishes, porcelain textures, elegant floral framing, and museum quality painted brushwork.

---

## Publishing the set

The source's recommended carousel order (which is deliberately *not* the written order),
the "Before You Generate" checklist, the nine-step Arcads run process, and the Common
Mistakes table are all reproduced verbatim in `technique-notes.md` §8 and §9.

Two lines from the source worth keeping in view while working:

> Skipping the lock → You get a different person in a nice style. Useless.

> The real idea here is not thirty styles. It is one question: what world does this portrait live in? Once you start asking that instead of "what filter should I use", you stop making edits and start making art direction.
