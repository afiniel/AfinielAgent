<p align="center">
  <img src="logo.png" width="220" alt="The orange Afiniel fox typing at a tiny computer">
</p>

<h1 align="center">Afiniel Agent</h1>

<p align="center">
  <strong>Your own AI assistant for Windows. Private, local, and powered by your own graphics card.</strong>
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/afiniel/AfinielAgent?style=for-the-badge&color=ff7a1a&label=download"></a>
  <a href="../../releases"><img alt="Installer downloads" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fafiniel%2FAfinielAgent%2Fmaster%2Fdownloads.json&style=for-the-badge"></a>
  <a href="../../wiki"><img alt="Read the wiki" src="https://img.shields.io/badge/docs-wiki-444?style=for-the-badge"></a>
  <a href="https://discord.gg/gYVgvsbApp"><img alt="Join the Afiniel Discord" src="https://img.shields.io/badge/Discord-join%20us-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
  <a href="https://github.com/sponsors/afiniel"><img alt="Sponsor Afiniel on GitHub" src="https://img.shields.io/badge/Sponsor-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
</p>

<p align="center">
  <a href="../../releases/latest"><strong>Download for Windows</strong></a> ·
  <a href="../../wiki"><strong>Wiki</strong></a> ·
  <a href="#news">News</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="https://discord.gg/gYVgvsbApp">Discord</a>
</p>

---

