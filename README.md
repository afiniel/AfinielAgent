<p align="center">
  <img src="logo.png" width="180" alt="The orange Afiniel fox working at a tiny computer">
</p>

<h1 align="center">Afiniel Agent</h1>

<p align="center">A local AI assistant for Windows, powered by your own Strata server.</p>

<p align="center"><a href="../../releases/latest"><strong>Download the latest release</strong></a></p>

## What Afiniel does

- **Chat and research.** Use six Afiniel Intelligence modes, including Build and Research, with adjustable thinking budgets. Bring your own SearXNG server for web search in the current release.
- **Work with your documents.** Attach PDFs and Office files, search folders you grant access to, or group related conversations in a workspace with shared instructions and reference files.
- **Build and test code.** Edit and preview code from a reply. Run Python, JavaScript, TypeScript, or SQL in an offline sandbox.
- **Make it your own.** Set up named agents, import reusable skills, and connect MCP tools. Programs and file changes that require approval show you what they will do.
- **Share your models.** Optional server mode lets other people on your network sign in through their browser, with separate chats and account limits.

Model replies run through [Strata](https://github.com/Niko1221/Strata) on your PC or a machine you control. Afiniel stores its desktop data on your PC. Web search sends queries to the provider you choose when Search is enabled.

## Install on Windows

1. Download `AfinielAgent-Setup-<version>.exe` from the [latest GitHub release](../../releases/latest).
2. Run the installer on 64-bit Windows 10 or 11.
3. Open **Afiniel AI**, then choose a model on a graphics card supported by Strata or enter the address of a running Strata server on your network. Local model files are downloaded separately and can take substantial disk space.
4. When a new release is available, Afiniel can download it and prompt you to restart.

## In development: 1.3.2

The fox above is the **working pose** of the upcoming desktop mascot. In the app, it looks around while idle, types when a reply is in progress, and curls up after a quiet stretch.

- **A smoother start and finish.** Branded progress screens, an optional startup chime, and a way to start or connect to Strata before opening chats.
- **Clearer activity.** A compact new-chat screen, plainer reply stages, and a collapsible history of completed tool runs.
- **More local options.** Desktop dictation and read-aloud with a local Speaches server, a Strata-only terminal, and a pinned MCP catalog that helps set up prerequisites.
- **More flexible workspaces.** Optional search across workspace references, workspace copies for sharing, and short excerpts from earlier turns to help long chats fit.
- **Search with less setup.** Built-in DuckDuckGo search on the desktop, with self-hosted SearXNG available as an alternative.
- **One desktop database.** MongoDB also stores server accounts and the Files index, with a backed-up migration for older data.

The download above points to the latest published build. This repository distributes the installer and documentation.
