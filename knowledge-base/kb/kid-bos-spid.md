# KID, BOS and SPID: config placement and syntax

All three are powerofthree SKSE frameworks that change records **at runtime** from plain-text INI files. They write nothing to plugins or saves, so adding or removing a config is reversible. Each has a VR build on Nexus that needs the VR Address Library.

## Where the files go (version matters)

Checked against the upstream GitHub source and release logs on 2026-12-16.

| Framework | Config file name | Versions that read the Data root | Versions that read a subfolder |
|---|---|---|---|
| Keyword Item Distributor (KID) | `*_KID.ini` | up to 4.1.0 | **5.0.0 and later: `Data\KeywordItemDistributor\`** |
| Base Object Swapper (BOS) | `*_SWAP.ini` | up to 3.5.0 (VR build 3.4.1 also) | **4.0.0 and later: `Data\BaseObjectSwapper\`** |
| Spell Perk Item Distributor (SPID) | `*_DISTR.ini` | 7.3.x reads the Data root | no subfolder move found as of 7.3.3 |

What happens on a mismatch (seen in real logs):
- KID 5.0.1 with configs still in the Data root logs `N _KID INI(s) in Data not loaded. Move them to Data\KeywordItemDistributor` and `Distribution will be skipped`.
- BOS 4.0.0 logs the same kind of message for `_SWAP` files left in the Data root.
- The author publishes a **Config Updater** (MO2 plugin or Vortex extension) that moves old configs automatically.

Rules of thumb:
1. **Match the installed framework version before moving or writing anything.** Check the DLL's version resource, not only the MO2 folder name (folder names have been seen disagreeing with the DLL inside).
2. Do not move configs for a framework that is still on the older version; the older version would stop reading them.
3. A config for a framework that is **not installed** is inert. `*_KID.ini` files do nothing without KID.
4. In MO2 the Data root is the virtual one: the config can live in any enabled mod folder or in Overwrite. Put a moved config in a mod folder you control, and keep the file name.
5. Back up the configs and the profile files before moving anything, then launch once and read the framework's log to confirm every config loaded.
6. After a framework **downgrade**, move configs back to where that version reads them.

Links: [KID on Nexus](https://www.nexusmods.com/skyrimspecialedition/mods/55728), [BOS on Nexus](https://www.nexusmods.com/skyrimspecialedition/mods/62934), [SPID on Nexus (SE/AE)](https://www.nexusmods.com/skyrimspecialedition/mods/36869) and [SPID VR](https://www.nexusmods.com/skyrimspecialedition/mods/59121), source at [powerof3 on GitHub](https://github.com/powerof3).

## Form references

- By EditorID: `WeapMaterialDwarven`.
- By FormID: `0x12345~Plugin.esp` (tilde, leading zeros optional). Do not paste the `12345:Plugin.esp` colon form used by other tools; it can be misread.
- Comments start with `;`.

## KID (`_KID.ini`): keywords onto items

Adds keywords to item records (weapons, armor, ammo, magic effects, potions, books, and more) at startup.

```ini
Keyword = <Keyword>|Type|StringFilters and/or FormFilters|Traits|Chance
```

- Sections are positional; count the pipes. Leave unused middle sections empty or `NONE`.
- `Type` must be the exact type name (`Magic Effect`, `Soul Gem`).
- Filters: `+` requires, `-` excludes, `*` wildcard substring (strings only); bare means match any.
- A keyword EditorID that does not exist is **created at runtime** by KID.
- `Chance` is 0 to 100, default 100.
- `ExclusiveGroup = Name|kwd1,kwd2` defines mutually exclusive keywords (from the source).
- No `[Section]` headers; KID reads the unnamed root section.
- Do not put KID files under `Data\SKSE\Plugins\` (that is SkyPatcher's area).

## SPID (`_DISTR.ini`): spells, perks, items, keywords, factions onto NPCs

```ini
FormType = FormOrEditorID|StringFilters|FormFilters|LevelFilters|TraitFilters|CountOrPackageIndex|Chance
```

- `FormType` is e.g. `Spell`, `Perk`, `Item`, `Keyword`, `Faction`, `Outfit`, `Package`, `Shout`, `LevSpell`.
- Seven sections, six pipes. A chance written one pipe early lands in the wrong section and is silently misread.
- String filters match EditorIDs or names; form filters match factions, races, keywords and so on. `-` excludes.
- Trait filters use letters such as `F`/`M` (female/male), `-U` (not unique), and others; see the SPID page.
- `Chance` 0 to 100; append `!` to make the roll deterministic per NPC.
- The `_DISTR` suffix is mandatory. SPID skips unparseable lines and unknown filter terms, so read the SPID log.
- A parsed file is not proof an NPC received anything; check in game or with a record/layer tool.

## BOS (`_SWAP.ini`): swap placed objects and change reference properties

Sections (confirmed in the BOS 4.0.0 source):

| Section | Purpose |
|---|---|
| `[Forms]` | Swap every reference of a base form |
| `[References]` | Swap specific placed references |
| `[Transforms]` / `[Properties]` | Change position, rotation, scale or other properties of references without swapping |
| `[Forms\|Condition,...]` | Conditional swaps that apply only where the condition (e.g. a location or keyword) matches |

Line shape:

```ini
[Forms]
<base form>|<swap form>|<properties>|<chance>

[Transforms]
<ref or base form>|<transform>|<traits>
```

- Forms are written as EditorID or `0xID~Plugin.esp`.
- Multiple swap targets can be listed for a random pick.
- Property and transform syntax has many options (position, rotation, scale, flags, chance). **Check the BOS Nexus description for the exact property grammar for your version** before writing lines. [grammar details not re-verified here]

## Checking results

- Read the framework log in `Documents\My Games\<game>\SKSE\` after one launch: files found, entries parsed, errors.
- Lint configs if you have a linter. A data-layer tool that can list distributor layers helps measure which records a config reaches.
- SkyPatcher is a separate framework with its own folders under `Data\SKSE\Plugins\SkyPatcher\`; do not mix its paths with these.
