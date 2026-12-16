# Plugins, Papyrus, assets and placement

Reusable working notes for building and fixing mods. None of this replaces the owner's approval step in `safety-habits.md`.

## Reading plugins

- Read first; reading is always safe. Look at which plugins touch a record (the conflict tree) before changing it.
- FormIDs: logs and the console show runtime IDs such as `0x0C065580`; writes and configs use the **defining** master, e.g. `065580:SomeMod.esm` or `0x65580~SomeMod.esm`. Light plugin refs appear as `FE xxx yyy`.
- Text diff: serialise copies to YAML with Spriggit (`--GameRelease SkyrimVR` for VR) and diff the YAML, not the bytes. Spriggit's `--version` can exit 1, it drops unknown YAML fields silently, and `deserialize` overwrites its output folder. Keep copies.

## Editing plugins safely

- Prefer a **new patch plugin** in a new MO2 mod folder that wins the conflict.
- **Cell overrides must copy all fields of the base cell** (DATA flags, FULL, XCLL, XCCM, XCIM and the rest). A stub CELL override crashed the game on load.
- To hide a placed reference, remove its enable parent if needed and set **Initially Disabled**, rather than deleting the record.
- VMAD alias index: a quest alias script stored with alias -1 (`00 00 FF FF`) never binds (`Unable to bind script ... base types do not match`). Setting the alias index to the right alias fixes it.
- Build plugins from data (YAML plus a build script) rather than hand-typed record bodies, and add build-time assertions for rules like the cell one.
- New ESL records stay in `xx000800`-`xx000FFF`. Do not compact IDs an existing save references.
- Scripts that look plugins up by **filename + FormID** (`GetFormFromFile(0x8xx, "file.esp")`) break on any rename or merge; rename before a long playthrough, or recompile and update configs.
- Do not drop a scripted plugin from a live save; see `safety-habits.md`.

## Compiling Papyrus

- Compile against the **live** sources of the mod you are changing, and keep a `.orig` plus a diff.
- Caprica (under Wine on Linux, or natively) needs the game flag file (`-f TESV_Papyrus_Flags.flg`) and import paths (`-i`) for every script the source references.
- **Import order matters:** your compile folder, then stubs or sources of frameworks you call, then PapyrusUtil / SKSE sources, then the base game sources. **Never ship stubs** or third-party sources.
- Compile against the **real** framework sources where possible. A stub with the wrong signature compiles fine but fails at runtime (`Mismatched types assigning to variable named "::NoneVar"`).
- Caprica accepts some syntax the Creation Kit compiler does not (`For`, `Switch`, `+=` on array elements). Avoid it if the script may be rebuilt by the CK compiler.
- Success is exit code 0 and no new errors; unknown-event and unused-variable notices are normal.
- Ship only the changed `.pex`, with sources in the layout the live mod uses (`Scripts\Source\` and/or `Source\Scripts\`).
- Stamp a unique log line per build, and put tunables in GlobalVariables or a storage library so iteration does not need a recompile.
- Lint with a Papyrus linter where available.
- Champollion can fail or crash on complex scripts and may delete a same-named `.psc` when it fails; decompile copies only. Decompiled output can contain variable shadowing that Papyrus (case-insensitive) rejects.
- Recompiled `.pex` files are not byte-identical across compiles (header timestamp), so compare string tables or decompiled text rather than hashes when checking equivalence.

## Assets: meshes, archives, textures, animations

- Is a file loose or in an archive? List the archive read-only (`bsa` listing tools) instead of unpacking it to look.
- Inspect NIFs on a **copy**. Check texture paths, shader flags and skeleton nodes. Orphaned extended-skeleton nodes have caused Havok contact-solver CTDs.
- Textures: convert with `texconv` (e.g. `-f BC7_UNORM -ft DDS`).
- FaceGen files live under the **defining** plugin's folder (`meshes\actors\character\facegendata\facegeom\<defining plugin>\`). FaceGen written under an overriding plugin's folder is not found, and the NPC can look wrong.
- A missing armor mesh for a worn slot can hide the body while the head still shows.
- New animations or FNIS lists need the behaviour engine (Pandora or Nemesis) re-run through MO2.
- Do not copy paid or restricted assets into anything published; name and link them instead.

## Placing NPCs, furniture and markers

1. Find the spot offline where possible: check navmesh coverage and clearance along the approach.
2. Rotation: Skyrim angle Z is degrees clockwise from north (+Y). `SetAngle` takes degrees, but some inspection tools report radians.
3. Live test (this save only): read the player position and heading, `PlaceAtMe` the base form **disabled**, move it, then `EnableNoWait()`. Read back position, angle and enabled state. Undo with `prid <ref>`, `disable`, `markfordelete`.
4. Make it permanent with an override-only patch plugin, installed through the normal flow.
5. NPC sandbox packages only reach as far as their radius; an NPC whose idle spot is outside the package radius will not go there.
6. A high-priority package or scene lock keeps a follower or sandbox AI from pulling an NPC away mid-scene; remove it when the scene ends.

## Live in-game checks (DevBench)

- DevBench is an in-game REST/MCP test host. Read the bound port from its `runtime.json`; the defaults are 8920 (SE/AE) and 8921 (VR). Scripts that hard-code one port need checking for the other game.
- Probe health first, then read state (including whether the session is VR) and the mod list.
- **Read before you change, read back after.** Runtime changes live in the save only; permanent changes go in a patch.
- Avoid in a live session: the camera tool, simulated input while the player wears the headset, `coc` into the current cell (crashed), `smp reset`. `game save` has been seen to deadlock. Heavy console commands can time out; re-read state before retrying.
- `Debug.Notification` shows one message at a time with a delay; use `Debug.Trace` with a `[TAG]` prefix for reliable logging.

## Debugging habits

- If a fix keeps failing, search how experienced modders solved it (Nexus pages and posts, the mod's docs and bug reports, STEP/wiki, Reddit, GitHub issues) before building another attempt.
- Cite where each fact came from, and mark anything not re-checked as `[unverified]`.
