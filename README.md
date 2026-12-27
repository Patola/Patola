# Hi, I'm Patola

**Linux gamer · VR enthusiast · 3D maker · open source addict**

I'm an enthusiast of Linux and games, especially virtual reality games, with
a long history of contributions to free and open source software.

More recently I got acquainted with LLMs in software development, and I've come to
embrace them fully: several of my projects are LLM-assisted, and some are
plainly vibecoded. However, that doesn't make them "slop", or lazily done. On the contrary: not
micromanaging the code (especially boilerplate, which I hate) leaves me much
more time for what really matters: the design, maintenance, bug fixing,
user interface, packaging and so on. I make every one of them with the utmost
care and love.

All of them, without exception, are free and open source: I truly believe
it's the only ethical way to make software. And most of them are Linux-only,
because I think proprietary operating systems are a scourge on the computing
world, something that corrupted and tainted the trajectory of computer science
which would be much better today without them. That's why my projects try to avoid
incentivizing the use of these systems.

## My projects on GitHub

| Project | What it is | Built with | License | Activity | Status / how I got here | It's also on |
|---|---|---|---|---|---|---|
| [**X4VRMOD**](https://github.com/Patola/X4VRMOD) | A VR mod for X4: Foundations on Linux | C++ | GPL-3.0 | ![release](https://img.shields.io/github/v/release/Patola/X4VRMOD?label=release) ![stars](https://img.shields.io/github/stars/Patola/X4VRMOD?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Patola/X4VRMOD?label=updated) | It's my favorite game. It didn't have VR. I made a very performant VR mod for it. | AUR (Arch User Repositories) |
| [**JKXRL**](https://github.com/Patola/JKXRL) | Jedi Knight games on OpenXR headsets, Linux-only, with Vulkan and SDL3; a fork of Team Beef's [JKXR](https://github.com/Team-Beef-Studios/JKXR) | C++ | GPL-2.0 | ![release](https://img.shields.io/github/v/release/Patola/JKXRL?label=release) ![stars](https://img.shields.io/github/stars/Patola/JKXRL?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Patola/JKXRL?label=updated) | JKXR didn't run on Linux via proton, so I ported it to Linux, then to Vulkan+SDL3, and now I'm finishing porting to Linux ARM64 (Steam Frame). Note that the Linux releases (arch packages) are already fully playable | … |
| [**vrturner**](https://github.com/Patola/vrturner) | A small utility for Linux VR that allows joystick turning in OpenXR and OpenVR games | Rust, Qt 6 | GPL-3.0 | ![release](https://img.shields.io/github/v/release/Patola/vrturner?label=release) ![stars](https://img.shields.io/github/stars/Patola/vrturner?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Patola/vrturner?label=updated) | I have 1000+ VR games on Steam, about 30% of them must have turning issues, so I've done an universal fixer for them | AUR (Arch User Repositories) |
| [**Proton Renegade**](https://github.com/Patola/Proton/tree/proton-renegade) | A fork of Valve's [Proton](https://github.com/ValveSoftware/Proton) that accepts renegade (e.g. LLM) patches | C++ | Proton's (mixed) | ![release](https://img.shields.io/github/v/release/Patola/Proton?label=release) ![stars](https://img.shields.io/github/stars/Patola/Proton?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Patola/Proton?label=updated) | Valve [rejected](https://github.com/ValveSoftware/Proton/pull/10463) a LLM-generated fix for Little Nightmares VR and [denied](https://github.com/ValveSoftware/Proton/pull/10463) further feedback on it, so with ~80 bug reports that went for years unattended, I decided to take matters in my own LLM hands | [**Yakuda Connect**](https://github.com/yakuda-stack/yakuda-connect/), an intuitive GUI for WiVRn |
| [**vigemtux**](https://github.com/Patola/vigemtux) | A drop-in replacement for [ViGEmBus](https://github.com/nefarius/ViGEmBus), a Windows-only driver that creates virtual game controllers, for Windows games and mods running on Wine/Proton | C | BSD-3-Clause | ![release](https://img.shields.io/github/v/release/Patola/vigemtux?label=release) ![stars](https://img.shields.io/github/stars/Patola/vigemtux?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Patola/vigemtux?label=updated) | Some VR mods turn the VR controllers into an Xbox controller through ViGEmBus, which can't run on Wine or Proton. So I made a driver that can, and the mods don't notice the difference | … |
| [**sc-controller-cc**](https://github.com/Patola/sc-controller-cc) | User-mode driver and GTK3 GUI for game controllers, including but not limited to the Steam Controller; coded by Claude Code | Python | GPL-2.0 | ![release](https://img.shields.io/github/v/release/Patola/sc-controller-cc?label=release) ![stars](https://img.shields.io/github/stars/Patola/sc-controller-cc?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Patola/sc-controller-cc?label=updated) | forked [sc-controller](https://github.com/C0rn3j/sc-controller) to add Steam Controller v2 support, ended up doing lots of bugfixing and maintenance (specially for other controllers) and decided to keep my own enhanced version, with resizeable windows and Qt instead of GTK3 | … |
| [**MotherVRL**](https://github.com/Patola/MotherVRL) | A fork of [MotherVR](https://github.com/Nibre/MotherVR) that brings this Alien: Isolation VR mod to Linux | Python | MIT (its patchers; the mod DLLs they edit are proprietary) | ![release](https://img.shields.io/github/v/release/Patola/MotherVRL?label=release) ![stars](https://img.shields.io/github/stars/Patola/MotherVRL?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Patola/MotherVRL?label=updated) | MotherVR didn't run on Linux, because the DLL checks for exe instead of doing something more neutral. I devised a patcher for it. Later I added GrandMotherVR support the same way | … |
| [**vrcrafter**](https://github.com/Patola/vrcrafter) | A VR mod for The Planet Crafter on Linux, done through a custom Proton | C#, C | MIT | ![stars](https://img.shields.io/github/stars/Patola/vrcrafter?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Patola/vrcrafter?label=updated) | Work in progress: It's an experiment, made in a weird and inefficient way on purpose: the mod uses a custom Proton to bridge bepinex instead of being through a regular extension. It's playable in VR but still in a rough state. There are no releases at this time and I don't even know how I will package it. | … |
| [**ebook**](https://github.com/Patola/ebook) | *Livro de Impressão 3D*: a book on 3D printing in Portuguese, written in AsciiDoc | AsciiDoc | CC BY-SA 4.0 | ![stars](https://img.shields.io/github/stars/Patola/ebook?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Patola/ebook?label=updated) | This is an older project, still took me months to create, 600+ PDF pages. Unfortunately nowadays I don't have a 3D printing/electronics/chemistry lab to be able to update and translate it. | … |

## My projects on GitLab

| Project | What it is | Built with | License | Activity | Status / how I got here | It's also on |
|---|---|---|---|---|---|---|
| [**ajudadora**](https://gitlab.com/linuxgamesbr/ajudadora) | A Telegram group companion bot with a personality: she mocks "bom dia" greetings, corrects Portuguese (and English) with configurable rules, drops sarcastic replies and deletes anonymous-channel spam | Python | GPL-2.0-or-later | ![stars](https://img.shields.io/gitlab/stars/linuxgamesbr/ajudadora?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/gitlab/last-commit/linuxgamesbr/ajudadora?label=updated) | It was an IRC bot which I originally started circa 1995. I decided to reimplement it for telegram. | … |
| [**Envision-WiVRn**](https://gitlab.com/linuxgamesbr/envision-wivrn) | A fork of [Envision](https://gitlab.com/gabmus/envision) that brings back WiVRn, which was removed from it | Rust | AGPL-3.0 | ![release](https://img.shields.io/gitlab/v/release/linuxgamesbr/envision-wivrn?label=release) ![stars](https://img.shields.io/gitlab/stars/linuxgamesbr/envision-wivrn?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/gitlab/last-commit/linuxgamesbr/envision-wivrn?label=updated) | Envision creators decided to drop wivrn support and I used it thoroughly, so I used LLM to restore, enhance and do other things for it (like Steam Frame support) | … |

## Collaborations

Projects that aren't mine, but that I contribute to.

| Project | What it is | Built with | License | Activity | What I do there | It's also on |
|---|---|---|---|---|---|---|
| [**WiVRn**](https://github.com/WiVRn/WiVRn) | Streams VR games wirelessly from a Linux computer to standalone headsets | C++ | GPL-3.0 | ![release](https://img.shields.io/github/v/release/WiVRn/WiVRn?label=release) ![stars](https://img.shields.io/github/stars/WiVRn/WiVRn?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/WiVRn/WiVRn?label=updated) | I have translated it to Brazilian Portuguese since 2025, manually, no LLMs involved | AUR (Arch User Repositories), Flathub |
| [**Cura**](https://github.com/Ultimaker/Cura) | UltiMaker's slicer, which prepares 3D models for 3D printing | Python, Qt 6 | LGPL-3.0 | ![release](https://img.shields.io/github/v/release/Ultimaker/Cura?label=release) ![stars](https://img.shields.io/github/stars/Ultimaker/Cura?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/Ultimaker/Cura?label=updated) | I have translated it to Brazilian Portuguese since 2017, manually, no LLMs involved | Flathub |
| [**Kaon**](https://github.com/LorenDB/Kaon) | A manager for UEVR and other VR mods on Linux | C++, Qt 6 | GPL-3.0 | ![release](https://img.shields.io/github/v/release/LorenDB/Kaon?label=release) ![stars](https://img.shields.io/github/stars/LorenDB/Kaon?label=%E2%98%85&style=flat) ![last commit](https://img.shields.io/github/last-commit/LorenDB/Kaon?label=updated) | I occasionally send patches, and I maintain its Arch package | AUR (Arch User Repositories) |

## Elsewhere

- YouTube: [Linux Games BR](https://youtube.com/@LinuxGamesBR) - I showcase many of my projects on this youtube channel, so you might want to subscribe to it to be updated on them.
- GitLab: [linuxgamesbr](https://gitlab.com/linuxgamesbr) - for my gaming telegram groups
