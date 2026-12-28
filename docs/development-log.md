# Development Log

## 2026-12-15: Repo setup and design brief

**Goal:** Create the project repo, protect `main`, and finalize the design brief before any modeling.

**Prompt (summary):** Asked the AI to scaffold a folder structure, then to review my `.gitignore`, branching approach, and branch protection settings. Shared the design brief and ChatGPT-generated concept sheet for review.

**AI output:**
- PowerShell and bash commands to create the structure with `.gitkeep` files, plus a `.gitignore`.
- Advice on feature branches, squash merging, and a ruleset for `main`.
- A review of the brief against the concept sheet, flagging inconsistencies and technical risks.

**Verification:**
- Checked the tree and the Source Control count (13 files) in VS Code before committing.
- Tested the ruleset by committing to `main` locally and pushing. The push was rejected, so the rule works.
- Compared the AI's review against the brief myself. The concept sheet is an earlier draft and the brief is the source of truth.

**What was wrong or needed correcting:**
- The AI assumed the repo was public. Rulesets weren't available on a private repo on the free plan, so I made the repo public. I confirmed the history was clean first.
- The AI's first bypass advice was wrong. "Always allow" for Repository admin would have let me push straight to `main`. It needed to be "For pull requests only."
- The first commit went straight to `main`, before protection existed. The initial scaffold only, but a good reminder to branch first.
- The `.gitignore` excludes Valve-extracted content, so the public repo won't redistribute Valve's assets. This needs checking every time I commit.

**Decision / next step:**
- One feature branch per stage, merged by PR with squash or rebase.
- Next: extract the original Warden model, measure it, and fill in the technical budget table.
- Process note: AI advice on tool settings needs checking against the actual UI. This setup had two errors, caught by comparing screenshots against the advice.

## 2026-12-16: Extracting and measuring the original Warden model

**Goal:** Extract Warden from the game files and fill in the technical budget with real measurements.

**Prompt (summary):** Asked for commands to list and extract the model with Source 2 Viewer CLI, then for help reading the Blender import (a screen of unexplained blobs) and measuring it as a first-time Blender user.

**AI output:** List and extract commands, glTF and decompile exports, and step-by-step Blender instructions for counting triangles, materials and bones.

**Verification:**
- Ran every command and read the errors myself. Both exports completed (`warden.glb`, then 533 files from the decompile).
- Measured triangles per mesh in Blender and confirmed bones (283) and materials (`warden_temp`, shared by 5 meshes) in the UI.
- Checked texture sizes in file properties (2048² color, 1×1 normal/roughness).
- Confirmed the extracted files stay out of git.

**What was wrong or needed correcting:**
- The AI guessed the blobs in the viewport were physics shapes. They were the skeleton's bone display, and I found the fix by testing the eye icons in the Outliner.
- The AI said hiding the top Outliner row would hide the meshes too. It didn't, because that row was the armature itself.
- The AI described Blender 5.2 menu options from memory and several didn't exist in my version. I reported what I actually saw and the instructions were corrected.
- My first extraction command had a typo and the wrong filter argument. The error output showed the problems.
- The AI's estimate for the gun's triangle count (~35k) is an inference and still unverified.

**Findings:**
- Character is ~102k triangles at LOD0, with the body mesh at 86% of the total
- 283 bones; 4 LOD levels per mesh
- One shared material, one 2K color map, no real normal map
- A cloth proxy mesh exists, and animations appear to come from a shared skeleton

**Decision / next step:** Decompile the `.vmat` and read `warden.vmdl` for cloth, LOD and attachment details, then run the pipeline smoke test.

## 2026-12-20: Reading and recording the tool documentation

**Goal:** Read the docs for the builder, Source 2 Viewer and Deadlock Mod Manager before building the real character, record tool versions, and answer three open questions: does Reduced CSDK 13 work with the builder, what is unverified in game, and how does the mod manager disable and remove mods.

**Prompt (summary):** Asked the AI to read each reference in the hand-off list, check for newer builder releases (the copies read earlier were from October), and draft a References section with link, scope, date read and plan impacts.

**AI output:** A References section for `docs/technical-notes.md` (now in the file), with tool versions, plan impacts per document, and answers to the three questions. The mod manager answers came from its source code, because its docs don't say what the actions change on disk.

