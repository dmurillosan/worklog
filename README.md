# Worklog: one connected record of my homelab

A self-hosted web app I built that connects the machines in my homelab and documents the work done across them, as a searchable timeline and a live map of the lab.

![Overview with totals, project cards and the latest work entries](screenshots/01-overview.png)
*The overview: totals across the lab, one card per project, and the latest work on the right. (Titles reworded.)*

## Overview

My homelab is spread over two Proxmox nodes, more than a dozen containers and VMs, and a few machines outside the cluster. Work on one part often touches another, and after a few weeks I could no longer answer simple questions like "when did I change that reverse proxy, and what exactly was done?". Worklog answers them. A small client on each connected machine sends in what was done there: the goal, the outcome, the commands and the file edits. The server works out which container, VM or service each piece of work touched and presents it as an overview, a timeline, a history per project and a map.

It is a private tool, reachable only over my Tailscale network. In the screenshots below, entry titles and labels are reworded and private addresses are masked.

This repository holds the documentation and pictures. The source code is not included.

## Architecture

```mermaid
flowchart LR
  subgraph machines["Connected machines"]
    client["Worklog client<br/>goal, outcome, commands, edits"]
  end
  client -->|"entries + hourly heartbeat"| server
  subgraph lxc["LXC 117, Brazilnode2 (Tailscale-only)"]
    server["ASGI app (uvicorn)<br/>assigns the guest / service touched"]
    db[("SQLite WAL<br/>+ FTS5 search")]
    poll["Every 5 min:<br/>reads Homepage + tailscale status"]
    server --> db
    poll --> server
  end
  server --> views["Overview, timeline,<br/>per-project history, map"]
```

*Each machine reports what was done there; the server works out which container, VM or service it touched and records how it decided, so wrong guesses can be traced and corrected.*

## Walkthrough

### Overview: what has been worked on

*Pictured at the top of this page.*

The top row counts work entries, sessions, projects, file edits and commands. Each project card shows how many entries it has, since when, how many file edits (±) and shell commands ($) went into it, and a small activity chart. Projects are sorted by most recent work, so the top left is always what was touched last. The mission log on the right is the newest slice of the timeline.

### The map: how the lab connects

![2D map with both Proxmox nodes, their guests and services, the Tailnet hub and two remote servers](screenshots/02-map-2d.png)
*The 2D map: both Proxmox nodes with their containers and VMs, the Tailnet hub at the top, and the two remote servers with their apps on the right. (Tailscale addresses replaced.)*

The map is generated, not drawn by hand. Guests are grouped under their Proxmox node, together with the services that were worked on. Remote servers come from my [Homepage](https://github.com/dmurillosan/homelab/tree/main/self-hosted-apps/homepage) dashboard: Worklog re-reads its list every five minutes and checks each remote app, so an app that stops answering turns red.

Bigger nodes have had more work, and brighter ones were worked on more recently. Pink lines join guests that were changed in the same piece of work, which shows how the parts of the lab depend on each other. The Tailnet hub shows how many of my devices are online. There are filters for time range, services and idle guests, and the same map can be shown as a 3D scene.

![The same map as a 3D scene: glowing nodes for the Proxmox hosts, their containers and VMs and the services worked on, the Tailnet hub at the centre, and the remote servers, joined by lines for work done together](screenshots/03-map-3d.png)
*The same data as a 3D scene, rendered in the browser with WebGL. Node size still grows with how much work a part has had and glow with how recently; the pink lines join guests changed in the same piece of work, and the Tailnet hub sits at the centre. (Tailscale addresses replaced.)*

![The Homepage container selected on the map, with its linked guests highlighted and its recent work in the side panel](screenshots/04-map-target.png)
*Clicking a guest highlights everything it was worked on together with and lists its recent work. (Titles reworded.)*

### Timeline of the work

![Timeline for one day with time, machine, title, project tags and counts](screenshots/05-timeline.png)
*One day in the timeline: a wrong address fixed on Homepage, a speaker connected to Home Assistant, and network devices identified in NetAlertX. (Titles reworded.)*

Each row shows the time, the machine the work was done from, the projects and services it touched, and how many edits and commands it took. The tags come from what was actually done: a command run inside a container tags the entry with that guest's name and ID, and edited files are listed by name. One entry can touch several projects at once. The timeline can be filtered by text, project and machine.

### One entry in detail

![Entry detail page with the objective, the outcome and the action log](screenshots/06-entry-detail.png)
*One piece of work from start to finish: naming every known device in NetAlertX, with the result and the steps behind it. (Text shortened and addresses replaced.)*

Each entry has its own page with the objective, the outcome and the action log. Every command and edit is listed with a short description and can be expanded to the full command or diff. Previous and next links walk through the session, and an entry filed under the wrong project can be moved by hand.

### Connected machines

![Machines table with logging status, last check-in, last log, sessions, entries, client version and OS](screenshots/07-machines.png)
*Every connected machine: whether it is logging, when it last checked in and sent a log, and its session and entry counts. (Labels reworded, system versions hidden.)*

Each machine checks in every hour and sends its log after each piece of work. Machines marked "ready" are connected but have nothing to log yet. A red dot marks a machine that has not checked in for seven days.

A new machine joins with a one-line installer over Tailscale. It sets up the client, sends a test check-in and uploads the machine's earlier history in the background. The client removes the API keys, tokens and passwords it recognizes before sending. It cannot catch every one, which is one reason the app stays private. If the server is unreachable, logs wait on the machine and go out later.

## How it works

- **Host:** LXC 117 `worklog` on node Brazilnode2. Unprivileged Debian 13 container, 2 vCPU, 1 GB RAM, 8 GB disk, starts on boot.
- **Server:** a Python ASGI app (`app.main:app`) under uvicorn, in a venv in `/opt/worklog`. It listens only on localhost and runs as a dedicated `worklog` user under a hardened systemd unit (`NoNewPrivileges`, `ProtectSystem=strict`, `PrivateTmp`, write access only to `/var/lib/worklog`).
- **Exposure:** `tailscaled` runs in the container (with `/dev/net/tun` passed through) and Tailscale Serve publishes the app over HTTPS on the tailnet only. It is not reachable from the LAN or the internet.
- **Storage:** SQLite in WAL mode, with tables for machines, projects, sessions, work entries, actions, the guests and services they touched, and per-project notes, plus an FTS5 index for full-text search.
- **Project assignment:** projects are tied to anchors such as a guest ID, a folder or a machine name. Each entry records how its project was chosen, so wrong guesses can be traced and corrected.
- **Remote servers:** every five minutes the server reads Homepage's service list and `tailscale status`, records each remote machine and app, and checks whether the app answers.
- **Client:** a small Python client on each machine. An hourly systemd timer sends a heartbeat.
- **Backups:** a nightly systemd timer runs `backup.sh`, which takes a consistent `sqlite3 .backup`, gzips it and keeps 30 days.

## Tech stack

Python 3.13 · uvicorn (ASGI) · SQLite (WAL, FTS5) · Cytoscape.js (2D map) and a 3D force-graph view · Tailscale Serve · systemd services and timers · Debian 13 LXC on Proxmox VE
