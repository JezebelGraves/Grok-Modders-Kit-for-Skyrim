# Beginner's guide to the Grok Modders Kit for Skyrim

Welcome. This page is for someone who has never modded Skyrim, and who may not yet know words like **Mod Organizer 2**, **SKSE**, **load order**, or **plugin**.

The **Grok Modders Kit for Skyrim** is a starter kit. It helps a **Grok Bot** (an AI assistant with its own Linux computer) work as a careful helper on **your** Windows PC, where Skyrim Special Edition (SE), Anniversary Edition (AE), or Skyrim VR is installed. The kit ships instructions, skills, small helper scripts, and a knowledge base. It ships **no game mods**. You still download mods and tools from their official pages.

If you already know the jargon and just want the short install path, use [INSTALL.md](../INSTALL.md), [QUICKSTART.md](../QUICKSTART.md), or [SETUP.md](../SETUP.md). Come back here when a word or a first crash is confusing.

This kit's docs use the name **Grok Modding Kit** in a few places. It is the same project.

---

## What you will have at the end

After first-time setup:

1. Your Windows PC can be reached by your bot over a private network called **Tailscale**, using a login method called **SSH**.
2. The bot's Linux computer has the kit's helper tools and skills installed.
3. You can say **"Run the getting-started Skyrim modding skill."** The bot looks around **without changing anything**, then gives you one ranked list of problems and suggested fixes.
4. Nothing is written to your game until **you** say go, in your own words.

The kit never edits your mod list files, never drops files straight into the game's `Data` folder, and never asks for a password or a private key.

---

## Words you will see on this page

