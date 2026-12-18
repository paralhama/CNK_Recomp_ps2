# Development Log — CNK_Recomp_ps2

Chronological record of meaningful milestones. Focus on what helps another developer/AI continue the work.

## 2026-12-18 — Project bootstrap (workspace, repo, tooling, initial identification)

### What was being developed
Initial project setup: workspace separation, GitHub repository, baseline documentation, and first local game identification.

### What was changed/created
- Confirmed workspace layout (separate `repository/` and `developing_and_test_recomp/` folders).
- Preserved `repository/PUT_YOUR_ISO_HERE/`.
- Created dev workspace folders (`work/`, `extracted/`, `build/`, `recomp_out/`, `notes/`).
- Cloned local dependencies into `repository/external/` (ignored by Git): PS2Recomp and ps2-recomp-Agent-SKILL.
- Created initial repo files: `.gitignore`, `README.md`, `LICENSE`, config template, and documentation.
- Created public GitHub repo `paralhama/CNK_Recomp_ps2` and pushed the initial commit(s).

### Why
To establish a safe, reproducible foundation that separates publishable project code from proprietary/local development artifacts.

### Problems encountered
- PowerShell `&&` separator not supported in this shell (used separate commands instead).
- `git push` produced a PowerShell NativeCommandError-style message but the push actually succeeded (verified by remote state).

### How resolved
- Used separate commands / checked actual git/gh state (`git status --short --branch`, `gh repo view`).

### Tests / verification performed
- Verified dev ISO exists and is readable (local only).
- Inspected ISO structure locally and identified `SYSTEM.CNF` -> `SLUS_206.49` (NTSC-US).
- Extracted `SYSTEM.CNF` and main ELF to local dev workspace only and confirmed ELF header/entrypoint.
- Verified GitHub repo exists, is public, and contains only safe bootstrap files.

### Files/components affected
- `repository/*` documentation/config/structure
- `developing_and_test_recomp/*` local workspace (not committed)

### Integrated into official repository?
Yes (bootstrap/documentation only). No game files, no generated game code.

### Remaining tasks
- Generate analyzer TOML for `SLUS_206.49`.
- Run first recompilation pass.
- Start runtime/build integration based on observed gaps.

## 2026-12-18 — Documentation language/structure update

### What was being developed
Repository documentation compliance for public release.

### What was changed/created
- Rewrote repository docs in English.
- Added visible recompilation progress percentage in `README.md` and `PS2_PROJECT_STATE.md`.
- Added required handoff/state files: `PS2_PROJECT_STATE.md`, `DEVELOPMENT_LOG.md`, `TECHNICAL_DECISIONS.md`, `AI_HANDOFF.md`.
- Removed old Portuguese docs under `docs/`.

### Why
To make the public GitHub repository fully English and to provide continuity for another developer/AI agent.

### Problems encountered
- Some leftover folder README files were still in Portuguese.

### How resolved
- Translated remaining folder READMEs and pushed a follow-up commit.

### Tests / verification performed
- Verified tracked files contain no personal absolute paths.
- Verified `git status` clean and commits pushed to `main`.

### Integrated into official repository?
Yes.
## 2026-12-18 — Initial analyzer/TOML generation (local)

### What was being developed
First PS2Recomp analysis step for Crash Nitro Kart (`SLUS_206.49`).

### What was changed/created
- Built `ps2_analyzer` and `ps2_recomp` locally from the cloned PS2Recomp source (dev workspace build folder).
- Ran `ps2_analyzer` on the locally extracted `SLUS_206.49` ELF.
- Generated an initial TOML config in the local dev workspace (`developing_and_test_recomp/work/SLUS_206.49.toml`).

### Why
The TOML is the configuration/map used by the recompiler to know how to process the game's code.

### Problems encountered
- First analyzer build attempt failed because PS2Recomp dependencies were not fetched in that build configuration; rebuild with `PS2X_BUILD_RECOMP=ON` resolved it.
- `cmake`/`ninja` were not on PATH; used the local tool paths.

