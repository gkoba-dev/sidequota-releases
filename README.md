# SideQuota: installation

SideQuota shows, in a slim bar on the edge of your screen, how much of your AI subscription limits you have used on
Windows: Codex, Claude Code and Antigravity. You see the percentage used of the 5-hour and weekly windows, when each
one resets and, for Claude, extra-usage credits, without opening any website.

You install it once. After that, the app receives new versions by itself.

**[Download the latest version](../../releases/latest)** (file `SideQuota-Setup-<version>.exe`)

This repository is private: to download, accept the invitation sent to your email and sign in to GitHub with the
invited account.

The app's interface is in Brazilian Portuguese; this guide shows each label as it appears on screen, with a
translation.

## Before installing

- Windows 10 or 11, 64-bit.
- At least one tool installed and signed in to **your** account. SideQuota has no account of its own: it reads usage
  through the session those tools already have.
  - **Claude Code** (with a Claude subscription; an API key does not have these limits): in PowerShell,
    `irm https://claude.ai/install.ps1 | iex`, then `claude auth login`.
  - **Codex** (ChatGPT account): the Codex app, or, with Node.js installed, `npm install -g @openai/codex`, then
    `codex login`.
  - **Antigravity**: the `agy` CLI signed in, and/or the Antigravity IDE. IDE usage only updates while the IDE is open.
  - If any of these commands change, follow the provider's official installation instructions.

## Install

1. In **Releases**, open the latest version and download `SideQuota-Setup-<version>.exe`.
2. Run the file. The installer is not digitally signed, so Windows may show
   **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
   If your company's IT blocks the file, tell whoever sent you the link.
3. The installer runs by itself, for your user only, without administrator rights, and opens SideQuota when done.
4. From then on it starts with Windows. To open it manually, search for **SideQuota** in the Start menu.

## First use

1. On first launch, the panel lists the tools found on your computer. Tick the ones you want to follow and click
   **Concluir** (Done). If one shows **Não encontrado** (Not found), install it, sign in, and click
   **Verificar de novo** (Check again).
2. SideQuota then becomes a slim bar on the **right edge** of the monitor your mouse is on. The fill level is the
   main tool's usage. Hover over it to open the panel; move the mouse away to close it.
3. The large number is the main tool's most-used limit. Click a line in the footer to make that tool the main one.
   Red and amber mean a limit is close to running out.

To change the tools later: SideQuota icon in the system tray (next to the clock) → **Configurar provedores…**
(Configure providers).

## Updates

The app checks for new versions on launch and every 4 hours. When it finds one, it downloads it in the background
and verifies that the file arrived intact. Then the panel shows **Versão <version> pronta · Reiniciar**
(Version ready · Restart):

- **Reiniciar** (Restart) installs it now and reopens SideQuota.
- If you ignore the notice, the new version is installed when you close the app.

The tray icon menu shows the installed version, and **Procurar atualizações** (Check for updates) checks right away.
Your choices (theme, tools, main tool) are kept across updates.

## Data and privacy

- The app runs on your computer. Your choices are stored in `%APPDATA%\sidequota`.
- SideQuota has no server of its own and sends nothing to whoever distributed the app. To show usage, it queries each
  provider with the session you already have: Claude through the Claude Code session, Codex and Antigravity through
  their own programs. It only reads usage: it sends no prompts, makes no model requests, does not copy your
  credentials and changes nothing in your subscription.
- Apart from that, it only goes online to check for updates in this repository.

## Uninstall

Open **Windows Settings → Apps → Installed apps → SideQuota → Uninstall**. The start-with-Windows entry is removed too.
Your choices in `%APPDATA%\sidequota` are kept; delete that folder if you are not reinstalling.

## Common problems

| Situation | What to do |
| --- | --- |
| "Windows protected your PC" | **More info → Run anyway** (the installer is not digitally signed) |
| I can't find SideQuota on screen | It sits on the right edge of the monitor your mouse is on. Or click the tray icon → **Expandir / Recolher** (Expand / Collapse) |
| A tool shows "Não encontrado" (Not found) | Install it and sign in, then tray → **Configurar provedores…** → **Verificar de novo** (Check again) |
| "Falha ao atualizar" (Update failed) or "sem conexão" (no connection) | Sign in again in the tool itself (`claude auth login`, `codex login`, `agy`) and click refresh in the panel |
| Antigravity IDE shows "sem conexão" | IDE usage is only read while the Antigravity IDE is open |
| "Não foi possível procurar atualizações" (Could not check for updates) | No internet, or GitHub is blocked on the company network; the app tries again later |
| Anything else | Tray → **Copiar diagnóstico** (Copy diagnostics) and paste the text to whoever sent you the app (it contains no emails or passwords) |

---

This repository only holds SideQuota installers; the installed app checks the Releases here to update itself.
