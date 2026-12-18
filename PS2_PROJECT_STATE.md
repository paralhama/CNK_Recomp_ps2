# PS2 Project State — CNK_Recomp_ps2

This is the main source of truth for the current project state.
Update this file after every meaningful milestone.

## Project overview
- **Project:** CNK_Recomp_ps2
- **Game:** Crash Nitro Kart (PS2)
- **Goal:** Build a native PC port (Windows first) using static recompilation (PS2Recomp).
- **Core rule:** This repository contains only project-owned code/docs/tools. No original game files.

## Recompilation progress (high-level estimate)

**Overall: 15%**

| Stage | Progress | Status | Notes |
|---|---:|---|---|
| Workspace/repo setup | 100% | Done | Dev workspace separated from public repo |
| Tooling & dependencies | 100% | Done (local) | PS2Recomp + skill cloned locally; analyzer/recompiler built locally |
| Game identification | 100% | Done (local) | `SYSTEM.CNF` points to `SLUS_206.49` (NTSC-US). ELF entrypoint identified locally. |
| Analyzer config (TOML) | 100% | Done (local) | Initial TOML generated in dev workspace (not committed) |
| First recompilation pass | 100% | Done (local, with issues) | C++ output generated locally; 25,519 unhandled instructions reported |
| Runtime boots | 0% | Pending |  |
| Graphics / Input / Audio | 0% | Pending |  |
| Playable | 0% | Pending |  |

> Percentages are estimates for communication only. They are not proof of playability.

## Current development stage
**Stage:** First recompilation pass completed locally. The pass produced output, but the report shows many unhandled instructions that must be investigated before expecting a runnable build.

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
- Local build of PS2Recomp analyzer and recompiler tools.
- Initial analyzer TOML generated locally for `SLUS_206.49`.
- First recompilation pass executed locally (output generated).

## What has been successfully tested
- Development ISO exists and is readable (local only).
- ISO structure inspected (local only): `SYSTEM.CNF` and main ELF identified.
- Main ELF header read locally (entrypoint confirmed).
- `ps2_analyzer` executed successfully on `SLUS_206.49` and produced a TOML (local only).
- `ps2_recomp` executed with the generated TOML and produced local C++ output.

## What is currently working
- Repository structure and documentation baseline.
- Local toolchain presence checks.
- Local analyzer/recompiler build.
- Local TOML generation for the game ELF.
- Local recompilation pass (produces output).

## What is partially implemented / pending
- Root-cause analysis of unhandled instructions (pending).
- Runtime integration/build for this game (not started).
- Graphics/input/audio/save support (not started).

## Known issues / limitations
- First recompilation pass reported: 17,096 functions discovered, 16,945 recompiled, 186 stubs, 0 skipped, 25,519 unhandled instructions, 5,144 warnings.
- Many unhandled instructions are concentrated in a small set of functions (possible data misinterpreted as code, or decoder gaps) — needs investigation.
- No buildable game port yet.
- The generated TOML and any generated C++ are game-derived and must remain local.

## Next tasks (priority)
1. Investigate why the recompiler reported many unhandled instructions (check top offending functions / possible non-code regions).
2. Refine analyzer/recompiler config (or function boundaries) and rerun recompilation locally.
3. Identify missing stubs/syscalls/runtime gaps from build/run attempts.
4. Implement project-owned runtime fixes in `src/` (only validated, non-proprietary code).
5. Document each milestone in `DEVELOPMENT_LOG.md` and update this state file.

## Build & test instructions (current)
No game build yet. Current validated checks: local environment checks, ISO/ELF identification, analyzer build, TOML generation, first recompilation pass.

## Important warnings (never do)
- Never commit ISOs, ELFs, extracted assets, or generated game-specific C++.
- Never edit generated `runner/` files as a permanent fix; fix runtime/overrides instead.
- Never hardcode personal absolute paths in publishable project code.
- Never claim a feature works unless it was tested.
