<div align="center">

<img src="assets/logo.png" width="112" alt="CodeFort">

# CodeFort

**An agentic coding environment that runs entirely on your Android device.**

[![Download](https://img.shields.io/badge/download-latest%20release-23543E?style=for-the-badge)](../../releases/latest)
[![Version](https://img.shields.io/badge/version-2.6-23543E?style=for-the-badge)](../../releases/latest)
[![Android](https://img.shields.io/badge/android-7.0%2B-3C3C3C?style=for-the-badge)](../../releases/latest)
[![License](https://img.shields.io/badge/license-proprietary-3C3C3C?style=for-the-badge)](#license)

</div>

---

## What it is

CodeFort gives you a real development environment on a phone. Projects, conversations and
checkpoints live in local storage. The agent runs on the device, edits your files directly, and
executes commands in an embedded Linux userland — no laptop, no remote server, no account.

It is not a terminal client for someone else's machine, and it does not proxy your code anywhere.
You bring your own model endpoint.

## Screenshots

<table>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/home.jpg" alt="Home"><br><sub><b>Home</b> — what you are building, and where the agent stands</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/agent.jpg" alt="Agent"><br><sub><b>Agent</b> — per-project conversation, mode and reasoning depth</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/projects.jpg" alt="Projects"><br><sub><b>Projects</b> — local workspaces, ZIP import and Git clone</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/terminal.jpg" alt="Terminal"><br><sub><b>Terminal</b> — a real shell with Python 3.12 on device</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/models.jpg" alt="Models"><br><sub><b>Models</b> — bring your own endpoint, keys sealed on device</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/settings.jpg" alt="Settings"><br><sub><b>Settings</b> — one typeface, one icon set, no shadows</sub></td>
</tr>
</table>

## Capabilities

| | |
|---|---|
| **Agentic coding** | A tool-calling agent that reads, writes and runs your project. Command execution is approval-gated, edits apply through a fuzzy-context patch engine, and an interrupted turn resumes instead of restarting. |
| **Three modes** | Agent, Ask and Plan, with a reasoning depth control. |
| **Project memory** | Every project keeps its own memory — a graph of decisions, modules, files and open issues — written by the agent as it works and recalled by relevance on later turns. Projects never share a store. |
| **Embedded runtime** | Python, Node, Git and SQLite on device, so the agent can actually run what it writes. Background processes stay alive with logs you can inspect and stop. |
| **Editor and preview** | A native editor with syntax highlighting, multiple tabs, find and replace, a minimap and inline diffs. A loopback server previews the running project in the built-in browser. |
| **Terminal** | An interactive shell with a safety analyzer that refuses destructive commands. |
| **Integrations** | Model Context Protocol servers, reusable skills, and a built-in browser for pages that need a real renderer. |

## Design

One typeface, one icon set, no shadows. Hierarchy comes from surface, border and text weight rather
than elevation, and every animation respects the system reduce-motion preference.

## Install

Download the APK from the [latest release](../../releases/latest), or install over USB:

```sh
adb install CodeFort-v2.6-universal-release.apk
```

Android 7.0 and newer. Sideloading requires allowing installs from unknown sources for your
file manager or browser. No Play Store account, no sign-up, no telemetry.

## Privacy

Your code never leaves the device. The only outbound requests go to the model endpoint you
configure and to URLs you or the agent explicitly open. API keys are sealed with the Android
Keystore and are not stored in plain text anywhere, including backups.

## License

CodeFort is proprietary software. Copyright © 2026 Md Ikram Hossain Joy. All rights reserved.

The application is free to download and use for anyone. The source code is not published, and no
right is granted to copy, modify, distribute or reverse engineer it. Bundled third-party components
remain under their own licenses — see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
