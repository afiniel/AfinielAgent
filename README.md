<p align="center">
  <img src="logo.png" width="180" alt="The orange Afiniel fox working at a tiny computer">
</p>

<h1 align="center">Afiniel Agent</h1>

<p align="center">
  <strong>Your own AI assistant for Windows. Private, local, and powered by your own graphics card.</strong>
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/afiniel/AfinielAgent?style=for-the-badge&color=ff7a1a&label=download"></a>
  <a href="../../releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/afiniel/AfinielAgent/total?style=for-the-badge&color=444"></a>
  <a href="https://discord.gg/gYVgvsbApp"><img alt="Join the Afiniel Discord" src="https://img.shields.io/badge/Discord-join%20us-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
  <a href="https://github.com/sponsors/afiniel"><img alt="Sponsor Afiniel on GitHub" src="https://img.shields.io/badge/Sponsor-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
</p>

<p align="center">
  <a href="../../releases/latest"><strong>Download for Windows</strong></a> ·
  <a href="#documentation"><strong>Read the docs</strong></a> ·
  <a href="../../wiki"><strong>Wiki</strong></a> ·
  <a href="https://discord.gg/gYVgvsbApp"><strong>Join the Discord</strong></a> ·
  <a href="https://github.com/sponsors/afiniel"><strong>Become a sponsor</strong></a>
</p>

---

