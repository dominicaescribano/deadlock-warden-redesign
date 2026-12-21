# Concept art prompts

Prompts used in ChatGPT for the Warden reference images. The images are AI-generated. `docs/design-brief.md` takes precedence where a prompt or image differs from it.

The front view prompt predates the 2026-12-20 design change: it asks for a cape over the left shoulder only and an eye emblem. The design now uses a symmetrical mantle over both shoulders and no emblem.

## 1. Front view

Input: the earlier concept sheet, attached to the prompt.

Results: `warden-front-approved.png` (approved, mantle over both shoulders) and `warden-front-rejected-asymmetric-cape.png` (rejected, cape over one shoulder).

```text
Create a single full-body character reference image for 3D modeling, based on the attached concept sheet. Where the sheet and this description differ, follow this description.

Character: a hardened, middle-aged career supernatural hunter, a militant alchemist. Broad, imposing, grounded build with realistic proportions, not superhero proportions. Thick, full mustache. Eyes in shadow beneath a structured military-style peaked field cap, worn under a raised hood. Stern, disciplined expression.

Clothing: a substantial, knee-length military field coat in midnight navy wool, with a high collar, visible stitching and natural wear. Dark charcoal military trousers tucked into heavy, worn dark-brown leather boots. Heavy leather gloves. Aged brown leather belt and functional equipment harness. An asymmetrical, weathered, faded olive canvas cape draped over the left shoulder only, hanging down the back and left side to mid-thigh, with frayed edges, visible repairs and a small, subtle embroidered eye emblem. The cape must not cover the arms or hands.

Equipment: several small glass alchemical flasks with antique brass fittings on the belt and harness, containing a faint, restrained violet glow. A ghoul hand held in a small dark-steel cage, hanging from the right hip. A preserved eyeball in a small glass-and-brass container on the belt. Muted antique brass and darkened steel hardware only, no polished or ornamental metal.

Style: grounded dark-fantasy, early-20th-century military field uniform with Edwardian and Victorian influence. Clothing is used and weathered, not pristine.

Avoid: police uniforms or police-style hats, steampunk gears and machinery, decorative armor, superhero capes, teeth, claws, bones or trophies.

Pose and format (important, this is a 3D modeling reference):
- Strict front view, camera at chest height, orthographic feel, no perspective distortion
- Neutral A-pose: standing straight, feet shoulder-width apart, arms held out and down at about 45 degrees from the body, hands open with fingers relaxed, palms facing down
- Nothing held in the hands, no weapon
- The entire figure visible from the top of the hood to the soles of the boots, centered, with margin on all sides
- Plain, flat light-grey background, no floor, no cast shadows, no scenery
- Soft, even, neutral studio lighting from the front, no dramatic shadows except the shadow over the eyes from the cap
- Single character only, no text, labels, color swatches or extra views
```

## 2. Remove cape

Result: `warden-front-no-cape.png`, the input for image to 3D.

```text
Keep this exact character, pose, framing, lighting and background, and every detail unchanged, but remove the cape completely. Show the coat's shoulders, sleeves and back as they would look underneath it. Keep the hood, which is part of the coat. There must be clear empty background between each arm and the body from armpit to hand.
```
