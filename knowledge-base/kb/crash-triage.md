# Crash, hang and log triage

Read-only first. Pull logs, summarise them, and only then form a theory.

## 1. Collect (read-only)

- Papyrus: `Papyrus.0.log` plus `Papyrus.1.log` to `Papyrus.3.log` to compare sessions.
- SKSE: `sksevr.log` or `skse64.log`, and each plugin's own log (`po3_*.log`, `JContainersVR.log`, framework logs).
- Crash Logger: `crash-*.log` (older builds wrote `.txt`). BlackBox or hang dumps, if installed.
- Note timestamps and which session each file belongs to. Check for OneDrive redirection of Documents.
- Confirm Skyrim and MO2 state before reading MO2 profile files; an open MO2 can hold unsaved profile changes.

## 2. Read cheaply

1. Summarise before reading: if the kit's `logsum` is installed, run `$KIT_HOME/tools/bin/logsum P0.log` and read `P0.log.summary.txt` first.
2. Group Papyrus errors by script and line (`rg -n` counts, or a crash/Papyrus triage helper).
3. Open the raw log only at the lines you need.

## 3. Crash log walk-through

Read the top of the crash log:
- exception type (`EXCEPTION_ACCESS_VIOLATION`, `EXCEPTION_STACK_OVERFLOW`, ...)
- faulting address: `SkyrimVR.exe+OFFSET` or `SkyrimSE.exe+OFFSET`, the module it lands in, and any Address Library ID
- registers and the object named there (e.g. `RCX TESObjectREFR [01003057] SomePlugin.esp`)
- probable call stack: which DLLs appear, in what order
- stack scan objects and actors, cell, player position, uptime

Then:
1. **Compare with earlier crashes at the same address.** A repeated address plus a repeated object or cell is the strongest clue.
2. List **what changed recently** (new or updated mods, config moves, unticked mods).
3. Check whether your own plugins touch that cell, actor or record at all (rule out before blaming).
4. **Search the web for the signature** (module + offset, object type, plugin name): Nexus posts and bug tabs, r/skyrimvr, GitHub issues. Prefer fixes proven by experienced modders over guesses.
5. Write up findings: signature, objects, prior occurrences, mods ruled out, fix options, and what needs the owner's go.

## 4. Recipes for signatures seen in practice

| Signature / symptom | Likely cause | What helped or to try |
|---|---|---|
| Pathing CTD on a door; register holds a `TESObjectREFR` from an SE mod whose FormID is above the VR `Update.esm` range | SE-only or CC record injected into VR, null linked door | VR copy of the plugin with those records removed, in a new MO2 folder that wins |
| Crash on load, AV, register = `TESObjectCELL` | A CELL override written as a stub dropped cell fields (DATA, FULL, XCLL, XCCM, XCIM); interior loads as a broken exterior | Cell overrides must copy **all** fields of the base cell |
| `EXCEPTION_STACK_OVERFLOW` on a physics job thread, Havok character-controller foot-IK linear cast, same spot repeatedly, HIGGS hooks in the stack | Havok stack overflow near high-poly collision | Havok Solver Crash Fix (Nexus SE 194392; lists VR support) with its queue-loop and foot-IK protection options; keep NPCs away from the spot |
| CTD with an animation-alignment DLL as frame 1, `BSAnimationGraphManager` | A per-frame animation hook from a plugin whose page says it does not support VR | Disable that plugin and retest |
| Crash while **loading a save**; register holds a `BGSListForm` and a `TESAmmo`; same address on several loads | A form list with stale or null entries written by a mod at runtime | Try loading from the main menu instead of the journal; try an earlier save; run ReSaver on a **copy**; check the mod's upstream issues; test with the mod off only with the owner's go |
| Crash on game start, stack strings name one `.bsa` many times | Archive in the wrong format (e.g. an Oldrim v104 BSA among v105 archives) | Find the odd archive; replace with an SE-format version |
| Crash Logger's `msdia140.dll` listed as "not loaded" in the SKSE log | It is Crash Logger's helper, not an SKSE plugin | Ignore |
| Main-thread **hang** (BlackBox hang dump) with physics DLLs on the wait chain | Unreproduced contention | Watch for repeats; test with optional physics hooks off, one change at a time |
| AV in `SkyrimScript::HandlePolicy` / `SimpleAllocMemoryPagePolicy` | Papyrus VM page-policy fault, not RAM exhaustion | Do not shrink Papyrus page sizes on heavy lists; page size and pool size are coupled |
| Physics contact CTD when a creature touches geometry | Orphaned extended `skeleton.nif` left by a removed creature mod | Restore the vanilla creature skeleton |

## 5. Papyrus log patterns

| Log line | Meaning |
|---|---|
| `Cannot open store for class "X"` | Often orphan noise from removed or lobotomised mods; harmless by itself. Also appears when a required plugin (e.g. JContainers) failed to load, so check the SKSE log too. |
| `Cannot access an element of a None array` | Array used before it was allocated |
| `Unable to bind script X to Y because their base types do not match` | Script attached to the wrong object type, e.g. an alias script whose VMAD alias index is -1 (`00 00 FF FF`) |
| `Unbound native function "X"` | Native missing on this runtime or plugin version (SE-only native, old DLL) |
| `Static function X not found on object Y` | Called function missing: optional dependency absent, or a native the VR plugin does not export |
| `Mismatched types assigning to variable named "::NoneVar"` | Script compiled against a stub whose signature differs from the real one (e.g. stub `Function SetIntValue(...)` vs real `int function SetIntValue(...)`) |
| `Cannot cast from None to Actor[]` | A native returned None and the result was cast; guard it |
| `<plugin> not loaded` | Unguarded optional-plugin lookup; guard with `Game.GetModByName` |
| `cannot be moved/rotated` | `SetPosition` on an unloaded or persistent ref |
| `slow stage ... took N s` / slow ticks | Polling loop doing too much work per tick; reduce scope or frequency, avoid polling where an event exists |
| Thousands of repeats of one error | A polling script; fix the source rather than the log |

`GetTargetActor() == None` is not a valid guard for an unbound ActiveMagicEffect `Self`: a native call on an unbound self logs an error but does not return None.

## 6. Whole-build health check (read-only)

1. Count active plugins (full / light); list missing or late masters.
2. Check ESL FormIDs are in range.
3. From the SKSE log: plugins loaded vs not loaded, and which copy wins each contested DLL.
4. Check master/config file placement for distributor frameworks (see `kid-bos-spid.md`).
5. Group Papyrus errors by script and line; list crash signatures from recent sessions.
6. Compare installed framework versions against upstream releases (see `update-safety.md`).
7. Output: top issues by severity, each with evidence, and nothing changed.
