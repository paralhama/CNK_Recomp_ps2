# CNK_Recomp_ps2

Native PC port project for *Crash Nitro Kart* (PS2), built with a static recompilation workflow (PS2Recomp).

> **Legal notice:** this repository does **not** distribute the game.
> It contains no ISO, ELF, extracted assets, textures, audio, videos, or any proprietary Crash Nitro Kart content.
> You must use your own legally obtained copy of the game.

> [!NOTE]
> **This project is new.** A playable vanilla version of the game is already available at [crash-nitro-kart-pc](https://github.com/paralhama/crash-nitro-kart-pc).
> <br>It preserves the original game experience, with support for higher resolutions and widescreen.
> <br>This repository is being developed separately, focusing on mods, performance optimizations and other new features.

## Recompilation progress

**Overall progress: 25%** (Ghidra-guided recompilation + data-as-code filtering passes completed locally)

| Stage | Status | Notes |
|---|---:|---|
| Workspace & repository setup | 100% | Dev/repo separation, GitHub repo, safe .gitignore |
| Tooling/dependencies located | 100% | PS2Recomp/skill cloned locally; Ghidra/PCSX2/REA detected; analyzer/recompiler built locally |
| Game identification (ISO/ELF) | 100% | `SYSTEM.CNF` -> `SLUS_206.49` (NTSC-US), entrypoint identified locally |
| Analyzer config (TOML) | 100% | Heuristic TOML + Ghidra-exported TOML/CSV generated locally (not committed) |
| First recompilation pass | 100% (local) | Heuristic pass produced output; 25,519 unhandled instructions |
| Ghidra-guided recompilation pass | 100% (local) | Ghidra map pass produced output; 16,766 unhandled instructions (top offenders mostly data-as-code) |
| Filtered recompilation passes (data-as-code skip) | 100% (local) | Run1 (7 skips): 1,738 unhandled. Run2b (104 skips): 28 unhandled. Run3 (108 skips): **0 unhandled**, 13,796 warnings, 0 decode failures (exit 0). |
| Runtime boots | 0% | Not started |
| Graphics (GS) | 0% | Not started |
| Input / Audio / Saves | 0% | Not started |
| Playable | 0% | Not started |

*This percentage is a high-level estimate and will be updated as validated milestones are reached. "0 unhandled" in a recomp pass does not mean the game runs; runtime integration and warning/control-flow review are still required.*

## What this project is (simple explanation)

The PS2 uses a different CPU (MIPS R5900) than a PC.  
Instead of emulating the whole PS2 all the time, static recompilation translates the game's code into C++ that can be compiled for PC. That translated code then runs together with a "runtime" (a layer that provides the functions/services the game expected on PS2).

This project is built as a clean-room reimplementation of the infrastructure: original project code lives here, and game-specific data is generated locally by each user from their own dump.

## What you need

- A legally purchased original copy of *Crash Nitro Kart* (PS2), **NTSC-US (`SLUS_206.49`)** (the version currently targeted/tested by this project).
- Your own dump of your original disc as an ISO file. **Do not use downloaded ISOs.** The ISO filename can be anything (spaces are allowed, but a simple name is recommended), as long as it is a dump of the correct game/disc: *Crash Nitro Kart* (PS2, `SLUS_206.49` / NTSC-US).
- A PC with the required tools (documented as the pipeline matures).

## Repository structure

- `src/` - project-owned source code (runtime/patches/integration).
- `docs/` - project documentation.
- `config/` - configuration templates (`local.example.toml`).
- `scripts/` - automation scripts.
- `tests/` - tests.
- `external/` - local dependencies cloned by the developer/user (not versioned in this repo).
- `PUT_YOUR_ISO_HERE/` - place your own ISO here (ignored by Git).
- `PS2_PROJECT_STATE.md` - main project state / source of truth.
- `DEVELOPMENT_LOG.md` - chronological development milestones.
- `TECHNICAL_DECISIONS.md` - important technical/architecture decisions.
- `AI_HANDOFF.md` - handoff guide for another developer or AI agent.

## Quick setup (for users cloning this repo)

1. Clone this repository.
2. Copy `config/local.example.toml` to `config/local.toml` and set your local ISO path/name.
3. Put your legally dumped ISO in `PUT_YOUR_ISO_HERE/` (or any local path you prefer). The filename does **not** need to match anyone else's (example: `Crash_Nitro_Kart.iso` is fine, but any name works).
4. Make sure the ISO is for the currently supported target: *Crash Nitro Kart* (PS2, **NTSC-US `SLUS_206.49`**). Other regions/versions may need different config/maps.
5. Clone local dependencies when needed:
   - `git clone https://github.com/ran-j/PS2Recomp.git external/PS2Recomp`
   - `git clone https://github.com/hkmodd/ps2-recomp-Agent-SKILL.git external/ps2-recomp-Agent-SKILL`

## Developer workspace layout (local)

This project uses two separate local folders:

- `repository/` (this repo): only safe, publishable project-owned files.
- `developing_and_test_recomp/`: local workspace for ISO, extracted files, generated code, builds, and experiments. **Nothing proprietary from there is copied into the repo.**

The development ISO path is configured locally and is not required for other users.

## Status

Filtered Ghidra-guided recompilation passes completed locally. Run3 (108 data-as-code skips) produced recompilation output with **0 unhandled instructions**, 0 decode failures, and 13,796 warnings (exit 0). Next blockers are control-flow/runtime warning review and actual runtime integration/build.

## License

Project-owned code in this repository is licensed under the MIT License (see `LICENSE`).  
Dependencies cloned into `external/` keep their own upstream licenses.
