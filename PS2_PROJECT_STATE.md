# PS2 Project State — CNK_Recomp_ps2

This is the main source of truth for the current project state.
Update this file after every meaningful milestone.

## Project overview
- **Project:** CNK_Recomp_ps2
- **Game:** Crash Nitro Kart (PS2)
- **Goal:** Build a native PC port (Windows first) using static recompilation (PS2Recomp).
- **Core rule:** This repository contains only project-owned code/docs/tools. No original game files.

## Recompilation progress (high-level estimate)

**Overall: 5%**

| Stage | Progress | Status | Notes |
|---|---:|---|---|
| Workspace/repo setup | 100% | Done | Dev workspace separated from public repo |
| Tooling & dependencies | 80% | Partial | PS2Recomp + skill cloned locally; Ghidra/PCSX2/REA/PCSX2-MCP detected |
| Game identification | 100% | Done (local) | `SYSTEM.CNF` points to `SLUS_206.49` (NTSC-US). ELF entrypoint identified locally. |
| Analyzer config (TOML) | 0% | Pending | Next step |
| First recompilation pass | 0% | Pending | Generates C++ (must stay local) |
| Runtime boots | 0% | Pending |  |
| Graphics / Input / Audio | 0% | Pending |  |
| Playable | 0% | Pending |  |

> Percentages are estimates for communication only. They are not proof of playability.

## Current development stage
**Stage:** Initial setup / pre-recompilation analysis.

## Architecture (planned / current)
- **PS2Recomp analyzer (`ps2xAnalyzer`)**: scans the game ELF and produces a TOML config (functions/stubs/skips/patches).
- **PS2Recomp recompiler (`ps2xRecomp`)**: reads ELF + TOML and generates C++ ("runner" code). *Generated code is game-derived and must not be committed.*
- **Runtime (`ps2xRuntime` / project runtime)**: implements PS2 system services (syscalls, memory, scheduling, devices) needed by the recompiled code.
- **Project-owned patches/runtime code (`src/`)**: our clean-room implementations/fixes.

## Development environment (local)
- OS: Windows
- Repo (publishable): `repository/`
- Dev workspace (local only, may contain proprietary/generated files): `developing_and_test_recomp/`
- Local dependencies (not versioned): `external/PS2Recomp`, `external/ps2-recomp-Agent-SKILL`
- Tools detected locally: Git, GitHub CLI (`gh`), Python, Ghidra (+ EmotionEngine extension), JDK 21, PCSX2, PCSX2-MCP, REA MCP.

## Repository structure
- `src/` — project-owned source code
- `docs/` — documentation
- `config/` — config templates (no personal paths)
- `scripts/` — automation scripts
- `tests/` — tests
- `PUT_YOUR_ISO_HERE/` — user-supplied ISO location (ignored content)
- `external/` — local clones (ignored)

## What has been implemented
- Workspace separation (dev vs repo).
- Safe `.gitignore` blocking ISO/ELF/assets/generated/build artifacts.
- Initial documentation and config template.
- Local clone of PS2Recomp and the PS2 recomp agent skill.

## What has been successfully tested
- Development ISO exists and is readable (local only).
- ISO structure inspected (local only): `SYSTEM.CNF` and main ELF identified.
- Main ELF header read locally (entrypoint confirmed).

## What is currently working
- Repository structure and documentation baseline.
- Local toolchain presence checks.

## What is partially implemented / pending
- Analyzer TOML config (not generated yet).
- Recompiler pass (not run yet).
- Runtime integration/build for this game (not started).
- Graphics/input/audio/save support (not started).

## Known issues / limitations
- No recompilation output yet.
- No buildable game port yet.
- Game-specific generated artifacts must remain local until a clean-room strategy is confirmed.

## Next tasks (priority)
1. Generate an initial analyzer config (TOML) for `SLUS_206.49` in the dev workspace.
2. Run first recompilation pass into the local dev workspace output folder.
3. Identify missing stubs/syscalls/runtime gaps from build/run attempts.
4. Implement project-owned runtime fixes in `src/` (only validated, non-proprietary code).
5. Document each milestone in `DEVELOPMENT_LOG.md` and update this state file.

## Build & test instructions (current)
No game build yet. Current validated checks are local environment checks and ISO/ELF identification.
Future build steps will be documented here when they exist and are tested.

## Important warnings (never do)
- Never commit ISOs, ELFs, extracted assets, or generated game-specific C++.
- Never edit generated `runner/` files as a permanent fix; fix runtime/overrides instead.
- Never hardcode personal absolute paths in publishable project code.
- Never claim a feature works unless it was tested.
