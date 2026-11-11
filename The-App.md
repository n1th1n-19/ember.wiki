# The app

Open **Ember** from your app list, or run `ember`. The sidebar has every page; the header has
**Range** (last 60 s or last hour), **Theme** (dark or light) and **Motion** (animation on or off).

## Overview

Six panels at a glance: CPU, memory, GPU, temperatures, battery and network, each with its
illustration, the current number and a chart. Click a panel to open its page.

## Monitor pages

Each reading is drawn as a machine that changes with your system. Every page has the current
value, charts, and a strip of details along the bottom.

| Page | Illustration | Shows |
|---|---|---|
| **CPU** | A boiler: flames = total load, one piston per core, pressure dial = clock | load, per-core bars, clock, load average, temperature, uptime |
| **Memory** | An ink tank; swap drips into a bucket | used, free, swap |
| **Disks** | A filing cabinet; a drawer slides out while its disk works | space per disk, read and write speed |
| **Network** | A radio tower; rings show traffic | download and upload |
| **Temperatures** | A rack of thermometers grouped by part | CPU, SSD, RAM, board |
| **Battery** | A power cell | charge, health, cycles, power draw |
| **GPU** | Graphics cards; a switched-off one sleeps | clock, usage, video memory |
| **Fans** | A box fan | speed, or a note when the firmware hides fans |

When a reading can't be measured, Ember shows `--` instead of a made-up number.

![CPU, memory, disks, network](https://raw.githubusercontent.com/n1th1n-19/ember/main/assets/screenshots/dark/grid-cpu-memory-disks-network.png)

## Processes

Every running program with CPU, memory, user and priority. Search by name, command or PID;
sort by CPU, memory or name. Click a row to **End**, **Kill**, **Pause**, **Resume** or change its
priority. Programs owned by other users ask for your password.

## Services

Your user services and the system's services. Start, stop, restart, and choose whether they
start at boot. System services ask for your password.

## Control

- **Power profile**: Battery, Balanced, Performance (needs system76-power)
- **Graphics mode**: integrated, hybrid, NVIDIA, compute (takes effect after a restart)
- **Battery charge limit**, where the laptop allows it
- **CPU**: governor, turbo boost, maximum performance
- **Fans**: Quiet, Normal or Max, where the firmware allows it

CPU and fan changes ask for your password.

## Apps

Every installed app from APT, Flatpak, Snap, AppImage, hand-made launchers, cargo, npm and
bun, with icons, sizes and versions. Filter by source, search, sort by size.

Select an app to:
- **Uninstall**: shows what will be removed and the matching command first. APT removals are
  checked with a dry run; anything that would remove part of the system is refused.
- **Hide from launcher** (or **Disable** for snaps), and undo it later.
- **Copy command**, to run it yourself in a terminal.

## Quick panel

Everything the COSMIC panel applets do, on one page: clock and calendar, sound, Bluetooth,
network and Wi-Fi, power and brightness, now playing, Do Not Disturb, tiling, keep awake and
the session menu. See [Panel applets](Panel-Applets) for details on each.

## Settings

See [Settings](Settings).
