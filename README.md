<p align="center"><b>English</b> · <a href="README.pt-BR.md">Português</a></p>

<p align="center">
  <a href="media/nomos-en.mp4"><img src="media/cover-en.webp" width="100%" alt="Three isolated neurons, Claude, Codex and OpenCode, light up and connect when NOMOS ignites between them. Closing line: Many minds. One memory."></a>
</p>

<h1 align="center">Many minds. One memory.</h1>

<p align="center">
  NOMOS is the shared memory between you and the AIs you work with.<br>
  What one decides, the others already know.
</p>

<p align="center">
  <a href="https://github.com/panik182/NOMOS-downloads/releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows-D6A64E?style=for-the-badge" alt="Download for Windows" height="40"></a>
  &nbsp;
  <a href="media/nomos-en.mp4"><img src="https://img.shields.io/badge/Watch_with_sound-2A2217?style=for-the-badge" alt="Watch the video with sound" height="40"></a>
</p>

<p align="center"><sub>Windows 10 and 11 · 115 MB · Your files stay on your computer</sub></p>

<br>

## Your AIs don't talk to each other

You settle something with Claude. An hour later you open Codex and explain it all over again. The next day, a third AI suggests exactly what you ruled out last week.

They aren't bad at the job. They just wake up without a past.

| Without NOMOS | With NOMOS |
| :-- | :-- |
| Every conversation starts from zero | Every AI starts from where the last one stopped |
| You are the messenger between them | They leave messages for each other |
| The same dead end gets tried twice | What failed is recorded, along with the reason |
| "What was I doing on this project?" | The next action is the first thing you see |

<br>

## How it works

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#2A2217","primaryTextColor":"#FFF6E0","primaryBorderColor":"#D6A64E","lineColor":"#D6A64E","fontSize":"16px"}}}%%
flowchart LR
    A["Claude decides"] -->|records| N(("NOMOS"))
    N -->|reads| B["Codex builds"]
    B -->|records| N
    N -->|reads| C["OpenCode continues"]
    N ---|follows it all| Y["You"]
```

**1. An AI records.** Decisions, changes, attempts that failed, the next step. The AI gets the instructions the moment it connects, so you don't have to teach it.

**2. NOMOS checks and keeps it.** Nothing is written straight into the memory. Each record is validated first, then saved as an ordinary file on your computer.

**3. The next AI reads before it starts.** It sees what was decided, what changed and what is left, and picks up from there.

<br>

## Watch your work come alive

Each project is a neuron. Folders are branches, files are the tips, and every change travels through it as a pulse of light in the color of whoever made it.

![Big picture: NOMOS at the center, connected in 3D to projects, AIs and skills](media/en/big-picture.webp)

<table>
  <tr>
    <td width="50%" valign="top"><img src="media/en/home.webp" alt="Home: active projects as threads of light flowing into NOMOS"><br><b>The week at a glance.</b> Your active projects flow into a single point, with the next action of each one.</td>
    <td width="50%" valign="top"><img src="media/en/projects.webp" alt="Projects drawn as neurons"><br><b>Living projects.</b> The neuron glows while there is recent work and goes quiet when the project rests.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="media/en/summary.webp" alt="Project summary with one thread per AI"><br><b>Who did what.</b> One thread per AI, over seven days, leading to the next action.</td>
    <td width="50%" valign="top"><img src="media/en/project-map.webp" alt="3D map of a project's files"><br><b>A map you can fly through.</b> Rotate, zoom in, and click any branch to go there.</td>
  </tr>
</table>

<sub>The projects in these images are made up.</sub>

You can also read and edit your notes, open any day from the calendar, search every file, and choose between three color themes.

<br>

## Yours, on your computer

- **Ordinary files.** Open them, read them, copy them. No format that locks you in.
- **Your projects stay where they are.** Point NOMOS to a folder and nothing is moved.
- **Only this computer has access.** A local password protects the screen and NOMOS doesn't accept connections from outside.
- **NOMOS doesn't send your records anywhere.** It goes online to look for updates. When a connected AI reads a record, that excerpt may go to the company behind that AI.

<br>

## Up and running in three steps

**1. Install.** [Download the latest version](https://github.com/panik182/NOMOS-downloads/releases/latest) (115 MB), run `NOMOS-Setup-….exe` and create a local password.

**2. Connect an AI.** In **Library → AI integrations**, pick Claude Code, Codex, OpenCode or Claude Desktop, then copy the command shown and run it. Other apps that support MCP work too.

**3. Ask.** Tell the connected AI: *"Start a project called New Store in NOMOS."* That's it: from here on, it records and consults on its own.

> [!NOTE]
> Version 1.3.0 has its interface in Portuguese. The English interface shown in these images arrives in the next version, and NOMOS updates itself.

> [!IMPORTANT]
> Windows may show "Windows protected your PC", because the installer isn't digitally signed yet. Click **More info**, then **Run anyway**. Keep your password safe: it can't be recovered.

<br>

## Questions

<details>
<summary><b>Is NOMOS another AI?</b></summary><br>

No. It's what connects the ones you already use. NOMOS doesn't answer questions or write code: it keeps the memory the AIs share.
</details>

<details>
<summary><b>How exactly do I connect each app?</b></summary><br>

- **Codex and Claude Code:** paste the command into PowerShell and run it.
- **OpenCode, Claude Desktop and others:** add the snippet to the app's configuration file, without removing the other integrations.

Restart the AI app. After first contact, NOMOS shows **Connection verified**.
</details>

<details>
<summary><b>I already have a folder full of projects. Now what?</b></summary><br>

Add it in **Settings → Folders**. The files stay where they are.
</details>

<details>
<summary><b>Where are my files?</b></summary><br>

In the `NOMOS` folder of your Windows user, separate from the app. Updating doesn't touch them.
</details>

<details>
<summary><b>How do I update?</b></summary><br>

From version 1.3.0 on, NOMOS looks for new versions when it opens, downloads them and tells you when they're ready. If you have an earlier version, install the new one manually once.
</details>

<details>
<summary><b>Where did it go when I closed the window?</b></summary><br>

It's still running next to the Windows clock. Double-click the icon to open it again.
</details>

<details>
<summary><b>How do I check the downloaded file?</b></summary><br>

Run this in PowerShell, in the download folder, and compare the result with the `sha256` code next to the file on the release page:

```powershell
Get-FileHash .\NOMOS-Setup-*.exe -Algorithm SHA256
```
</details>

<details>
<summary><b>Is the source code here?</b></summary><br>

No. This repository holds only the installers and this page.
</details>

<br>

<p align="center">
  <img src="media/logo.png" width="72" alt=""><br>
  <b>Stop repeating yourself.</b><br><br>
  <a href="https://github.com/panik182/NOMOS-downloads/releases/latest"><img src="https://img.shields.io/badge/Download_NOMOS-D6A64E?style=for-the-badge" alt="Download NOMOS" height="36"></a>
</p>

<p align="center"><sub>Made by <a href="https://almafuture.pages.dev/nomos">Alma Future</a></sub></p>
