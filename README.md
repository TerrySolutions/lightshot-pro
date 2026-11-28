<h1 align="center">Lightshot Pro - Screenshot Capture and Annotation Utility for Windows 10/11</h1>

<p align="center"><i>Lightshot Pro is a screenshot capture tool for Windows 10/11 with a drag-select region picker, inline annotation, and one-step clipboard or link sharing. This page documents its requirements, configuration paths, comparison of capture modes, keyboard shortcuts, CLI flags, and known fixes for support staff and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3178c6?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Lightshot Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://terrysolutions.github.io/lightshot-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Lightshot Pro runs as a tray-resident capture service. A global hotkey activates the selection overlay, the region is annotated in place, then dispatched to clipboard, disk, or the share host.

### What It Does

Captures a rectangular region, a full window, or a scrolling viewport, then exposes an editor with arrows, freehand, text boxes, highlighter, and blur. Finished captures can be copied, saved to a configurable directory, or uploaded in one action to produce a short link.

### Who It Is For

Support engineers, QA testers, technical writers, and IT administrators who need repeatable screenshot output with consistent annotation and fast link delivery. The CLI and config file support make it viable for scripted capture pipelines on managed fleets.

### What Ships in the Build

The installer deploys the main capture executable, a helper CLI binary, the annotation module, language packs, and a default settings file. No separate runtime is required beyond the visual C++ redistributable bundled with the package.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 1809 (build 17763) | Windows 11 22H2 or later |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz or faster |
| RAM | 2 GB | 8 GB |
| Display | 1024x768, 32-bit color | 1920x1080 or higher with per-monitor DPI |
| Storage | 120 MB free | 500 MB free on the capture directory volume |
| Clipboard / Capture | Single-monitor desktop | Multi-monitor with mixed scaling, second display active |

## Key Features

* **Region Capture** , drag a rectangle over any visible window or desktop area to lock the capture bounds.
* **Annotation Editor** , insert arrows, text, boxes, and highlights before the image leaves the app.
* **Blur and Redact** , paint over sensitive values with a pixelation brush that renders into the exported file.
* **Clipboard and Upload Actions** , copy immediately or push to the share host and pull back a short link.
* **Scrolling Capture** , stitch a tall window such as a chat log or settings page into one image.
* **Delayed Capture Timer** , schedule a 1, 3, or 5 second delay so transient menus stay open in frame.
* **Managed Hotkey Bindings** , rebind the capture key per machine from the settings file or app UI.
* **Helper CLI** , trigger silent captures and batch exports from scripts and scheduled tasks.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\Lightshot Pro\settings.json` | Per-user capture, hotkey, and upload preferences |
| `%APPDATA%\Lightshot Pro\annotations\` | Saved annotation presets and brush state |
| `%LOCALAPPDATA%\Lightshot Pro\Cache\` | Thumbnail cache and pending upload queue |
| `%LOCALAPPDATA%\Lightshot Pro\Logs\` | Rotating diagnostic logs, one file per session |
| `%PROGRAMDATA%\Lightshot Pro\policy.json` | Machine-wide policy overrides written by administrators |
| `%APPDATA%\Lightshot Pro\history.db` | Local history of captures, destinations, and share links |

| Setting | Default | Notes |
| --- | --- | --- |
| `capture.hotkey` | `Ctrl+Shift+9` | Global capture trigger, rebindable per machine |
| `capture.delaySeconds` | `0` | Allowed values 0, 1, 3, 5 |
| `clipboard.autoCopy` | `true` | Copies finished image on save or upload |
| `upload.autoOpenLink` | `false` | Opens the share link in the default browser |
| `app.launchAtStartup` | `true` | Registers a per-user startup entry |
| `update.channel` | `stable` | Switch to `beta` for pre-release builds |
| `log.level` | `warn` | Set to `debug` before filing a support request |

## Mode Comparison

| Capture Mode | Max Region Size | Avg CPU per Capture | Clipboard Latency | When to Pick |
| --- | --- | --- | --- | --- |
| Region Select | Unlimited (per monitor) | 4 to 7 % | Under 120 ms | Most annotation and bug-report work |
| Full Window | Window bounds | 3 to 5 % | Under 120 ms | Dialog captures, form reproduction |
| Full Screen | Native resolution | 6 to 9 % | 150 to 250 ms | Multi-monitor reference shots |
| Scrolling Capture | Configurable cap (default 20000 px tall) | 12 to 18 % | 400 ms or more | Chat logs, long settings pages |
| Delayed Region | Unlimited (per monitor) | 5 to 8 % | Under 120 ms | Menus, tooltips, hover states |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Start region capture | `Ctrl+Shift+9` |
| Capture entire screen | `Ctrl+Shift+6` |
| Capture active window | `Ctrl+Shift+7` |
| Copy selection to clipboard | `Ctrl+C` |
| Save selection to file | `Ctrl+S` |
| Upload and copy link | `Ctrl+Shift+U` |
| Undo last annotation | `Ctrl+Z` |
| Redo annotation | `Ctrl+Y` |
| Cancel capture overlay | `Esc` |
| Open settings | `Ctrl+Shift+,` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--capture` | `region` , `window` , `screen` | Starts capture of the chosen scope |
| `--delay` | Seconds (0 to 10) | Pre-capture wait before the overlay appears |
| `--output` | File path | Writes the capture to a specific file instead of the default folder |
| `--clipboard` | None | Forces the result to the clipboard after capture |
| `--upload` | None | Pushes the capture to the share host and returns a link |
| `--no-editor` | None | Skips the annotation UI for scripted batch runs |
| `--config` | File path | Loads an alternate settings file |
| `--silent` | None | Suppresses tray notifications and toasts |