**Verification:**
- Each claim names the document, or the source file and commit, it came from, so it can be rechecked.
- The latest builder version came from the CHANGELOG and release notes, and the latest Source 2 Viewer version from NuGet, because neither Releases page could be loaded fresh.
- I checked my installed versions: builder 0.16.0 and Source 2 Viewer 21.2.7894 match the latest found. The mod manager was 2.2.0, older than the 2.4.0 source the AI read, so I updated it to 2.4.0 to match.

**What was wrong or needed correcting:**
- The earlier assumption that the builder README requires CSDK 12 was based on an October copy. Builder 0.13.0 (2026-11-15) made CSDK 13 the default.
- The assumption that loading the mod didn't touch the game install was wrong. **Launch modded** edits `gameinfo.gi` and keeps a `gameinfo.gi.bak` backup, which is also why a plain Steam launch didn't show the mod. My rule is to ask before touching game files, so this is noted here.
- The 524,288-corner per-mesh limit no longer appears in the current model preparation doc. It stays an open question.
- New for the plan: our own cape and coat only move with **Automatic secondary motion**, not the default physics mode. Replacement materials have a glow setting, but nothing says it has been tested with the outline.

**Decision / next step:** Re-run Test my setup on builder 0.16.0, then apply the pending smoke test documentation (Task 2).

## 2026-12-20: Choosing AI tools and the first AI-generated test model

**Goal:** Pick free AI tools for modeling and rigging, then test one model end to end before any detail work.

**Prompt (summary):** Asked the AI to research free image-to-3D, texturing and rigging tools that work without an NVIDIA GPU and whose terms allow a public portfolio, to write a reference image prompt from the brief, and to guide me through Blender, Mixamo and the builder.

**AI output:**
- Tool research and a recommendation: Hunyuan 3D Global for the model, Mixamo for the rig. The comparison is in `docs/technical-notes.md`.
- A reference image prompt written from the brief (in `references/concept-art/prompts.md`).
- Step-by-step Blender, Mixamo and builder instructions.

**Verification:**
- Inspected the Hunyuan model from front, back and side, in the untextured view, and checked the face count.
- Checked the triangle count, transforms and texture in Blender.
- Checked the Mixamo rig preview.
- Confirmed the mod loads in game. This was a quick check only.

**What was wrong or needed correcting:**
- The AI flagged the symmetrical cape as against the brief and blocking, and proposed regenerating it. I chose to keep it as a design change. The AI then proposed a workaround: build the cape separately with its own bones.
- Hunyuan dropped the ghoul hand (its cage now holds crystals) and the eye flask from the reference.
- The default output was 1.5M triangles, 15x the budget. Fixed with the 50k option.
- The glTF import rotation made the Dimensions panel misleading.
- The AI could not read the builder's 0.16.0 release notes while planning, so the bone-chain plan for the cape rested on `MODEL_PREPARATION.md` alone. The notes were read later, while writing this entry. They don't contradict the plan, but the cape is still untested.

**Decision / next step:** Full in-game check of the test model (animations, coat, gun, attachments), then the cape test.

## 2026-12-28: In-game check of the AI test model

**Goal:** Check the AI test model in game and record the builder settings, the problems, and what it answers for the next version.

**Result:** The model loads in game.

**Builder settings used:**
- Physics mode: **Preserve original physics** (default).
- Mesh mapping: **Apply suggested mapping**. `node_0.001` is mapped to `body`. `hat`, `cage_hand`, `backfaces_front_coat` and `backfaces_rear_coat` are switched off, and so are Warden's club, handcuffs, keys and hand_cage pieces. The gun is kept.
- Material surface: preset generic, roughness 0.5, metalness 0.

**Problems found:**
- The coat skirt stretches with the legs. It is skinned to the thighs, and Preserve mode moves only the hero's own cloth.
- The hands don't wrap around the gun. Possible causes are the finger mapping or a hand proportion mismatch. Neither is verified.

**Questions answered:**
- The Hunyuan export includes a normal map.
- The builder's material step has an Emission image slot and a **Change glow (emission)** option. The interaction with the outline is untested.

**Decision / next step:** No fixes on this model. The art direction changes in `docs/design-brief.md` (Art direction notes, 2026-12-28) require a v2 reference image and a regenerated model first.

## Entry template
[keep your template here]