# display-idle-off

Your Mac's screen stays on for hours while coding agents work, even after you leave. This script turns the display off once you have been away for 10 minutes, and leaves it on when an app you use needs it.

## Install

```bash
chmod +x display-idle-off
./display-idle-off --dry-run     # what it would do right now
./display-idle-off --install     # check every minute from a launchd agent
```

Remove it with `./display-idle-off --uninstall`. The log is `~/Library/Logs/display-idle-off.log`.

## Why the screen stays on

Agents that drive a browser (Playwright, Chrome over the DevTools protocol, desktop agent apps) take screenshots. Each screenshot creates a short display assertion named `Capturing`, and macOS restarts its display-sleep countdown on each one. A video playing in an agent's browser holds a `Video Wake Lock` the whole time. Agents that screenshot more often than your display-sleep setting keep the screen on indefinitely.

You can see it in the power log. On the machine this was written for, one 6-hour screen-on stretch held 14,431 screenshot assertions, and the display went dark 5.2 minutes after the last one, on a 5-minute setting.

```bash
pmset -g log | grep -E 'Capturing|Video Wake Lock|Display is turned'
```

## What it does

Every minute it reads how long it has been since the last keyboard or mouse input. After `DISPLAY_IDLE_MIN` minutes (default 10) it runs `pmset displaysleepnow`, once per absence.

It skips that step when a display lock comes from an app that is not on its agent list, such as a video call or a video in your everyday browser. Screenshot locks never count. The agent list covers Chrome Beta, Chrome for Testing, headless Chrome, Chromium, Claude, Codex, Cursor and `caffeinate`; add your own with `DISPLAY_IDLE_AGENTS='Name1|Name2'`, or edit `AGENT_OWNERS` in the script.

It turns off only the display. Your agents keep running, the Mac's own sleep settings are untouched, and nothing changes in System Settings.

## Limits

- If your everyday browser is the same app your agents use (for example both are Google Chrome), its video locks count as agent activity, so a video you watch without touching the mouse goes dark after 10 minutes. Point your agents at Chrome Beta or Chrome for Testing to keep them apart.
- macOS only. Tested on macOS 26 on Apple Silicon.

MIT, like the rest of this repository.
