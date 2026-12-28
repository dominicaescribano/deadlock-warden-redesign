# Design Brief — Warden: The Occult Field Commander

## Concept

A lore-inspired redesign of Deadlock's Warden, replacing his existing Neon Prime-era placeholder model with an original interpretation that better reflects his background as a member of a long lineage of militant alchemists dedicated to protecting humanity from supernatural threats. The design portrays Warden as a hardened, career supernatural hunter: disciplined, imposing, practical, and deeply familiar with the occult. His appearance combines early-20th-century military styling, Victorian influences, and restrained supernatural elements. The goal is to create a character that feels like a believable, polished addition to Deadlock's existing art direction while retaining the recognizable identity of the original Warden.

## Inspiration and references

- **Primary visual reference:** The approved front-view A-pose image in `references/concept-art/warden-front-approved.png`, AI-generated specifically for this project.
- **Secondary inspiration:** Community-created Warden fan art depicting possible interpretations of his eventual canonical appearance. These designs inform the overall direction but will not be directly replicated.
- **Character lore:** Warden's family history of militant alchemy, generational preparation for supernatural threats, and personal mission to protect humanity.
- **Historical influences:** Early-20th-century military field uniforms, Edwardian clothing, and practical Victorian-era equipment.
- **Art direction:** Dark fantasy, occult military aesthetic, grounded character design, and functional equipment.

### Key visual references

- Approved reference: the front-view A-pose image in `references/concept-art/warden-front-approved.png`
- Original Warden in-game model: `references/original-model/`
- Additional inspiration and reference material: `references/`
- The approved reference supersedes the earlier concept sheet in `references/concept-art/`, which is kept as an early draft. Where any image conflicts with this brief, the brief takes precedence.

## Design goals

### Silhouette

Preserve Warden's recognizable identity while replacing the outdated placeholder appearance.

- Retain his iconic thick mustache and shadowed eyes.
- Use a structured military-style cap underneath a raised hood.
- Maintain a broad, imposing, grounded silhouette.
- Introduce a symmetrical, weathered olive mantle over both shoulders. It drapes over the upper arms and hangs to mid-thigh, with a heavily frayed, tattered hem.
- Use a substantial military field coat with a high collar.
- Dark military trousers tucked into heavy-duty leather boots.
- Heavy gloves and functional equipment harnesses.
- Avoid police officer styling and conventional superhero proportions.

### Color palette

**Primary:**
- Midnight navy
- Dark charcoal
- Slate blue

**Secondary:**
- Weathered olive
- Muted khaki
- Aged leather brown

**Accent:**
- Antique brass
- Restrained supernatural violet/purple

Purple should primarily appear in alchemical equipment and supernatural components rather than dominating the clothing.

### Materials

- **Clothing:** Heavy, weathered wool and canvas with visible stitching, reinforced sections, and natural wear.
- **Cape (mantle):** Faded olive canvas or similar rugged fabric, worn symmetrically over both shoulders, with a heavily frayed, tattered hem, uneven wear, and visible repairs.
- **Leather:** Dark, aged leather for belts, harnesses, pouches, gloves, and boots.
- **Metal:** Muted antique brass and darkened steel. Avoid excessive polished or ornamental metalwork.
- **Alchemical equipment:** Glass flasks, brass fittings, and containers with subtle purple emissive contents.
- **Supernatural specimens:** Preserved organic materials with appropriate glass, metal, and containment details.

### Distinctive equipment and accessories

- Multiple alchemical flasks attached to the uniform.
- A caged ghoul hand, retained from Warden's existing character design.
- A preserved supernatural eyeball in an alchemical container.
- Binding Word-related equipment may remain attached to his belt.

The ghoul hand and eyeball represent harvested supernatural components with potential alchemical applications, not decorative hunting trophies.

Avoid random teeth, claws, bones, or excessive monster trophies.

### Overall aesthetic

The character should look like a career supernatural hunter who happens to wear a military uniform, rather than a military officer who happens to hunt supernatural creatures.

Prioritize practicality, discipline, age, and experience over ornamentation.

