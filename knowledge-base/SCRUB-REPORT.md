# Scrub report

What was removed or generalized while turning the private Skyrim VR knowledge base and its skill into this pack. Removed values are not quoted here.

## Sources used
- The private shared Skyrim VR knowledge base (index, rules, setup, tools, known issues, recipes, project notes).
- The private `skyrim-vr-knowledge-base` skill.
- For general VR engine facts: an older, general Skyrim modding knowledge base on the same machine that the private KB cites, which had no personal strings.
- For adult-framework APIs: older general framework notes on the same machine, reduced to neutral technical facts.
- For KID/BOS/SPID placement: the upstream GitHub source of each framework, checked on 2026-12-16.

## Removed entirely
| Category | What was dropped |
|---|---|
| People's names | The owner's name and handles, and publication sign-offs. The kit's license copyright line was not copied; the license notes name the license only. |
| PCs and machine IDs | PC names, hardware details, and machine identifiers. |
| Remote access | VPN mesh networking details, proxy settings, remote-shell aliases, key names, ports, remote-access helper scripts, and any address. |
| Personal paths | Paths under the owner's user profile, the owner's MO2 instance and game folders, and box folders. Replaced by placeholders (`<MO2_DIR>`, `<SKYRIM_VR_DIR>`, `<STAGING_DIR>`, `<BACKUP_DIR>`, `<PROFILE>`, `$KIT_HOME`, `$KB_HOME`) or dropped. |
| Owner's own mods, characters and scenes | All project notes about the owner's own mods, characters, manor and scene systems, companions, buffs, camera-patch mods and hardware bridges. Their recipes were mined only for general lessons (for example, stub compile signatures, dependency mapping, FaceGen folder rules). |
| Team and bot references | Bot names, roles, who installs what, agent IDs, and relay or approval wording tied to specific bots. Replaced by generic "the owner" and "one installer". |
| Private status history | Dated install logs, backup names, hashes of the owner's files, save names, staged-package status. |
| Secrets | None were present in the files read for this pack. Secret values in the environment were not read. |
| Third-party mod files | None included. Mods are linked to their Nexus pages. |
| Hardware-bridge and device notes | Dropped as specific to the owner's setup. |

## Generalized
- "Ask the owner before editing their existing plugins" replaces a dated personal rule.
- Backup, staging and rollback steps describe the pattern, with placeholders instead of the owner's folders.
- Known issues became generic crash signatures and log patterns, with the owner's characters, mods and locations removed.
- The skill no longer names any PC, bot or person, and no longer points at a private folder; it uses `$KB_HOME`.
- Adult-framework notes keep only APIs, requirements and compatibility. No scene or character content.

## Kept but uncertain
- ESL plugins losing `GetFormFromFile` results after an in-session reload: one build's observation, marked `[unverified]`.
- Vanilla `Faction` actor enumeration failing on VR: build-specific, marked.
- PapyrusTweaks NG 4.1.1 breaking VR dialogue: reported, not re-tested.
- BOS property/transform grammar details: left to the BOS page, marked.
- Version numbers (SKSE, DevBench ports, framework versions) reflect late 2026 and will age.
