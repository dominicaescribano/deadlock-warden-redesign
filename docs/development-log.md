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

---

## Entry template
[keep your template here]