Avoid:
- Police uniforms or police-style hats.
- Excessive steampunk machinery and gears.
- Oversized decorative armor.
- Superhero-style capes. The mantle covers both shoulders, so it must read as worn, practical field gear: heavy canvas, tattered hem, mid-thigh length, never a clean, flowing cape.
- Excessive trophies or ornamental accessories.
- Overly clean, pristine clothing.

## Art direction notes (2026-12-28)

From the in-game check of the AI test model. These changes require a v2 reference image and a regenerated model first.

1. **Bigger, more muscular body:** The body must match Warden's heavy build. The test model reads thin next to other heroes. The bulk must come from the reference image, since match hero proportions only matches bone lengths.
2. **Closer to Deadlock's stylization:** Simpler, chunkier shapes, fewer small straps and buckles, larger readable forms, and painted textures, with less realism and grime noise.
3. **Weapon reskin:** Plan it after the character is approved (new task).

## Constraints

### Technical constraints

- Must preserve Warden's original skeleton and bone hierarchy wherever possible.
- Must remain compatible with his existing animations.
- Must preserve weapon positioning and relevant attachment points.
- Must work within Deadlock's Source 2 asset pipeline.
- Must be compatible with the Deadlock Mod Builder workflow.
- Must support appropriate material and texture conversion.
- Must minimize mesh clipping and deformation during animations.
- Clothing and accessories should be modeled with animation compatibility in mind.
- Cape movement should be explored using available physics or cloth simulation functionality.
- Must keep Warden's mesh names, body group, and bone-based attachments so the compiled model matches the original's structure.
- Must keep proportions compatible with the existing hitboxes and collision size.
- The cape needs its own bone chains. The builder generates its cloth from them, so no hand-built cloth proxy is needed.

### Visual constraints

- Must remain readable at normal gameplay camera distance.
- Must preserve recognizable Warden characteristics, particularly his mustache and shadowed eyes.
- Important accessories should remain visually distinguishable without becoming distracting.
- Purple emissive effects should be restrained and intentional.
- The overall model must feel consistent with Deadlock's existing art direction.
- Fine detail must survive the in-game solid outline and stylized lighting.

## Technical budget

Measured from the original Warden model (glTF import into Blender 5.2.6 plus the decompiled `.vmdl` and `.vmat` files). Targets are proposals and may change after the pipeline smoke test.

### Original model measurements
| Metric | Original (measured) | Target | Notes |
|---|---|---|---|
| Triangles, character (LOD0) | 102,185 (body 88,076, hat 6,674, cage_hand 5,781, front coat 596, rear coat 1,058) | At or under ~100k | Gun (35,189) excluded. AI-generated meshes will need retopology to hit this |
| LODs | 4 sets (LOD0 to LOD3), switch thresholds 0 / 16 / 32 / 50 | LOD0 required; LOD1 to LOD3 decided after smoke test | LOD triangle counts not yet measured |
| Bones | 283 in the Blender import: 131 authored plus 152 generated cloth bones | Keep all 131 authored bones | Cloth bones are regenerated from the cloth proxy |
| Materials | 1 shared by all character meshes (`warden_temp`, confirmed for all 20 mesh files); gun uses its own | 1 for the character, more only with a documented reason | Shader `pbr.vfx`, NPR lighting, solid color outline |
| Textures | Color 2048 x 2048; metalness map and tint mask present; normal flat (1 x 1), roughness constant, AO default | 2048 x 2048 color, plus real AO, normal and roughness, metalness and tint masks | The original has no real detail maps, so exceeding it is justified |
| Shader inputs | Separate color, normal, roughness, AO, metalness, tint mask, rim-light mask, self-illum mask | Match what `pbr.vfx` expects | Confirm the packing the compiler expects |
| Proportions | Collision height 80, standing pivot z = 97.2 | Match, so hitboxes and camera stay valid | Measure Blender dimensions |

### AI test model against the budget (2026-12-20)
- The body came out at 50,000 triangles from Hunyuan's 50k option, leaving about 50k of the ~100k target for the cape, caged hand and props.

