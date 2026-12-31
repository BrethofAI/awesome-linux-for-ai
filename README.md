# awesome-linux-for-ai

> Curated tier list of Linux distros, ranked specifically for **running local AI on your own hardware in 2026** — NVIDIA driver currency, CUDA / ROCm ergonomics, kernel cadence, btrfs / snapshot safety. Not a general-purpose desktop list.

Maintained by [Brethof AI](https://brethof.ai). Companion to Nova's
episode 2 — **[Best OS for Local AI in 2026](https://brethof.ai/nova/ep-002-best-os-local-ai/)** —
which is the long-form video version of this list. Watch the episode
for the editorial argument; use this list as the at-a-glance reference.

## Why this list exists

Every "best Linux for AI" article in 2026 still says "Ubuntu, because
that's what the tutorials assume." That was true in 2022. In 2026 the
tutorials are written by AI agents, and three things decide an AI
workstation.

**The newest drivers and kernel, fast.** In September 2026 CachyOS ran
kernel 7.2 and packaged NVIDIA's new 615 driver the day after it was
released; Ubuntu 26.04 LTS sat on kernel 7.0 and the older 595 driver
line.

**One command, not a guide.** `pacman -S docker`.
`pacman -S nvidia-container-toolkit`. `pacman -S cuda python-pytorch-cuda
ollama-cuda`. On Ubuntu, Docker's own guide tells you to remove Ubuntu's
Docker packages first, then runs eight commands to add Docker's key and
repository; NVIDIA's container toolkit isn't in Ubuntu 26.04 LTS's
repositories at all — five more commands to add NVIDIA's. And
`apt install firefox` hands you a snap.

**Snapshots of everything, automatically.** Every update on CachyOS takes
a btrfs snapshot first, and the Limine boot menu lists them: if a driver
update breaks something, reboot into yesterday's system. Ubuntu installs
onto ext4 with GRUB — there is nothing to go back to.

This list ranks distros by **the things that actually matter for
running models on your own GPU**:

- How fast does the NVIDIA driver land after a release?
- What's the kernel currency, and does it match the cards on the market?
- Does CUDA install in one command, or does it install in a weekend?
- Are containers + the NVIDIA Container Toolkit a first-class path?
- Is there btrfs + snapshots to roll back a broken driver update?
- Is the desktop usable for the other 90% of your time at the machine?

**Where is Ubuntu Desktop?** Not here. Ubuntu Server is our pick for a
server; the desktop edition is not a pick for anything. Nova's episode has
the long argument for moving off it.

## Inclusion rules

To be on the list:

- A distro a real person could install on a real AI workstation in 2026.
- Active maintenance — a release, point release, or kernel rebase in
  the last 12 months.
- A real artefact (not a "coming soon" landing page).
- The best of the best at its job. Working, popular or well known is not
  enough. The one entry marked 🔴 is here as a warning.

## How to read it

- **🟢 The best.** The one to install: CachyOS on a desktop, Ubuntu Server
  on a server.
- **🟡 The runners-up.** Excellent, with trade-offs. The entry says which.
- **🔵 For one special job.** Good at that, and not for an AI workstation.
- **🔴 Not our pick.** Often recommended elsewhere, and why we don't.

The pills on each entry carry the specific reasons.

<!-- LIST:START -->
## Contents

- [Desktop: the best](#desktop-the-best) (1)
- [Desktop: the runners-up](#desktop-the-runners-up) (3)
- [Server: the best](#server-the-best) (1)
- [For one special job](#for-one-special-job) (3)
- [Not our pick, and why](#not-our-pick-and-why) (1)

<!-- The list below is generated from entries/*.yaml by scripts/gen_awesome_readme.py. Edit the YAML, not this section. -->

## Desktop: the best

One entry, because there is no contest. Drivers, upkeep, installing software, coming from Windows: take any of them and CachyOS wins it. If you only read one part of this list, read this one.

- **[CachyOS](https://cachyos.org)** — 🟢 Best desktop · Best first Linux after Windows · NVIDIA drivers within a day · AutoFDO + Propeller kernel · x86-64-v3 packages · btrfs snapshots by default · pacman + paru · KDE polish  
  The best desktop Linux there is, and nobody else wins a single round against it: not on drivers, not on upkeep, not on installing software, and not as the first Linux for somebody coming from Windows. People said for years that a Linux desktop like this could not be done, and CachyOS did it. NVIDIA drivers land within about a day (615.71.09: NVIDIA release 2026-09-09, CachyOS package 2026-09-10, in the repos 2026-09-11). The linux-cachyos kernel is tuned (EEVDF, Clang LTO, AutoFDO/Propeller by default; BORE one package away in linux-cachyos-bore), the packages are compiled for modern processors (x86-64-v3, LTO, PGO, BOLT), and btrfs snapshots are on by default, so a bad update is undone from the Limine boot menu in 30 seconds. The whole Arch wiki applies. Gaming and AI are both first-class. Also Nova's pick for local AI in 2026.

## Desktop: the runners-up

Very good, and each asks something of you that CachyOS doesn't. Pop!_OS works out of the box with the NVIDIA driver included, on an older base. Omarchy is Arch with the setup done, coding agents and local models included, a month behind Arch by default. Plain Arch has the newest packages and the best wiki in Linux, if you are happy to configure the machine yourself.

- **[Pop!_OS (COSMIC)](https://system76.com/pop)** — 🟡 LTS base, arrives late · COSMIC desktop · Rust DE · No snap (Flatpak) · NVIDIA ISO · Own kernel + driver · Ubuntu 26.04 base  
  System76's Pop!_OS with the COSMIC desktop — Rust-based, the only fully from-scratch desktop project in this category. COSMIC went stable with Pop!_OS 24.04 LTS on 2025-12-11, and Pop!_OS 26.04 LTS followed on 2026-11-24. System76 strips snap (Flatpak is the default), ships a dedicated NVIDIA ISO with the proprietary driver preinstalled, and carries its own kernel and driver on top of the base. The price is the base: an Ubuntu LTS with the older packages that brings, and the 26.04 release came seven months after Ubuntu 26.04 itself.
- **[Omarchy](https://omarchy.org)** — 🟡 Stable runs a month behind Arch · Arch base · Hyprland · 20+ coding agents packaged · Local models built in · DGX Spark / RTX Spark images · Snapshot on every update  
  Arch with the setup already done, by DHH, and the distro built most openly around AI agents. Launchers for more than twenty coding agents (Claude Code, Codex, OpenCode, Pi, Qwen Code and others), each new release packaged within the hour. Since 4.6 (2026-12-02) those agents can run on a model on your own machine: `omarchy models list` shows what fits your hardware, and the NVIDIA container toolkit comes installed on NVIDIA machines. There are images for the DGX Spark and RTX Spark too. Every update takes a snapshot you can boot back into. What it costs you: the stable channel runs a month behind Arch, so new NVIDIA drivers arrive later than on CachyOS, unless you switch to the edge channel. And the desktop is Hyprland, driven from the keyboard, with DHH's choices made for you: you like that or you don't.
- **[Arch Linux](https://archlinux.org)** — 🟡 Setup ritual · Rolling · AUR · Maximum transparency · Best wiki in Linux · pacman  
  Vanilla Arch. The 2020-era "breaks every Tuesday" reputation is outdated in 2026. Setup is a project, not an install — but configure everything yourself and you get maximum transparency, current packages, and the best wiki in Linux. AUR has a recipe for every CUDA / NVIDIA / ROCm release.

## Server: the best

A machine in the corner or in a data centre, with no desktop on it. Different job, different winner.

- **[Ubuntu Server 26.04 LTS](https://ubuntu.com/server)** — 🟢 Best server · Free · Five years of updates · Most guides written for it · Not the desktop edition  
  The best server Linux at the moment, and it is free. An LTS release gets five years of security updates, and nearly every guide for CUDA, Docker or a model server is written for it first, so the answer to your problem already exists. On a server nothing that ruins the desktop edition gets in your way. Ubuntu Desktop is not on this list: it forces snap on you (`apt install firefox` hands you one), ships NVIDIA drivers late (the 615 branch, out since 2026-09-09, had only reached -proposed by 2026-09-29), and advertises Ubuntu Pro in your terminal.

## For one special job

Not for your AI workstation. Each is here for one thing it does better than the rest, or, in Mint's case, because we still like it.

- **[NixOS 26.11](https://nixos.org)** — 🔵 Best for identical machines · NixOS 26.11 · Reproducible (flakes) · Steep Nix learning curve · Fleet-friendly · Genius + unpaid labour  
  Reproducibility gold standard — pin your CUDA version, kernel, and PyTorch build in a flake; your colleague clones the flake and gets the identical environment six months later. But: Nix language is a math proof, flakes still "experimental" after years, your Bluetooth headset becomes a packaging project, your bank's .deb installer becomes a packaging project. For places where every machine must be provably the same, a bank for example. Not for a single desktop.
- **[Debian 13 (Trixie)](https://debian.org)** — 🔵 Set it up once, leave it alone · Better desktop than Ubuntu · Debian 13 Trixie · No upsell · Old NVIDIA driver · DKMS dance · 2-yr stable cycle  
  The steady one: conservative, runs for years, and a more honest desktop than Ubuntu, because nobody is selling you anything on it. Not for an AI desktop, though: NVIDIA drivers live in non-free + contrib; DKMS silently fails unless you install kernel-headers first; stable and backports both still ship the 550.163.01 driver (`550.163.01-4~bpo13+1`), and it fails to build against the 7.2 kernel now in trixie-backports (Debian bug #1148283, 2026-09-18). A new stable release comes every two years, so the packages are old.
- **[Linux Mint 27](https://linuxmint.com)** — 🔵 Soft spot · Cinnamon · No snap · Ubuntu 26.04 LTS base · Supported until 2031 · Drivers arrive late  
  Our soft spot. Mint was one of the first Linuxes we spent a long time on, and we still like its interface: Cinnamon is calm, familiar and stays out of your way, and Mint refuses snap. We think it has gone in the wrong direction since, and CachyOS is now the better first Linux. Mint 27 "Adrien" came out in December 2026 on the Ubuntu 26.04 base and is supported until 2031, so drivers and kernel follow Ubuntu LTS and arrive late for new cards.

## Not our pick, and why

Everybody will recommend it to you, so here is why we don't.

- **[Fedora Workstation 45](https://fedoraproject.org/workstation)** — 🔴 Breaks too often · Fedora 45 · Red Hat's test field · SELinux friction · NVIDIA via RPMFusion  
  It would be great if Red Hat didn't use it as the test field for everything it is working on. New desktop technology lands here first (Wayland, PipeWire, HDR), and so does the breakage: a new release every six months, and upgrades that break things too often. For AI work it adds its own friction: SELinux blocks containers and mounts, and NVIDIA needs RPMFusion, signed kernel modules and a reboot dance.

<!-- LIST:END -->

## Related work

- **[awesome-local-ai](https://github.com/BrethofAI/awesome-local-ai)** — Local-first AI tools (runtimes, chat apps, agents) that will live on these distros.
- **[awesome-private-ai](https://github.com/BrethofAI/awesome-private-ai)** — Privacy-respecting AI more broadly.
- **[awesome-mcp-servers](https://github.com/BrethofAI/awesome-mcp-servers)** — MCP servers that sit happily next to a local LLM.
- **[awesome-llms-txt](https://github.com/BrethofAI/awesome-llms-txt)** — Tools that publish `llms.txt` for agent discovery.

## Watch the episode

The companion video — **[Nova ep 002: Best OS for Local AI in 2026](https://brethof.ai/nova/ep-002-best-os-local-ai/)** — has the long-form pros / cons walkthrough per distro, the catchphrases, and the editorial argument. This README is the short reference; the episode is the argument.

## Contributing

A tool is here because it is the best of the best at its job, and for no
other reason. We leave out what is merely fine, and we take out what has been
overtaken. Nobody can pay for a place.

**You use something great that is missing?** Open an issue with its link and
tell us what makes it better than the ones here. For a distro, say why it matters
for AI work in particular (drivers, kernel, CUDA path), with a link for each
fact. Mistakes and dead links are welcome as issues too.
Entries live as one YAML file each under `entries/`; this README is
generated from them.

**You made the tool?** This list is our own choice, so we don't take
submissions from makers here. Your place is with our two sister projects,
which are open to every working product: add it to
[The Global Almanac](https://theglobalalmanac.com/), the catalog, and
launch it on [Debut Week](https://debutweek.com/submit/), where new software
starts every Monday.

## License

[MIT](LICENSE).

---

Maintained by **[Brethof AI](https://brethof.ai)** — local-first AI tools for people who take their hardware seriously.