### How resolved
- Reconfigured and rebuilt with the correct options and local tool paths.

### Tests / verification performed
- Analyzer completed successfully and wrote the TOML file.
- TOML inspected (local): contains stubs/entry points/jump tables/patches sections; no game files committed.

### Files/components affected
- Local only: `developing_and_test_recomp/build/ps2recomp/*`, `developing_and_test_recomp/work/SLUS_206.49.toml`

### Integrated into official repository?
No game-derived artifacts. Only documentation/state updates should be committed.

### Remaining tasks
- Run first recompilation pass using the generated TOML.
- Inspect generated C++ and runtime gaps.
## 2026-12-18 — First recompilation pass (local, output generated with issues)

### What was being developed
First `ps2_recomp` run using the generated TOML.

### What was changed/created
- Ran `ps2_recomp` on `developing_and_test_recomp/work/SLUS_206.49.toml`.
- Generated local C++ output in `developing_and_test_recomp/work/output/` (not committed).
- Captured log in `developing_and_test_recomp/work/recomp_first_pass.log`.

### Why
To validate the pipeline end-to-end (ELF + TOML -> generated C++) and identify the next blockers.

### Problems encountered
- The recompiler reported many unhandled instructions (25,519) and warnings (5,144), though it still completed and produced output.
- Some shell commands were moved to background by the environment; user requested terminal-visible commands going forward.

### How resolved
- Kept outputs/logs local for inspection.
- Collected summary counts and top offending functions for follow-up analysis.

### Tests / verification performed
- `ps2_recomp` completed (exit code 0) and generated output files (including function/stub headers and generated .cpp files).
- Report summary (local): 17,096 functions discovered; 17,131 processed; 16,945 recompiled; 186 stubs; 0 skipped; 0 decode failures; 25,519 unhandled instructions.

### Files/components affected
- Local only: `developing_and_test_recomp/work/output/*`, `developing_and_test_recomp/work/recomp_first_pass.log`

### Integrated into official repository?
No game-derived artifacts committed. Documentation/state updated in repo.

### Remaining tasks
- Investigate top functions causing unhandled instructions (possible bad boundaries/data-as-code/decoder gaps).
- Refine config and rerun recompilation.
## 2026-12-18 — Ghidra-guided function export and recompilation pass (local)

### What was being developed
Improved function mapping using Ghidra (EmotionEngine Reloaded) and reran recompilation.

### What was changed/created
- Ran Ghidra headless analysis for `SLUS_206.49` using `r5900:LE:32:default`.
- Patched the PS2Recomp export script for headless args and exported:
  - `developing_and_test_recomp/work/ghidra_export/SLUS_206.49.functions.csv`
  - `developing_and_test_recomp/work/ghidra_export/SLUS_206.49.ghidra.toml`
- Recompiled using the Ghidra-exported TOML to `developing_and_test_recomp/work/ghidra_recomp_out/`.

### Why
To reduce bad function boundaries from heuristic analysis and isolate real recompilation issues.

### Problems encountered
- Ghidra headless initially failed due wrong processor ID and script class/name mismatch; fixed.
- Recompilation still reports unhandled instructions (16,766).

### How resolved
- Used correct r5900 language and a headless-compatible script variant.
- Compared logs and inspected top offending addresses in the ELF.

### Tests / verification performed
- Ghidra export succeeded (19,131 functions + 96,418 executable labels).
- Ghidra-guided recompilation completed (exit code 0) and generated output.
- Report summary: 115,549 discovered/processed, 115,491 recompiled, 58 stubs, 16,766 unhandled, 14,012 warnings.
- Top 10 unhandled functions account for 15,484/16,766; sampled bytes indicate data/table regions interpreted as code.

