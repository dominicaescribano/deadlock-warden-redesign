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
3. Edit/replace meshes in Blender (not started)
4. Compile with Deadlock Mod Builder and load in game (not started; smoke test next)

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

## Original model findings

### Meshes and LODs
| Mesh | LOD0 triangles |
|---|---|
| body | 88,076 |
| hat | 6,674 |
| cage_hand | 5,781 |
| backfaces_front_coat | 596 |
| backfaces_rear_coat | 1,058 |
| gun | [not yet measured] |

- Character total (excluding gun): 102,185 triangles
- Four LOD groups with switch thresholds 0, 16, 32, 50 (units not yet determined). Every mesh, including the gun, has LOD1 to LOD3.
- `cage_hand` and its LODs are in a `low_violence` body group. Keep the mesh names and the group if replacing them.
- LOD1 to LOD3 triangle counts: [not yet measured]

### Skeleton
- 283 bones in the Blender glTF import
- The `Skeleton` section of the decompiled `.vmdl` lists roughly 130 bones by my hand count (unverified)
- The cloth proxy setting `add_bones_to_render_mesh = true` may account for the difference. **To verify** by comparing bone names in Blender against the `.vmdl`.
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
- Whether any mesh is actually weighted to the club and keys bones: **to verify**
- Separate ragdoll capsules and joints exist (`PhysicsShapeList`, `PhysicsJointList`)

### Gameplay-bound data (do not change)
- Hitboxes (18 capsules on head, spine, pelvis, limbs, clavicles)
- Collision radius 20, collision height 80, step height 32
- Standing pivot at z = 97.2, crouching pivot at z = 77.76
- Camera settings and the animation graph references (`hero.vnmgraph+warden.vnmgraph`)
- Animations use shared source files from other hero folders (`kelvin`, `kelvin_v2`, `warden_v3`), so the skeleton must stay compatible

### Materials and textures
- Both `warden.vmat` and `maya/warden_temp.vmat` use shader `pbr.vfx`
- In the Blender import, body, hat, cage_hand, and both coat meshes share one material (`warden_temp`)
- Color map: `warden_v2_color`, 2048 x 2048
- Normal/roughness/AO: Valve default placeholder textures (1 x 1) per the decompile output
- Gun uses separate materials (`gigawatt_gun_*`)
- Which of the two `.vmat` files the compiled meshes actually reference: **to confirm**

## Plan implied by the findings
**Keep:** skeleton and bone names, attachments, hitboxes, physics/ragdoll setup, gun and its materials, animations and anim graph, game data.

**Replace:** body, hat, cage_hand, the two coat meshes, and the cloth proxy.

**New work:** a cloth proxy and simulation setup for the cape; textures for the `pbr.vfx` material, including real AO/normal/roughness maps, which the original doesn't have.

## Open questions
- [ ] Bone count discrepancy (283 vs ~130 authored)
- [ ] Which `.vmat` the meshes use
- [ ] Gun and LOD triangle counts
- [ ] Units for the LOD switch thresholds
- [ ] Whether the model compiles and loads with only LOD0
- [ ] Whether the decompiled `.vmdl` recompiles unchanged (smoke test)

## Known issues log
| Issue | Cause | Fix |
|---|---|---|
| Extraction wrote 0 files | `-f` was given a text file path, not an in-VPK path | Use the model path as listed by `-l` |
| 7,400 files dumped into a folder named `vmat_c` | `-o` and `-e` swapped; no extension filter set | `-e` filters by extension, `-o` is the output folder |
| Large blobs around the model in Blender | The importer's bone display, not physics | Hide the armature object with its eye icon in the Outliner |