# Technical Notes

## Environment
- Windows, PowerShell/cmd
- Blender 5.2.6 LTS
- Source 2 Viewer CLI 21.2.7894, Deadlock Mod Builder 0.16.0, Deadlock Mod Manager 2.4.0, reduced CSDK 13
- Deadlock Steam app ID: 1422450
- All extracted Valve files live in `references/original-model/` (git-ignored, never committed)

## Pipeline status
1. Extract the original model (done)
2. Measure and document it (done)
3. Pipeline smoke test (done; results to be documented in their own PR)
4. AI model pipeline test: reference image to a model that loads in game (done, quick check only)
5. Full in-game check of the test model: animations, coat, gun, attachments, hitboxes (next)
6. Cape test: separate mesh with `cape_*` bone chains (not started)
7. Final character model: caged hand, eye flask, props and detail (not started)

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

## AI model pipeline (test, 2026-12-20)
One AI-generated model taken from reference image to game, to test the route before any detail work. The test files are kept outside the repo.

1. **Reference image:** ChatGPT, front view, A-pose, flat grey background, no cape, arms clear of the body. Prompts are in `references/concept-art/prompts.md`.
2. **Image to 3D:** Hunyuan 3D Global (web app, free tier). The default output was 1,498,782 triangles. Regenerated with the 50k option to 50,000 triangles, textured, and exported as GLB. No visible watermark seen.
3. **Blender 5.2.6:** File > Import > glTF 2.0. The importer adds a 90° X rotation (quaternion W 0.707, X 0.707), so the Dimensions panel shows the height on Y (1.13 m). Fixed with Ctrl+A > All Transforms.
4. **Export:** File > Export > FBX, Include: Selected Objects, Path Mode: Copy with Embed Textures.
5. **Mixamo auto-rigger:** Use Symmetry on, Standard Skeleton (65). Marker placement:
   - Chin: below the mustache
   - Wrists: at the glove/forearm-guard join
   - Elbows: at the top of the forearm guards
   - Knees: just above the boots, not the coat hem
   - Groin: where the legs split under the coat

   The rig preview looked good. Animations tried: [ ].
6. **Download:** FBX Binary, With Skin, no animation, pose option [ ]. Imported into Blender as an armature plus mesh with rotation X -90° and scale 100 (Mixamo works in cm). Left unapplied for the builder. The texture came through embedded. Deleted the unrigged copy and the default camera and light, and saved as `warden_test_rigged.blend`.
7. **Builder 0.16.0:** built and installed.
   - Settings: [ ]
   - Warnings: [ ]
   - Bone and mesh mapping: [ ]
   - Physics mode: [ ]
   - Movement preview: [ ]
8. **In game via Deadlock Mod Manager:** the model loads (quick check only). Animations, coat behavior, gun, attachments and hitboxes are not yet checked.

### Findings from the in-game check (2026-12-28)
- **Normal map from Hunyuan:** the export includes a normal map.
- **Builder emission support:** the builder's material step has an Emission image slot and a **Change glow (emission)** option. How it interacts with the outline is untested (see Open questions).

## Task 7: AI tool evaluation (2026-12-20)
Constraints: free tools only; Intel Arc B580 (no CUDA); terms must allow showing and using the output in a public portfolio.

