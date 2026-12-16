# Changelog

## v1.3 — 2026-12-16

Adds a modding knowledge base. No tools, scripts or third-party files changed.

- **`knowledge-base/`** (new): general, reusable Skyrim SE/AE/VR modding knowledge, cleaned of personal details.
  - `kb/safety-habits.md`: backup first, staged and SHA-256-verified installs, rollback, verify masters, MO2 only, never edit `plugins.txt` / `loadorder.txt` / `modlist.txt`.
  - `kb/vr-vs-se.md`: VR vs SE/AE runtimes, SKSEVR, VR DLLs, VR Address Library, masters, ESL, and an SE-to-VR port checklist.
  - `kb/crash-triage.md`: collecting and reading logs, crash and hang signatures, Papyrus log patterns, a read-only health check.
  - `kb/kid-bos-spid.md`: where KID, BOS and SPID configs are read from by version, and their line syntax.
  - `kb/update-safety.md`: updating frameworks safely and rolling back one mod at a time.
  - `kb/plugins-papyrus-assets.md`: plugin edits, compiling Papyrus, assets, placement, live checks.
  - `kb/adult-frameworks-technical.md`: SexLab, OStim and Devious Devices requirements and compatibility, as neutral technical notes.
  - `PROMPT.md`: a prompt to paste into any assistant to load the knowledge base. `SCRUB-REPORT.md`: what was removed or generalized, by category.
- **`skills/skyrim-vr-knowledge-base/`** (new): points an assistant at `knowledge-base/` at the start of a Skyrim task.
- `LICENSE-NOTES.md` lists `knowledge-base/**` under the docs license (CC BY 4.0). README mentions the new folder. `SHA256SUMS` regenerated.

## v1.2 — 2026-12-10

Refreshed the ten skills that had drafts, compared against WingedGuardian Skyrim AI Assistant Toolkit v4.4.4 and houseCARL 2.2.x. No tools, scripts or third-party files changed.

- **remote-skyrim-modding-session:** added a runtime table (SE/AE 1.7.104 + SKSE64 2.3.1; VR 1.4.15 + SKSEVR 2.0.12), the DevBench launch-approval rule, a menus-open note, toolkit v4.4.4 as current upstream, a short box-side Papyrus tools note (Champollion, Caprica) and "never edit modlist/plugins.txt/loadorder".
- **housecarl-data-layer-modding:** retargeted to houseCARL 2.2.x docs (latest reviewed v2.2.3), with a version table and a "what changed in 2.2.x" list (tool and parameter renames, removed compact/merge, new texture-reference skill).
- **skyrim-nif:** added BodySlide / Outfit Studio write guards (always `--targetdir` a scratch folder; never Data or mod-manager folders) and the validation gate order.
- **skyrim-bsa:** made the BSArch rule explicit: list only, never unpack an archive just to list it.
- **skyrim-save:** added a check-first note for the box `resaver` CLI, ReSaver++ as an opt-in alternative the owner builds, and ".ess + .skse are one save".
- **skyrim-audio:** added the AutoMod `audio` commands as an if-installed section.
- **triage-and-conflicts:** added accounting tips (exit codes, log naming, multi-install picker).
- **box-token-saving-tools:** added backup-only fallbacks and a "When a tool is broken" note. Paths keep the kit's `$KIT_HOME`.
- **skyrim-whats-here:** kept the v1.1 box-side `whats-here` / `devbench` text and docs links; added the launch-approval and menus-open notes.
- **getting-started-skyrim-modding:** added the current-runtime line and dropped a personal sign-off attribution. Examples stay neutral.
- `skills/devbench-gfx-menu-testing` is unchanged.

## v1.1 — 2026-11-23

- **What's here** (`whats-here`): read-only `look`, `near`, `ref`, `effects` and `watch` through DevBench, for use from the bot's box (`DEVBENCH_URL`, optional `DEVBENCH_SOCKS`). Attributed MIT copy of WingedGuardian toolkit v4.2.0, with a transport adaptation for remote DevBench. Skill: `skills/skyrim-whats-here`. Guide: `docs/whats-here.md`.
- **skyrim-winner 4.2.0 bugfix:** a plugin plus a short record ID no longer traces the wrong record when that plugin also overrides a master with the same low bytes. Wrapper: `tools/bin/skyrim-winner`.
- Short skill docs for triage and conflicts, saves, NIFs, audio and BSA archives, written for this kit's rules (Installer-only writes, backup then re-hash, never edit load-order files, ask before each plugin edit). Useful facts taken from toolkit 4.2.0 skill text; no skyguard, save vault, vr-headless, setup.sh, or houseCARL gateway.
- **ToolkitProbe** documented only (`docs/TOOLKIT-PROBE.md`). The DLL is not bundled. The owner installs it through their mod manager; it needs DevBench 1.35+.
- DevBench API notes updated for newer tools (`forms`, window focus / alwaysActive) and for What's here.
- `THIRD-PARTY-NOTICES.md` records the copied toolkit files, copyright and MIT license.

## v1.0 — 2026-11-23

- First public release: SE/AE and VR installer (`install.bat`), box tools, five skills, templates and docs.
