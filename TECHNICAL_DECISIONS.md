# Technical Decisions — CNK_Recomp_ps2

Record important technical/architectural decisions so future work does not repeat investigations or reverse choices blindly.

## 2026-12-18 — Separate development workspace from public repository

- **Problem/requirement:** PS2 recompilation produces/extracts proprietary game data (ISO, ELF, assets, generated C++). The public repo must remain clean and legal.
- **Options considered:**
  1. Single folder for everything.
  2. Two folders: one for dev artifacts, one for publishable repo (selected).
- **Decision:** Use `developing_and_test_recomp/` for local dev/testing and `repository/` for the Git repo.
- **Why:** Prevents accidental leaks, keeps Git history clean, makes collaboration safer.
- **Tradeoffs:** Requires discipline to copy only validated project-owned code into the repo.
- **Consequences:** Scripts/tools must support configurable paths (no hardcoded personal paths).

## 2026-12-18 — Local ISO discovery via config + standard folder

- **Problem/requirement:** Developer has a local ISO path; other users will have their own.
- **Options considered:**
  1. Hardcode dev path (rejected).
  2. Only fixed folder (limited).
  3. Config + standard `PUT_YOUR_ISO_HERE/` fallback (selected).
- **Decision:** Use `config/local.example.toml` (copied to ignored `config/local.toml`) and keep `PUT_YOUR_ISO_HERE/` as default user location.
- **Why:** Works for both dev and future cloners without leaking private paths.
- **Tradeoffs:** Needs small config-loading logic later.
- **Consequences:** All scripts should read config first.

## 2026-12-18 — Keep dependencies local (not vendored into Git)

- **Problem/requirement:** PS2Recomp and the agent skill are needed, but embedding them can bloat/confuse licensing/history.
- **Options considered:**
  1. Git submodules.
  2. Vendor copies committed.
  3. Local clones ignored by Git with documented commands (selected for now).
- **Decision:** Clone into `external/` locally and ignore `external/` in Git.
- **Why:** Fast bootstrap, avoids accidental upstream history mixing; user can clone exact deps.
- **Tradeoffs:** Less reproducible than pinned submodules.
- **Consequences:** May switch to pinned submodules/commit hashes later for reproducibility.

## 2026-12-18 — English-only GitHub repository content

- **Problem/requirement:** User requested the GitHub repo (including README) be entirely in English.
- **Decision:** All committed repo documentation is written in English.
- **Why:** Matches request and makes the public repo consistent.
- **Tradeoffs:** Local chat/reporting can still be in Portuguese per workspace instruction, but repo files remain English.
- **Consequences:** Future doc updates must stay English.
## 2026-12-18 — Local build of PS2Recomp tools (analyzer/recompiler)

- **Problem/requirement:** Need `ps2_analyzer` and `ps2_recomp` to generate TOML and recompile the game ELF.
- **Options considered:**
  1. Use prebuilt binaries (not available/verified).
  2. Build locally from cloned PS2Recomp source (selected).
- **Decision:** Build PS2Recomp tools locally in `developing_and_test_recomp/build/ps2recomp` using CMake+Ninja+MSVC.
- **Why:** Reproducible in the dev environment and uses the pinned cloned source.
- **Tradeoffs:** First configure/build takes time due to dependency fetch/compile.
- **Consequences:** Build outputs stay local; only project-owned docs/config may be committed.


## 2026-12-18 - Filter data-as-code regions via TOML skip list (iterative, local)

- **Problem/requirement:** Ghidra-guided recompilation still produced many unhandled instructions, mostly from data/table/string regions mislabeled as executable code.
- **Options considered:**
  1. Manually patch generated C++ (rejected; generated/game-derived and non-repeatable).
  2. Improve boundaries by hand-editing exported function ranges one-by-one (slow for first pass).
  3. Iteratively add TOML `skip` entries for confirmed data-as-code/boundary-overrun regions and rerun recompilation (selected for this phase).
- **Decision:** Use filtered TOML variants (`filtered`, `filtered2`, `filtered3`) with explicit skip entries for suspected/confirmed non-code regions; keep local timestamped TXT logs and analysis artifacts for each run.
- **Why:** Fastest safe way to separate data-as-code noise from real decoder/runtime issues and reach a clean recompilation pass (0 unhandled instructions in run3).
- **Tradeoffs:** Skipping can hide real code if misclassified; skip lists are game-specific local artifacts and must not be committed as proprietary mappings without review.
- **Consequences:** Next work must review control-flow warnings and validate skipped regions during runtime bring-up. Any permanent fix should move toward better boundary detection/config generation, not manual generated-code edits.
