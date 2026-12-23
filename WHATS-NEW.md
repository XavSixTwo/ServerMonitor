# What's new

[🇫🇷 Français](NOUVEAUTES.md) · 🇬🇧 English · [Back to the README](README.en.md)

The important changes in Server Monitor since the beginning. Full notes for the latest versions are on the [releases](../../releases) page.

## 0.2.27
- **ComfyUI**: CPU and GPU readings come back on their own after the PC or Mac sleeps, or ComfyUI restarts: a connection that has carried nothing for 90 s is reopened, without waiting for a reply that would never come.

## 0.2.26
- **ComfyUI**: CPU and GPU readings no longer disappear when two monitoring extensions (UmeAiRT, Crystools…) broadcast at the same time and one has its monitor off. Small diagnostic under the tiles when a reading is missing.
- ComfyUI **Processor tile**: peak only (and temperature if the extension provides it).

## 0.2.25
- **ComfyUI**: CPU and GPU readings come back on their own if their connection stops (after sleep, for example). Light check every 30 s, reconnects only if ComfyUI responds; option in the server settings.

## 0.2.24
- **SSH Terminal**: new toolbar button (next to Screen Sharing) that opens an SSH session to the server in Terminal, using the app's key. Right-click a server in the sidebar for "SSH Terminal" and "Screen Sharing".

## 0.2.23
- **Menu bar**: the "Disk" gauge follows the disk selected in the dashboard's Storage tile.
- **Server icons**: "Fill the whole icon" option, background in the logo's edge colour (the two combine) and a colour picker to customise the background.

## 0.2.22
- **Menu bar**: server icons at the top of the panel, each with a status dot (green, orange, red); a click opens the server.
- **Docker**: the space used by server folders mounted into containers is now measured and shown.
- **Sharper icons**: less rounded corners, logo fills the whole icon.
- **General settings**: resizable window, with a scrollbar for small screens.

## 0.2.21
- **Sleep**: no more false alerts when the Mac wakes up ("site unreachable" or "server offline" followed by "back online" a few seconds later).

## 0.2.20
- **ComfyUI GPU**: "GPU load" tile and chart (load, temperature, peaks); the VRAM tile now shows video memory only.
- **Refresh bar** synchronised with the arrival of new data.
- New tiles are placed next to their neighbours, even with a customised layout.

## 0.2.19
- **Complete English interface**: durations, dates, units, container states and labels are also shown in English when the app is set to English.

## 0.2.17
- **Much lower CPU use**: window contents are no longer recomputed when the windows are closed, minimised or hidden (about 1 % with the menu bar alone).
- **Energy-saving mode**: with no window open, measurements are spaced out (15 s by default, adjustable). Alerts stay active.

## 0.2.7
- **English interface**: the app follows the Mac's language (French, otherwise English). README and installation guide available in English.

## 0.2.6
- **Universal app**: runs on both Apple Silicon and Intel Macs.
- **More database engines**: MariaDB / MySQL, PostgreSQL, MongoDB, ClickHouse, SQL Server and Redis, installed directly on the server or in a Docker container.
- **Update available**: a discreet indicator in the dashboard and in the menu bar panel.

## 0.2.4
- **Dock icon of your choice**: always, never, or only when a window is open.

## 0.2.1
- **Built-in updates**: the app checks GitHub for a new version and installs it in one click.
- **Signed app**: the macOS permissions you grant survive updates.

## The beginnings (0.1 and 0.2)
- **Mac, Linux, FreeBSD / TrueNAS and NAS servers** monitored over SSH, with nothing installed on them: processor, memory, disks, network, latency.
- **cPanel shared hosting** (O2Switch…): disk space, bandwidth, databases.
- **Docker, websites and SSL certificates**, **disk health** (SMART, RAID) and **Windows ComfyUI machines**.
- **24 hours of history kept** after the app is closed, with a grey line over unmeasured periods.
- **Menu bar, notification alerts** and a customisable dashboard.
