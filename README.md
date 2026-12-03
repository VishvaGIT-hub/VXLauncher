<p align="center">
  <img src="launcher/assets/vxlauncher-banner.jpg" alt="VXLauncher" width="520">
</p>

# VXLauncher — Rust & Java Edition Minecraft Launcher

[![Release](https://img.shields.io/github/v/release/VishvaGIT-hub/VXLauncher?color=purple&label=Release)](https://github.com/VishvaGIT-hub/VXLauncher/releases)
[![Version](https://img.shields.io/badge/Version-1.1.5-6C5CE7)](https://github.com/VishvaGIT-hub/VXLauncher/releases)
[![License](https://img.shields.io/github/license/VishvaGIT-hub/VXLauncher?color=blue)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows-blueviolet)](https://github.com/VishvaGIT-hub/VXLauncher/releases)

A fast, lightweight, Rust-powered Minecraft launcher built for speed, offline play, and effortless setup. Play either the **Rust Edition** or **any Minecraft: Java Edition version** (including the latest releases and mod loaders) with automatic file setup and zero external launcher dependencies.

---

## Key Features

- ⚡ **Rust-Powered Speed:** Native GPU interface built in Rust for instant startup, low memory usage, and smooth navigation.
- 🎮 **Rust Edition & Any Java Edition Version:** Switch between the high-speed Rust Edition (26.3) and **any** Minecraft: Java Edition version (latest releases, Fabric, Forge, NeoForge, Quilt).
- 📥 **Auto-Download & Repair on Play:** No third-party launcher needed — if `.minecraft` or any client jar, library, native, or asset index is missing, VXLauncher automatically downloads and repairs it when you press **Play**.
- 👤 **Play Offline or Online:** Jump straight into singleplayer and offline servers with your custom username, or sign in with a Microsoft account for online-mode servers.
- 🎨 **3D Wardrobe (Offline Skins & Capes):** Upload any classic or slim skin PNG and custom cape PNG in **Wardrobe**, preview them on an interactive **3D character viewer**, and switch your cape anytime with the **Cape On/Off** toggle — persisted across restarts.
- 📦 **Auto-Detect or Pick Your Own Jar:** Automatically finds existing Minecraft folders, or lets you choose a custom jar via **Choose jar…** on Home.
- 🔧 **Mods, Shaders & Instances:** Built-in browser for mods, resource packs, and shaders, plus isolated instances and server hosting / Play with Friends invite codes.
- 🛡️ **Clean, Private & Ad-Free:** Zero ads, zero sponsored/pre-added multiplayer servers, and per-user installation with no administrator rights required.

---

## Tutorial

🎬 **[Watch the VXLauncher Setup & Gameplay Tutorial (Google Drive)](https://drive.google.com/file/d/1wc3gE50GK2pHbGkrMM0FZ2UNccRBk9lX/view?usp=sharing)**

---

## Quick Start

1. Go to the [Releases](https://github.com/VishvaGIT-hub/VXLauncher/releases) page.
2. Download the latest **`VXLauncher-Setup.exe`** installer.
3. Run the installer (installs per-user to `%LOCALAPPDATA%\Programs\VXLauncher` with no admin rights required).
4. Open **VXLauncher**, pick your edition/version, customize your skin & cape in **Wardrobe** (optional), and click **Play** — missing game files are downloaded automatically.

---

## Build from Source

On Windows (PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

Or build the launcher crate directly with Cargo:

```sh
cd launcher
cargo build --release --locked
```

---

## Repository Structure

- `launcher/` — GPUI-based VXLauncher desktop application, offline account/skin/cape manager, mod/version/Java downloaders, and CLI.
- `crates/` — Rust Edition client, world, protocol, cosmetics, mods, shaders, theme, and helper crates.
- `packaging/` — Windows Inno Setup installer (`setup.iss`), application icons, and desktop metadata.
- `WEB/` — Public landing page assets.
- `build.ps1` — Windows build script.

---

## Credits

Created by **Vishva Dev**

- **GitHub:** [https://github.com/VishvaGIT-hub](https://github.com/VishvaGIT-hub)
- **Instagram:** [https://www.instagram.com/_just.vishva/](https://www.instagram.com/_just.vishva/)
- **Releases:** [https://github.com/VishvaGIT-hub/VXLauncher/releases](https://github.com/VishvaGIT-hub/VXLauncher/releases)

---

## License

This project is licensed under the [MIT License](LICENSE) — see the `LICENSE` file for details.

> Unofficial fan project. Not affiliated with Mojang or Microsoft.
