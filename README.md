# Deadlock Warden Redesign

A personal, AI-assisted project to create a custom skin for Warden in Deadlock, built to practice prompting, validating AI output, and learning an unfamiliar toolchain.

## Goals
- Produce a working, loadable Warden skin
- Document how AI was used, how its output was verified, and where it failed

## Toolchain
- Blender 5.2 LTS
- Deadlock Mod Builder
- Source 2 Viewer CLI
- Reduced CSDK 13

## Repo layout
| Folder | Purpose |
|---|---|
| `docs/` | Design brief, technical notes, development log |
| `references/` | Concept art and local-only reference material |
| `blender/scripts/` | Blender Python scripts |
| `assets/` | Original models, textures, materials |
| `tools/` | Helper scripts and tool configuration |
| `output/` | Build output (not tracked) |

## Status
[Planning / In progress / Complete]

## AI Disclosure

This project uses AI at several stages, and the repo documents each one.

- **Concept art:** The Warden concept sheet in `references/concept-art/` was generated with ChatGPT GPT-6 on 12/14/2026. It went through several drafts. The sheet in the repo is an **earlier draft**, and [`docs/design-brief.md`](docs/design-brief.md) is the source of truth where the two differ.
- **3D assets and scripts:** [Fill in as the project goes: e.g. AI-assisted mesh generation, Blender Python scripts.]
- **My role:** I wrote the design brief, set the technical constraints, and checked AI output against the original model, the toolchain, and the game before accepting it. Mistakes the AI made and how I caught them are logged in [`docs/development-log.md`](docs/development-log.md).

The concept art is an unofficial fan interpretation. It is not canon and has no connection to Valve.

## Legal
Deadlock and Warden are the property of Valve. This is a fan project and the repo does not include Valve's original assets.