---
name: skyrim-save
description: >-
  Read and investigate Skyrim save files (.ess / .skse). Use for orphaned
  scripts, mod footprint, bloat, or before any save change. This kit does not
  include a save vault.
---
# Save files

Read first. Never delete, move, overwrite or "clean" a save without the owner's explicit go, and never while the game is running.

## Reading
The kit does not bundle a save parser. Use ReSaver (Nexus mod 5031, Apache-2.0) or the box `resaver` CLI if it is already installed. Note player name, level, location, plugin count, and any script or FormID hits you were asked to find.

**Check the box CLI first:** run `command -v resaver`, and confirm it works (for example a `resaver verify`-style check) before relying on it. If it is missing or the check fails, say so and ask for the ReSaver install or the owner's own ReSaver GUI. Do not download or install ReSaver on your own, and do not try to work around a failed check.

**Alternative: ReSaver++ (ResaverPP).** `github.com/Tonycubed2/ResaverPP` is a C++ port of ReSaver (Apache-2.0). It had no published releases when this skill was refreshed (Dec 2026; active commits), so treat it as opt-in, built by the owner from source on Windows, and never as something to install automatically. Building it needs Visual Studio 2022 Build Tools, which is system software: give the owner the steps, do not install it. Its JSON output is close to but not identical to the Java ReSaver's, so never diff the two outputs and call the difference a save change. Never run a ReSaver++ executable with write or batch flags (`-o`, `--batch`, `--apply`) yourself; use only its read-only report modes.

SSE/VR saves use LZ4. A raw byte hit is a lead, not proof of an orphaned script or an active effect. Structured ReSaver output is the next step.

## Common read-only uses
- **Orphaned scripts:** a script-name hit is a lead; use structured ReSaver instance and reference data to decide whether instances are orphaned.
- **Effect accumulation:** raw FormID byte counts do not establish active effects or stacking; check the structured records and runtime state.
- **Mod footprint:** search a mod's prefix to find candidate bytes; these are not semantic reference counts.
- **Save bloat:** compare decompressed size across saves over time.

## Changing a save
This kit does **not** include the toolkit's save vault, and you must not add it. If a change is approved:

1. Copy the `.ess` and matching `.skse` to a backup the owner can see, and SHA-256 both. A save is a `.ess` plus its `.skse` co-save: they are ONE save, so back up and restore both.
2. Preview any ReSaver write (no `--apply` / no overwrite of the live pair). ReSaver CLI write operations (`set-global`, `set-var`, `clean`, `reset-havok`, `cleanse-formlists`, `remove-created`) are dry runs unless `--apply`, and should always write a NEW file.
3. Write a new pair, never over the original, unless the owner asked to replace and the backup is confirmed.
4. Re-hash and report the new hashes. Ask the owner to load the new save in game as the final check.

Do not run ReSaver GUI or CLI write flags in a way that skips a preview. Do not work around a locked save.

Attribution: context from WingedGuardian Skyrim AI Assistant Toolkit save skill docs (MIT), checked against v4.4.4 (the save skill is unchanged from 4.2.0 to 4.4.4, and the toolkit's ReSaver Plus notes inform the alternative above). This kit keeps none of the toolkit's vault or hook machinery.