| Tool | Decision | Terms | Limits and notes |
|---|---|---|---|
| Hunyuan 3D Global (web) | **Chosen** for image to 3D | Global terms (updated 2026-02-06): Tencent assigns its rights in outputs to the user. Published outputs should be marked AI-generated. Tencent may add visible watermarks and invisible marks | Free daily allowance is reported inconsistently (20/day at the 2025 launch, 5/day in a Nov 2026 report). Recheck before relying on it |
| TRELLIS.2 / Pixal3D | Backup | MIT license (DINOv3 component under Meta's own license) | Free via Hugging Face demos / Comfy Cloud. Not practical locally: the official requirement is an NVIDIA GPU with 24 GB, and running on Arc is unverified. TRELLIS.2 can also texture an existing mesh, which is planned for the cape |
| Meshy (free) | Rejected | CC BY 4.0 | Free downloads are limited to untextured Meshy 6 Lite models |
| Tripo (free) | Rejected | Free outputs are non-commercial and public, and the docs list the IP as Tripo's | None recorded |
| Mixamo | **Chosen** for rigging | Free and royalty-free | In maintenance mode |

## Plan implied by the findings
**Keep:** skeleton and bone names, attachments, hitboxes, physics/ragdoll setup, gun and its materials, animations and anim graph, game data.

**Replace:** body, hat, cage_hand, and the two coat meshes. The cloth proxy is not rebuilt by hand: the builder generates cloth from bone chains.

**New work:** a separate cape mesh with 4 to 6 `cape_*` bone chains, simulated through the builder's Automatic secondary motion; the caged hand and eye flask as separate pieces; textures for the `pbr.vfx` material, including real AO, normal, and roughness maps, which the original doesn't have; an emissive approach for the purple glow.

## Open questions
- [ ] Self-illumination: the builder has emission controls (see the 2026-12-28 findings), but does it work alongside the outline feature, and how does it render in game? Fallback: paint the glow into the color texture.
- [ ] Do the coat meshes use `$cloth_` vertex groups? Are any meshes weighted to the club and keys bones?
- [ ] LOD1 to LOD3 triangle counts, and the units of the LOD switch thresholds
- [ ] Whether the model compiles and loads with only LOD0
- [ ] Whether the decompiled `.vmdl` recompiles unchanged (smoke test)
- [ ] Does the coat skirt need its own bone chains, or does the builder's Long skirts fine-tune suffice? The builder's moving parts are bone chains, and the test model's skirt is skinned to the thighs
- [ ] Does the cape bone-chain approach work, in the Movement preview and in a match?
- [ ] Did builder 0.16.0 change fabric detection in a way that affects us? The [release notes](https://github.com/OverseerAlbedo/deadlock-mod-builder/blob/main/docs/RELEASE_NOTES.md) say Prepare model now finds more moving parts, including parts named coat or sleeve, and that long hanging pieces move differently. The effect on our cape and coat is untested
- [ ] Should the transforms of the Mixamo import (rotation X -90°, scale 100) be applied before the builder?
- [ ] Do attachments and hitboxes line up with a real model?
- [ ] Does the per-mesh limit of 524,288 corners (about 174k triangles) apply to body meshes? It is no longer in the current model preparation doc
- [ ] Does the builder simplify the lower LODs, or reuse the source meshes unchanged on LOD1 to LOD3?
- [ ] How does the builder handle the `low_violence` body group on `cage_hand`?
- [ ] Can the extracted `warden.glb` serve as builder input? Its 152 cloth bones may confuse the bone mapping
- [ ] Valve's current stance on mods has not been checked. My decision how to proceed
- [ ] Does the finger bone mapping cause the gun grip problem? The test model's hands don't wrap around the gun

## Known issues log
| Issue | Cause | Fix |
|---|---|---|
| Extraction wrote 0 files | `-f` was given a text file path, not an in-VPK path | Use the model path as listed by `-l` |
| 7,400 files dumped into a folder named `vmat_c` | `-o` and `-e` swapped; no extension filter set | `-e` filters by extension, `-o` is the output folder |
| Large blobs around the model in Blender | The importer's bone display, not physics | Hide the armature object with its eye icon in the Outliner |
| `findstr: Cannot open *.dmx` | `findstr` only searches the current folder | Run from the repo root with `/s` and the full relative path |

## References

All references were read on **2026-12-20** unless noted. Installed versions were recorded from my own install on 2026-12-20. Anything marked unconfirmed has not been checked against the source named.

### Tool versions

| Tool | Installed version | Latest found (2026-12-20) | Source of "latest" |
|---|---|---|---|
| Deadlock Mod Builder | 0.16.0 | 0.16.0 (2026-12-13) | `CHANGELOG.md` and `docs/RELEASE_NOTES.md` on `main`. Up to date |
| Reduced CSDK | 13 | 13 (builder default since 0.13.0) | Builder README and CHANGELOG |
| Source 2 Viewer CLI | 21.2.7894 | 21.2 (2026-11-26) | NuGet package `ValveResourceFormat` 21.2.7894 (same project and version line). Matches the installed build; the GitHub Releases page was not loaded fresh |
| Deadlock Mod Manager | 2.4.0 | 2.4.0 on `main` (commit `410aa30`, 2026-12-20) | `apps/desktop/package.json` in the source repo. Matches the installed version (updated from 2.2.0 on 2026-12-20) |
| Blender | 5.2.6 LTS | 5.2 LTS recommended | Builder TROUBLESHOOTING lists 4.2 to 4.5, 5.0, 5.2 LTS and 5.3 as accepted |

### Deadlock Mod Builder

| Reference | Scope | Date read | Plan impacts |
|---|---|---|---|
| [README](https://github.com/OverseerAlbedo/deadlock-mod-builder) | Requirements, install, quick start | 2026-12-20 (re-read) | Now lists Reduced CSDK 13 as the compiler and says CSDK 12 and a separate model toolset are not needed. The October copy listed 12 |
| [MODEL_PREPARATION.md](https://github.com/OverseerAlbedo/deadlock-mod-builder/blob/main/docs/MODEL_PREPARATION.md) | Steps, bone mapping, moving parts, materials, guns | 2026-12-20 (spot check) | The flow is now 6 steps (Mesh mapping became step 4 in 0.14.6). Replacement-model materials have a **glow** setting under Appearance & weapons → Materials ("Changes on top"), untested. The 524,288-corner per-mesh limit no longer appears in this file; treat it as unconfirmed |
| [TROUBLESHOOTING.md](https://github.com/OverseerAlbedo/deadlock-mod-builder/blob/main/docs/TROUBLESHOOTING.md) | Setup, compatibility, fixes for common failures | 2026-12-20 | CSDK 13 is the supported setup; CSDK 12 is legacy. S2V CLI 21.1 and 21.2 are supported, and changing the CLI makes the app re-extract the hero. **Physics mode must be Automatic secondary motion**, or our own cape and coat stay still (the default, Preserve original physics, only moves the hero's own cloth). A cape hung from the chest is simulated as a long skirt (Fine-tune → Long skirts). Hero VPKs built before the 2026-10-16 game update have a rotated camera; rebuild them |
| [RELEASE_NOTES.md](https://github.com/OverseerAlbedo/deadlock-mod-builder/blob/main/docs/RELEASE_NOTES.md) | Notes for the current release (0.16.0) | 2026-12-20 | 0.16.0 reworks Automatic secondary motion for coats, sleeves, capes and skirts. Projects on Automatic built with an earlier version must be rebuilt, and models prepared earlier need Prepare model re-run. No list of what is or is not verified in game |
| [CHANGELOG.md](https://github.com/OverseerAlbedo/deadlock-mod-builder/blob/main/CHANGELOG.md) | Version history, 0.13.0-alpha to 0.16.0 | 2026-12-20 (searched, not read in full) | 0.13.0 (2026-11-15) made CSDK 13 the default; earlier builds may not support it. Several cape and cloth fixes in 0.14.x to 0.16.0 |
| [Releases page](https://github.com/OverseerAlbedo/deadlock-mod-builder/releases) | Installers | Not loaded fresh | Installed 0.16.0 matches the latest in the CHANGELOG |
| [DEVELOPMENT.md](https://github.com/OverseerAlbedo/deadlock-mod-builder/blob/main/docs/DEVELOPMENT.md) | Build and test commands | Not read (low priority) | None yet |

### Source 2 Viewer

| Reference | Scope | Date read | Plan impacts |
|---|---|---|---|
| [Command-line guide](https://s2v.app/ValveResourceFormat/guides/command-line.html) | CLI options and examples | 2026-12-20 | `-i` input (the `_dir.vpk`), `-o` output, `-d` decompile (needs `-o`), `-e` extension filter (comma-separated), `-f` path prefix filter (case-insensitive; a bare folder name does not match, use `*name*`). `--gltf_export_format gltf\|glb` implies `-d`. The guide says arguments can change between versions, so record the CLI version with every command |
| [Releases](https://github.com/ValveResourceFormat/ValveResourceFormat/releases) | Versions | Not loaded fresh; NuGet checked | Latest 21.2, matching the installed 21.2.7894. Builder versions before 0.14.6 could fail on some heroes with 21.2 ("Unsupported ModelDoc30"); Warden was not among the heroes named |

### Deadlock Mod Manager

| Reference | Scope | Date read | Plan impacts |
|---|---|---|---|
| Docs: [Getting started](https://docs.deadlockmods.app/using-mod-manager/getting-started), [Library](https://docs.deadlockmods.app/using-mod-manager/library), [Settings](https://docs.deadlockmods.app/using-mod-manager/settings), [Troubleshooting](https://docs.deadlockmods.app/using-mod-manager/troubleshooting), [FAQ](https://docs.deadlockmods.app/using-mod-manager/faq) | Enable, disable, uninstall, launch, recovery | 2026-12-20 | The docs name the actions but not what they change on disk |
| [Source code](https://github.com/deadlock-mod-manager/deadlock-mod-manager) | `mod_manager/manager.rs`, `manager/lifecycle.rs`, `game_config_manager.rs`, `vpk_manager/operations.rs` | 2026-12-20, commit `410aa30` | **Launch modded edits `gameinfo.gi`**: it writes a tagged search-path block that mounts `game\citadel\addons` and copies the original to `gameinfo.gi.bak` the first time. Launch without mods rewrites the block as disabled. This is why a plain Steam launch did not show the mod, and it means the game install has already been changed |

### Answers to the reference questions

**Does Reduced CSDK 13 work with the builder?** Yes, in current versions. Since 0.13.0 (2026-11-15) CSDK 13 is supported and is the default; the README copy that listed 12 predates that release. CSDK 12 with a downloaded model toolset is the older setup and still works. The installed builder is 0.16.0, so CSDK 13 is the supported default. Running Test my setup again on 0.16.0 is a cheap final check.

**What do the release notes say is not verified in game?** No release note lists unverified features. What the docs do say:
- In general, a successful build and the previews do not replace checking the character in a match (TROUBLESHOOTING).
- **Cloth and cape:** the Movement preview simulates the game's cloth, but only a match is proof. Our cape only moves with Physics mode → Automatic secondary motion. 0.16.0 changed the cloth rules, so a project built earlier must be rebuilt. No doc says a real cape and coat were checked in game.
- **Self-illumination:** no in-game test is mentioned. The replacement-material glow setting is not mapped to `F_SELF_ILLUM` in the docs, and nothing says whether it works with the outline. Recoloring the hero's own materials does not offer emission.
- **Also check in game:** gun aim and grip, and Face, which is marked Beta.

**How does Deadlock Mod Manager deactivate and remove a mod?** From the 2.4.0 source code, matching the installed version, since the docs do not say:
- **Enable:** the VPK sits in `game\citadel\addons` (or a numbered shard folder past 99 files) as `pakNN_dir.vpk`, and the manager tracks it in a manifest.
- **Disable:** renames the file to `<mod_id>_<original name>.vpk` so the game no longer loads it, and marks it disabled in the manifest. The file stays on disk.
- **Remove (uninstall):** renames the files to staging names, removes the mod from the manifest, then deletes the VPKs and the mod's downloaded folder in the app's data. **Clear All Mods** deletes every tracked VPK.
- A VPK the builder installed shows as an unrecognized addon until **Analyze** links it.
- **Launch modded / without mods** switch the search-path block in `gameinfo.gi`, as above. The manager also offers gameinfo backup, restore and Reset to Vanilla.