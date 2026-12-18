# AI Handoff — CNK_Recomp_ps2

This file is the practical starting point for another developer or AI agent taking over.

## Project summary
- **Project:** CNK_Recomp_ps2
- **Goal:** Native PC port of *Crash Nitro Kart* (PS2) via static recompilation (PS2Recomp).
- **Repo:** https://github.com/paralhama/CNK_Recomp_ps2 (public)
- **Hard rule:** Never commit or distribute game ISO/ELF/assets or generated game-specific C++.

## Current state (verified)
- Workspace split exists: `repository/` (publishable) and `developing_and_test_recomp/` (local dev).
- Dev ISO exists locally and was verified readable (not committed).
- ISO inspected locally: `SYSTEM.CNF` boots `cdrom0:\SLUS_206.49;1` (NTSC-US). Main ELF identified and entrypoint read locally.
- PS2Recomp and ps2-recomp-agent-skill are cloned locally under `repository/external/` (ignored by Git).
- `ps2_analyzer` and `ps2_recomp` were built locally (dev workspace).
- Heuristic TOML generated locally; first recompilation pass completed (25,519 unhandled instructions).
- Ghidra (r5900 / EmotionEngine Reloaded) headless export produced local function CSV/TOML.
- Ghidra-guided recompilation pass completed locally (16,766 unhandled instructions; top offenders mostly data-as-code).

## What is NOT done yet
- No clean recompilation pass yet (data-as-code + remaining decoder gaps).
- No runtime/build integration for this game.
- No graphics/input/audio implementation.

## Where to work
- **Do development/testing in:** the local `developing_and_test_recomp/` workspace (outside this Git repo).
- **Commit only safe project-owned files in:** this `repository/` (Git root).

## First files to read
1. `PS2_PROJECT_STATE.md`
2. `DEVELOPMENT_LOG.md`
3. `TECHNICAL_DECISIONS.md`
4. `README.md`
5. `config/local.example.toml`
6. `external/PS2Recomp/README.md` (local clone)
7. `external/ps2-recomp-Agent-SKILL/SKILL.md` (local clone)

## Tools / dependencies (local, detected)
- Git + GitHub CLI (authenticated)
- Python
- Ghidra (+ EmotionEngine Reloaded extension)
- JDK 21
- PCSX2
- PCSX2-MCP server
- REA MCP (configured in OpenCode)

## Immediate next task
Filter obvious data-as-code regions from recompilation (based on Ghidra map/inspection), rerun recompilation, then analyze the remaining real unhandled instruction classes.

## Before making changes
- Verify the ISO exists locally (do not touch it).
- Confirm you are in the correct folder (repo vs dev workspace).
- Never copy extracted assets/ELF/generated C++ into `repository/`.
- Run/record tests for any change you mark as working.

## Safety / restrictions
- No proprietary game content in commits.
- No personal absolute paths in publishable code/docs.
- No secrets/tokens in repo.
- Do not claim success without validation.