### Budget rules
- Stay near the original's triangle count, material count and texture resolution unless a reason is documented.
- Surface detail (stitching, rivets, frayed edges, wear) goes in textures, not geometry.
- Silhouette-defining parts (hood, cape, coat hem, lantern, flasks) get geometry. Small hardware does not.
- Purple glow is limited to flasks, the ghoul-hand cage and the eye container. The shader supports self-illumination (`F_SELF_ILLUM` plus a mask texture), but the original character material doesn't enable it and it is untested alongside the outline feature. Fallback: paint the glow into the color texture.
- The character renders with a solid dark outline. Fine detail must be sized to survive it.

### Rig plan
- Keep the original skeleton, bone names, and hierarchy. Attachments, hitboxes, ragdoll and animations all reference them.
- Keep mesh names (`body`, `hat`, `cage_hand`, `backfaces_front_coat`, `backfaces_rear_coat`) and the `low_violence` body group on `cage_hand`.
- Coat: the coat skirt comes fused with the body from AI generation. In the test model it is skinned to the thighs. Whether it needs its own bone chains is an open question. Whether the original coat meshes use `$cloth_` vertex groups is still to be checked.
- Cape: a separate mesh built in Blender. A flat cape shape is draped over the body with cloth simulation, then AI-textured from the approved reference. A script adds 4 to 6 bone chains named `cape_*`, and the builder's **Automatic secondary motion** simulates them. Not tested yet. Record every added bone and test result here.
- Caged ghoul hand and eye flask: generate them as separate pieces later, because the AI test model dropped both. The hand also needs to be separate because `cage_hand` is its own mesh in the `low_violence` body group.
- Belt equipment: the original has physics chains for a cage, handcuffs, club and keys. Reusing unused chains for hanging flasks is an option once confirmed they drive no meshes.

### Attachment points to preserve
- [ ] `weapon_attach` (weapon_bone_R) and the gun
- [ ] `ability_cast` (hand_L), `ability_apply` (spine_2), `ability_apply_ground`
- [ ] `head_fx`, `mask` (head) and `healthbar`; hood and cap must not interfere
- [ ] `zipline`, `idol`, `carry`, `hero_attach_0` to `hero_attach_4`
- [ ] Hand and hip positions that the lantern and flasks must not obstruct

### Validation checklist (run for every build)
- [ ] Opens in Blender with no missing or broken materials
- [ ] Armature matches the original authored bone hierarchy
- [ ] Triangle and material counts are within budget
- [ ] Mesh names, body group, and attachments unchanged
- [ ] Compiles through the mod builder without errors
- [ ] Loads in game
- [ ] Idle, run, jump, dash and ability animations checked for clipping and stretching
- [ ] Cloth (coat and cape) behaves during dashes, jumps and lifts
- [ ] Hitbox and collision proportions unchanged
- [ ] Outline and status effects render correctly
- [ ] Readable at normal gameplay camera distance
## Scope

### In scope

- Complete character mesh replacement.
- Custom head, clothing, and equipment geometry.
- AI-assisted 3D asset generation and refinement.
- Custom textures and materials.
- Custom alchemical equipment and accessories.
- Cape geometry and appropriate movement/physics.
- Rigging and compatibility with Warden's existing skeleton.
- Mesh mapping and attachment adjustments.
- Asset conversion, compilation, and VPK packaging.
- In-game testing and visual refinement.
- Python automation for repetitive asset preparation and build operations.

### Out of scope

- New character animations.
- Changes to Warden's abilities or gameplay mechanics.
- New ability VFX or gameplay effects.
- Changes to character voice lines or audio.
- Changes to game balance or underlying character behavior.
- Creation of an entirely new character or skeleton.

The objective is a visual character replacement, not a gameplay modification.

## Success criteria

The project is considered successful when:

1. The custom Warden model loads successfully in Deadlock.
2. The character retains all original animations and gameplay functionality.
3. The final model closely matches the approved concept art.
4. Clothing and accessories deform and move naturally.
5. The character remains visually readable during gameplay.
6. The model and materials compile reliably through a documented build pipeline.
7. The repository documents the development process and allows others to understand and reproduce the workflow.