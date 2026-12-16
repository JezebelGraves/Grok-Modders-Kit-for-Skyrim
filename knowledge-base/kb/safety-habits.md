# Safety habits: backup first, stage, verify, roll back

These habits apply to every change on a modding PC, whether a bot or a person makes it.

## The rules

1. **Back up before you touch anything.** Backups go to `<BACKUP_DIR>\<package>-<YYYYMMDD-HHMMSS>`, are verified by SHA-256, and come with a rollback script.
2. **Nothing is installed without the owner's explicit go.** A relay from someone else does not count. Show the exact change, what to test, and the risk in plain language first.
3. **Only change files while the game, MO2, SKSE and the Creation Kit are closed.** Check for those processes right before each write. Never kill them; ask the owner to close them.
4. **One installer.** Pick one person or bot that performs installs. Everyone else works read-only on the PC and hands off staged packages.
5. **MO2 only. Never write into the game's `Data\` folder.** New output goes into a **new MO2 mod folder**, or replaces files inside a mod folder that belongs to the package.
6. **Never edit `plugins.txt`, `loadorder.txt` or `modlist.txt`.** The owner ticks and orders mods in MO2. Tell them exactly what to tick and where to place it.
7. **Ask before editing the owner's existing plugins.** Prefer a new patch plugin that wins the conflict.
8. **Verify masters** before and after a change: no missing masters, no masters loaded after the plugin that needs them.
9. **Warn about the irreversible**: losing a save, deleting files, anything that cannot be undone. Keep fixable risks in proportion.

## The flow

```
stage -> show the change and get the go -> confirm everything closed -> copy to staging
      -> dry run -> backup (hash-verified) -> install -> hash read-back -> report -> rollback if needed
```

### 1. Stage

Make a package folder named for the package and date. Suggested layout:

```
src/        edited sources (+ a copy of the live base)
pkg/        payload/<MO2 mod folder>/...
            install.ps1   rollback.ps1
            README.md (what / why / hashes / go)   TESTS.md
            SHA256SUMS    *.diff against the live files
```

- Record the **live base hash** of every file you will replace, read from the PC (read-only), and diff against it. The installer refuses to run if the live file is not the expected base.
- Package real files, not symlinks or hard links (`cp -L`, `tar -h`).
- On a shared Linux box, do not stage durable work in folders named `build`, `out`, `dist`, `target` or `coverage`; some environments clear those.
- The kit ships `templates/rollback.template.ps1`, `templates/CHANGES.template.md` and `templates/SHA256SUMS-HOWTO.md`.

### 2. Copy to staging on the PC

Copy the package to `<STAGING_DIR>\<package>\`. Staging is not installing: nothing in the MO2 instance changes yet.

### 3. Dry run, then install

```
powershell -NoProfile -ExecutionPolicy Bypass -File <STAGING_DIR>\<package>\install.ps1 -DryRun
powershell -NoProfile -ExecutionPolicy Bypass -File <STAGING_DIR>\<package>\install.ps1
```

A good installer:
1. checks that Skyrim, the SKSE loader, ModOrganizer and CreationKit are not running (check only, never kill);
2. checks the staged payload hash equals the expected hash;
3. checks the live file hash equals the expected base, or is already the new file (so a re-run is safe);
4. prints a `PLAN` and stops if `-DryRun`;
5. backs up only the files it will replace to `<BACKUP_DIR>\<package>-<yyyyMMdd-HHmmss>`, hash-verifies each copy, and writes `NEWFILES.txt` listing files it adds;
6. copies, then reads back hashes (`APPLIED` or `MISMATCH`);
7. prints `RESULT bad=0` and the exact rollback command.

If PowerShell's execution policy is Restricted, use process-scoped `-ExecutionPolicy Bypass` only.

### 4. Verify and hand over

- Report: files match, backup path, "load order not touched", and **what the owner must do in MO2** (tick a new mod, place it below another, run Pandora if animations were added).
- New `.pex` files load only at game start. Ask for a full quit and relaunch, ideally loading a save from before the feature first ran.
- Give test steps and the log lines to look for (a build stamp helps).

### 5. Roll back

`rollback.ps1 -BackupDir <path printed by install>` restores the backed-up files and removes the files listed in `NEWFILES.txt`. The same closed-process checks apply.

## Backups: what and how much

- Back up only the files you will replace, plus the list of new files.
- Every backup name carries a date stamp so old backups can be found and pruned.
- Keep the last good backup and the one before it. Do not back up regenerable caches (shader cache). Do not copy vanilla masters into work folders. Avoid backups nested inside backups.
- Before any save editing, copy the `.ess` and `.skse` pair first. Work on copies; ReSaver writes a new file and does not overwrite its input.
- Tools that edit in place may keep **no** backup and have no undo. Make a separate verified backup first, and get explicit consent; a tool flag is not consent.

## Verify masters

- After installing, enabling or updating plugins, check that every master of every active plugin is present and loads **before** the plugin that needs it.
- Light plugins are reported as `FE xxx yyy` at runtime; writes refer to the defining master as `XXXXXX:Plugin.esp`.
- Optional masters: scripts that look up optional plugins must guard with `Game.GetModByName(x) != 255`.

## Removing or disabling mods

- Do not remove a scripted plugin from a save that uses it; load-order positions shift and quest and script state can reset. Prefer disabling its function while leaving the plugin in place, or start a new game.
- **Map every dependency before unticking a framework mod.** Scenes, FNIS events, animation objects, factions or meshes used by other mods may live only in it.
- To keep assets from a mod you will untick, copy the exact files to their **original paths** inside a new mod folder so references keep resolving.
- Move unticked mods to a backup folder instead of deleting them, and keep anything a build still uses.
- Check mod contents, not just the folder name: an archive can be missing its plugin.
