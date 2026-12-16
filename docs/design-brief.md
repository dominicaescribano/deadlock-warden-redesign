# Design Brief — Warden: The Occult Field Commander

## Concept

A lore-inspired redesign of Deadlock's Warden, replacing his existing Neon Prime-era placeholder model with an original interpretation that better reflects his background as a member of a long lineage of militant alchemists dedicated to protecting humanity from supernatural threats. The design portrays Warden as a hardened, career supernatural hunter: disciplined, imposing, practical, and deeply familiar with the occult. His appearance combines early-20th-century military styling, Victorian influences, and restrained supernatural elements. The goal is to create a character that feels like a believable, polished addition to Deadlock's existing art direction while retaining the recognizable identity of the original Warden.

## Inspiration and references

- **Primary visual reference:** Original AI-generated Warden concept art developed specifically for this project.
- **Secondary inspiration:** Community-created Warden fan art depicting possible interpretations of his eventual canonical appearance. These designs inform the overall direction but will not be directly replicated.
- **Character lore:** Warden's family history of militant alchemy, generational preparation for supernatural threats, and personal mission to protect humanity.
- **Historical influences:** Early-20th-century military field uniforms, Edwardian clothing, and practical Victorian-era equipment.
- **Art direction:** Dark fantasy, occult military aesthetic, grounded character design, and functional equipment.

### Key visual references

- Approved concept art: `references/concept-art/`
- Original Warden in-game model: `references/original-model/`
- Additional inspiration and reference material: `references/`

## Design goals

### Silhouette

Preserve Warden's recognizable identity while replacing the outdated placeholder appearance.

- Retain his iconic thick mustache and shadowed eyes.
- Use a structured military-style cap underneath a raised hood.
- Maintain a broad, imposing, grounded silhouette.
- Introduce an asymmetrical, weathered olive shoulder cape draped over one shoulder.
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
- **Cape:** Faded olive canvas or similar rugged fabric, with frayed edges, uneven wear, and visible repairs.
- **Leather:** Dark, aged leather for belts, harnesses, pouches, gloves, and boots.
- **Metal:** Muted antique brass and darkened steel. Avoid excessive polished or ornamental metalwork.
- **Alchemical equipment:** Glass flasks, brass fittings, and containers with subtle purple emissive contents.
- **Supernatural specimens:** Preserved organic materials with appropriate glass, metal, and containment details.

### Distinctive equipment and accessories

- Multiple alchemical flasks attached to the uniform.
- A caged ghoul hand, retained from Warden's existing character design.
- A preserved supernatural eyeball in an alchemical container.
- Binding Word-related equipment may remain attached to his belt.
- A subtle eye emblem embroidered or incorporated into the olive cape. This should be its primary placement.

The ghoul hand and eyeball represent harvested supernatural components with potential alchemical applications, not decorative hunting trophies.

Avoid random teeth, claws, bones, or excessive monster trophies.

### Overall aesthetic

The character should look like a career supernatural hunter who happens to wear a military uniform, rather than a military officer who happens to hunt supernatural creatures.

Prioritize practicality, discipline, age, and experience over ornamentation.

Avoid:
- Police uniforms or police-style hats.
- Excessive steampunk machinery and gears.
- Oversized decorative armor.
- Superhero-style capes.
- Excessive trophies or ornamental accessories.
- Overly clean, pristine clothing.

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

### Visual constraints

- Must remain readable at normal gameplay camera distance.
- Must preserve recognizable Warden characteristics, particularly his mustache and shadowed eyes.
- Important accessories should remain visually distinguishable without becoming distracting.
- Purple emissive effects should be restrained and intentional.
- The overall model must feel consistent with Deadlock's existing art direction.

## Technical budget

Targets are derived from measurements of the original Warden model, not guesses. Measure first, then fill in the table.

### Original model measurements
| Metric | Original (measured) | Target | Notes |
|---|---|---|---|
| Triangle count (LOD0) | [ ] | [ ] | Blender: Statistics overlay, triangulated view |
| LOD levels / triangles per LOD | [ ] | [ ] | |
| Bone count | [ ] | [ ] | Source 2 Viewer / Blender armature |
| Material count | [ ] | [ ] | |
| Texture resolution per material | [ ] | [ ] | Color, normal, roughness/metalness, emissive |
| Texture set / channel layout | [ ] | [ ] | Match the original's packing |
| Model height and proportions | [ ] | [ ] | Match so animations and hitboxes stay valid |

### Budget rules (proposed, to be revised after measuring)
- Stay close to the original's triangle count, material count and texture resolution unless there's a documented reason to exceed them.
- Surface detail (stitching, rivets, frayed edges, wear) goes in textures and normal maps, not geometry.
- Silhouette-defining parts (hood, cape, coat hem, lantern, flasks) get geometry. Small hardware does not.
- Emissive purple is limited to flasks, the ghoul-hand cage and the eye container, using the original's emissive setup.

### Rig plan
- Keep the original skeleton and its bone names and hierarchy.
- Extra bones for the cape and coat hem are allowed only if existing animations don't need to drive them. Record each added bone here.
- Decide per part: skinned to existing bones, extra bones, or cloth physics. Record the decision and test result.

### Attachment points to preserve
- [ ] Weapon attachment
- [ ] Ability-related attachment points
- [ ] Hand and hip positions that the lantern and flasks must not obstruct

### Validation checklist (run for every build)
- [ ] Opens in Blender with no missing or broken materials
- [ ] Armature matches the original bone hierarchy
- [ ] Triangle and material counts are within budget
- [ ] Compiles through the mod builder without errors
- [ ] Loads in game
- [ ] Idle, run, jump, and ability animations checked for clipping and stretching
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