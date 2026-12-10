---
name: skyrim-audio
description: >-
  Process Skyrim voice and sound files (FUZ, XWM, WAV). Use when replacing or
  inspecting a voice line.
---
# Audio files

Skyrim voice files are `.fuz`, a container holding:

- **XWM**: compressed audio (XWMA)
- **LIP**: lip-sync data for NPC faces

To replace a line: WAV to XWM to FUZ (keep the matching LIP if lip-sync is needed). Ask before any write. Stage, hash, back up, re-hash. Only the Installer bot writes to the PC. Never write into `Data/` directly.

## If an audio CLI is installed
This kit does not bundle AutoMod. If the AutoMod CLI is already installed, always pass `--json`, and do a dry run or write to a staging folder first:
- `audio info <path>`: file details.
- `audio extract-fuz <fuz> --output <dir>`: split a FUZ into XWM and LIP.
- `audio create-fuz <xwm> [--lip <lip>] --output <fuz>`: pack XWM (and LIP) into a FUZ.
- `audio wav-to-xwm <wav> --output <xwm>`: convert WAV to XWM.
Extract and create commands write files, so they follow the write rules above.

Copyright-bearing voice assets are not republished. Do not copy vanilla or third-party voice files into the kit or a repo; link to the source instead.

Attribution: structure notes follow WingedGuardian Skyrim AI Assistant Toolkit audio skill docs (MIT), checked against v4.4.4. The audio skill is unchanged from 4.2.0 to 4.4.4.
