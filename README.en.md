# Server Monitor

[🇫🇷 Français](README.md) · 🇬🇧 English

**Watch your servers from your Mac's menu bar, without installing anything on them.**

Server Monitor is a native macOS app that connects to your machines over SSH, reads their status every few seconds and alerts you as soon as something goes wrong. No agent, no service, no account: everything stays between your Mac and your servers.

[**Download the latest version**](../../releases/latest)

![Server overview: processor, memory, storage, Docker, network and websites](images/en/01-vue-ensemble.png)

*The screenshots show the French interface; the app switches to English automatically on a Mac that isn't set to French.*

The latest important changes are listed in [What's new](WHATS-NEW.md).

## Overview

**A server at a glance**: live gauges, charts, disk and website status.

![Overview of an O2Switch shared hosting account](images/en/07-o2switch-vue-ensemble.png)

**Websites, SSL certificates and hosting**: availability, response time, certificate expiry, Docker disk usage.

![Websites, SSL certificates and Docker space](images/en/02-sites-hebergement.png)

**Shared hosting (cPanel)**: disk space, bandwidth and databases.

![cPanel hosting and databases](images/en/06-o2switch-hebergement.png)

**Docker**: containers grouped by project, resources used, start, stop and logs.

![Docker containers](images/en/03-docker.png)

**Processes**: the biggest consumers of processor and memory.

![Process list](images/en/04-processus.png)

**ComfyUI machine**: GPU load and temperature, video memory, processor, generation queue.

![Monitoring a ComfyUI machine](images/en/08-comfyui.png)

**Settings**: what each server displays, its address, the websites to watch.

![Server settings](images/en/05-reglages.png)

## What the app monitors

- **Processor, memory, disks, network and latency**, with live gauges and 24-hour charts.
- **Several servers at once**: Mac, Linux, FreeBSD / TrueNAS and NAS, including cPanel shared hosting (such as O2Switch).
- **Disk health**: SMART readings and RAID volume status, when the machine exposes them.
- **Docker**: container list, status and resources used, plus the size of the databases they host.
- **Databases**: MySQL / MariaDB, PostgreSQL, MongoDB, ClickHouse, SQL Server and Redis, in a container, installed directly on the server, or on shared hosting.
- **Windows machines** running ComfyUI.
- **Websites**: availability, response time and detected language (PHP, Python, Node.js…), including for Docker containers.

## Built to run in the background

- **Menu bar**: the status of all your servers at a glance, without opening a window.
- **Energy-saving mode**: with no window open, measurements are spaced out (15 s by default, adjustable) for about 1 % CPU. Alerts stay active.
- **Alert notifications** when a server stops responding or an indicator becomes worrying.
- **24 hours of history kept**, even if you close the app. A grey line clearly marks the periods when nothing was measured (app closed, Mac asleep).
- **Built-in updates**: the app checks here for a new version and installs it in one click.
- **Dock icon your way**: always, never, or only when a window is open.
- **English or French**: the app follows the system language (French on a French Mac, English otherwise), or can be set by hand in *General Settings › Language*.

## Installation

1. Download `Server-Monitor-x.y.z.zip` from the [latest release](../../releases/latest) and unzip it.
2. Drag **Server Monitor.app** into the **Applications** folder.
3. The first time, **right-click › Open** (the app isn't notarized by Apple yet). If macOS still blocks it, go to *System Settings › Privacy & Security* and click **Open Anyway**.

Requirements: macOS 13 or later (Apple silicon or Intel Mac).

📄 An [illustrated PDF guide](Server-Monitor-Installation-EN.pdf) (also [in French](Server-Monitor-Installation.pdf)) covers these steps, with the messages macOS may show.

## Getting started

1. On the machine you want to monitor, turn on SSH access (on a Mac: *System Settings › General › Sharing › Remote Login*).
2. In Server Monitor, open the settings and add the server: address and account name.
3. Click **Install key…**: the app creates a dedicated key and installs it on the server, so you never type a password again. If password login is disabled (cloud servers, for example), click **Copy my public key** instead and paste it into `~/.ssh/authorized_keys` or into your host's console.
4. Click **Test connection**.

Alerts only work while the app is open and your Mac is awake.

## Privacy

The app only contacts your own servers, and GitHub to check for updates. It sends no data to any third party.

## Updates

Versions are numbered `0.2.1`, `0.2.2`, `0.3.0`… Each version is published in this repository's [releases](../../releases). In the app, *General Settings › Updates* lets you check by hand or turn off the automatic check.

---

This repository only contains the downloadable versions of the app. The examples in the screenshots use fictional names.
