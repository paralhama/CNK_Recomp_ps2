# Development Log — CNK_Recomp_ps2

Chronological record of meaningful milestones. Focus on what helps another developer/AI continue the work.

## 2026-12-18 — Project bootstrap (workspace, repo, tooling, initial identification)

### What was being developed
Initial project setup: workspace separation, GitHub repository, baseline documentation, and first local game identification.

### What was changed/created
- Confirmed workspace layout under `D:\CNK_Recomp_ps2` (`repository/` + `developing_and_test_recomp/`).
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
