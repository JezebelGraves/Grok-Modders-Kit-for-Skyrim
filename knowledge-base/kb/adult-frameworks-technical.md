# Adult frameworks: technical notes (SexLab, OStim, Devious Devices, ZaZ)

Plain technical notes for modders who script against these frameworks. They describe APIs, requirements and compatibility only. Get each framework from its official page and follow its requirements; nothing here redistributes mod files.

## Requirements and VR support

- **SexLab** needs a VR patch build to run on Skyrim VR. Version strings reported by the scripts can disagree with the archive name (one VR patch reported a 1.62.8 base while shipping over 1.63 files), so **do not gate code on the version functions**; check which API functions the live sources actually declare. Some 1.63 API calls are missing from older VR patch sources and fail at runtime.
- **OStim Standalone** has a separate VR DLL. The VR mod may ship no scripts, so the SE scripts are paired with the VR DLL; check that the natives the scripts declare exist in the VR DLL.
- **Devious Devices NG** has a DLL that is aware of VR (`IsVR`) and uses the VR Address Library. Older DD DLLs with the same file name can be shadowed by the NG one; check which copy wins in MO2. "Devious Devices SE patch.esp" being unticked is normal when DD NG is used.
- **ZaZ Animation Pack** and DD/DM3 furniture frameworks use furniture scripts that can conflict with VR camera behaviour; VR camera lock patches exist for some of them.
- Framework add-ons can be SE-only. For example, OStim Anchor Align's page has stated it is not supported in VR; it was seen in a VR crash stack (see `crash-triage.md`).
- Registry limits: SexLab keeps a registry of animations with a configurable cap. If registration reports no free slot, raise the cap in its settings rather than dropping animations blindly.

## SexLab API (scripting)

- Start: `SexLabFramework.NewThread()`, `StartSex(Actor[] Positions, sslBaseAnimation[] Anims, ...)`, `QuickStart(...)`, or the thread builder (`AddActor`, `StartThread`, `SetAnimations`, `DisableBedUse`, `SetHook`, `DisableRagdollEnd`, ...).
- Validate actors first: `ValidateActor` / `IsValidActor` return negative codes for "already animating", "not loaded", "dead", "disabled", "mounted" and similar. **It does not check whether the actor is in OStim or a DD/ZaZ animation.**
- Hooks: SexLab sends mod events named `"Hook" + name`, carrying `(int tid, bool HasPlayer)`, both globally and per hook as `"Hook" + name + "_" + hook`. Names include `AnimationStart`, `StageStart`, `OrgasmStart`, `AnimationEnd`, `AnimationChange`.
- `AnimationEnd` fires before the thread is fully released; the thread stays frozen for a while before returning to the pool. Wait until `IsActorActive(actor)` is false before reusing the actors.
- VR: SexLab locks the player through VRIK settings (`lockPosition`, `lockRotationAngle`). On unlock it calls `SetVehicle(none)` for every actor, and `VrikRestoreSettings()`, which restores VRIK settings written to disk. **Any other mod's runtime VRIK pin can be cleared when a SexLab scene ends.** If ragdoll-at-end is on, the player can be pushed at the end; `DisableRagdollEnd()` avoids that.
- Free-camera toggles in SexLab's VR settings rely on console `tfc`, which crashes SkyrimVR. Do not call them.

## OStim API (scripting)

- Start: `OThread.QuickStart(Actor[] Actors, string StartingAnimation = "", ObjectReference FurnitureRef = None)` returns -1 on failure; or `OThreadBuilder.Create(Actor[])` with options (`SetFurniture`, `SetDuration`, `SetStartingAnimation`, `NoAutoMode`, `NoUndressing`, `NoFurniture`, ...) and `Start`.
- **Start is asynchronous.** `Start` returns an id at once, but `OThread.IsRunning(tid)` stays false for 1-2 seconds while the thread builds. Wait for `IsRunning`, validate the scene, then continue. The player thread is always id 0.
- Stop: `OThread.Stop(tid)`, then confirm `IsRunning` is false and `OActor.IsInOStim(actor)` is false before another framework touches the actors.
- Events (mod events): `ostim_prestart`, `ostim_start`, `ostim_thread_start`, `ostim_thread_scenechanged`, `ostim_thread_end`, `ostim_end`, `ostim_actor_orgasm`, and others.
- VR: the OStim VR DLL pins the body through the VRIK interface and can disable HIGGS gravity gloves during scenes (INI options in `OStimVR.ini`). It writes the same VRIK `lockPosition` that VRFreeCam-style locks use, so release other camera locks before an OStim start and reapply them after.

## Running SexLab and OStim together

- Neither framework checks whether the other is animating an actor. Keeping them apart is the calling mod's job.
- Do not run both on the same actors at the same time. Before starting one, check the other's active state (`IsActorActive`, `IsInOStim`), and wait for full release afterwards.
- Use only animations that are registered in the framework's registry, and check that a suitable animation exists for the actor combination before starting.

## Devious Devices interaction

- DD NG hooks every SexLab scene start (`zadBQ00`). With DD's animation filter **off**, it only hides blocking gear during the scene and restores it at the end. With the filter **on** (DD default), it can replace the chosen animation, reorder actors, or end the scene when no matching animation exists.
- At the end of a SexLab scene where the player wears a DD blindfold, DD calls `ForceFirstPerson()` then `ForceThirdPerson()`, which is outside the calling mod's control.
- DD can cap movement speed while the player is bound.
- DD ships OStim compatibility scripts; optional compatibility mods change how worn gear affects OStim scene selection.

## Dependencies

- Map dependencies before disabling an adult framework: animations, FNIS/Pandora events, animation objects, factions and meshes used by other mods may live only in it.
- Overrides: a loose script that overrides a framework script (e.g. `zadLibs.pex`, `zbfSlot.pex`) must be re-diffed after every framework update.
