<div align="center">

<img src="assets/logo.png" width="112" alt="CodeFort logo">

# CodeFort

**A standalone autonomous AI coding environment and mobile IDE built to run natively on Android.**

Create projects, edit code with live intelligence and breakpoints, run Python & JavaScript locally, manage Git branches and merges, inspect network/Playwright browser tests, and control multi-session VT100 terminals directly on your phone — with zero cloud lock-in, zero telemetry, and full project isolation.

<p>
  <a href="https://github.com/mdikramhossainjoy/CodeFort/releases/download/v1.1/CodeFort-v1.1-arm64-v8a-release.apk">
    <img alt="Download ARM64 APK" src="https://img.shields.io/badge/Download_ARM64_APK-v1.1_(88.6_MB)-23543E?style=for-the-badge&logo=android&logoColor=white">
  </a>
  <a href="../../releases/latest">
    <img alt="Latest Release" src="https://img.shields.io/badge/Release-v1.1-1F4B37?style=for-the-badge">
  </a>
  <a href="../../releases/latest">
    <img alt="Android 7.0+" src="https://img.shields.io/badge/Android-7.0%2B_(API_24%2B)-2B3036?style=for-the-badge">
  </a>
  <a href="LICENSE">
    <img alt="Proprietary License" src="https://img.shields.io/badge/License-Proprietary-2B3036?style=for-the-badge">
  </a>
</p>

<p>
  <a href="#download--install">Download</a> •
  <a href="#what-codefort-is">What It Is</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#complete-feature-inventory">What We Have</a> •
  <a href="#architecture--security">Security</a> •
  <a href="#specifications">Specs</a> •
  <a href="#license">License</a>
</p>

</div>

---

## Download & Install

Download the signed self-contained native Android ABI-split APK for your device from **[CodeFort v1.1 Release](../../releases/latest)** (`arm64-v8a` fits modern 64-bit phones):

<table>
  <thead>
    <tr>
      <th nowrap>Release&nbsp;Asset</th>
      <th nowrap>Version</th>
      <th nowrap>Size</th>
      <th nowrap>Target&nbsp;ABI</th>
      <th nowrap>Signature</th>
      <th nowrap>Direct&nbsp;Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap><code>CodeFort-v1.1-arm64-v8a-release.apk</code></td>
      <td nowrap><code>1.1</code>&nbsp;(<code>versionCode&nbsp;2</code>)</td>
      <td nowrap><code>88.6&nbsp;MB</code>&nbsp;(<code>92,919,262</code>&nbsp;bytes)</td>
      <td nowrap><code>arm64-v8a</code>&nbsp;(Modern&nbsp;Phones)</td>
      <td nowrap>RSA-4096&nbsp;(APK&nbsp;Sig&nbsp;v2&nbsp;&amp;&nbsp;v3)</td>
      <td nowrap><a href="https://github.com/mdikramhossainjoy/CodeFort/releases/download/v1.1/CodeFort-v1.1-arm64-v8a-release.apk"><b>Download&nbsp;APK</b></a></td>
    </tr>
    <tr>
      <td nowrap><code>CodeFort-v1.1-armeabi-v7a-release.apk</code></td>
      <td nowrap><code>1.1</code>&nbsp;(<code>versionCode&nbsp;2</code>)</td>
      <td nowrap><code>84.2&nbsp;MB</code>&nbsp;(<code>88,283,465</code>&nbsp;bytes)</td>
      <td nowrap><code>armeabi-v7a</code>&nbsp;(32-bit&nbsp;ARM)</td>
      <td nowrap>RSA-4096&nbsp;(APK&nbsp;Sig&nbsp;v2&nbsp;&amp;&nbsp;v3)</td>
      <td nowrap><a href="https://github.com/mdikramhossainjoy/CodeFort/releases/download/v1.1/CodeFort-v1.1-armeabi-v7a-release.apk"><b>Download&nbsp;APK</b></a></td>
    </tr>
    <tr>
      <td nowrap><code>CodeFort-v1.1-x86_64-release.apk</code></td>
      <td nowrap><code>1.1</code>&nbsp;(<code>versionCode&nbsp;2</code>)</td>
      <td nowrap><code>88.7&nbsp;MB</code>&nbsp;(<code>92,994,905</code>&nbsp;bytes)</td>
      <td nowrap><code>x86_64</code>&nbsp;(Emulators&nbsp;&amp;&nbsp;Chromebooks)</td>
      <td nowrap>RSA-4096&nbsp;(APK&nbsp;Sig&nbsp;v2&nbsp;&amp;&nbsp;v3)</td>
      <td nowrap><a href="https://github.com/mdikramhossainjoy/CodeFort/releases/download/v1.1/CodeFort-v1.1-x86_64-release.apk"><b>Download&nbsp;APK</b></a></td>
    </tr>
  </tbody>
