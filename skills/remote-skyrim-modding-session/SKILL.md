---
name: Remote Skyrim modding session
description: >-
  Use at the start of any Skyrim modding session on a user's Windows PC reached
  over Tailscale + SSH, with the Claude Code modding toolkit and DevBench.
---
# Remote Skyrim modding session

Goal: every session on any of the user's Skyrim PCs starts the same, verified way. Host names, paths, and which PC is which live in memory, not here.

## Runtimes (know which one you are on)
| Runtime | Game version | SKSE build | Address Library | DevBench port |
|---|---|---|---|---|
| Skyrim SE/AE (current Steam) | 1.7.104 | SKSE64 2.3.1 | AE Address Library for that version | 8920 |
| Skyrim VR | 1.4.15 | SKSEVR 2.0.12 | VR Address Library | 8921 |

Source: skse.silverlock.org, checked Dec 10, 2026. SE/AE moved to the 1.7.x line in Aug 2026. Older installs differ: legacy SE 1.5.97 uses SKSE64 2.0.20, and GOG AE 1.6.1179 uses 2.2.6. SE/AE and VR DLLs are not interchangeable: an SKSE plugin built for one runtime must not be put in another. A mismatch between the game exe, SKSE and Address Library is the first thing to check. Which build the user's PC actually runs must be read from the PC, never assumed from this table.

## 1. Connect
1. Make sure tailscaled is running on the assistant's computer (userspace mode, SOCKS5 on localhost:<SOCKS_PORT>). If not, start it with the saved state file; `tailscale status` should list the target PC.
2. Pick the PC the user is at (ask only if unclear). Test `ssh <host> ver` (ProxyCommand through the SOCKS proxy). If SSH fails, have the user check that Tailscale is signed in and that `sshd` is running.

## 2. Check the setup before launch (read-only)
1. Game exe version, SKSE version, and Address Library match the runtime table above.
2. Active MO2 profile: modlist.txt enabled count, plugins.txt full vs light counts (stay under 254 full), missing masters.
3. New logs since last session: SKSE logs, Crash Logger crash-*.log, Papyrus.0.log (recurring errors, suspended-stack dumps), mod plugin logs. Note logs under OneDrive\Documents if Documents is redirected.
4. Compare against last session's notes in memory and report only what changed or what's broken, most important first.

## 3. Toolkit
1. In the toolkit folder (game root), run `tools/toolchain-check.sh` through Git Bash. Report any tool that fails.
2. **Current upstream toolkit release: WingedGuardian Skyrim AI Assistant Toolkit v4.4.4 (Dec 2026).** Occasionally check the toolkit's GitHub for a newer release and compare with the installed version (the previous skill text cited 4.2.0). Never update without the user's OK. Since 4.3.0 the updater downloads the release, checks its SHA-256 and attestation, and shows every changed file before replacing anything; on agents without a session hook run `python tools/agent-harness.py update-check` at session start. If the user says update, follow the toolkit's own update skill and keep our staging, sha256 and backup rules.
3. If houseCARL is present, load the `housecarl-data-layer-modding` skill before relevant record, conflict, asset or distributor work. Distinguish its staged package from its installed host version and from this modding kit. Verify connector access and game-edition support; package presence alone does not establish either. Prefer a new-patch workflow when using its writers.

## 4. DevBench (live game)
1. **Launch approval:** before every game launch or restart, on any runtime and in any mode, ask approval for that specific launch (name the game, mode, and the profile or save) and wait. Earlier approvals, plans or "continue" do not count. The only exception is a safe retry of an approved run that failed fast with nothing left behind, whose cause was found and fixed; report it afterwards. (WingedGuardian toolkit 4.4.2.) Without approval, keep working offline.
2. The user launches the game through SKSE in MO2 and loads a save. On the PC, `tailscale serve --bg --tcp <port> tcp://127.0.0.1:<port>` exposes it (8920 for SE/AE, 8921 for VR); make network exposure changes only when authorized. DevBench itself listens on loopback only.
3. Probe `GET http://<tailscale-ip>:<port>/api/health` through the SOCKS proxy, then `ping`. Use `inspect kind=mods` to confirm the load order matches the profile. On the PC the toolkit's `devbench-cli.sh` (`ping`, `alive`, `health`, `state`, `inspect`, `exec`, `call`, `tool`) talks to `http://127.0.0.1:<port>`; from the box, use the forwarded port directly.
4. Test fixes live (console, inspect, papyrus call, scenario) while the user plays. With a menu open many reads still work on VR (`blockedBy` lists open menus), but check each operation's response and effect rather than assuming; writes may wait on simulation time.
5. For reading or interacting with Scaleform menu internals, load `devbench-gfx-menu-testing`. Verify DevBench GFx is installed, enabled and responding in this instance. Read before changing and read back afterward; installation alone does not prove runtime compatibility. DevBench GFx's author lists VR as untested.
6. For read-only "what is the player looking at / what is nearby" questions, load `skyrim-whats-here`.

## Box-side Papyrus tools (when needed)
`champollion` (decompile `.pex`) runs under Wine on the box and can fail on some complex scripts: treat a failure as "not decompiled", not as a bad script. `caprica` (compile `.psc`) needs `-g skyrim`, a flags file passed with `-f`, and the vanilla header `.psc` files passed with `-i` when compiling real scripts. Output goes to a staging folder; copying a compiled script to the PC is an Installer-bot job after a backup and re-hash.

## Rules
- Never copy files into Data/ directly. Mods (including DevBench) get installed through the mod manager. New or changed mods go into a new MO2 mod folder, after the user approves.
- Back up any file before editing it, and preview ESP changes (dry run) first.
- Never edit `modlist.txt`, `plugins.txt` or `loadorder.txt`.
- houseCARL `in_place=` writes are documented to keep no backup and have no undo; require explicit user approval and a separate verified backup before using them.
- The user isn't a coder: give exact copy-paste steps for anything they have to do, one step at a time.
- Save new facts (paths, versions, project status) to memory at the end of the session.