Afiniel Agent is a chat assistant for coding, research, writing and everyday questions that runs
**entirely on hardware you control**. Its answers come from [Strata](https://github.com/Niko1221/Strata),
a model server on your own PC or another computer in your network. There are no cloud models and no
sign-up, and your chats are saved only on your PC.

| | |
| --- | --- |
| **Platform** | Windows 10 and 11 (64-bit). Other devices can use it through a browser with server mode. |
| **Engine** | Strata, on this PC or another PC in your network |
| **Price** | Free |
| **Your data** | Stays on your PC. No accounts, no cloud, no tracking |
| **Latest version** | See [the latest release](../../releases/latest) |

## News

- **December 9, 2026: Afiniel Agent 1.3.4 is out.** Afiniel can change just one part of a file after
  you approve it, lookups run together even when a change follows, models that think inside their
  answer show it live, and Auto mode reads attached files. [Release notes](../../releases/tag/v1.3.4).
- **December 9, 2026: 1.3.3.** Auto Intelligence picks the right mode for every
  message by itself, independent searches and files now run at the same time, and a new Ember glass
  look with a living start screen where the fox types along with you. [Release notes](../../releases/tag/v1.3.3).
- **December 9, 2026: 1.3.2.** Fork any message into a new chat, temporary chats
  that are never saved, long chats that stay sharp (Compact chat), smarter memory, web search with no
  setup, the Strata terminal, a safe tools catalog, a faster start and a Shared library for server
  mode. [Release notes](../../releases/tag/v1.3.2).
- **December 9, 2026: the [wiki](../../wiki) is open**, with guides for every part of Afiniel,
  troubleshooting and a FAQ.
- **December 9, 2026: on its way to winget.** The package `Afiniel.AfinielAgent` is waiting for
  review by the winget moderators.
- **December 7, 2026: 1.3.1.** An offline code sandbox (Python, JavaScript, TypeScript, SQL),
  Workspaces, a new Code window and six Afiniel Intelligence modes.
- **December 7, 2026: 1.3.0.** Afiniel now brings its own database, so chats and settings are
  stored safely on your PC with no extra setup.

Older versions are on the [releases page](../../releases).

## Features

| | |
| --- | --- |
| **Private by design** | Chats, memories and settings stay in a database on your PC. Your messages go only to your own Strata. |
| **Thinks on its own** | Auto Intelligence picks Everyday, Explain, Build, Investigate, Research or Security for every message, so simple questions are answered right away and big tasks get deep thinking. |
| **Real tools** | Calculator, web search, your documents, an offline code sandbox, folder access and MCP servers. Anything that acts outside the chat asks you first. |
| **Remembers what matters** | Memory for every chat or only one agent or workspace, with optional automatic learning. |
| **Organized work** | Workspaces with shared instructions and files, saved agents, skills, forks and temporary chats. |
| **Your documents** | Attach PDF, Word, Excel, PowerPoint and more, or let Afiniel search whole folders. Read on your PC only. |
| **Share with your people** | Optional server mode lets family or a team use your models from their browser, each with private chats. |
| **Keeps itself current** | Updates install with one click, and your chats and settings are kept. |

## Requirements

| | Minimum | Recommended |
| --- | --- | --- |
| **Windows** | Windows 10 or 11, 64-bit | Windows 11 |
| **Processor** | A CPU with AVX2 (almost every PC from 2014 on) | |
| **Graphics card** | NVIDIA RTX 20 series or newer, or AMD Radeon RX 6700 XT class or newer, with about 6 GB of graphics memory | 12 GB of graphics memory or more |
| **Memory** | 16 GB of RAM | 32 GB or more for bigger models |
| **Disk** | An SSD with room for models | Models are often 5 to 40 GB each |

**No suitable graphics card?** Run Strata on another PC in your network, or sign in to someone's
Afiniel server from any browser. Afiniel checks your PC and tells you what fits. More in the wiki:
[Requirements](../../wiki/Requirements).

## Install

1. Download **`AfinielAgent-Setup-<version>.exe`** from the [latest release](../../releases/latest).
2. Run it. Windows SmartScreen may warn because the installer is not signed: click **More info**, then
   **Run anyway**.
3. Click **Finish**. If Strata is missing and your graphics card can run it, Setup offers to download it
   (it asks first).
4. In Afiniel, open **Afiniel AI → Strata**, pick a model and press **Start Strata**. Nothing is
   downloaded until you say yes.

Once the winget package is listed you can also run `winget install Afiniel.AfinielAgent`.
Step by step: [Installation](../../wiki/Installation) and [Getting Started](../../wiki/Getting-Started).

## Roadmap

What is being worked on and what may come next. Plans can change; ideas and votes are welcome in the
[Discord](https://discord.gg/gYVgvsbApp).

**Now (1.3.5)**
- [ ] List Afiniel in winget.
- [ ] More testing of the installer on fresh and slower PCs.
- [ ] Small fixes and polish from feedback on 1.3.4.

**Next**
- [ ] Talk with Afiniel by voice in a continuous conversation (dictation and read-aloud already work).
- [ ] Interactive MCP Apps, and sign-in to remote MCP servers.
- [ ] Reading text from scanned PDFs, and search by meaning as well as by words.
- [ ] More languages in the code sandbox (PowerShell, C#) and extra Python packages.
- [ ] Syncing skills from GitHub.

**Later and ideas**
- [ ] Workspaces that several server users edit together.
- [ ] A code-signed installer without the SmartScreen warning.
- [ ] An API key for your own scripts and apps.

**Recently done**
- [x] Edit part of a file, faster tool steps, live reasoning and smarter Auto mode (1.3.4)
- [x] Auto Intelligence, tools that run together and the Ember glass look (1.3.3)
- [x] Fork, temporary chats and Compact chat (1.3.2)
- [x] Smarter memory and web search with no setup (1.3.2)
- [x] Strata terminal and the safe tools catalog (1.3.2)
- [x] Code sandbox, Workspaces and six thinking modes (1.3.1)
- [x] Built-in database (1.3.0)

## Documentation

Everything is in the **[wiki](../../wiki)**:

| Start | Using Afiniel | Help |
| --- | --- | --- |
| [Requirements](../../wiki/Requirements) | [Afiniel AI and Strata](../../wiki/Afiniel-AI-and-Strata) | [Troubleshooting](../../wiki/Troubleshooting) |
| [Installation](../../wiki/Installation) | [Thinking Modes](../../wiki/Thinking-Modes) | [FAQ](../../wiki/FAQ) |
| [Getting Started](../../wiki/Getting-Started) | [Chats and Memory](../../wiki/Chats-and-Memory) | [Keyboard Shortcuts](../../wiki/Keyboard-Shortcuts) |
| | [Workspaces, Agents and Skills](../../wiki/Workspaces-Agents-and-Skills) | [Privacy and Your Data](../../wiki/Privacy-and-Your-Data) |
| | [Tools and MCP Servers](../../wiki/Tools-and-MCP-Servers) | |
| | [Files, Folders and Code](../../wiki/Files-Folders-and-Code) | |
| | [Server Mode](../../wiki/Server-Mode) | |

In the app, press **F1** for Help: every button explained, plus all shortcuts.

## Privacy

Your messages go only to the Strata server you set up. With **Search** on, only your search words go
to DuckDuckGo (or your own SearXNG). Otherwise Afiniel only contacts GitHub to check for updates.
There are no Afiniel accounts, no sync and no tracking. Details: [Privacy and Your Data](../../wiki/Privacy-and-Your-Data).

## Community

- Questions, ideas, or want to show what you built? **[Join the Afiniel Discord](https://discord.gg/gYVgvsbApp)**.
- Found a bug? [Open an issue](../../issues) and say which version you use (**Settings → General → About**).

## Support Afiniel

Afiniel is free. If it is useful to you, please consider
**[sponsoring the project on GitHub](https://github.com/sponsors/afiniel)**. It pays for test hardware
and development time, and keeps new versions coming.

<p align="center">
  <a href="https://github.com/sponsors/afiniel"><img alt="Sponsor Afiniel on GitHub" src="https://img.shields.io/badge/Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
  <a href="https://discord.gg/gYVgvsbApp"><img alt="Join the Afiniel Discord" src="https://img.shields.io/badge/Join%20the%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
</p>

## License

This repository distributes the Afiniel Agent installer and its documentation. See [LICENSE](LICENSE).
Strata is a separate project with its own license.