</table>

### Install via ADB

```sh
adb install CodeFort-v1.1-arm64-v8a-release.apk
```

### Sideload on Device

1. Download **`CodeFort-v1.1-arm64-v8a-release.apk`** (or match your device ABI) on Android `7.0` (API `24`) or newer.
2. Open the APK from your browser or file manager and permit installation if prompted.
3. Launch **CodeFort**, choose your canvas/accent preset, and connect **NVIDIA NIM** or any OpenAI-compatible API endpoint with your own key.

### Verify Integrity & Signature

```sh
# 1. Verify APK SHA-256 checksums
sha256sum CodeFort-v1.1-*-release.apk
# 49096c084f39d2dfe0b7085da57b9bc8749c9ac3e69405f9ba01a0c8fa8620db  CodeFort-v1.1-arm64-v8a-release.apk
# 4f8a45db6f00aaa52f80d5ad641efd43e8def4a4a99cd67adc4b2af5e9e6796a  CodeFort-v1.1-armeabi-v7a-release.apk
# b6a54ea50b596b8909bd1b25a5cb87163364daa3f8bff077640b9be85b660b0b  CodeFort-v1.1-x86_64-release.apk

# 2. Verify APK signing certificate with Android SDK apksigner
apksigner verify --verbose --print-certs CodeFort-v1.1-arm64-v8a-release.apk
# Expected Cert SHA-256: 670e0121f31276307f31ec71f8b765840d55fe8437bef420ee649857c85ed537
```

---

## What CodeFort Is

CodeFort is a complete, local-first software engineering workspace built directly for Android — not an SSH thin client and not a remote-only wrapper around a cloud container.

Every file, Git repository, SQLite conversation store, per-project AI memory graph, snapshot checkpoint, and Keystore-encrypted API credential resides locally inside your device sandbox. Bring your own AI provider endpoint (NVIDIA NIM, OpenRouter, Gemini OpenAI-compatible endpoints, Ollama, or custom OpenAI REST/SSE base URLs) and build, edit, run, test, debug, and preview software right on your phone or tablet.

### How the On-Device Workspace Fits Together

1. **Workspace & Storage Layer** — Manages isolated per-project folders, ZIP/file imports, SAF exports, revertable turn checkpoints, and a recursive `FileObserver` watcher that auto-refreshes open tabs, file tree, Git status, and preview when shell scripts modify files.
2. **Autonomous Agent Layer** — Runs multi-step **Agent**, **Ask**, and **Plan** loops with selectable reasoning depth, interactive approval gates for sensitive actions, contextual `SKILL.md` auto-activation, MCP external tools, and cross-session per-project memory.
3. **Editor & Code Intelligence Layer** — Renders a custom native Jetpack Compose editor (`NativeCodeEditor`) with live diagnostics, cross-file workspace + keyword completions, multi-language formatting, clickable breakpoint tracing, side-by-side diffs, and an AI Refactor Studio.
4. **Runtime, Terminal & Browser Layer** — Executes self-contained native **Node.js 24.23.0 + npm 12.2.3 + esbuild 0.28.2**, **CPython 3.14.10 + pip 26.3**, **Git 2.56.1**, **ripgrep 16.0.0**, and **BusyBox 1.38.0** packaged directly inside the APK's executable `nativeLibraryDir`, plus JNI **PTY** **VT100/ANSI** terminal sessions + foreground daemons, and an integrated **Chromium WebView** preview + **Playwright** test bridge.

---

## Screenshots

<table>
  <tr>
    <td width="33%" align="center">
      <img src="docs/screenshots/home.jpg" width="240" alt="Home screen"><br>
      <sub><b>Home</b><br>Active workspace status and quick actions</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/screenshots/agent.jpg" width="240" alt="Agent chat screen"><br>
      <sub><b>Agent</b><br>Tool calls, reasoning depth, and diffs</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/screenshots/projects.jpg" width="240" alt="Projects workspace screen"><br>
      <sub><b>Projects</b><br>Local workspaces, ZIP import, and Git</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <img src="docs/screenshots/terminal.jpg" width="240" alt="Terminal shell screen"><br>
      <sub><b>Terminal</b><br>VT100/ANSI shell and Python 3.12 runtime</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/screenshots/models.jpg" width="240" alt="Models configuration screen"><br>
      <sub><b>Models</b><br>Bring-your-own endpoints, sealed keys</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/screenshots/settings.jpg" width="240" alt="Settings and theme screen"><br>
      <sub><b>Settings</b><br>Themes, typography, and motion controls</sub>
    </td>
  </tr>
