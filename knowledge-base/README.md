# Grok Modding Knowledge Base for Skyrim (SE / AE / VR)

A shareable knowledge base for careful Skyrim modding with an AI assistant. It collects general, reusable modding knowledge: how Skyrim VR differs from SE/AE, how to triage crashes and logs, where KID, BOS and SPID configs go, how to update frameworks safely, and the backup-first, verify-and-rollback habits that keep a build recoverable.

It is a companion to the **Grok Modders Kit for Skyrim**. The kit provides the tools, installer, templates and workflow; this folder provides the reference knowledge an assistant reads before it works.

> **No game mods are included.** This folder is documentation only. It ships no plugins, scripts, meshes, textures, archives or third-party binaries. Get mods and tools from their official pages (for mods, the Nexus Mods page of each mod) and respect each author's permissions.

## Contents

| Path | What it is |
|---|---|
| [`PROMPT.md`](PROMPT.md) | A prompt to paste into any assistant to load this knowledge base |
| [`../skills/skyrim-vr-knowledge-base/SKILL.md`](../skills/skyrim-vr-knowledge-base/SKILL.md) | The same guidance as an assistant skill (frontmatter `name` and `description`) |
| [`kb/`](kb/README.md) | The knowledge base, one topic per file |
| [`../LICENSE-NOTES.md`](../LICENSE-NOTES.md) | License notes for the whole kit, including this knowledge base |
| [`SCRUB-REPORT.md`](SCRUB-REPORT.md) | What was removed or generalized from the source notes, by category |
| [`../SHA256SUMS`](../SHA256SUMS) | Per-file checksums for the whole kit |

## Use it with the Grok Modders Kit

1. Install the kit as its [`INSTALL.md`](../INSTALL.md) describes, and verify it with `sha256sum -c SHA256SUMS`. This folder comes with the kit from v1.3 on.
2. Give your assistant the knowledge base in one of these ways:
   - paste [`PROMPT.md`](PROMPT.md) at the start of a session, with the `kb/` files attached or available; or
   - install the kit's skills with `bash tools/install.sh --skills-dir <YOUR_SKILLS_FOLDER>`, which also copies [`skyrim-vr-knowledge-base`](../skills/skyrim-vr-knowledge-base/SKILL.md). If your assistant loads skills from a fixed folder, use that folder.
3. Fill in your own paths where the notes use placeholders (`<MO2_DIR>`, `<SKYRIM_VR_DIR>`, `<STAGING_DIR>`, `<BACKUP_DIR>`, `<PROFILE>`). Keep real paths, machine names and credentials in your own private notes, not in this knowledge base.

The kit's workflow and this knowledge base agree on the core rules: read-only diagnosis first, backup before any change, staged and hash-verified installs, a rollback for every change, masters verified, and no edits to `plugins.txt`, `loadorder.txt` or `modlist.txt`.

## Accuracy

The notes describe what was observed on working builds in late 2026. Mod versions change; check the versions actually installed and the current upstream pages. Anything not re-checked is marked `[unverified]`.