### Files/components affected
- Local only: `developing_and_test_recomp/work/ghidra_project/*`, `ghidra_export/*`, `ghidra_recomp_out/*`, logs

### Integrated into official repository?
No game-derived artifacts. Documentation updates only.

### Remaining tasks
- Exclude/skip data-as-code regions and rerun recompilation.
- Investigate remaining real unhandled instruction classes.

## 2026-12-18 - Filtered recompilation passes (data-as-code skips) + run3 zero-unhandled result (local)

### What was being developed
Follow-up recompilation passes to eliminate unhandled-instruction errors caused primarily by data regions being interpreted as code.

### What was changed/created
- Used the Ghidra-exported TOML as base and created filtered TOML variants locally (run1/run2b/run3) by adding `skip` entries for data-as-code/boundary-overrun regions.
- Ran filtered recompilation passes in background with timestamped TXT logs/status/summary files in the local dev workspace (`developing_and_test_recomp/work/results/`).
- Confirmed run1 (7 skips) completed: 1,738 unhandled instructions, 13,998 warnings, exit 0 (2026-12-18 06:42:54 -03:00).
- Confirmed run2b (104 skips, captured stdout) completed: 28 unhandled instructions, 13,804 warnings, exit 0 (2026-12-18 07:04:53 -03:00).
- Analyzed remaining 28 unhandleds (all in 4 functions) and classified them as data-as-code/boundary-overrun candidates (local analysis TXT).
- Confirmed run3 (108 skips) completed: **0 unhandled instructions**, 13,796 warnings, 0 decode failures, 58 stubs, 115,383 recompiled, 108 skipped, exit 0 (2026-12-18 07:35:50 -03:00).

### Why
The Ghidra-guided pass reduced unhandled instructions substantially, but top offenders were still mostly data/table/string regions. Filtering those regions allowed validation that the remaining unhandled count could be driven to zero before runtime integration work.

### Problems encountered
- One intermediate filtered run (run2) exited 0 but stdout was not captured by the wrapper, so its summary counts were not preserved; reran as run2b with full stdout capture.
- One watcher attempt (PowerShell script) did not produce output as expected; replaced with a Python watcher that writes a DONE marker and shows a Windows popup on completion.

### How resolved
- Standardized local run capture: timestamped run log + status + summary + DONE marker + watcher log in `work/results/`.
- Re-ran with full stdout capture (run2b) and continued with run3.

### Tests / verification performed
- Verified process completion and exit codes from local logs/status files.
- Verified final summaries:
  - Run1: 115,549 discovered/processed, 115,484 recompiled, 58 stubs, 7 skipped, 0 decode failures, 1,738 unhandled, 13,998 warnings.
  - Run2b: 115,549 discovered/processed, 115,387 recompiled, 58 stubs, 104 skipped, 0 decode failures, 28 unhandled, 13,804 warnings.
  - Run3: 115,549 discovered/processed, 115,383 recompiled, 58 stubs, 108 skipped, 0 decode failures, 0 unhandled, 13,796 warnings.
- Verified generated output folders exist locally for filtered runs (no game-derived content committed).

### Files/components affected
- Local only: `developing_and_test_recomp/work/ghidra_export/*filtered*.toml`, `developing_and_test_recomp/work/ghidra_recomp_out_filtered*/`, `developing_and_test_recomp/work/results/*`
- Repo docs (safe): `README.md`, `PS2_PROJECT_STATE.md`, `DEVELOPMENT_LOG.md`, `AI_HANDOFF.md`, `TECHNICAL_DECISIONS.md`

### Integrated into official repository?
Documentation/state updates only. No ISO/ELF/assets/generated C++/local logs committed.

### Remaining tasks
- Analyze remaining 13,796 control-flow warnings (`JR/JALR` unresolved/fallback promotion) and prioritize fixes/investigation.
- Start runtime integration/build path for generated output.
- Validate that skipped data-as-code regions do not hide required executable entrypoints during runtime bring-up.