```
lightshot-cli.exe --capture region --delay 3 --output "%USERPROFILE%\Pictures\shot.png" --silent
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Capture completed and output delivered |
| `1` | No region selected, user cancelled overlay |
| `2` | Output path unwritable or volume unavailable |
| `3` | Upload failed, share host unreachable |
| `4` | Invalid flag combination or config parse error |

## Troubleshooting

### Hotkey does nothing after login

The capture key is swallowed by another application or the startup entry was removed.

1. Confirm `app.launchAtStartup` is `true` in `settings.json`.
2. Check Task Manager startup tab for a disabled Lightshot Pro entry and re-enable it.
3. Rebind `capture.hotkey` to a combination unused by other apps, such as `Ctrl+Shift+9`.
4. Sign out and back in so the global hook registers against the new session.

### Captures come out at the wrong scale on mixed-DPI setups

Borders look clipped or an overlay appears offset on the second monitor.

1. Set per-monitor DPI awareness in the app or via the compatibility tab for the executable.
2. Restart the tray service after the change.
3. Test a capture on each monitor and confirm the overlay tracks the cursor.
4. If scaling still drifts, temporarily set the secondary display to 100 % and compare.

### Upload returns a link that fails to open

The upload completed but the short URL does not resolve.

1. Open `%LOCALAPPDATA%\Lightshot Pro\Logs\` and find the newest log file.
2. Search for `upload` and capture the HTTP status next to the failing request.
3. Confirm the corporate proxy or firewall allows the share host domain.
4. Re-run with `log.level` set to `debug` and `--upload` for a full request trace.

### Overlay does not appear when a full-screen game or remote session is active

Exclusive full-screen or RDP sessions block the capture hook.

1. Switch the offending app to borderless windowed mode.
2. For RDP, run the capture inside the session rather than on the local desktop.
3. Use `Ctrl+Shift+6` for full-screen mode as a fallback and crop afterwards.
4. If the issue persists, restart the tray service from Task Manager.

## FAQ

### Can Lightshot Pro capture a long page that scrolls beyond one screen?

Yes, the Scrolling Capture mode stitches multiple frames into one image. Set a height cap in `settings.json` and it will stop at that boundary rather than trimming silently.

### Does the helper CLI support scripted captures inside a locked-down environment?

It does, provided the process runs in an interactive session. Use `--capture`, `--output`, and `--silent` together, and set `policy.json` under `%PROGRAMDATA%` to pin hotkeys and upload targets on managed fleets.

### Can I keep sensitive captures off the share host entirely?

Yes. Set `clipboard.autoCopy` to `true` and leave `upload.autoOpenLink` alone, or run the CLI with `--output` only. That forces captures to disk or clipboard with no network call.

## Notes

Lightshot is a trademark of its respective owner. Lightshot Pro for Windows 10/11 is distributed by the vendor listed on the download page, and this documentation describes the shipped build only.