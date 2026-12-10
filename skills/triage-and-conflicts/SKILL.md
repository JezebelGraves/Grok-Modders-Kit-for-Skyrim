---
name: triage-and-conflicts
description: >-
  Figure out which plugin wins a record, and triage Papyrus or crash logs,
  without touching load order. Use for override/conflict questions and log
  analysis.
---
# Triage and conflicts

Start read-only. One ranked list of findings, then wait for the owner's go before any write.

## Who wins a record
`skyrim-winner` (from WingedGuardian toolkit, MIT, checked against v4.4.4) answers "which plugin actually wins this record?" against a full load order via xEdit, on the Windows install. A plugin plus a short record ID used to be able to trace the wrong record (a master override with the same low bytes); the copy in this kit includes that fix.

```bash
skyrim-winner chain <formid> [plugin]
skyrim-winner winner <formid> [plugin]
```

Needs Node and xEdit's library on the PC. If you cannot run it, say so and use houseCARL or xEdit by hand instead of guessing. Do not answer from a hand-picked subset of plugins: a plugin outside your list can win, and a short list can silently load nothing and still resolve. Judge success by the wrapper's exit code (0 ok, 2 error, 3 did not finish), not node's: the underlying node script can exit 127 on complete success.

## Logs
Always shrink Papyrus / SKSE / crash logs with `logsum` before reading (`box-token-saving-tools`). Report errors and warnings, then the likely cause, then a ranked fix list. If the toolkit's `papyrus-triage`, `crash-triage` or `skse-load-status` helpers are present, they add accounting that a hand-rolled `grep | sort | uniq -c` does not:
- Papyrus entries span several lines, so count entries, not lines. Severity is spelled both `warning:` and `WARNING:`.
- CrashLogger dumps are `crash-*.log` or older `crash-*.txt`; check both extensions or you get a confident partial count.
- `skse-load-status` reads `sksevr.log` (VR) or `skse64.log` (SE/AE) and says which file and how old. That log describes the last launch, not the DLLs on disk now.
- When more than one Skyrim install exists (SE, VR, GOG, Epic), check which folder the helper picked; a report about the wrong install reads perfectly. Overrides: `$PAPYRUS_LOG_DIR`, `$SKSE_CRASH_DIR`, `$SKSE_LOG_DIR`.

## Hard rules
- Never edit `modlist.txt`, `plugins.txt` or `loadorder.txt`. Load order advice is advice only; the owner's mod manager owns the order.
- Ask the owner before each plugin edit.
- Only the Installer bot writes to the PC. Back up first, SHA-256 every file, re-hash after, and leave a rollback script.
- Do not install or copy files into `Data/`. Mods and SKSE plugins go through the owner's mod manager (MO2).
- No LOOT auto-sort, houseCARL gateway, or "install this archive" tools.

Useful facts from the WingedGuardian toolkit docs (v4.4.4; triage skill unchanged from 4.2.0): a read-only LOOT advisor must never write the load-order files; a missing-texture check that cannot finish the archive list must not report "none missing"; snapshot ESP references before a bulk plugin edit and verify them after.