Afiniel Agent is a chat assistant for coding, research, writing and everyday questions that runs
**entirely on hardware you control**. Its answers come from [Strata](https://github.com/Niko1221/Strata),
a model server on your own PC or another computer in your network. There are no cloud models and no
sign-up, and your chats are saved only on your PC.

## Why Afiniel

| | |
| --- | --- |
| **Private by design** | Chats, memories and settings stay in a database on your PC. Nothing goes to a cloud model. |
| **Six thinking modes** | Everyday, Explain, Build, Investigate, Research and Security. Each sets how deeply Afiniel thinks and which tools it keeps ready. |
| **Real tools** | Calculator, web search, your documents, an offline code sandbox, folder access and MCP servers. Anything that acts outside the chat asks you first. |
| **Remembers what matters** | Memory for every chat or only one agent or workspace, with an optional switch that lets Afiniel learn lasting facts on its own. |
| **Organized work** | Workspaces with shared instructions and files, saved agents, skills, forks and temporary chats. |
| **Share with your people** | Optional server mode lets family or a team use your models from their browser, each with private chats. |

## What's new in 1.3.2

- **Fork and Temporary chat.** Branch a new chat from any message, or open a chat that is never saved (**Ctrl+Shift+Y**).
- **Long chats stay sharp.** Afiniel summarizes older turns while your PC is idle; **Compact chat** does it right away, with Undo.
- **Smarter memory.** Facts for every chat or just one agent or workspace, categories, search and editing, "forget that" in chat, and opt-in automatic learning.
- **Web search with no setup.** Built-in DuckDuckGo search (only your search words leave the PC, and only while Search is on).
- **Strata terminal.** Run Strata's own commands in a pane under the chat (**Ctrl+J**).
- **Safe tools catalog.** Checked MCP servers with their risk shown, and Afiniel installs what they need.
- **Faster start.** The window opens right after Setup, with your newest chats first.
- **Shared library** for server mode: share copies of workspaces and skills with the other users.

See the [full release notes](../../releases/latest).

## Requirements

- **Windows 10 or 11**, 64-bit, with a CPU that supports AVX2 (almost every PC from 2014 on).
- **A graphics card Strata supports:** NVIDIA RTX 20 series or newer, or AMD Radeon RX 6700 XT class or
  newer, with about **6 GB of graphics memory** (12 GB recommended).
- **16 GB of RAM** at the least (32 GB or more for bigger models) and an SSD with room for models
  (they are often 5 to 40 GB each).
- No suitable card? Afiniel can still use **Strata on another PC** in your network, or sign in to
  someone's **Afiniel server** from a browser.

## Install

1. Download **`AfinielAgent-Setup-<version>.exe`** from the [latest release](../../releases/latest).
2. Run it. Windows SmartScreen may warn because the installer is not signed: click **More info**, then
   **Run anyway**.
3. Click **Finish**. If Strata is missing and your graphics card can run it, Setup offers to download it
   (it asks first).
4. In Afiniel, open **Afiniel AI → Strata**, pick a model and press **Start Strata**. Afiniel shows the
   download size and whether it fits your PC, and downloads nothing until you say yes.

Afiniel **updates itself**: when you see **Restart to update**, click it. Your chats and settings are
kept. You can also install with winget: `winget install Afiniel.AfinielAgent` (once the package is
listed).

## Documentation

<details>
<summary><strong>Getting started</strong></summary>

- The start screen shows **Get started in three steps**: check this PC, start Strata, pick a model.
- Choose an **Afiniel Intelligence** mode (Everyday is the default), type your message and press **Enter**.
- The **model picker** at the top shows which model answers; a green dot means it is running.
- Problems are shown in plain words with one button that fixes them, such as **Open Afiniel AI** or
  **Try again**. A message that could not be sent stays in the box.
- Press **F1** (or the **?** in the sidebar) for Help: every button explained, plus all shortcuts.

</details>

<details>
<summary><strong>Afiniel AI and Strata (the engine)</strong></summary>

- **Afiniel AI** in the top bar is where the engine lives: whether this PC fits, start, stop or switch
  models, the models on this PC with their disk use, pictures, speed settings and web search.
- Strata on another computer? Enter its address (for example `http://192.168.1.20:8080`) under
  **Afiniel AI**.
- Deleting a model shows exactly which files go and asks you once more.
- Speed depends mostly on whether the model fits your graphics memory plus RAM. Afiniel picks speed
  settings for your PC and keeps each prompt's start the same between turns so Strata can reuse its work.
- **Strata terminal** (**Ctrl+J**) runs only Strata's own commands, such as `status`, `doctor` or
  `models list --installed`. Anything that changes something asks in a Windows dialog first.

</details>

<details>
<summary><strong>Afiniel Intelligence modes</strong></summary>

| Mode | Best for |
| --- | --- |
| **Everyday** | Quick, friendly answers |
| **Explain** | Learning something step by step |
| **Build** | Writing, fixing and testing code |
| **Investigate** | Deep analysis and finding causes |
| **Research** | Web search with cited sources (turns Search on) |
| **Security** | Defensive reviews and hardening of what you own |

Each mode has a **thinking budget** (tokens or seconds) for reasoning models. Change it per chat in
**Chat settings**.

</details>

<details>
<summary><strong>Chats: fork, temporary chats and Compact chat</strong></summary>

- **Edit** or **regenerate** a message and switch between versions with `‹ 1 / 2 ›`.
- **Fork** under any message opens a new chat with everything up to that message. The original stays as it was.
- **Temporary chat** (**Ctrl+Shift+Y**) is never saved, uses no memory and is not searched.
- **Compact chat** (in the **⋯** menu) replaces older turns with a short summary so long chats fit
  and answer faster. **Undo** brings the full history back. Afiniel also does this on its own while the PC is idle.
- **Search** (**Ctrl+K**) finds words in every message of every chat. Rename, bookmark, export and import chats too.

</details>

<details>
<summary><strong>Memory</strong></summary>

- Say "Remember that…" or "Forget that…" in chat, or add facts yourself in **Memory**.
- Facts can be for **every chat**, **one agent** or **one workspace**, with categories, search and editing.
- **Learn from chats automatically** (off by default): Afiniel keeps lasting facts you mention, with
  **Undo** under the reply.
- Passwords, keys and similar secrets are never kept.

</details>

<details>
<summary><strong>Workspaces, agents and skills</strong></summary>

- **Workspaces** group chats with shared instructions, up to 10 reference files and a choice of
  skills. Export a copy to share it.
- **Agents** are saved helpers with their own model, instructions, thinking budget, tools and skills.
  Four ready-made ones help you start.
- **Skills** are instruction packs (`SKILL.md`) that Afiniel loads when a task fits. Create, import
  (`.md`, `.zip`, a folder), edit and export them; five come built in.

</details>

<details>
<summary><strong>Tools, MCP servers and approvals</strong></summary>

- With **Tools** on, the model can use a calculator, the date and time, memory, your earlier chats and,
  with **Search** on, the web.
- **Smart tool choice** offers each message only the tools it needs, so replies start faster.
- **Tool settings** turns any single tool on or off.
- **MCP servers:** add checked servers from the **Catalog** (files, Git, a browser, time zones and
  more). Each shows its maker, source and risk, and Afiniel installs what it needs after asking.
- Every tool that acts outside the chat asks first: **Allow once**, **Allow in this chat**,
  **Always allow** or **Deny**. Starting a program always shows the exact command in a Windows dialog.

</details>

<details>
<summary><strong>Files, folders and the code sandbox</strong></summary>

- **Attach** pictures and up to 10 files per message: text, code, PDF, Word, Excel, PowerPoint,
  OpenDocument and RTF.
- **Files → Search folders** lets Afiniel search and quote your documents or a code project. They are only read.
- **Files → Folder access** lets Afiniel read chosen folders, and with your yes save files (keeping the
  old version) or run PowerShell (Windows shows every command first).
- **Code** opens code from replies as files. Run **Python, JavaScript, TypeScript or SQL** in a sandbox
  with no network and no access to your files (**Ctrl+Enter**). HTML and SVG get a safe preview.

</details>

<details>
<summary><strong>Server mode (share Afiniel on your network)</strong></summary>

- Turn on **Settings → Accounts → Server mode**, create your admin account and add users. Others open
  the address in a browser and get their own private chats.
- Roles with limits (models, tools, reply length, messages per hour, tokens per day), invites or open
  sign-up, two-factor sign-in, passkeys, single sign-on (OpenID Connect), LDAP / Active Directory,
  moderation and HTTPS.
- The **Shared library** lets users share copies of workspaces and skills. Chats are never shared.
- Off by default. It is also how PCs without a suitable graphics card can use Afiniel.

</details>

<details>
<summary><strong>Keyboard shortcuts</strong></summary>

| Shortcut | Does |
| --- | --- |
| **Ctrl+Shift+O** | New chat |
| **Ctrl+Shift+Y** | Temporary chat |
| **Ctrl+K** | Search chats |
| **Shift+Esc** | Jump to the message box |
| **Esc** | Stop the reply |
| **Ctrl+B** | Show or hide the chat list |
| **Ctrl+J** | Show or hide the Strata terminal |
| **Ctrl+,** | Settings |
| **F1** or **Ctrl+/** | Help and shortcuts |
| **Ctrl+Enter** | Run code (in the Code window) |

</details>

<details>
<summary><strong>Privacy and where your data is</strong></summary>

- Chats, memories, agents and settings are in a MongoDB database that Afiniel runs on your PC only
  (`%APPDATA%\Afiniel Agent`), reachable only from this PC and protected with its own password.
- Your messages go only to the Strata server you set up. With **Search** on, only the search words go
  to DuckDuckGo (or your own SearXNG). Otherwise Afiniel only checks GitHub for updates.
- There are no Afiniel cloud accounts and no sync. Export your chats from **Settings → Data** whenever you like.

</details>

<details>
<summary><strong>Troubleshooting</strong></summary>

- **"No model running"**: open **Afiniel AI** and start a model, or enter the address of Strata on another PC.
- **This PC can't run Strata**: Afiniel tells you so. Use Strata on another computer or an Afiniel server.
- **The database does not start on a fresh Windows**: install the
  [Microsoft Visual C++ 2015-2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe) and start Afiniel again.
- **Slow replies**: pick a smaller model that fits your graphics card (**Afiniel AI** shows which fit).
- **SmartScreen warning**: the installer is not signed. Click **More info → Run anyway**.
- Still stuck? Ask in the [Discord](https://discord.gg/gYVgvsbApp) or open an [issue](../../issues).

</details>

## Community

Guides, troubleshooting and FAQ are in the **[wiki](../../wiki)**.
Questions, ideas, or want to show what you built? **[Join the Afiniel Discord](https://discord.gg/gYVgvsbApp)**.
Found a bug? [Open an issue](../../issues).

## Support Afiniel

Afiniel is free. If it is useful to you, please consider
**[sponsoring the project on GitHub](https://github.com/sponsors/afiniel)**. It helps keep new
versions coming.

<p align="center">
  <a href="https://github.com/sponsors/afiniel"><img alt="Sponsor Afiniel on GitHub" src="https://img.shields.io/badge/Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
  <a href="https://discord.gg/gYVgvsbApp"><img alt="Join the Afiniel Discord" src="https://img.shields.io/badge/Join%20the%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
</p>

## License

This repository distributes the Afiniel Agent installer and its documentation. See [LICENSE](LICENSE).
Strata is a separate project with its own license.
