# Skyrim VR vs Skyrim SE/AE: what changes for modding

General, reusable notes. Versions are what was observed in late 2026; always check the version actually installed.

## Runtimes at a glance

| Runtime | Game version | Script extender | Address Library | DevBench default port |
|---|---|---|---|---|
| Skyrim SE/AE (current Steam) | 1.6.1170 or 1.7.104 | SKSE64 (e.g. 2.2.8 for 1.6.1170) | AE Address Library (`versionlib-1-6-1170-0.bin` style) for that exact version | 8920 |
| Skyrim VR | 1.4.15 | SKSEVR 2.0.12 | VR Address Library for SKSEVR (CSV database) | 8921 |

- Skyrim VR is built on the SSE engine but is a **separate executable** (`SkyrimVR.exe`). SE/AE binaries, offsets and address libraries do not carry over.
- In xEdit / xelib, VR uses the SSE game mode (`gmSSE = 4`); there is no separate VR mode. For ESL support, xEdit 4.1.5c and later enable ESL in TES5VR mode when SkyrimVRESL is detected.
- SKSEVR is a separate build from SKSE64. **The most common cause of a mod failing in VR is an SKSE64 DLL with no SKSEVR build.** A Nexus file labelled "VR" can still contain the SE DLL; the proof is `sksevr.log`.

## SKSE DLLs and the Address Library

