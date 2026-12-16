# Knowledge base index

| File | Contents |
|---|---|
| [safety-habits.md](safety-habits.md) | Backup first, staging with SHA-256 checks, dry run, install, verify, rollback; one installer; MO2 only; never edit plugins.txt / loadorder.txt / modlist.txt; verify masters; removing mods safely |
| [vr-vs-se.md](vr-vs-se.md) | VR vs SE/AE runtimes, SKSEVR vs SKSE64, VR DLLs and shadowing, VR Address Library, VR Update.esm range, SkyrimVRESL and ESL ID range, VR Papyrus and camera pitfalls, skeleton and animation notes, log folders, SE-to-VR port checklist |
| [crash-triage.md](crash-triage.md) | Collecting logs, reading them cheaply, crash log walk-through, recipes for crash and hang signatures, Papyrus log patterns, read-only whole-build health check |
| [kid-bos-spid.md](kid-bos-spid.md) | Where KID, BOS and SPID configs are read from, by version; what the logs say on a mismatch; line syntax; checking results |
| [update-safety.md](update-safety.md) | Before, during and after framework updates; VR file choice; config-location changes; override re-diffs; bulk version checks; one-at-a-time rollback |
| [plugins-papyrus-assets.md](plugins-papyrus-assets.md) | Reading and editing plugins, safe edit patterns, compiling Papyrus, assets and FaceGen, placement, live checks with DevBench, debugging habits |
| [adult-frameworks-technical.md](adult-frameworks-technical.md) | SexLab, OStim and Devious Devices: VR requirements, scripting APIs and events, VR camera/VRIK interactions, running SexLab and OStim apart, dependencies |

Placeholders used across the knowledge base: `$KB_HOME` (the kit's `knowledge-base/` folder), `$KIT_HOME` (the Grok Modders Kit folder), `<MO2_DIR>` (your MO2 instance), `<SKYRIM_VR_DIR>` (your Skyrim VR game folder), `<STAGING_DIR>`, `<BACKUP_DIR>`, `<PROFILE>` (your MO2 profile).
