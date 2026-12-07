<p align="center">
  <img src="logo.png" width="140" alt="Afiniel fox logo">
</p>

<h1 align="center">Afiniel Agent</h1>

<p align="center">
  A private AI assistant for Windows that runs on your own PC. It helps with coding, research, documents and everyday questions, and your chats never leave your computer.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest version</b></a>
</p>

---

## What is Afiniel?

Afiniel is your own AI assistant, like ChatGPT or Claude, except the AI runs **locally** on your own graphics card through [Strata](https://github.com/Niko1221/Strata). Nothing you type is sent to a cloud AI service, and there is no account or subscription.

It doesn't just answer. With its tools it searches your documents and the web, does exact math, reads and saves files in folders you allow, and runs commands you approve. Anything that changes your files or runs on your computer waits for your OK.

## Features

- **Afiniel AI**: choose, start and stop AI models in one panel. Afiniel shows whether a model fits your PC and its download size before anything is downloaded, and shows the model's speed and your graphics card use while it answers.
- **Afiniel Intelligence**: friendly, direct replies that look things up or calculate instead of guessing. Six modes (Everyday, Explain, Build, Investigate, Research and Security), each with its own depth of thinking, tools and a **thinking budget** so a slow PC never thinks for minutes. Set the budget per chat or per agent too.
- **Documents**: attach PDF, Word, Excel, PowerPoint and other files, or add whole folders of documents or code that Afiniel can search and quote.
- **Folder access**: let Afiniel read chosen folders and, if you allow it, save files (it keeps the old version) and run PowerShell (Windows shows you every command first).
- **Tools and add-ons**: calculator, clock, memory, web search through your own SearXNG, and MCP add-ons from a built-in catalog. Attach an add-on's files or use its ready-made prompts from the **MCP library**, and answer questions from Afiniel or an add-on right above the message box. Turn any tool on or off.
- **Agents and skills**: save specialist assistants with their own model, instructions, tools and skills (reusable instruction packs).
- **Workspaces**: group chats with shared instructions and reference files.
- **Code window**: edit, preview and download generated code, and run Python, JavaScript, TypeScript and SQL in a safe sandbox with no network. Afiniel can test its own code there.
- **Pictures**: make pictures on your own PC with Strata's image model.
- **Share with others**: server mode lets family or colleagues use your PC's models from their browser, each with their own private chats, with accounts, roles, limits, single sign-on, two-factor sign-in and passkeys.
- **Easy to use**: a warm dark and light look, a three-step start, problems explained in plain words with the button that fixes them, and a Help window with keyboard shortcuts.
- **Updates itself**: new versions download in the background and install with one click.

## Requirements

| | |
| --- | --- |
| **Operating system** | Windows 10 or 11, 64-bit |
| **Graphics card** | NVIDIA RTX 20 series or newer, or AMD Radeon RX 6000 or newer (or Ryzen AI Max), with about 6 GB of graphics memory (12 GB recommended). **There is no CPU-only mode.** Without such a card, Afiniel can use Strata on another computer in your network (an Apple M1 or newer works too), or you can sign in to an Afiniel server. |
| **Strata** | Free from [Strata](https://github.com/Niko1221/Strata). Setup offers to download it if your graphics card can run it. |
| **MongoDB** | Installed by Setup. It stores your chats and runs only on your own PC, only while Afiniel is open. |
| **Disk space** | About 500 MB for Afiniel, plus the size of the AI models you download. |

## Install

1. Go to the [**latest release**](../../releases/latest) and download **AfinielAgent-Setup-&lt;version&gt;.exe** under **Assets**.
2. Run the installer. When it finishes, it offers to download Strata if your graphics card can run it.
3. **Windows SmartScreen** may say *"Windows protected your PC"*. That happens because the installer isn't signed with a paid certificate, not because something is wrong. Click **More info**, then **Run anyway**.
4. Open **Afiniel Agent** from the Start menu or desktop.

## First start

1. The start screen shows **Get started in three steps**: it checks your PC, Strata and a model, and tells you the next step.
2. Open **Afiniel AI → Strata**, choose a model and press **Start Strata**. Afiniel shows the download size first and waits for your yes.
3. **Say hi.** Chat normally, or hand it a task: *"Summarize the PDFs in my Reports folder"* or *"Write a PowerShell script that renames my photos by date."*

Strata on another computer? Enter its address (for example `http://192.168.1.20:8080`) under **Afiniel AI**.

## Updating

Afiniel updates itself: when a new version is out it downloads in the background and shows **Restart to update**. Your chats and settings are kept.

Coming from 1.3.0 and some chats are missing? Install 1.3.1: on its first start it brings them back (after a backup). Coming from 1.1.x? Since 1.3.0, Afiniel uses Strata instead of LM Studio and needs a graphics card from the list above. Chats from 1.1.x are not shown, but they are not deleted: they stay in `%APPDATA%\Afiniel Agent`. Blender 3D modelling is no longer included.

## Privacy

Your chats, settings and memory are stored on your PC in `%APPDATA%\Afiniel Agent`. Messages go only to the Strata and SearXNG addresses you set up. Without web search, Afiniel makes no internet requests apart from the update check.

---

<p align="center"><sub>Afiniel Agent is free to use. The source code is not published in this repository; it only hosts the README and the installer downloads.</sub></p>
