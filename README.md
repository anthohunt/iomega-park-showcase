# Iomega park

**Idle school PCs, pooled like a small private cloud and lent to AI coding agents that build virtual reality content.**

**English** · [Français](README.fr.md) · [![Status of the showcase checks workflow](https://github.com/anthohunt/iomega-park-showcase/actions/workflows/checks.yml/badge.svg)](https://github.com/anthohunt/iomega-park-showcase/actions/workflows/checks.yml)

![Illustration of the park: two administrators' laptops, the coordination tower and its agent, five workstations each with an agent and its tools, Git branches, the servers and eight VR headsets, all linked by lines](docs/park.webp)

*Illustration, not a screenshot. The real screens follow.*

![Screen recording of the real park dashboard: the workstations with their live load, one workstation opened with its processor, memory and 24-hour history, then the interactive architecture mockup with three journeys highlighted](docs/demo.webp)

*Recording of the real dashboard (interface in French) and of the project's interactive mockup. Screens and people's names are blurred.*

<details>
<summary>Recording with the mockup in French</summary>

![Same screen recording with the mockup shown in French](docs/demo.fr.webp)

</details>

> **Showcase repository.** The code, the machines and their data are private. This repository holds the description, real screenshots and the architecture diagram; there is nothing to install or run.

## The problem

An engineering school's virtual reality room has desktop PCs that sit idle between classes, and a fleet of Meta Quest headsets. Building a VR app (Unity builds, 3D assets, tests on a headset) needs powerful machines for hours. The park lends these idle PCs to AI coding agents: the work runs in the background, and people keep priority in the room.

## What the park does

- **Lends workstations.** A park manager, an agent session that is always on, lends a workstation to each agent and records who works where.
- **Runs agents.** Claude Code agents build and test HITeC, the school's VR training app for industrial-engineering courses, in Unity, make 3D assets in Blender and push to Git from the workstation.
- **Shows every workstation live.** State, screen, processor, memory, GPU and disks every 2 seconds, with a 30-day history at one reading per minute.
- **Gives people priority.** When the room is booked in the calendar, the workstation people use is closed to agents from one hour before to one hour after. Each agent removes its working copies when it is done.
- **Ships to the headsets.** A merge request into `develop` runs the tests on the workstations, then a test build goes to the headsets through Horizon Managed Services (HMS), Meta's console for managed headsets. Only people merge `develop` into `master`, after a shared trial.
- **Closes the loop.** A tester records a video in the headset; the video and the app's logs come back through [QuestFleet](https://github.com/anthohunt/questfleet-showcase), an agent fixes the issue, and a new test build goes out.

![The real park dashboard cropped to two workstations marked free, each with its blurred screen and its processor, memory, GPU and disk gauges](docs/dashboard.webp)

![The history of one workstation over 24 hours: its mode, then processor, memory, GPU and disk activity](docs/post-history.webp)

## Architecture

![Architecture: the administrator asks the park manager for work (1); the manager lends a PC and starts agents (2); agents commit and open a merge request into develop (3); develop sends a test build to the eight headsets (4); video and logs come back to the workstations through QuestFleet (5); develop goes into master after a shared trial (6), and master is released to the headsets (7). A control server reads metrics from the workstations.](docs/architecture.svg)

<details>
<summary>Diagram in French</summary>

![Architecture du parc en français, mêmes étapes numérotées de 1 à 7](docs/architecture.fr.svg)

</details>

- **Workstations**: ordinary Windows desktops (for example a Core i7-10700K, an RTX 2080 Super and 32 GB of RAM) with Unity, Blender, Node.js, Git and Claude Code. The same tool list is applied to each of them every night.
- **Coordination**: the park manager runs on a school server and restarts automatically if it stops. A control server hosts the dashboard (Python, SQLite for the history), the nightly health checks and the cleanup.
- **Network**: Tailscale; workstations are reached by SSH only.
- **Git and CI**: GitLab, with a CI runner on the workstations. Each developer works on a personal branch; `develop` is the shared test branch, `master` is production.
- **Headsets**: Meta Quest headsets managed in HMS, with a test channel and a production channel.

![The project's interactive mockup in English, upper part: the feedback-loop journey highlights the people, the workstations, the VR code and the Git branch it goes through, with the mockup's own flow numbers; names and internal details are blurred](docs/mockup.webp)

*The interactive mockup that documents the park, upper part: each journey lights up the blocks and flows it uses. It holds 87 user stories, including 29 on security, 26 on accessibility and 16 on speed.*

## Status and limits

- **In use** since September 2026 for the school's VR app: five workstations and the room's eight headsets.
- **Slow builds on ordinary PCs**: a Unity build of the app took about 20 minutes on a workstation, about 80 minutes the first time (measured on 26 November 2026).
- **Rules, not locks.** Agents follow written park rules (which files and processes they may touch, when to leave a workstation); most are not enforced technically.

## Author

Designed and built by **Anthony Hunt** · [Website](https://ingevision.cloud/?lang=en) · [LinkedIn](https://www.linkedin.com/in/anthony-hunt-3948a9196/) · [GitHub](https://github.com/anthohunt)

© 2026 Anthony Hunt. All rights reserved: text, images and diagram may not be reused without permission.
