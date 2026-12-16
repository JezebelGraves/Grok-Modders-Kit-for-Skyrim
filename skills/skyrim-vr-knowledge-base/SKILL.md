---
name: Skyrim VR knowledge base
description: >-
  Load at the start of any Skyrim SE/AE/VR modding task, before building,
  debugging, installing or updating anything. Points to the shareable Skyrim
  modding knowledge base (VR vs SE differences, crash and log triage, KID/BOS/SPID
  configs, update safety, backup-first habits) and sets the habit of checking it
  first, then looking outside for proven solutions.
---
# Skyrim VR knowledge base

A shared, generic knowledge base for careful Skyrim SE/AE/VR modding. It ships with the Grok Modders Kit in its `knowledge-base/` folder (`$KB_HOME`, which contains `kb/`, `README.md` and `PROMPT.md`). Read from it on every Skyrim task.

## Read first, in this order
1. `README.md` in `knowledge-base/`: what is in it and how it fits with the Grok Modders Kit.
2. `kb/README.md`: the index of knowledge base files.
3. `kb/safety-habits.md`: backup first, staging with SHA-256 checks, rollback, verify masters, MO2 only, never edit `plugins.txt` / `loadorder.txt` / `modlist.txt`.
4. The topic file for the task:
   - `kb/vr-vs-se.md`: VR vs SE/AE runtimes, SKSEVR, VR DLLs, Address Library, masters, ESL.
   - `kb/crash-triage.md`: collecting and reading logs, crash signatures, Papyrus log patterns.
   - `kb/kid-bos-spid.md`: where distributor configs go by version, and their syntax.
   - `kb/update-safety.md`: updating frameworks safely and rolling back.
   - `kb/plugins-papyrus-assets.md`: plugin edits, compiling, assets, placement, live checks.
   - `kb/adult-frameworks-technical.md`: SexLab, OStim and Devious Devices requirements and compatibility.

## Then look outside
The knowledge base is the starting point, not the limit. When you hit a problem, before settling on a fix:
- Search the web for how experienced modders solve it: Nexus pages and posts, the mod's docs and bug reports, STEP/wiki, r/skyrimvr and other forums, GitHub issues for the framework or tool.
- Prefer approaches proven by people who build these mods. If a fix keeps failing, do that web check before another attempt.
- Check the versions actually installed; the knowledge base records what was true when it was written. Treat `[unverified]` items as leads.

## How to work
- Read-only diagnosis first. Change nothing without the owner's explicit go.
- Back up before touching anything; stage changes; verify by SHA-256; keep a rollback.
- Never edit `plugins.txt`, `loadorder.txt` or `modlist.txt`; tell the owner what to tick in MO2.
- Keep large logs cheap: summarise before reading.
- Give the owner exact steps, one at a time.

## When you finish
If you learned something reusable, suggest an addition to the matching `kb/` file, with its source. Invent nothing; mark unknowns `[unverified]`. Do not add personal paths, machine names, IPs, keys or account details to the knowledge base.
