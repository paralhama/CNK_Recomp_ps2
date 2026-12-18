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
