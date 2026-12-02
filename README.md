# Iomega park

**Reused school PCs, run like a small private cloud, where AI coding agents build virtual reality content.**

**English** · [Français](README.fr.md)

![Illustration of the park: two administrators' laptops, the coordination tower and its agent, five desktop posts each with an agent and its tools, Git branches, the servers and eight VR headsets, all linked by lines](docs/park.webp)

*Illustration of the park, not a screenshot. The real screens follow.*

![Screen recording of the real park dashboard: the posts with their live load, one post opened with its processor, memory and 24-hour history, then the interactive architecture mockup with a journey highlighted](docs/demo.webp)

*Screen recording of the real dashboard and of the project's interactive mockup. Post screens and people's names are blurred; the dashboard interface is in French.*

<details>
<summary>Recording with the mockup in French</summary>

![Same screen recording with the mockup shown in French](docs/demo.fr.webp)

</details>

> **Showcase repository.** The code, the machines and their data are private. This repository holds the description, real screenshots and the architecture diagram; there is nothing to install or run.

## The problem

An engineering school's virtual reality room has desktop PCs that sit idle between classes, and a fleet of Meta Quest headsets. Building a VR app (Unity builds, 3D assets, tests on a headset) needs powerful machines for hours. The park lends these idle posts to AI coding agents, so the work runs in the background while people keep priority in the room.

## What the park does

- **Lends posts.** A park manager, an agent session that is always on, lends a post to each agent and records who works where. Posts are reached by SSH over a private Tailscale network.
- **Runs agents.** Claude Code agents build and test the school's VR training app (HITeC) in Unity, make 3D assets in Blender and push to Git from the post. Every post has the same tools, synced every night.
- **Shows every post live.** A dashboard shows each post's state, screen, processor, memory, GPU and disks every 2 seconds, with a history kept 30 days (one reading per minute).
- **Gives people priority.** When the room is booked in the calendar, the post people use is closed to agents from one hour before to one hour after. Each agent removes its working copies when it is done.
- **Ships to the headsets.** A merge request into `develop` runs the tests on the posts, then a test build goes to the headsets through Meta's managed-headset console (HMS). Only people merge `develop` into `master`, after a shared trial on headsets.
- **Closes the loop.** A tester records a video in the headset; the headset's video and logs come back through [QuestFleet](https://github.com/anthohunt/questfleet-showcase), an agent fixes the issue on a post, and a new test build goes out.

![The real park dashboard: five posts marked free, each with its blurred screen and its processor, memory, GPU and disk gauges](docs/dashboard.webp)

*The park dashboard. Screens are blurred.*

![The detail of one post: processor, memory, disks, network and GPU on the left, and its 24-hour history of processor, memory, GPU and disk activity](docs/post-history.webp)

*One post opened: live load and 24-hour history.*

## Architecture

![Architecture: the administrator asks the park manager for work (1); the manager lends a post and starts agents (2); agents commit and open a merge request into develop (3); develop sends a test build to the eight headsets (4); video and logs come back from the headsets to the posts (5); develop goes into master after a shared trial (6), and master is released to the headsets (7). A control server reads live metrics from the posts.](docs/architecture.svg)

<details>
<summary>Diagram in French</summary>

![Architecture du parc en français, mêmes étapes numérotées de 1 à 7](docs/architecture.fr.svg)

</details>

- **Posts**: ordinary Windows desktops (for example a Core i7-10700K, an RTX 2080 Super and 32 GB of RAM) with Unity, Blender, Node.js, Git and Claude Code. The same tool list is applied to every post each night.
- **Coordination**: the park manager runs on a school server and is restarted automatically if it stops. A control server hosts the dashboard (Python, SQLite for the history), the nightly health checks and the cleanup of the posts.
- **Network**: Tailscale; posts are reached by SSH only.
- **Git and CI**: GitLab, with a CI runner on the posts. Each developer works on a personal branch; `develop` is the shared test branch, `master` is production.
- **Headsets**: eight Meta Quest headsets managed in HMS, with a test channel and a production channel.

![The project's interactive mockup in English: the feedback-loop journey highlights the people, the posts, the VR code and the Git branches it goes through, with numbered flows; names and machine identifiers are blurred](docs/mockup.webp)

*The interactive mockup that documents the park: each journey lights up the blocks and numbered flows it uses. It lists 87 user stories, including 29 on security, 26 on accessibility and 16 on speed.*

## Status and limits

- **In daily use** since autumn 2026 for the school's VR app: five posts, eight headsets.
- **Builds are slow on ordinary PCs**: a Unity build of the app takes about 20 minutes on a post, about 80 minutes the first time.
- **Rules, not locks.** Agents follow written park rules (which files and processes they may touch, when to leave a post); most are not enforced technically.

## Author

Designed and built by **Anthony Hunt** · [Website](https://ingevision.cloud/?lang=en) · [LinkedIn](https://www.linkedin.com/in/anthony-hunt-3948a9196/) · [GitHub](https://github.com/anthohunt)

© 2026 Anthony Hunt. All rights reserved: text, images and diagram may not be reused without permission.
