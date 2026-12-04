<div align="center">

<img src="banner.png" alt="ROVIX Manager: Roblox account manager and multi-client launcher for Windows" width="100%">

A local-only Roblox account manager and multi-client launcher for Windows.<br>
Your cookies stay encrypted on your PC.

### [⬇️ Download for Windows](../../releases/latest)

![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-8b2cf5?style=for-the-badge&logo=windows)
![License MIT](https://img.shields.io/badge/license-MIT-8b2cf5?style=for-the-badge)
![Tauri 2](https://img.shields.io/badge/Tauri-2-24c8db?style=flat-square&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-dea584?style=flat-square&logo=rust&logoColor=black)
![React](https://img.shields.io/badge/React-61dafb?style=flat-square&logo=react&logoColor=black)

[Features](#-features) · [Install](#-install) · [Quick start](#-quick-start) · [Safety](#-safety-and-privacy) · [FAQ](#-faq) · [Build](#-build-from-source) · [Credits](#-credits)

<img src="home.png" alt="ROVIX Home page" width="100%">

<sub>Screenshots use demo data.</sub>

</div>

## 💡 What is ROVIX?

Playing on several Roblox accounts usually means signing out, signing in and finding the game again. ROVIX removes that:

- **Add each account once**, through Roblox's own sign-in page.
- **See every account at a glance**: status, Robux, friends, and whether the sign-in still works.
- **Paste a game link** and launch one account or many, even into the same server.
- **Run several Roblox windows side by side** and bring back any that crash or get kicked.

## 📸 Screenshots

| | |
|---|---|
| <img src="accounts.png" alt="Accounts"><br>**Accounts**: statuses, groups and a details panel | <img src="play.png" alt="Play"><br>**Play**: choose who plays, then where |
| <img src="performance.png" alt="Performance"><br>**Performance**: presets for running more clients | <img src="security.png" alt="Security"><br>**Security**: master password, recovery code, auto-lock |
| <img src="appearance.png" alt="Appearance"><br>**Appearance**: themes, accent and corners | <img src="settings.png" alt="Settings"><br>**Settings**: searchable, by area or goal |

## ✨ Features

### 🔐 Encrypted vault
- Cookies are encrypted with Windows DPAPI, or with a master password (Argon2id + AES-256-GCM).
- The whole database is encrypted with SQLCipher.
- Auto-lock, optional recovery code, and Windows Hello or password confirmation before reveal, copy or export.
- Encrypted backups.

### 👥 Accounts
- Avatars, live presence, Robux, limiteds value, friends, followers and 2-step status.
- Groups, aliases, notes, favourites, search and filters.
- Check one sign-in or all of them. A **MAIN** account stays out of select-all.

### 🚀 Launching
- Paste a game link, place ID, job ID, private server, share link, profile or `@username`.
- Join a friend, save favourites, browse games inside the app, or return to the last server.
- Batch launch into the same server or spread across servers.

### 🪟 Multi-instance and window tools
- Several clients side by side, with live previews on Home.
- Hide, shrink, tile, minimise or close clients. Resize below Roblox's normal minimum.

### 🔁 Reliability
- Auto-rejoin after disconnects. Optional restart for crashed, frozen or memory-hungry clients.
- A crash breaker stops retrying an account that keeps failing. Optional anti-AFK.

### 📈 Performance and monitor
- **Max alts**, **Balanced** and **Roblox defaults** presets, with every change shown first.
- FPS cap, lowest graphics, allowlisted graphics flags, CPU limits, core pinning and memory trims.
- Per-client CPU, memory, disk, network and uptime.

### 🗺️ Also included
- Server browser, game details and badges.
- Discord alerts to your own webhook, and optional rich presence ([setup](#discord-rich-presence)).
- Roblox update checks, installing only Roblox-signed installers.
- News from the Roblox DevForum and Newsroom.
- Public-network protection, modpacks, custom themes, background images and cookie export.
- 18 languages, including right-to-left Arabic.

### Not included
Compared with RoALT, ROVIX has no remote phone/PC dashboard, self-updater, online counter, sponsor card or donation screens.

## 📥 Install

### [⬇️ Download ROVIX Setup](../../releases/latest)

1. On the latest release, download **`ROVIX-Setup-1.0.0.exe`**.
2. Run it. No admin rights are needed.
3. Open ROVIX from the Start menu or desktop shortcut.

You can also build it yourself: see [Build from source](#-build-from-source). GitHub users can run **Actions → Build ROVIX** and download the `ROVIX-windows` artifact.

| Requirement | |
|---|---|
| Windows | 10 (1809 or later) or 11, x64 |
| WebView2 Runtime | Built into Windows 11 |
| Roblox | Installed normally |

The installer isn't code-signed, so Windows SmartScreen may warn you. Data is stored in `%LOCALAPPDATA%\ROVIX`.

## 🏁 Quick start

1. **Add an account:** press **Add account** (`Ctrl+N`) and sign in on Roblox's page, or paste a `.ROBLOSECURITY` cookie of your own account.
2. **Protect the vault (optional):** set a master password in **Settings → Security** and keep the recovery code somewhere off this PC.
3. **Launch:** open **Play**, pick accounts, paste a game link and press `Ctrl+Enter`.
4. **Run several:** multi-instance is on by default. Start ROVIX before Roblox.
5. **Keep them running:** turn on auto-rejoin in **Settings → Launching**.

| Keys | Action |
|---|---|
| `Ctrl+N` | Add account |
| `Ctrl+F` | Search accounts |
| `Ctrl+Enter` | Play |
| `F5` | Refresh |

### Discord rich presence
Create an application at <https://discord.com/developers/applications>, upload an art asset named `rovix`, put the application ID in `CLIENT_ID` in `src-tauri/src/rpc.rs`, and rebuild.

## 🔒 Safety and privacy

- No ROVIX account, server or telemetry.
- Network traffic goes to Roblox, plus: the DevForum and Newsroom for News, your Discord webhook if set, and Rolimons only if you turn its values on.
- Encryption protects against a copied database. With DPAPI only, software running as your Windows user could still reach it; a master password protects the vault while locked.
- **Never share** a cookie, backup or password, including with someone claiming to help you.
- Use ROVIX only with accounts you own. Roblox doesn't officially support running several clients.

## ❓ FAQ

**Roblox is already running?** Use **Close Roblox** or **Take over** when ROVIX offers it.

**Cookie expired?** Roblox ended the sign-in. Add the account again.

**Forgot the master password?** Use your recovery code on the unlock screen (same Windows user and PC). Without it, the password cannot be recovered.

**Can I import my RoALT data folder?** No. ROVIX uses its own names inside the encryption, so add your accounts again.

## 🔨 Build from source

Install [Node.js 22](https://nodejs.org), [Rust](https://rustup.rs), Visual Studio Build Tools (C++ workload) and Perl (for example Strawberry Perl, used to build OpenSSL).

```powershell
npm ci
npm run tauri dev                      # run while developing
npm run tauri build -- --no-bundle     # src-tauri\target\release\rovix.exe
```

For an installer, add [Inno Setup 6](https://jrsoftware.org/isdl.php) and run `scripts\build-installer.ps1`.

## 📁 Project layout

```
src/              React interface
src-tauri/src/    Rust backend (vault, storage, launcher, instances)
installer/        Inno Setup script
scripts/          build and test scripts
```

## 🙏 Credits

ROVIX Manager is based on **[RoALT](https://github.com/inspectsoftware/RoALT) by inspectsoftware**. Its code, including the features and encryption design, is the foundation of this project and is used under the MIT License. The original copyright notice is kept in [LICENSE](LICENSE); see also [NOTICE.md](NOTICE.md).

ROVIX is not RoALT and is not made or endorsed by its authors.

The interface uses the **Geist** and **Geist Mono** fonts, under the SIL Open Font License 1.1. Rust and JavaScript libraries keep their own licences.

## ⚖️ License and disclaimer

MIT, see [LICENSE](LICENSE). Not affiliated with, endorsed by or sponsored by Roblox Corporation. Roblox is a trademark of Roblox Corporation.
