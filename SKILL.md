---
name: mac-mini-fleet
description: Set up a Mac mini (or any Mac) as a 24/7 automation box — launchd plists done right, macOS permission walls pre-cleared, single-owner job mapping, local-model sizing. Use when moving any job to always-on.
---

# Mac Mini Fleet

The user wants jobs running 24/7 on a Mac. Build it so it still works after a reboot, a macOS update, and a month of nobody looking.

## Step 1 — The job census

List every job they want always-on. For each: what triggers it (schedule, watch folder, incoming message), what it touches (files, APIs, messaging), and what happens if it silently dies for 3 days (decides monitoring effort).

Then draw the **single-owner map**: every job assigned to exactly one machine. Anything currently runnable from two machines (a bot poller on laptop AND mini) gets one owner and a read-only/ad-hoc variant for the other — two pollers on one token/queue is a state-corruption bug, not redundancy.

## Step 2 — launchd, correctly

Generate a plist per job into `~/Library/LaunchAgents/`. The decisions that matter:

- **KeepAlive vs StartInterval vs WatchPaths** — long-running daemons get `KeepAlive` (relaunch on crash); periodic jobs get `StartCalendarInterval`; folder-drop workflows get `WatchPaths`/`QueueDirectories` — prefer watch folders when the trigger is "a file shows up," nothing to remember
- **Absolute paths everywhere** — launchd has no shell profile; `python3` means nothing, `/usr/bin/python3` or the venv's full path does
- **Logs to real files** — `StandardOutPath`/`StandardErrorPath` to `~/Library/Logs/<job>.log`; a headless job without logs fails invisibly
- **`RunAtLoad` true** for anything that must resume after reboot
- Load with `launchctl bootstrap gui/$(id -u) <plist>`; verify with `launchctl list | grep <label>`

## Step 3 — The permission walls (the silent killers)

macOS grants TCC permissions (Full Disk Access, Automation, Accessibility) to the **binary**, and headless jobs get no prompt — they just fail:

- Identify which jobs touch protected paths (Desktop/Documents/Downloads, Mail, Messages) → that job's *interpreter binary* needs Full Disk Access in System Settings, and the plist must invoke that exact binary path (a different python3 than the granted one = permission-blind with no error that says so)
- Jobs that drive other apps (AppleScript/osascript) need Automation grants — trigger each one manually ONCE while watching the screen, approve the prompt, then it's headless-safe
- Write the checklist: binary path → grant needed → how to verify (`ls ~/Documents` from the job's exact interpreter)

## Step 4 — Box hygiene

- **Local models**: ≤ half the machine's RAM. An at-RAM model doesn't run slow, it hangs the box (recovery: `killall ollama`-equivalent from SSH). Heavy inference belongs in cloud APIs; the mini orchestrates.
- **Stay-awake**: `sudo pmset -a sleep 0 displaysleep 10` (box awake, display off); enable auto-restart after power failure (`sudo pmset -a autorestart 1`)
- **Remote access**: Screen Sharing + SSH enabled before you need them; a tailnet-style private network beats exposing ports
- **Updates**: macOS updates reboot the box — `RunAtLoad` + KeepAlive is what makes that a non-event; check `launchctl list` after every update

## Step 5 — The heartbeat

Every important job gets a dead-man's switch: the cheapest version is a daily one-line "alive + last run results" message to wherever the user already looks (Telegram bot, email). Silence = check the box. Generate it as its own small launchd job.

## Rules

- Working plists and exact commands, not concepts. Everything paste-ready, `sudo` included where needed.
- One job per plist. Mega-scripts that do five things restart five things when one crashes.
