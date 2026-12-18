# PS2 Project State - CNK_Recomp_ps2

This is the main source of truth for the current project state.
Update this file after every meaningful milestone.

## Project overview
- **Project:** CNK_Recomp_ps2
- **Game:** Crash Nitro Kart (PS2)
- **Goal:** Build a native PC port (Windows first) using static recompilation (PS2Recomp).
- **Core rule:** This repository contains only project-owned code/docs/tools. No original game files.

## Recompilation progress (high-level estimate)

**Overall: 25%**

| Stage | Progress | Status | Notes |
|---|---:|---|---|
| Workspace/repo setup | 100% | Done | Dev workspace separated from public repo |
| Tooling & dependencies | 100% | Done (local) | PS2Recomp + skill cloned locally; analyzer/recompiler built locally |
| Game identification | 100% | Done (local) | `SYSTEM.CNF` points to `SLUS_206.49` (NTSC-US). ELF entrypoint identified locally. |
| Analyzer config (TOML) | 100% | Done (local) | Heuristic TOML + Ghidra-exported TOML/CSV generated locally |
| First recompilation pass | 100% | Done (local, with issues) | Heuristic pass: 25,519 unhandled instructions |
| Ghidra-guided recompilation pass | 100% | Done (local, with issues) | Ghidra map pass: 16,766 unhandled instructions; top offenders mostly data-as-code |
| Filtered recompilation passes | 100% | Done (local, major improvement) | Run1 (7 skips): 1,738 unhandled. Run2b (104 skips): 28 unhandled. Run3 (108 skips): **0 unhandled**, 13,796 warnings, 0 decode failures, exit 0 (2026-12-18 07:35:50 -0300) |
| Runtime boots | 0% | Pending |  |
| Graphics / Input / Audio | 0% | Pending |  |
| Playable | 0% | Pending |  |

> Percentages are estimates for communication only. They are not proof of playability.

## Current development stage
**Stage:** Filtered Ghidra-guided recompilation passes completed locally. Run3 (108 data-as-code/boundary-overrun skips) produced output with **0 unhandled instructions**, 0 decode failures, 58 stubs, 115,383 recompiled functions, and 13,796 warnings (exit 0). The remaining recompilation-side issue is no longer missing instruction decoding; the next blockers are control-flow warnings (`JR/JALR` unresolved/fallback promotion) and actual runtime integration/build/testing.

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
- `src/` - project-owned source code
- `docs/` - documentation
- `config/` - config templates (no personal paths)
- `scripts/` - automation scripts
- `tests/` - tests
- `PUT_YOUR_ISO_HERE/` - user-supplied ISO location (ignored content)
- `external/` - local clones (ignored)

## What has been implemented
- Workspace separation (dev vs repo).
- Safe `.gitignore` blocking ISO/ELF/assets/generated/build artifacts.
- Initial documentation and config template.
- Local clone of PS2Recomp and the PS2 recomp agent skill.
- Local build of PS2Recomp analyzer and recompiler tools.
- Initial analyzer TOML generated locally for `SLUS_206.49`.
- Heuristic recompilation pass executed locally (output generated).
- Ghidra headless analysis + function export (TOML/CSV) executed locally.
- Ghidra-guided recompilation pass executed locally (output generated).
- Filtered recompilation passes (run1/run2b/run3) with data-as-code skip lists and local timestamped TXT result logs.

## What has been successfully tested
- Development ISO exists and is readable (local only).
- ISO structure inspected (local only): `SYSTEM.CNF` and main ELF identified.
- Main ELF header read locally (entrypoint confirmed).
- `ps2_analyzer` executed successfully on `SLUS_206.49` and produced a TOML (local only).
- `ps2_recomp` executed with the heuristic TOML and produced local C++ output.
- Ghidra (r5900/EmotionEngine Reloaded) headless export script produced function CSV/TOML locally.
- `ps2_recomp` executed with the Ghidra-exported TOML and produced local C++ output.
- Filtered recompilation run3 completed successfully (local): 115,549 discovered; 115,383 recompiled; 58 stubs; 108 skipped; 0 decode failures; 0 unhandled instructions; 13,796 warnings; exit 0 (2026-12-18 07:35:50 -0300).

## What is currently working
- Repository structure and documentation baseline.
- Local toolchain presence checks.
- Local analyzer/recompiler build.
- Local TOML generation for the game ELF.
- Local recompilation passes (produce output).
- Local timestamped TXT result/log capture for recomp passes.

## What is partially implemented / pending
- Review of 13,796 control-flow warnings (`JR/JALR` unresolved / fallback promotion) and their runtime impact (pending).
- Validation that skipped data-as-code regions do not hide required executable entrypoints (pending, but unhandled count dropped to 0).
- Runtime integration/build for this game (not started).
- Graphics/input/audio/save support (not started).

## Known issues / limitations
- Heuristic pass: 17,096 functions discovered; 25,519 unhandled instructions.
- Ghidra-guided pass: 115,549 discovered/processed; 115,491 recompiled; 58 stubs; 16,766 unhandled instructions; 14,012 warnings.
- Filtered run3 (108 skips): 115,549 discovered/processed; 115,383 recompiled; 58 stubs; 108 skipped; 0 decode failures; 0 unhandled instructions; 13,796 warnings.
- "0 unhandled instructions" means the recompiler decoded/recompiled the selected instruction stream without unhandled-instruction errors; it does **not** mean the game boots/runs.
- No buildable game port yet.
- Generated TOML/CSV/C++ outputs and local run logs are game-derived/local and remain outside Git.

## Next tasks (priority)
1. Analyze control-flow warnings (unresolved `JR/JALR`, fallback promotion) and classify which need runtime/support fixes vs. acceptable fallback.
2. Define/confirm the runtime integration path for generated output (PS2X runtime build/link flow for `SLUS_206.49`).
3. Identify missing stubs/syscalls/runtime gaps from the first build/run attempts.
4. Implement project-owned runtime fixes in `src/` (only validated, non-proprietary code).
5. Document each milestone in `DEVELOPMENT_LOG.md` and update this state file.

## Build & test instructions (current)
No game build yet. Current validated checks: local environment checks, ISO/ELF identification, analyzer build, TOML generation, heuristic recompilation pass, Ghidra export, Ghidra-guided recompilation pass, filtered recompilation passes (run1/run2b/run3) with local timestamped TXT logs.

## Important warnings (never do)
- Never commit ISOs, ELFs, extracted assets, or generated game-specific C++.
- Never edit generated `runner/` files as a permanent fix; fix runtime/overrides instead.
- Never hardcode personal absolute paths in publishable project code.
- Never claim a feature works unless it was tested.
