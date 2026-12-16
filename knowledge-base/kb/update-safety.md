# Update safety

Updating mods, frameworks or the game is the most common way a working build breaks. Treat every update as a change that needs a backup, a check and a way back.

## Before updating anything

1. **Back up** the mod folders you will replace and the MO2 profile files (`modlist.txt`, `plugins.txt`, `loadorder.txt`, profile INIs) to `<BACKUP_DIR>\<package>-<YYYYMMDD-HHMMSS>`. Verify the backup copies by SHA-256. Keep copies of the profile files even though you will not edit them: they record the working state.
2. Note the **installed** version of each mod from the DLL version resource or `meta.ini`, and the downloaded archive name (it carries the file version).
3. Read the new version's changelog and posts for VR notes, requirement changes and config-location changes.
4. Get the owner's go. Nothing is updated without it.

## Deciding whether an update is safe for VR

- **VR file, not the main file.** Use the VR-tagged download. After installing, confirm in `sksevr.log` that the plugin `loaded correctly`.
- **Runtime match.** SE/AE DLL updates are built for specific game versions (1.5.97, 1.6.1170, 1.7.104). A DLL for the wrong runtime does not load.
- **Requirements.** An update can add or change requirements (Address Library, SKSE Menu Framework, a behaviour engine). Check them.
- **Config locations.** Some frameworks move where they read configs between major versions. KID 5.0+ reads `Data\KeywordItemDistributor\` and BOS 4.0+ reads `Data\BaseObjectSwapper\`; older versions read the Data root. After such an update, move configs (with a backup) and confirm in the framework log. See `kid-bos-spid.md`.
- **Overrides of framework scripts.** If your build has a loose script that overrides a framework script (for example a patched `zadLibs.pex` or `zbfSlot.pex`), an update to that framework can be shadowed by, or break, the override. Re-diff the override against the new original on every update.
- **Script/DLL pairs.** Scripts and the DLL of the same mod must match. Downgrading a DLL may require that version's scripts.
- **Hold list.** Beta, preview and "not supported in VR" releases wait until they are proven. Plugins whose pages say they do not support VR stay off.
- **Mods the owner asked to leave alone** (for example a VR body mod with hand-tuned settings) stay as they are unless the owner asks.

## Checking versions in bulk

- Nexus has a GraphQL API. Its `legacyMods(ids: [...])` query returns only 20 results by default; pass `count: 100`, or mods look "missing" and get skipped.
- `modFiles(modId, gameId)` lists a mod's Files tab, including VR-specific files. Compare against the installed archive name.
- Cache results and do not hammer the API; stop after a few failures.

## After updating

1. Launch once through SKSE from MO2.
2. Check the SKSE log for plugins that failed to load, and each updated framework's own log.
3. Load a save, including a save-load test, and check the Papyrus log for new errors.
4. If something broke, **roll back one mod at a time** from the backup, hash-verify the restored files, and retest. Rolling back several at once hides which one caused it.

## Rollback after a bad update round

- Restore from the timestamped backup, verify hashes, and put moved configs back where the restored version reads them.
- Leave the load order as the owner set it; report what the owner needs to re-tick or re-order in MO2 instead of editing profile files.

## Downgrades

- A downgrade can reintroduce a bug that a later version fixed, and can change config paths back. Check both.
- Keep the newer files in the backup rather than deleting them, so the update can be redone.