- An SKSE plugin is compiled against a specific runtime's addresses. SE addresses do not map to VR.
- VR plugins resolve addresses through the **VR Address Library** (CSV format). Plugins built with CommonLibSSE-NG / CommonLibVR can ship one DLL for SE, AE and VR; others ship a separate VR DLL.
- Many SE plugins have community VR ports (often on the same Nexus page, in the Files tab, with "VR" in the file name). Check the VR file, not the main file.
- **Check what actually loaded:** `sksevr.log` (VR) or `skse64.log` (SE) in `Documents\My Games\<game>\SKSE\`. Look for `loaded correctly`, `disabled, incompatible with current version`, `does not appear to be an SKSE plugin`, and `Replacing native function` lines.
- The DLL on disk is the source of truth for the installed version, not the mod manager's metadata. Read the DLL's File/Product version resource.
- Watch for **shadowed or leftover sibling DLLs**. Examples seen:
  - JContainers: an SE/NG build placed where the VR build should be logs `JContainersVR.dll does not appear to be an SKSE plugin`, and Papyrus then reports `Cannot open store` for `jmap`/`jarray`/... and `setStr not found on object jmap`. Fix: enable the VR build, disable the non-VR one, relaunch, confirm the log.
  - The old 2019 `po3_papyrusextender_vr.dll` must not sit next to the modern Papyrus Extender VR DLL.
  - The VR build of po3 Papyrus Extender exports a **subset** of the SE build (about two dozen functions missing, e.g. `Apply3DHavokImpulse`, `GetAllActiveEffectsOnActor`, `InstantKill`). Mods calling a missing function fail with `Function X could not be found` / `Static function ... not found`.
  - PapyrusTweaks NG 4.1.1 was reported to break NPC dialogue menus in VR (NPC greets, but the choice menu never opens). Prefer the older stable VR-compatible build.
  - SE/AE-only natives: a script that calls a native the VR runtime or VR plugin does not provide logs `Unbound native function "X"` on every call and gets a default return value. Check VR support before calling newer natives.

## Masters and records

- VR `Update.esm` (1.4.15) ends at FormID `01002ECE`. An SE mod that overrides newer `Update.esm` records, or Creation Club records that VR does not have, can inject references with no valid base. A known symptom is a door with a null linked door and a **pathing CTD**.
- Check: parse the plugin and list every override of a FormID above the VR master's range (compare against the VR and SE `Update.esm`). Fix: a VR copy of the plugin with those records removed, shipped in a **new MO2 mod folder** that wins the conflict, or supply the missing records.
- Tools that assume SE can misreport VR: one data-layer tool was seen treating VR as AE 1.6.1170 and hard-coding SE implicit masters, which produced false "missing master" warnings. Verify masters independently (xEdit, or a load-order check that lists missing and late masters).

## ESL / light plugins

- VR needs **SkyrimVRESL** for ESL (light plugin) support.
- New records in an ESL must stay in `xx000800` to `xx000FFF` (2,048 IDs). Out-of-range IDs crash or corrupt data.
- Do not compact FormIDs that an existing save already references.
- Observed on one VR build: ESL plugins lost `GetFormFromFile` results after an in-session reload. Where scripts look a plugin up by filename, keeping that plugin a full ESP avoided the problem. **[unverified as a general VR behaviour; test reloads on your build]**
- Full plugin slots: 254 (ESM + ESP). Light plugins share the `FE` slot.

## Papyrus and scripts in VR

| Behaviour | VR note |
|---|---|
| Player movement | The VR thumbstick ignores `DisablePlayerControls` and `SpeedMult`. To stop the player moving, add `Actor.SetDontMove(true)` (keeps aggro). `SetRestrained` alone was not reliable. |
| Console `tfc` | Crashes SkyrimVR. Do not call free-camera toggles that rely on it. |
| `ForceThirdPerson` / `ForceFirstPerson` / `SetAngle` | Do not control the headset view. `SetVehicle` and player `MoveTo` can desync or spin the HMD camera. VR camera locks use VRFreeCam-style VRIK position locks instead. |
| Player teleport | `SetPosition` / `MoveTo` on the player triggers a cell reload (loading screen) in VR. |
| `Weapon.SetEquippedModel` | Makes the weapon vanish in VR. |
| `PlaceAtMe` then physics | VR can CTD if you change motion type or push before `Is3DLoaded()`. Spawn disabled (`PlaceAtMe(form, 1, false, true)`), move, then `EnableNoWait()`. |
| Controller buttons | SKSE input APIs do not see VR controller buttons the same way; VRIK exposes `VrikIsTriggerPressed` and similar. |
| VRIK settings | Do not edit VRIK settings files or call `VrikSaveSettings`. Runtime `VrikSetSetting` changes are fine. Note `VrikRestoreSettings()` restores settings written to disk, which can undo another mod's runtime lock. |
| Vanilla `Faction` | Could not enumerate actors on VR in one tool setup; PO3 `GetAllActorsInFaction` worked instead. **[build-specific observation]** |
| New `.pex` | Loads only at **game start**. A save made after the script first ran can restore the old instance; test with a save from before. |

## Animation, skeleton and behaviour

- VR uses the same Havok behaviour graph as SSE; `.hkx` files and Nemesis/Pandora patches work.
- VR is strict about the player skeleton: extra `PreWEAPON` / `PreSHIELD` nodes have caused CTDs. VRIK drives the visible body.
- OAR has VR support; DAR has a VR build with a known `IsInCombat` offset bug (DAR VR Fix, or move to OAR).
- **After adding animations or FNIS lists, re-run the behaviour engine (Pandora or Nemesis) through MO2**, or the new animations T-pose.
- Havok runs at 60 Hz by default; VR setups raise it toward the headset refresh rate with an INI tweak.

## Combat, UI and display

- Player collision differs: VR collides the player capsule with the enemy **ragdoll**, and the capsule is narrower.
- Precision (accurate melee collisions) is SE-only; VR uses PLANCK for melee hit detection.
- NPC blocks in VR are state-based (block state plus facing), not shield-mesh collisions. PLANCK does not change that.
- Player weapon block is a pose check controlled by `[VR]` keys in the MO2 profile `SkyrimVR.ini`: `fVRWeaponBlockEnterAngle`, `fVRWeaponBlockExitAngle`, `fVRWeaponBlockHeightThreshold`, `fVRWeaponVerticalNonBlockAngle` (defaults about 20 / 30 / 23 / 55 per the Skyrim VR INI dump). Community-recommended easier values: 30 / 45 / 20, leave the vertical angle at 55. Back up the INI first.
- SkyUI needs the SkyUI VR fork.
- Some `[Display]` INI keys are not read from `Skyrim.ini` on VR. Write them to `SkyrimVR.ini` / `SkyrimVRPrefs.ini` as appropriate and confirm with `getini`.
- ImageSpace post-processing trades off against VR UI rendering; Community Shaders has had UI issues in VR.

## Logs and folders

| What | VR | SE/AE |
|---|---|---|
| Papyrus log | `Documents\My Games\Skyrim VR\Logs\Script\Papyrus.0.log` | `Documents\My Games\Skyrim Special Edition\Logs\Script\Papyrus.0.log` |
| SKSE log | `...\Skyrim VR\SKSE\sksevr.log` | `...\Skyrim Special Edition\SKSE\skse64.log` |
| Crash logs | `...\Skyrim VR\SKSE\crash-*.log` | `...\Skyrim Special Edition\SKSE\crash-*.log` |

Documents may be redirected to OneDrive (`<USERPROFILE>\OneDrive\Documents\...`). Check before deciding a log is missing. Tools configured with SE log paths will read the wrong folder on a VR install.

## Porting checklist (SE mod to VR)

1. Records: any override above the VR `Update.esm` range or into CC content?
2. DLL: is there an SKSEVR / CommonLibVR build? Confirm in `sksevr.log`.
3. Address Library: VR CSV library installed?
4. Scripts: VR-unsafe calls (see table above), missing PO3 VR natives, SE-only natives.
5. ESL: SkyrimVRESL present; IDs in range.
6. Optional masters: guard lookups with `Game.GetModByName(x) != 255`.
7. Animations: behaviour engine re-run; skeleton nodes.
