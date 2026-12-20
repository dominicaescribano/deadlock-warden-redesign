# Technical Notes

## Environment
- Windows, PowerShell/cmd
- Blender 5.2.6 LTS
- Source 2 Viewer CLI [version], Deadlock Mod Builder [version], reduced CSDK 13
- Deadlock Steam app ID: 1422450
- All extracted Valve files live in `references/original-model/` (git-ignored, never committed)

## Pipeline status
1. Extract the original model (done)
2. Measure and document it (done)
3. Pipeline smoke test: compile the unmodified model and load it in game (next)
4. Edit/replace meshes in Blender (not started)

## Extraction commands
Replace `<REPO>` with your local repo path.

List files (here: Warden's model files):
```cmd
Source2Viewer-CLI.exe -i "steam:1422450/game/citadel/pak01_dir.vpk" -l -e "vmdl_c" -f "*warden*"
```

Export the main model to glTF for Blender (mesh, skeleton, materials):
```cmd
Source2Viewer-CLI.exe -i "steam:1422450/game/citadel/pak01_dir.vpk" -f "models/heroes_staging/warden/warden.vmdl_c" --gltf_export_format glb --gltf_export_materials --gltf_textures_adapt -o "<REPO>\references\original-model"
```

Decompile the model source (`.vmdl`, `.dmx` meshes and animations):
```cmd
Source2Viewer-CLI.exe -i "steam:1422450/game/citadel/pak01_dir.vpk" -f "models/heroes_staging/warden/warden.vmdl_c" -d -o "<REPO>\references\original-model"
```

Decompile materials and textures:
```cmd
Source2Viewer-CLI.exe -i "steam:1422450/game/citadel/pak01_dir.vpk" -d -e "vmat_c" -f "models/heroes_staging/warden/" -o "<REPO>\references\original-model"
```

Flag reference: `-i` input, `-f` path filter (matches the start of the path inside the VPK, or the whole path if it contains `*`), `-e` extension filter, `-o` output folder, `-l` list, `-d` decompile.

## Verification commands
Count authored vs. generated bones (Blender, Scripting tab, Python Console):
```python
names=[b.name for b in bpy.data.objects['warden'].data.bones]; print(len(names), sum(n.startswith('$cloth_') for n in names))
```

Find which mesh files reference a material (run from the repo root):
```cmd
findstr /s /m /c:"warden_temp" references\original-model\models\heroes_staging\warden\*.dmx
```

## Original model findings

### Meshes and LODs
| Mesh | LOD0 triangles |
|---|---|
| body | 88,076 |
| hat | 6,674 |
| cage_hand | 5,781 |
| backfaces_front_coat | 596 |
| backfaces_rear_coat | 1,058 |
| gun (excluded from character total) | 35,189 |

- Character total (excluding gun): 102,185 triangles. With the gun, the scene total is 137,374.
- Four LOD groups with switch thresholds 0, 16, 32, 50 (units not yet determined). Every mesh, including the gun, has LOD1 to LOD3.
- `cage_hand` and its LODs are in a `low_violence` body group. Keep the mesh names and the group if replacing them.
- LOD1 to LOD3 triangle counts: [not yet measured]

### Skeleton
- 283 bones in the Blender glTF import: 131 authored bones plus 152 generated `$cloth_m0p###` bones
- The cloth bones come from the cloth proxy (`add_bones_to_render_mesh = true`) and are regenerated from whatever proxy a build uses. Only the authored bones matter for animation compatibility.
- All authored bones are marked `do_not_discard`
- Notable bone groups: IK targets (`arm_*_IKTARGET`, `leg_*_IKTARGET`), twist bones, scapula aim constraints, weapon bones, and physics chains for the cage, handcuffs, club, and keys

### Attachments (preserve these)
Defined by bone name in the `.vmdl`. Key ones: `aim`, `weapon_attach`, `ability_cast`, `ability_apply`, `zipline`, `healthbar`, `head_fx`, `mask`, `idol`, `carry`, `hero_attach_0` to `hero_attach_4`, and the camera attachments used for portraits and previews.

### Cloth and physics
- One cloth proxy mesh (`warden_cloth_proxy.dmx`) with `add_bones_to_render_mesh = true`
- Cloth collision capsules/spheres on the spine, pelvis, and both legs
- Wind effects (`UP_`, `LEFT_`, `RIGHT_`, `BCK_`, `DWN_`, `FWD_`, `LastStand_`) are triggered from animation events during dashes, leaps, jumps, and lifts
- Simulated chains: `club_0`, `keys_0`, `handcuffs_0`, `hand_cage_0`
- Static cloth nodes at `spine_1`, `leg_upper_L_TWIST`, `leg_upper_R_TWIST` (probably the coat anchors, which is an inference)
- Whether the coat meshes use `$cloth_` vertex groups: **to verify**
- Whether any mesh is weighted to the club and keys bones: **to verify**
- Separate ragdoll capsules and joints exist (`PhysicsShapeList`, `PhysicsJointList`)

### Gameplay-bound data (do not change)
- Hitboxes (18 capsules on head, spine, pelvis, limbs, clavicles)
- Collision radius 20, collision height 80, step height 32
- Standing pivot at z = 97.2, crouching pivot at z = 77.76
- Camera settings and the animation graph references (`hero.vnmgraph+warden.vnmgraph`)
- Animations use shared source files from other hero folders (`kelvin`, `kelvin_v2`, `warden_v3`), so the skeleton must stay compatible

### Materials and textures
Both materials use `pbr.vfx` with `F_USE_NPR_LIGHTING` (stylized lighting) and `F_USE_STATUS_EFFECTS_PROXY`.

All 20 character mesh files (5 parts x 4 LODs) reference `warden_temp`; the gun files do not. `warden.vmat` is not referenced by the character meshes (likely legacy).

| | maya/warden_temp.vmat (character) | materials/warden.vmat (not used by character) |
|---|---|---|
| Color | `warden_v2_color`, 2048 x 2048 | `warden_color` (older) |
| Normal | flat 1 x 1 texture | default placeholder |
| Roughness | constant 1.0 | default placeholder |
| AO | default placeholder | default placeholder |
| Metalness | map split from the v2 color file | constant 0 |
| Tint / rim-light mask | tint mask texture (size TBD); rim-light mask constant | constant |
| Outline | `F_SOLID_COLOR_OUTLINE`, tint approx. [0.15, 0.05, 0.05] | NPR outline mask (default) |
| Self-illumination | not enabled | `F_SELF_ILLUM` = 1, default mask |

- The character renders with a solid dark outline. Fine detail should be sized to survive it.
- `pbr.vfx` supports self-illumination (`F_SELF_ILLUM`, scale, albedo factor, tint, mask texture), but the character's own material doesn't enable it. Whether it works alongside the outline feature, and how it renders in game, is untested.
- The gun uses separate materials (`gigawatt_gun_*`).

## Plan implied by the findings
**Keep:** skeleton and bone names, attachments, hitboxes, physics/ragdoll setup, gun and its materials, animations and anim graph, game data.

**Replace:** body, hat, cage_hand, the two coat meshes, and the cloth proxy.

**New work:** a cloth proxy and simulation setup for the cape; textures for the `pbr.vfx` material, including real AO, normal, and roughness maps, which the original doesn't have; an emissive approach for the purple glow.

## Open questions
- [ ] Self-illumination: does it work alongside the outline feature, and how does it render in game? Fallback: paint the glow into the color texture.
- [ ] Do the coat meshes use `$cloth_` vertex groups? Are any meshes weighted to the club and keys bones?
- [ ] LOD1 to LOD3 triangle counts, and the units of the LOD switch thresholds
- [ ] Whether the model compiles and loads with only LOD0
- [ ] Whether the decompiled `.vmdl` recompiles unchanged (smoke test)

## Known issues log
| Issue | Cause | Fix |
|---|---|---|
| Extraction wrote 0 files | `-f` was given a text file path, not an in-VPK path | Use the model path as listed by `-l` |
| 7,400 files dumped into a folder named `vmat_c` | `-o` and `-e` swapped; no extension filter set | `-e` filters by extension, `-o` is the output folder |
| Large blobs around the model in Blender | The importer's bone display, not physics | Hide the armature object with its eye icon in the Outliner |
| `findstr: Cannot open *.dmx` | `findstr` only searches the current folder | Run from the repo root with `/s` and the full relative path |