</table>

---

## What We Have (Complete Capability Inventory)

### 1. AI Coding Agent & Persistent Cross-Session Memory

<table>
  <thead>
    <tr>
      <th nowrap>Feature</th>
      <th nowrap>Status</th>
      <th nowrap>Included&nbsp;Capabilities</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap><b>Multi-Mode&nbsp;Agent&nbsp;Loop</b></td>
      <td nowrap>Included</td>
      <td nowrap><b>Agent</b>, <b>Ask</b>, and <b>Plan</b> modes; per-mode model assignment; configurable reasoning effort; interrupted-turn resume; live <code>t/s</code> telemetry.</td>
    </tr>
    <tr>
      <td nowrap><b>Per-Project&nbsp;Memory</b></td>
      <td nowrap>Included</td>
      <td nowrap>Project-isolated graph (<code>.codefort/memory.json</code>) saving pinned session outcomes, touched files, decisions, and secret redaction; interactive filter, pin, delete &amp; quick-add; <code>remember</code>/<code>recall</code>/<code>forget</code> tools.</td>
    </tr>
    <tr>
      <td nowrap><b>Fuzzy&nbsp;Patching&nbsp;&amp;&nbsp;Undo</b></td>
      <td nowrap>Included</td>
      <td nowrap>CRLF- and whitespace-tolerant multi-hunk <code>apply_patch</code> engine paired with automatic pre-turn checkpoints and per-turn file diff review.</td>
    </tr>
    <tr>
      <td nowrap><b>Provider&nbsp;Support</b></td>
      <td nowrap>Included</td>
      <td nowrap>NVIDIA&nbsp;NIM and any OpenAI-compatible REST/SSE endpoint (OpenRouter, Gemini OpenAI-compat, Ollama, custom base URLs), image vision uploads, and context-health compaction.</td>
    </tr>
  </tbody>
</table>

### 2. Native Code Editor, IDE Intelligence & Debugging

<table>
  <thead>
    <tr>
      <th nowrap>Feature</th>
      <th nowrap>Status</th>
      <th nowrap>Included&nbsp;Capabilities</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap><b>Native&nbsp;Compose&nbsp;Editor</b></td>
      <td nowrap>Included</td>
      <td nowrap>Multi-tab editing, pixel-aligned gutter, syntax highlighting, soft/no-wrap toggle, minimap scrubber, find &amp; replace, go-to-line, image/SVG preview, and coding quick-symbol bar.</td>
    </tr>
    <tr>
      <td nowrap><b>Live&nbsp;Diagnostics</b></td>
      <td nowrap>Included</td>
      <td nowrap>Real-time JSON parse errors, delimiter mismatch detection, Python header checks, unresolved Git conflict markers, and 1-tap AI fix action.</td>
    </tr>
    <tr>
      <td nowrap><b>Autocomplete&nbsp;&amp;&nbsp;Formatter</b></td>
      <td nowrap>Included</td>
      <td nowrap>Animated completion strip combining cross-file project symbols, buffer identifiers, and language keywords; 1-tap formatting for JSON, JS/TS, Kotlin, CSS, HTML/XML, and Python.</td>
    </tr>
    <tr>
      <td nowrap><b>Breakpoint&nbsp;Tracing</b></td>
      <td nowrap>Included</td>
      <td nowrap>Tap-to-toggle line breakpoints in gutter wired directly into Python <code>sys.settrace</code> locals inspection and JavaScript line-hit tracing on direct file runs.</td>
    </tr>
    <tr>
      <td nowrap><b>AI&nbsp;Refactor&nbsp;&amp;&nbsp;Diffs</b></td>
      <td nowrap>Included</td>
      <td nowrap>Side-by-side &amp; unified Myers/LCS diff viewer, selection-scoped AI Refactor Studio, and inline agent comments from code selections.</td>
    </tr>
    <tr>
      <td nowrap><b>LSP&nbsp;/&nbsp;DAP&nbsp;Wire&nbsp;Clients</b></td>
      <td nowrap>Protocol&nbsp;Ready</td>
      <td nowrap>Pure-Kotlin <code>Content-Length</code> JSON-RPC 2.0 LSP &amp; DAP clients ready for external stdio servers once optional native runtimes are attached.</td>
    </tr>
  </tbody>