Read this short list once. The [glossary](#glossary) at the bottom has more.

| Word | Plain meaning |
| --- | --- |
| **Skyrim SE / AE** | The "flat screen" PC versions. SE is Special Edition. AE is Anniversary Edition, which is SE plus extra official content. |
| **Skyrim VR** | The headset version. It is a separate game program (`SkyrimVR.exe`) with its own rules. |
| **Mod** | Extra files that change or add to the game: new places, fixes, textures, and so on. |
| **Plugin** | A data file a mod often includes, usually ending in `.esp`, `.esm`, or `.esl`. It tells the game which records (people, items, places) to use. |
| **Load order** | The order those plugins load. Later plugins can override earlier ones. The game also needs every plugin a file depends on (called a **master**) to be present and to load **before** it. |
| **Mod Organizer 2 (MO2)** | A program that keeps mods in separate folders and builds a virtual game folder when you launch. The kit's docs assume MO2. Vortex also works, but the steps here follow MO2. |
| **SKSE** | Skyrim Script Extender. Many mods need it. You launch the game through SKSE's loader from the mod manager. SE/AE uses **SKSE64**. VR uses **SKSEVR**. |
| **Address Library** | A helper file many SKSE mods need so they can find the right spots inside your exact game version. SE/AE and VR use **different** Address Libraries. |
| **Grok Bot** | The assistant. It works on its own Linux computer (the **bot's box**) and reaches your Windows PC only after you set that up. |
| **Read-only** | Looking, listing, and reading logs. No files on the PC change. |
| **Your "go"** | You telling the bot, in your own words, that a specific change may happen. |

---

## Before you start

You need:

- A Windows 10 or 11 PC with an administrator account you can approve.
- Skyrim SE/AE (Steam or GOG) or Skyrim VR (Steam), **started at least once** so Windows creates its settings folders.
- A mod manager. **Mod Organizer 2 is recommended.**
- The matching script extender, installed **through the mod manager**:
  - SE/AE: **SKSE64** for your game version, from [https://skse.silverlock.org/](https://skse.silverlock.org/), plus **Address Library for SKSE Plugins** from [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/32444).
  - VR: **SKSEVR** from [https://skse.silverlock.org/](https://skse.silverlock.org/), plus **VR Address Library for SKSEVR** when a mod lists it, from [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/58101).
- A Grok Bot with its own Linux computer and Python 3.11 or newer.
- A free Tailscale account, used on **both** the PC and the bot's box.
- The kit itself: the latest release zip, or Code > Download ZIP, from [the GitHub repository](https://github.com/JezebelGraves/Grok-Modders-Kit-for-Skyrim).

Optional later: DevBench (live in-game looking and testing), houseCARL (plugin record work), and the extra command-line tools in [OPTIONAL-CLIS.md](OPTIONAL-CLIS.md). You can skip all of those on day one.

**Safety, in one breath:** never paste a password, a private key, an API key, or a token into chat or into a kit file. The bot only ever needs your **public** SSH key. Keep real computer names, addresses, Windows user names, and folder paths in the bot's private memory.

---

## First-time setup, step by step

The kit has two halves:

- **Your Windows PC**, where Skyrim runs. `install.bat` prepares it so the bot can reach it.
- **The bot's box**, where the bot works. `tools/install.sh` installs tools and skills there.

Nothing the kit installs goes into your game or mod folders.

A practical order for a first day:

1. Put the kit on the bot's box and install its tools (so the bot can make a key).
2. Ask the bot for its **public** SSH key.
3. Run the Windows installer on the PC and paste that public key when asked.
4. Finish Tailscale sign-in on both machines.
5. Tell the bot the facts it needs, then start the getting-started skill.

The full write-ups are [INSTALL.md](../INSTALL.md) (both games, plus uninstall) and [SETUP.md](../SETUP.md) (every box and PC detail). The steps below follow those pages and what `install.bat` actually does.

### Step 1. Put the kit on the bot's box

On the bot's Linux computer:

```bash
unzip Grok-Modders-Kit-for-Skyrim.zip -d Grok-Modders-Kit-for-Skyrim
cd Grok-Modders-Kit-for-Skyrim
sha256sum -c SHA256SUMS
bash tools/install.sh --skills-dir <YOUR_SKILLS_FOLDER>
source tools/env.sh
```

What this does, in plain words:

- `sha256sum -c SHA256SUMS` checks that the files match the kit's fingerprint list. If a line fails, stop and download the kit again.
- `tools/install.sh` creates a private Python environment **inside the kit folder**, installs the pinned helper packages, puts the kit tools on the PATH, copies the skills into the folder you chose, and runs a short smoke test.
- It never edits the tracked kit files, so the fingerprint check still passes afterward.

`<YOUR_SKILLS_FOLDER>` is the folder your Grok Bot reads skills from. If you leave `--skills-dir` off, the installer asks, or skips when nobody is there to answer. `GROK_SKILLS_DIR` also works.

**Optional, for log summaries:** `logsum` needs a separate program called **rtk oss 1.2.0** (Apache-2.0). Download the Linux x64 release from that project's official releases page. Then run:

```bash
RTK_SRC=/path/to/rtk bash tools/install.sh --skills-dir <YOUR_SKILLS_FOLDER>
```

You can also put `rtk` on PATH, or set `RTK=/path/to/rtk`. Use the oss build. The kit docs say not to install `rtk-proxy`.

After install, [SETUP.md](../SETUP.md) Part A also covers:

- Running Tailscale in **userspace mode** on the box (most bot computers cannot create a full network device). You complete the Tailscale sign-in yourself.
- Creating an SSH key on the box if the bot does not already have one, then adding a short SSH config so the bot can reach the PC through Tailscale.
- Testing with `ssh <PC_ALIAS> ver`, which should print the Windows version.

The bot, or whoever maintains the box, usually does this Linux half. You do not need to become a Linux expert. You **do** need the bot to show you the **public** key line (it starts with `ssh-ed25519`, `ssh-rsa`, or `ecdsa-`).

### Step 2. Put the kit on the Windows PC

1. Download the same kit zip and unzip the **whole** folder anywhere. `install.bat` needs the `pc-setup` folder next to it. A fine example is your Downloads folder. If Windows marks the zip as downloaded from the internet, right-click the zip, open Properties, and choose Unblock **before** unzipping.
2. Optional preview: open a Command Prompt in that folder and run `install.bat -DryRun`. It walks through every question and changes nothing.
3. Double-click **`install.bat`**.

`install.bat` then:

1. Checks that this is Windows, that PowerShell exists, and that the kit files are present. It notes if `winget` (the Windows package helper) is missing. It warns if Skyrim or MO2 is running. Closing them first is safest. The installer still does not touch game or mod files.
2. Asks which game: type `1` for Skyrim SE/AE or `2` for Skyrim VR. You can also start it as `install.bat SE` or `install.bat VR`.
3. Starts the guided setup, which asks Windows for administrator permission.

### Step 3. Answer the setup questions

Every change is asked first. **Pressing Enter means No.** Re-running later is safe: finished steps are detected and skipped.

The setup window walks through:

1. **Python 3, Git, and Tailscale.** If they are missing, it offers to install them with winget. Without winget, it prints the official download pages.
2. **OpenSSH Server.** This is the Windows feature that lets the bot log in over SSH. Setup can install the feature, start the `sshd` service, add a firewall rule for that service, and optionally limit that rule to Tailscale addresses.
3. **Folders.** It asks for a root folder (the default is a `GrokModding` folder in your user profile) and offers to create `Toolkit`, `Staging`, and `Backups` inside it. Staging is where prepared packages land. Backups is where copies of replaced files go.
4. **Game check** for the edition you picked. It looks for the game folder, reads the game program's version, checks for `skse64_loader.exe` (SE/AE) or `sksevr_loader.exe` (VR), and offers to save those facts to `game-profile.txt` in the root folder. This step does not install SKSE or any mod. It prints the official pages for the script extender and Address Library.
5. **The bot's public SSH key.** Paste the one public line, or the path to its `.pub` file. Private keys are refused. You can press Enter to skip and add the key later.
6. **A read-only summary:** Tailscale status, whether SSH is running, your Windows user name, and the game and MO2 paths it found.

Then:

1. Sign in to Tailscale on the PC if it asks, using the **same** Tailscale account as the bot's box.
2. Follow the **Next steps** that `install.bat` prints, then press a key to close it.

Everything is logged to `pc-setup\setup-log.txt`. The log never stores key contents, only a fingerprint of the key.

If you play both SE/AE and VR, run `install.bat` once for each game. Only the game step differs.

### Step 4. Register the skills in the bot

`install.sh --skills-dir ...` already copied each skill folder. Point the bot at that folder, or add the skills as saved skills, or paste a `SKILL.md` and ask the bot to save it.

[SETUP.md](../SETUP.md) Part C suggests this order:

1. `box-token-saving-tools`
2. `getting-started-skyrim-modding`
3. `remote-skyrim-modding-session`
4. `housecarl-data-layer-modding` only if you install houseCARL
5. `devbench-gfx-menu-testing` only if you install DevBench and DevBench GFx
6. `skyrim-whats-here` only if you install DevBench
7. The rest as needed: triage, saves, meshes, audio, archives, and the knowledge-base skill

Then tell the bot, in chat:

- which game you use (SE/AE or VR)
- your PC's Tailscale machine name
- your Windows user name
- the game and MO2 paths from the installer summary
- your MO2 profile name
- the Staging and Backups folders

Never send a password or a private key.

### Step 5. First conversation

Say: **"Run the getting-started Skyrim modding skill."**

The bot should:

1. Ask how experienced you are, which Skyrim you play, and which mod manager and profile you use.
2. Connect to the PC.
3. Do **one read-only scan**.
4. Give you **one ranked fix list**: what looks broken, why, the suggested fix, and the risk.
5. Wait. You can approve, strike items, or ask questions.

Nothing is written until you say go. Before you approve the first change, read [WORKFLOW.md](WORKFLOW.md) and [INSTALLER-RUNBOOK.md](INSTALLER-RUNBOOK.md). Copy the files in [`templates/`](../templates/) into a project folder when you are ready for real changes: `LOCATIONS.example.md` becomes your location notes, and every package uses `CHANGES.template.md`, `SHA256SUMS-HOWTO.md`, and `rollback.template.ps1`.

[QUICKSTART.md](../QUICKSTART.md) is the same path in fewer words.

### What the Windows installer will never do

- Edit `modlist.txt`, `plugins.txt`, `loadorder.txt`, or any game or mod file.
- Change a file without backing it up first.
- Change your system-wide PowerShell policy. The bypass applies only to that one setup process.
- Ask for or store a password.

Uninstall steps are in [INSTALL.md](../INSTALL.md). The kit installs nothing into Skyrim, MO2, or your mods. Check the Backups folder before you delete it: it may hold the only copy of a file that was replaced.

---

## How a careful change works

Once setup is done, every real change follows the same path. You do not have to run these commands yourself. You **do** need to know the shape, so you can tell when a bot is rushing.

```
look first (read-only)
  -> one ranked fix list
  -> your "go"
  -> prepare the files on the bot's box
  -> fingerprint every file (SHA-256)
  -> back up the live files
  -> only the Installer bot copies them in
  -> fingerprint again
  -> you test in game
  -> a rollback script stays ready
```

Rules the kit treats as hard:

- **Read-only first.** One list, one approval.
- **Exactly one writer.** If you use several bots, only the Installer bot writes to the PC. You can start with one bot that wears every hat. See [`templates/bot-roster/`](../templates/bot-roster/README.md).
- **Your own "go".** A message forwarded by another bot does not count.
- **Close Skyrim and MO2 before any write.** The scripts check and refuse if those programs are open. They do not force-close them.
- **Mods go through the mod manager.** New or changed files go into an MO2 mod folder, never loose into the game's `Data` folder.
- **You own the load order.** The bot tells you what to tick and where to put it. You do that in MO2. The bot does not edit `plugins.txt`, `loadorder.txt`, or `modlist.txt`.
- **Back up first, and keep a way back.**

---

## What each skill does

A **skill** is a saved instruction sheet the bot reads before a kind of task. You reach for a skill by asking the bot to do that kind of work, or by naming the skill.

| Skill | What it does | When a beginner would use it |
| --- | --- | --- |
| [`getting-started-skyrim-modding`](../skills/getting-started-skyrim-modding/SKILL.md) | First conversation: connect to the PC, one read-only scan, one ranked fix list, and plain warnings before common first mistakes. | Day one, and any time you want a fresh "what is wrong with this setup?" pass. |
| [`remote-skyrim-modding-session`](../skills/remote-skyrim-modding-session/SKILL.md) | Starts every later session the same way: reconnect, check game / SKSE / Address Library versions, check masters, read new logs. | Every session after the first. |
| [`skyrim-vr-knowledge-base`](../skills/skyrim-vr-knowledge-base/SKILL.md) | Tells the bot to read the kit's knowledge base before building, debugging, installing, or updating. | Any Skyrim task, especially VR. |
| [`triage-and-conflicts`](../skills/triage-and-conflicts/SKILL.md) | Figures out which plugin wins a record, and reads crash or script logs, without touching load order. | "This item looks wrong" or "the game crashed, what do the logs say?" |
| [`box-token-saving-tools`](../skills/box-token-saving-tools/SKILL.md) | Tells the bot to shrink logs, convert saved pages, and split long docs before reading them. | Always on, in the background. You rarely ask for it by name. |
| [`skyrim-whats-here`](../skills/skyrim-whats-here/SKILL.md) | While the game is running, answers what you are looking at, what is nearby, or what keeps affecting the character. Read-only. Needs DevBench. | "What is this object?" or "why does this keep happening to me?" |
| [`skyrim-save`](../skills/skyrim-save/SKILL.md) | Reads and investigates save files. A save is a pair: `.ess` plus `.skse`. The kit does not include a save vault. | A save will not load, or you want to know what a mod left inside a save. |
| [`skyrim-nif`](../skills/skyrim-nif/SKILL.md) | Inspects 3D mesh files (`.nif`), including VR skeleton nodes that can crash the headset game. | Purple textures, a missing body, or a VR crash tied to a custom skeleton. |
| [`skyrim-audio`](../skills/skyrim-audio/SKILL.md) | Explains and carefully handles voice and sound files (`.fuz`, `.xwm`, `.wav`). | A line is silent, or you are replacing a voice clip. |
| [`skyrim-bsa`](../skills/skyrim-bsa/SKILL.md) | Lists archive files (`.bsa` / `.ba2`) without unpacking them just to look. Loose files win over archives. | "Is this texture loose, or packed inside an archive?" |
| [`housecarl-data-layer-modding`](../skills/housecarl-data-layer-modding/SKILL.md) | Safe use of the optional houseCARL helper for records, conflicts, and patches. | Later, if you install houseCARL and want plugin-level answers. |
| [`devbench-gfx-menu-testing`](../skills/devbench-gfx-menu-testing/SKILL.md) | Reads or tests in-game menus through optional DevBench GFx. | Later, when a menu or HUD looks wrong and those extras are installed. |

The getting-started skill may use a playful warning voice for risky moves. The risk itself is real: missing masters, a VR/SE mix-up, or a change with no backup.

---

## What each box tool does

These helpers live on the **bot's box**. They stay on the read side of game files. After `source tools/env.sh`, they are on the PATH. Full notes: [`tools/README.md`](../tools/README.md) and [CAPABILITIES.md](../CAPABILITIES.md).

| Tool | What it does | When a beginner would see it used |
| --- | --- | --- |
| `logsum` | Shrinks a Papyrus, SKSE, or crash log down to errors and warnings. Needs rtk oss 1.2.0. | After a crash or a messy script log. The bot should summarize before reading the huge raw file. |
| `tomd` | Turns a saved web page, PDF, or Word file into plain Markdown. | When the bot needs to read a mod page or a PDF guide. |
| `chunk` | Splits a long document into numbered pieces with an index. | When a guide is too long to read in one go. |
| `digest-watch` | Writes a short digest only when watched files or pages changed. | Later, if you want the bot to notice a changed log or page. |
| `devbench` | Talks to optional DevBench while the game is running: health, inspect, console capture, script calls. | Live testing, after you install DevBench through MO2 and approve a launch. |
| `whats-here` | Read-only look / near / effects / watch of the running game through DevBench. | "What am I looking at?" Needs the game already running. The bot must ask before any launch. |
| `skyrim-winner` | Asks which plugin actually wins a record. Needs Node and xEdit on the Windows PC. | Two mods change the same item, NPC, or place, and you need to know which one the game uses. |
| `psenc` | Packs a PowerShell command so it survives the trip over SSH. | Whenever the bot runs a Windows command on your PC. |
| `socks5nc` | Lets SSH travel through Tailscale's userspace proxy on the box. | Setup and every remote session. You rarely type this yourself. |
| `spriggit` (optional) | Wrapper for Spriggit, which turns a plugin into text so two versions can be compared. | Later, when someone is editing a plugin and wants a readable diff. |
| `champollion` (optional) | Wrapper for Champollion, which turns a compiled script back into readable source. | Later, when a script misbehaves and the source is missing. |
| `dream_archivetool` (optional) | Wrapper for a BSA/BA2 list-and-extract tool. Listing comes first. | Same moments as the BSA skill. |
| `inspect_plugin.py` (optional) | Read-only listing of records inside a plugin. Needs a separate Python library you install yourself. | Later, for plugin inspection. |

Optional extras the kit **documents** and does **not** install for you:

- **DevBench:** a development SKSE plugin that lets the bot inspect a running game. You install it through MO2. See [SETUP.md](../SETUP.md) Part D and [DEVBENCH-API.md](DEVBENCH-API.md).
- **ToolkitProbe:** an optional add-on for gaze and bounds. The kit does not ship the DLL. See [TOOLKIT-PROBE.md](TOOLKIT-PROBE.md).
- **Creation Kit for VR:** there is no VR Creation Kit. VR users who edit plugins use the SE Creation Kit. See [CK-VR-SETUP.md](CK-VR-SETUP.md). Skip this until you are editing plugins on purpose.

The knowledge base is a set of notes the bot should read. Start at [`knowledge-base/README.md`](../knowledge-base/README.md). You can also paste [`knowledge-base/PROMPT.md`](../knowledge-base/PROMPT.md) into a session.

---

## Common first problems, and how the kit helps

Most first crashes come from a short list of causes. The getting-started skill checks those before anything exotic. The bot should stay read-only until you approve a fix.

### The game crashes as soon as it starts

**What it often is:** a missing master, a plugin whose master loads too late, a script extender that does not match the game, or an SKSE plugin built for the wrong game.

**How the kit helps:** the first scan checks masters, game and SKSE versions, SKSE plugin files, and the newest crash / SKSE / Papyrus logs. `logsum` shrinks those logs. The crash-triage notes in [`knowledge-base/kb/crash-triage.md`](../knowledge-base/kb/crash-triage.md) walk through a crash log: the error type, which program file it landed in, and what changed recently.

**What you can do while you wait:** launch through the SKSE loader **inside MO2**. If it dies, tell the bot the time of the crash so it can find the right log.

### Wrong SKSE or Address Library version

**What it often is:** SKSE64 for 1.5.97 used on a newer AE game, an AE build used on old SE, or the SE Address Library dropped into VR.

**How the kit helps:** `install.bat` reads the game program version and checks for the matching loader file. Later sessions re-check that the game, SKSE, and Address Library match. The bot is told to read the versions **from your PC**.

**What you can do:** install the script extender build that matches **your** game version, through the mod manager. VR needs SKSEVR and, when a mod asks, the **VR** Address Library.

### Plugin load-order conflicts

**What it often is:** two plugins change the same record. The one that loads later wins. That is normal. Trouble starts when the winner is the wrong file, or when a needed master loads after the plugin that needs it.

**How the kit helps:** the triage skill can ask `skyrim-winner` which plugin wins, if Node and xEdit are on the PC. The bot gives load-order **advice**. You tick and drag in MO2.

**What you can do:** after a change, launch once and see whether the thing you care about looks right. If two mods fight, ask the bot which plugin wins before you disable anything.

### Missing masters

**What it often is:** a plugin is enabled, but a file it depends on is missing or turned off. This is the first crash cause the getting-started skill looks for.

**How the kit helps:** the read-only scan lists missing masters and masters that load too late. The safety notes say to check masters again after you enable or update plugins.

**What you can do:** on the mod's official page, read the Requirements list. Install those first. In MO2, a missing master often shows as a warning on the plugin.

### VR and SE mods mixed together

**What it often is:** an SE/AE SKSE plugin file (a `.dll`) placed in a VR setup, or the reverse. VR is a separate program. SE addresses do not carry over. A Nexus file with "VR" in the name can still contain the SE file. The proof is the SKSE log: `sksevr.log` for VR, `skse64.log` for SE/AE, under Documents > My Games > the matching game folder > SKSE.

**How the kit helps:** the first scan lists SKSE plugin files and flags SE builds inside a VR setup (and the reverse), duplicate files, and unmet requirements. The VR notes in [`knowledge-base/kb/vr-vs-se.md`](../knowledge-base/kb/vr-vs-se.md) explain the split.

**What you can do:** on a VR install, download the VR file from the mod's Files tab when the author provides one. After launch, ask the bot to read the SKSE log and confirm each plugin `loaded correctly`.

### Light plugins on VR

**What it often is:** SE/AE can load light plugins (`.esl`, or an `.esp` marked light) on its own. VR needs the **Skyrim VR ESL Support** SKSEVR plugin.

**How the kit helps:** the installer and the VR notes both call this out. The first scan can count full plugins versus light plugins.

### Logs that look empty or missing

**What it often is:** Windows moved Documents into OneDrive, so the logs live under OneDrive > Documents > My Games > ..., or the bot looked in the SE folder on a VR install.

**How the kit helps:** session checks and the crash notes both say to look for that redirection, and to use the folder that matches the game you launched.

### Animation mods that leave people in a T-pose

**What it often is:** you added animations and did not re-run the animation engine (Pandora, Nemesis, or FNIS) through MO2.

**How the kit helps:** the getting-started scan checks which engine is present and whether it was rerun after animation mods changed.

### A change made while the game or MO2 was open

**What it often is:** files written while those programs were running, so the manager and the disk disagree.

**How the kit helps:** write scripts refuse to run while Skyrim or MO2 is open. Close both, then try again.

### The bot cannot connect

Usual first checks, from [REMOTE-SESSION.md](REMOTE-SESSION.md):

- Tailscale is signed in on the PC, and the PC is awake.
- The `sshd` service is running.
- The public key was added. Admin accounts use a different key file than standard accounts. `install.bat` picks the right one.
- Right after Tailscale starts, SSH may fail once. Wait a few seconds and retry.

---

## Lessons from a large Skyrim VR setup

These habits come from the kit's knowledge base and workflow docs. They were learned on real builds. They apply to SE/AE as well, and they matter even more in VR.

1. **Back up before you change anything.** Copy the files you will replace into a dated backup folder, and check the copies. Keep a rollback script. A tool flag is not the same as your consent.

2. **Change one thing at a time.** If you update five mods and the game breaks, you will not know which one did it. After a bad update, roll back **one** mod, retest, then the next.

3. **Look first.** Read logs, versions, and masters before you disable half the list. Summarize a huge log before anyone reads it line by line.

4. **VR needs VR builds of SKSE plugins.** SKSEVR is a separate program from SKSE64. The most common VR mod failure is an SE plugin file with no VR build. Confirm in `sksevr.log` after launch.

5. **Use the VR Address Library on VR.** The SE/AE Address Library is a different mod.

6. **Do not mix game versions.** SE 1.5.97, AE 1.6.x, current AE 1.7.x, and VR 1.4.15 need matching SKSE and plugin builds. Check the versions actually installed.

7. **Install through the mod manager.** Loose files in `Data` are hard to undo and easy to mix with MO2.

8. **You tick the boxes.** Ask the bot what to enable and where to put it. Keep `plugins.txt`, `loadorder.txt`, and `modlist.txt` in MO2's hands.

9. **Close the game, MO2, SKSE, and the Creation Kit before writes.** Ask the bot to check. Do not force-close those programs from a script.

10. **Verify masters after every enable or update.** Each master must be present, turned on, and loaded before the plugin that needs it.

11. **Treat updates as changes.** Back up, read the new version's notes, confirm VR files on a VR install, launch once, read the SKSE log, then load a save. Hold beta or "not supported in VR" releases until they are proven.

12. **Do not remove a scripted plugin from a save that already uses it.** Quest and script state can break. Prefer turning the feature off, or start a new game. Map what else depends on a framework before you untick it.

13. **A save is two files.** Back up and restore the `.ess` and the matching `.skse` together. Work on copies.

14. **Re-run the animation engine after animation changes.** Otherwise new moves can T-pose.

15. **VR is strict about skeletons and cameras.** Extra `PreWEAPON` / `PreSHIELD` nodes on a skeleton have caused VR crashes. Free-camera tricks that work on SE can crash VR. SkyUI on VR needs the VR fork.

16. **Loose files beat archives.** If a texture looks wrong, check whether a loose file is overriding the archive, or the reverse.

17. **If a fix keeps failing, look up how experienced modders solved it.** Nexus posts, the mod's bug reports, and community write-ups beat a fifth guess. Check the versions you actually have. Notes go stale.

18. **Keep secrets and personal paths out of shared files.** Use placeholders in anything you publish. Put real paths in the bot's memory.

19. **Optional 18+ gameplay frameworks** have their own VR builds, patches, and camera rules. If you use them, read the official requirements and the kit's technical notes, and keep that work separate from a first vanilla-plus-fixes setup.

The longer versions of these habits live in [`knowledge-base/kb/safety-habits.md`](../knowledge-base/kb/safety-habits.md), [`update-safety.md`](../knowledge-base/kb/update-safety.md), and [WORKFLOW.md](WORKFLOW.md).

---

## A first-week rhythm that stays safe

1. Finish setup. Start the getting-started skill. Read the ranked list. Approve only what you understand.
2. Add mods slowly, from official pages, through MO2. Read Requirements. Launch through SKSE after each small batch.
3. If something breaks, stop adding mods. Ask the bot for a read-only triage. Change one thing.
4. Keep the last good backup. Know where the Backups folder is.
5. When you are ready for the bot to write a file, read the workflow pages, close the game and MO2, and give a clear "go" for that package only.

You can enjoy a stable game with a short mod list. A huge list is optional.

---

## Glossary

**Address Library**  
A data file that lets many SKSE plugins find the right locations inside one exact game version. SE/AE and VR each have their own.

**AE (Anniversary Edition)**  
Skyrim Special Edition plus the Anniversary upgrade content. For modding, AE is still the SE game family, with its own version numbers.

**Archive (BSA / BA2)**  
A packed folder of meshes, textures, and other assets. The game can load files from the archive. A loose file in the same path wins over the archive.

**Backup**  
A dated copy of files before they are replaced, stored outside the live mod folders, with a way to copy them back.

**Bot's box**  
The Linux computer the Grok Bot works on. Kit tools and skills install here.

**Crash log**  
A text file written when the game dies, often named `crash-...` under Documents > My Games > your Skyrim folder > SKSE. It names the error and often the plugin or file involved.

**Creation Kit**  
Bethesda's official editor for plugins. There is no separate VR Creation Kit. See [CK-VR-SETUP.md](CK-VR-SETUP.md) if you reach that stage.

**Data folder**  
The game's own `Data` directory. With MO2, you normally do not copy mods there by hand. MO2 shows the game a combined view when you launch.

**DevBench**  
An optional SKSE plugin for live, in-game inspection and testing. Not required for first setup.

**DLL / SKSE plugin**  
A small program file a mod may include, loaded by SKSE. It must match SE, AE, or VR.

**ESL / light plugin**  
A plugin that uses a shared slot so you can have more than the old full-plugin limit. VR needs extra support for these.

**FormID**  
The ID number of a record (an item, NPC, place, and so on). Tools often write it together with the plugin that defines it.

**Grok Bot**  
The assistant this kit is built for.

**Installer bot**  
The one bot allowed to write to the PC. With a single bot, that bot is the installer.

**Load order**  
The sequence of plugins. It decides which plugin wins when two change the same record, and whether masters load early enough.

**logsum**  
The kit tool that shrinks a long log to errors and warnings.

**Master**  
A plugin that another plugin depends on. If a master is missing or loads too late, the dependent plugin can fail or crash the game.

**Mod**  
A package of files that changes the game. It may include a plugin, meshes, textures, scripts, and SKSE plugin files.

**Mod Organizer 2 (MO2)**  
The recommended mod manager. Each mod stays in its own folder. You enable mods and plugins in MO2. Launch the game from MO2, through SKSE.

**MO2 profile**  
A named set of enabled mods, plugin order, and INI files inside MO2. You can keep more than one profile.

**Nexus Mods**  
The usual official download site for Skyrim mods. Use each mod's own page, and read Requirements and Posts.

**Papyrus**  
Skyrim's script language. Compiled scripts end in `.pex`. The Papyrus log records script errors.

**Plugin**  
A data file (`.esp`, `.esm`, `.esl`) that adds or edits game records. People often say "mod" and "plugin" as if they were the same. A mod can include one plugin, several, or none.

**Read-only**  
Inspection with no writes.

**Rollback**  
Copying the backup files back after a change goes wrong.

**Script extender (SKSE64 / SKSEVR)**  
A launcher and helper that many mods need. Start the game with `skse64_loader.exe` or `sksevr_loader.exe` from MO2.

**SE (Special Edition)**  
The 64-bit "flat" Skyrim that AE is built on.

**SHA-256**  
A fingerprint of a file. If the fingerprint changes, the file changed. The kit uses these checks when staging and deploying.

**SKSE log**  
`skse64.log` or `sksevr.log`. It records which SKSE plugins loaded. This is the place to confirm a VR build actually loaded.

**SSH**  
A way for the bot to run commands on your PC after you add its public key. The matching private key stays on the bot's box.

**Staging**  
A holding folder for a prepared change. Copying files into Staging is not the same as installing them into MO2.

**Tailscale**  
A private network between your PC and the bot's box. Both machines sign in to the same Tailscale account.

**VR (Virtual Reality)**  
Skyrim VR. Same family of engine as SE, different program, different SKSE, different Address Library, and extra rules for plugins, cameras, and skeletons.

**xEdit**  
A plugin viewer and editor. SE/AE uses SSEEdit. VR uses TES5VREdit. Useful later for conflicts and masters. The kit does not install it.

**Your "go"**  
Your own approval for a specific change.

---

## Where to go next

| If you want... | Open |
| --- | --- |
| The official install steps | [INSTALL.md](../INSTALL.md) |
| The shortest setup path | [QUICKSTART.md](../QUICKSTART.md) |
| Every box, SSH, and optional DevBench detail | [SETUP.md](../SETUP.md) |
| One line per tool, skill, and doc | [CAPABILITIES.md](../CAPABILITIES.md) |
| The safety rules for any write | [WORKFLOW.md](WORKFLOW.md) |
| The exact backup / deploy / rollback steps | [INSTALLER-RUNBOOK.md](INSTALLER-RUNBOOK.md) |
| Every-session connection fixes | [REMOTE-SESSION.md](REMOTE-SESSION.md) |
| Crash, VR, update, and safety notes | [`knowledge-base/`](../knowledge-base/README.md) |
| Optional extra command-line tools | [OPTIONAL-CLIS.md](OPTIONAL-CLIS.md) |

If a step in this guide and a step in INSTALL.md or SETUP.md ever seem to disagree, follow INSTALL.md and SETUP.md. Those pages are the install source of truth. This guide is the plain-language map.
