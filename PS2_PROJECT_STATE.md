# PS2 Project State — CNK_Recomp_ps2

This is the main source of truth for the current project state.
Update this file after every meaningful milestone.

## Project overview
- **Project:** CNK_Recomp_ps2
- **Game:** Crash Nitro Kart (PS2)
- **Goal:** Build a native PC port (Windows first) using static recompilation (PS2Recomp).
- **Core rule:** This repository contains only project-owned code/docs/tools. No original game files.

## Recompilation progress (high-level estimate)

**Overall: 18%**

| Stage | Progress | Status | Notes |
|---|---:|---|---|
| Workspace/repo setup | 100% | Done | Dev workspace separated from public repo |
| Tooling & dependencies | 100% | Done (local) | PS2Recomp + skill cloned locally; analyzer/recompiler built locally |
| Game identification | 100% | Done (local) | `SYSTEM.CNF` points to `SLUS_206.49` (NTSC-US). ELF entrypoint identified locally. |
| Analyzer config (TOML) | 100% | Done (local) | Initial TOML generated; Ghidra-exported TOML/CSV also generated locally |
| First recompilation pass | 100% | Done (local, with issues) | Heuristic pass: 25,519 unhandled instructions |
| Ghidra-guided recompilation pass | 100% | Done (local, with issues) | Ghidra map pass: 16,766 unhandled instructions; top offenders look like data-as-code |
| Runtime boots | 0% | Pending |  |
| Graphics / Input / Audio | 0% | Pending |  |
| Playable | 0% | Pending |  |

> Percentages are estimates for communication only. They are not proof of playability.

## Current development stage
**Stage:** Ghidra-guided recompilation pass completed locally. Output improved versus heuristic boundaries, but unhandled instructions remain. Investigation shows most top offenders are likely data regions interpreted as code; remaining smaller set needs decoder/config review.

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
- Tools detected locally: Git, GitHub CLI (`gh`), Python, Ghidra (+ EmotionEngine Reloaded extension), JDK 21, PCSX2, PCSX2-MCP, REA MCP.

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
- First heuristic recompilation pass executed locally (output generated).
- Ghidra headless analysis + function export (TOML/CSV) executed locally.
- Second recompilation pass executed using Ghidra-exported map (output generated).

## What has been successfully tested
- Development ISO exists and is readable (local only).
- ISO structure inspected (local only): `SYSTEM.CNF` and main ELF identified.
- Main ELF header read locally (entrypoint confirmed).
- `ps2_analyzer` executed successfully on `SLUS_206.49` and produced a TOML (local only).
- `ps2_recomp` executed with the heuristic TOML and produced local C++ output.
- Ghidra (r5900/EmotionEngine Reloaded) headless export script produced function CSV/TOML locally.
- `ps2_recomp` executed with the Ghidra-exported TOML and produced local C++ output.

## What is currently working
- Repository structure and documentation baseline.
- Local toolchain presence checks.
- Local analyzer/recompiler build.
- Local TOML generation for the game ELF.
- Local recompilation passes (produce output).

## What is partially implemented / pending
- Cleanup of data-as-code regions / function-boundary refinement (pending).
- Decoder/config handling for remaining real unhandled instructions (pending).
- Runtime integration/build for this game (not started).
- Graphics/input/audio/save support (not started).

## Known issues / limitations
- Heuristic pass: 17,096 functions discovered; 25,519 unhandled instructions.
- Ghidra-guided pass: 115,549 functions discovered (incl. labels); 115,491 recompiled; 58 stubs; 16,766 unhandled instructions; 14,012 warnings.
- Top 10 unhandled-instruction functions in Ghidra pass account for 15,484/16,766 errors; sampled top entries look like data/table bytes, not code.
- No buildable game port yet.
- Generated TOML/CSV/C++ outputs are game-derived and remain local.

## Next tasks (priority)
1. Exclude/skip obvious data regions misinterpreted as code (using Ghidra map/inspection) and rerun recompilation.
2. Inspect remaining real unhandled instructions (MMI/COP0/FPU/SPECIAL/opcode cases) and determine decoder/config gaps.
3. Identify missing stubs/syscalls/runtime gaps from build/run attempts.
4. Implement project-owned runtime fixes in `src/` (only validated, non-proprietary code).
5. Document each milestone in `DEVELOPMENT_LOG.md` and update this state file.

## Build & test instructions (current)
No game build yet. Current validated checks: local environment checks, ISO/ELF identification, analyzer build, TOML generation, heuristic recompilation pass, Ghidra export, Ghidra-guided recompilation pass.

## Important warnings (never do)
- Never commit ISOs, ELFs, extracted assets, or generated game-specific C++.
- Never edit generated `runner/` files as a permanent fix; fix runtime/overrides instead.
- Never hardcode personal absolute paths in publishable project code.
- Never claim a feature works unless it was tested.