</table>

### 3. On-Device Runtimes, Terminal, File Watcher & Local Git

<table>
  <thead>
    <tr>
      <th nowrap>Feature</th>
      <th nowrap>Status</th>
      <th nowrap>Included&nbsp;Capabilities</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap><b>Native&nbsp;Python&nbsp;3.14&nbsp;&amp;&nbsp;Node&nbsp;24</b></td>
      <td nowrap>Bundled&nbsp;Offline</td>
      <td nowrap>Self-contained native binaries in APK <code>nativeLibraryDir</code> (W^X-safe on Android 10-16): <b>Node&nbsp;24.23.0</b>, <b>npm&nbsp;12.2.3</b>, <b>esbuild&nbsp;0.28.2-1</b>, <b>CPython&nbsp;3.14.10-2</b>&nbsp;+&nbsp;<code>pip</code>, <b>Git&nbsp;2.56.1-1</b>, <b>ripgrep&nbsp;16.0.0</b>, and <b>BusyBox&nbsp;1.38.0-1</b>&nbsp;with&nbsp;JNI&nbsp;PTY.</td>
    </tr>
    <tr>
      <td nowrap><b>Offline&nbsp;Support&nbsp;Bundle</b></td>
      <td nowrap>Bundled&nbsp;Offline</td>
      <td nowrap>First-run local asset extraction installs Python stdlib and <code>pip</code>, <code>npm</code>&nbsp;CLI, <code>git-core</code>&nbsp;templates, and TLS CA certificates offline with zero required external binary downloads.</td>
    </tr>
    <tr>
      <td nowrap><b>VT100&nbsp;Terminal&nbsp;&amp;&nbsp;Daemons</b></td>
      <td nowrap>Included</td>
      <td nowrap>Multi-session terminal (<code>S-1...</code>) with VT100 progress/overwrite, screen-clear, ANSI colors, foreground service wake-lock daemons, and automatic Jest/Vitest/pytest test summaries.</td>
    </tr>
    <tr>
      <td nowrap><b>Live&nbsp;File&nbsp;Watcher</b></td>
      <td nowrap>Included</td>
      <td nowrap>Recursive Android <code>FileObserver</code> auto-reloads clean open editor tabs, file explorer tree, Git status, storage metrics, and live preview after external commands.</td>
    </tr>
    <tr>
      <td nowrap><b>Built-In&nbsp;Git&nbsp;Engine</b></td>
      <td nowrap>Included</td>
      <td nowrap>Pure-Kotlin local Git supporting <code>init</code>, <code>status</code>, <code>add</code>, <code>commit</code>, <code>branch</code>, <code>checkout</code>, <code>switch</code>, <code>restore</code>, <code>reset</code>, <code>diff</code>, <code>show</code>, <code>log</code>, <code>stash</code>&nbsp;(<code>push</code>/<code>list</code>/<code>pop</code>), <code>blame</code>, <code>merge</code> conflict markers, and HTTPS GitHub clones.</td>
    </tr>
  </tbody>
</table>

### 4. Built-In Browser, Playwright, MCP & Reusable Skills

<table>
  <thead>
    <tr>
      <th nowrap>Feature</th>
      <th nowrap>Status</th>
      <th nowrap>Included&nbsp;Capabilities</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap><b>Preview&nbsp;&amp;&nbsp;DevTools</b></td>
      <td nowrap>Included</td>
      <td nowrap>Loopback <code>127.0.0.1</code> static HTTP server, responsive WebView browser, 2-tab Console &amp; Network inspector drawer, HAR 1.2 copy/export, and 1-tap screenshots.</td>
    </tr>
    <tr>
      <td nowrap><b>Playwright&nbsp;Automation</b></td>
      <td nowrap>Included</td>
      <td nowrap>WebView Playwright bridge with semantic locators (<code>getByRole</code>/<code>Text</code>/<code>Label</code>/<code>TestId</code>), assertions (<code>expect</code>), screenshots, and <code>page.route</code>&nbsp;<code>fetch</code>/<code>XHR</code> mocking.</td>
    </tr>
    <tr>
      <td nowrap><b>MCP&nbsp;Client&nbsp;Hub</b></td>
      <td nowrap>Included</td>
      <td nowrap>Streamable HTTP, legacy HTTP+SSE, and STDIO transports, browser OAuth PKCE cookie sync, plus <code>tools</code>, <code>resources/read</code>, <code>prompts/list</code>, and <code>prompts/get</code>.</td>
    </tr>
    <tr>
      <td nowrap><b>Agent&nbsp;Skills&nbsp;(<code>SKILL.md</code>)</b></td>
      <td nowrap>Included</td>
      <td nowrap>Policy validator, custom skill editor, ZIP/folder import &amp; export, online skill search, pinning, and automatic per-task activation.</td>
    </tr>
  </tbody>
