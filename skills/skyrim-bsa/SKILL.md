---
name: skyrim-bsa
description: >-
  Read, list or (with approval) extract BSA/BA2 archives. Use when checking
  whether a mesh or texture is in an archive or loose.
---
# BSA / BA2 archives

**Loose files always override BSAs.** Check for a loose file in the relevant folder before assuming the archive is what the game loads.

## Read-only first
Use a lister: `info`, `list`, `validate`, `diff` (compare two archives) and a tool-availability `status`, or the kit's optional `dream_archivetool` wrapper (`docs/OPTIONAL-CLIS.md`). **BSArch is list-only here: list an archive's contents with a lister and never unpack an archive just to see what is inside.** Extraction is for approved work, never a way to list.

Listers can default to a short page. AutoMod's `archive list` defaults to `--limit 100`: pass `--limit 0` for every file and compare `showing` with `totalInArchive` before concluding a file is absent. Prefer `--json` output when the CLI offers it.

## Writes need approval
Ask before extract, create, add-files, remove-files, update-file, replace-files, merge or optimize. Stage outputs outside the live game folder, SHA-256 them, and keep a backup of anything you replace. Never write into `Data/` directly. Only the Installer bot writes to the PC, after a backup and a re-hash. Never edit `modlist.txt`, `plugins.txt` or `loadorder.txt`.

## Tools
This kit does not bundle AutoMod or BSArch. BSArch ships inside xEdit; a standalone BSArch version is not tracked. AutoMod (SpookyPirate) is still at v1.11.2, so the listing-limit note above still applies.

Attribution: the listing-limit and loose-file reminders follow WingedGuardian Skyrim AI Assistant Toolkit BSA skill docs (MIT), checked against v4.4.4. The BSA skill is unchanged from 4.2.0 to 4.4.4.
