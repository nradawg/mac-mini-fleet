# mac-mini-fleet

Turn a base Mac mini into a 24/7 automation box that survives reboots, permission walls, and the 19GB model that wants to eat it.

## The problem

"Just run it on a Mac mini" hides a dozen sharp edges: launchd is not cron and punishes you for thinking it is, macOS permission prompts (Full Disk Access, Automation) silently kill headless jobs that worked fine in your terminal, two machines running the same poller corrupt state, and the first oversized local model you load will hang the box so hard even the mouse lags over screen sharing.

## The twist

The doctrine that emerges from actually running one, not from a tutorial:

- **One owner per job.** Every poller, bot, and watcher runs on exactly ONE machine. The laptop gets read-only or ad-hoc variants. Two machines polling the same API/bot token = the bug you'll chase for a week.
- **The mini orchestrates; the cloud thinks.** Heavy inference goes to APIs; local models stay under half the box's RAM or they take the whole machine hostage.
- **launchd, done the way launchd wants** — KeepAlive vs StartInterval chosen correctly, logs to real files, and the Full Disk Access gotcha: macOS grants FDA to the *binary*, so your job needs the same python/interpreter path that got the grant, or it dies permission-blind with no prompt to tell you.
- **Watch folders over schedules** where possible — drop a file in, work happens; nothing to remember.

## Install

```bash
git clone https://github.com/nradawg/mac-mini-fleet.git
cd mac-mini-fleet && bash install.sh
```

## Use

```
/mac-mini-fleet
```

Describe the jobs you want always-on. It generates the launchd plists, the log setup, the permission checklist (the FDA/Automation grants each job needs, by binary path), and the single-owner map of which machine runs what.

MIT licensed.
