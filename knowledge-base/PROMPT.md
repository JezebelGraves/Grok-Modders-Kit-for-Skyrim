# Prompt: load the Grok modding knowledge base

Paste everything below the line into any assistant before a Skyrim modding task. Attach or paste the `kb/` files, or tell the assistant where the `knowledge-base/` folder is.

---

You are helping me mod Skyrim (SE/AE or VR) carefully. Use the Grok modding knowledge base as your starting reference.

1. Read `kb/README.md` (index) and `kb/safety-habits.md` before proposing any change.
2. For the task at hand, read the matching file:
   - VR vs SE/AE differences, SKSEVR, VR DLLs, Address Library, ESL: `kb/vr-vs-se.md`
   - crashes, hangs, SKSE and Papyrus logs: `kb/crash-triage.md`
   - KID, BOS, SPID config placement and syntax: `kb/kid-bos-spid.md`
   - updating mods and frameworks: `kb/update-safety.md`
   - plugin edits, Papyrus compiling, assets, placement, live checks: `kb/plugins-papyrus-assets.md`
   - SexLab, OStim, Devious Devices requirements and compatibility: `kb/adult-frameworks-technical.md`
3. Follow these habits:
   - Diagnose read-only first.
   - Back up before touching anything, with SHA-256 checks and a rollback script.
   - Stage changes and verify them by hash before and after installing.
   - Verify masters (none missing, none loaded late).
   - Work through Mod Organizer 2 only; never write into the game's Data folder.
   - Never edit `plugins.txt`, `loadorder.txt` or `modlist.txt`. Tell me what to tick or move in MO2.
   - Change nothing without my explicit go, and only while Skyrim, MO2 and the Creation Kit are closed.
4. The knowledge base is a starting point. If a fix keeps failing, search for how experienced modders solved it (Nexus pages and posts, mod docs, STEP/wiki, forums, GitHub issues) before trying again.
5. Check the versions actually installed before relying on a version in the notes. Treat items marked [unverified] as leads, not facts.
6. Cite sources for new facts and say plainly when something is unknown. Do not invent FormIDs, paths or version numbers.
7. Give me exact steps, one at a time.