</table>

---

## Architecture & Security

CodeFort enforces strict local-first device and workspace boundaries:

- **Workspace Path Confinement** — Canonical path checks prevent directory traversal (`..`) and symlink escape across file edits, ZIP extraction, Git commands, screenshots, and preview serving.
- **Network & SSRF Protections** — Enforces HTTPS on external endpoints, blocks private/loopback/link-local DNS targets on untrusted fetches, validates same-origin redirects, and gates local preview traffic to `127.0.0.1` while denying `.env` and internal metadata.
- **Hardware-Backed Credential Storage** — API keys, MCP bearer tokens, and synced session cookies are encrypted via **Android Keystore** (`AES/GCM`) and excluded from device backups.
- **Command & Process Safety** — Shell commands pass static safety classification (`CommandSafetyAnalyzer`) and user approval gates before execution, with bounded streams and clean process teardown.
- **UI & Accessibility** — Bundled **Geist** typography alongside system monospace fonts, WCAG-AA light/dark canvas presets, responsive viewport-clamped menus, and system `reduce-motion` support.

---

## Specifications

<table>
  <thead>
    <tr>
      <th nowrap>Property</th>
      <th nowrap>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap><b>Package&nbsp;ID</b></td>
      <td nowrap><code>com.codefort.dev</code></td>
    </tr>
    <tr>
      <td nowrap><b>Minimum&nbsp;Android</b></td>
      <td nowrap>Android&nbsp;<code>7.0</code>&nbsp;Nougat&nbsp;(<code>minSdk&nbsp;=&nbsp;24</code>)</td>
    </tr>
    <tr>
      <td nowrap><b>Target&nbsp;SDK</b></td>
      <td nowrap>Android&nbsp;<code>16</code>&nbsp;(<code>targetSdk&nbsp;=&nbsp;36</code>)</td>
    </tr>
    <tr>
      <td nowrap><b>Supported&nbsp;ABIs</b></td>
      <td nowrap><code>arm64-v8a</code>, <code>armeabi-v7a</code>, <code>x86_64</code></td>
    </tr>
    <tr>
      <td nowrap><b>APK&nbsp;Size</b></td>
      <td nowrap><code>84.2&nbsp;MB</code>&ndash;<code>88.7&nbsp;MB</code>&nbsp;(ABI-split, self-contained native binaries + offline stdlib)</td>
    </tr>
    <tr>
      <td nowrap><b>Automated&nbsp;Verification</b></td>
      <td nowrap><code>250</code>&nbsp;JVM/Robolectric&nbsp;unit&nbsp;tests&nbsp;(<code>0</code>&nbsp;failures;&nbsp;<code>3</code>&nbsp;Windows&nbsp;<code>/bin/sh</code>&nbsp;skips),&nbsp;<code>0</code>&nbsp;Kotlin&nbsp;warnings,&nbsp;<code>0</code>&nbsp;Android&nbsp;Lint&nbsp;errors</td>
    </tr>
  </tbody>
</table>

---

## Privacy

Your source code never leaves your device unless you explicitly push to a remote repository or open an external URL. Outbound network calls occur solely to:

1. Model API endpoints configured by you with your own key.
2. External URLs, npm/PyPI registries, MCP servers, or browser pages explicitly requested by you or an approved tool call.
3. External runtime asset fetches only when explicitly triggered (for example, `npm`/`pip` package installs or fallback runtime repairs).
4. Creator profile card bio/avatar display fetched from `https://github.com/mdikramhossainjoy`.

CodeFort contains **zero analytics SDKs, zero telemetry, zero ads, and requires no user account**.

---

## License

**Proprietary Software.** Copyright © 2026 Md Ikram Hossain Joy. All rights reserved.

CodeFort is private proprietary software. Users are free to download, install, and use the compiled Android application on their own devices. The application source code is not published, and no right is granted to copy, modify, redistribute, or reverse engineer the software without explicit written permission — see [LICENSE](LICENSE). Bundled open-source libraries, fonts, and icons remain under their respective licenses — see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

<p align="center">
  <sub>Designed and engineered by <b>Md Ikram Hossain Joy</b></sub>
</p>
