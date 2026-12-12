<p align="center">
  <img src="launcher/assets/vxlauncher-banner.jpg" alt="VXLauncher" width="520">
</p>

# VXLauncher

**A fast, Rust-powered Minecraft launcher for Windows PC & Android.**  
Play offline, auto-install missing game files on Play, and customize 3D skins & capes — with zero ads.

[![Release](https://img.shields.io/github/v/release/VishvaGIT-hub/VXLauncher?style=for-the-badge&color=6B4BFF&label=Latest%20Release)](https://github.com/VishvaGIT-hub/VXLauncher/releases)
[![Version](https://img.shields.io/badge/Version-1.1.5-16152A?style=for-the-badge&labelColor=6B4BFF)](https://github.com/VishvaGIT-hub/VXLauncher/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Android-blueviolet?style=for-the-badge)](https://github.com/VishvaGIT-hub/VXLauncher/releases)
[![License](https://img.shields.io/github/license/VishvaGIT-hub/VXLauncher?style=for-the-badge&color=2A2470)](LICENSE)

[Download](#-downloads) • [Features](#-features) • [Tutorial](#-video-tutorial) • [Installation](#-installation) • [File Locations](#-file-locations-windows) • [FAQ](#-faq)

</div>

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| ⚡ **Rust-Powered Speed** | Native GPU interface built in Rust for instant startup, low memory footprint, and smooth 60+ FPS navigation. |
| 🎮 **Rust & Java Editions** | Switch seamlessly between the ultra-fast **Rust Edition (26.3)** and **any Minecraft: Java Edition version** (latest releases, Fabric, Forge, NeoForge, Quilt). |
| 📥 **Auto-Download & Repair** | No third-party launcher needed. Missing `.minecraft` files, libraries, natives, or asset indexes download automatically when you press **Play**. |
| 🎨 **3D Wardrobe (Skins & Capes)** | Upload classic or slim skin PNGs and custom cape PNGs with a live interactive **3D character preview** and persistent **Cape On/Off** toggle. |
| 📱 **VXLauncher Android** | Native mobile edition with the Midnight Glass UI, opening banner animation, touch/controller support, and native mods & shaders. |
| 👤 **Offline & Online Ready** | Play singleplayer and offline servers with your own username, or sign in with Microsoft for online-mode servers. |
| 🔧 **Mods, Shaders & Instances** | Built-in Modrinth browser for mods, resource packs, and shaders, plus isolated instances and Play with Friends invite codes. |
| 🛡️ **Clean & Ad-Free** | Zero sponsor banners, zero pre-added servers, no hidden telemetry, and per-user installation without admin rights. |

---

## 📦 Downloads

| Platform | Package | Requirements |
| :--- | :--- | :--- |
| **Windows PC** | [`VXLauncher-Setup.exe`](https://github.com/VishvaGIT-hub/VXLauncher/releases) | Windows 10 / 11 (64-bit), modern GPU driver |
| **Android** | [`VXLauncher-Android-v1.1.5.apk`](https://github.com/VishvaGIT-hub/VXLauncher/releases) | Android 8.0+ (`arm64-v8a`), Vulkan 1.1 / OpenGL ES |

> [!TIP]
> Grab the latest installers directly from the **[GitHub Releases](https://github.com/VishvaGIT-hub/VXLauncher/releases)** page.

---

## 🎬 Video Tutorial

Watch the full setup & gameplay walkthrough on Google Drive:

👉 **[Watch the VXLauncher Setup & Gameplay Tutorial](https://drive.google.com/file/d/1wc3gE50GK2pHbGkrMM0FZ2UNccRBk9lX/view?usp=sharing)**

---

## 🚀 Installation

### Windows PC
1. Download **`VXLauncher-Setup.exe`** from [Releases](https://github.com/VishvaGIT-hub/VXLauncher/releases).
2. Run the installer — it installs cleanly per-user to `%LOCALAPPDATA%\Programs\VXLauncher` *(no admin rights required)*.
3. Open **VXLauncher**, pick your edition/version, customize your skin & cape in **Wardrobe** *(optional)*, and click **Play**.

### Android
1. Download **`VXLauncher-Android-v1.1.5.apk`** from [Releases](https://github.com/VishvaGIT-hub/VXLauncher/releases).
2. Open the `.apk` on your phone and allow *Install unknown apps* if prompted.
3. Launch **VXLauncher Android**, set up your profile & game resources, and start playing.

---

## 📂 File Locations (Windows)

- **Minecraft game files (versions, libraries, assets):** `%APPDATA%\vxlauncher\minecraft`
  - For **Rust Edition (26.3)**, if `%APPDATA%\.minecraft` already exists with 26.3, VXLauncher uses it directly and automatically repairs any missing files; otherwise it downloads into `%APPDATA%\vxlauncher\minecraft`.
  - For **Java Edition** instances (any version), files are downloaded and managed in `%APPDATA%\vxlauncher\minecraft`.
- **Launcher data, instances, skins & capes:** `%APPDATA%\vxlauncher`
- **Rust Edition worlds, settings & mods:** `%APPDATA%\vxlauncher-game`

---

## ❓ FAQ

<details>
<summary><b>Is VXLauncher free and safe?</b></summary>
<br>
Yes — 100% free, ad-free, zero pre-added sponsor servers, and built without spyware or external runtime dependencies.
</details>

<details>
<summary><b>Do I need a Microsoft account or another launcher?</b></summary>
<br>
No. You can play offline with your own username, skin, and cape, and VXLauncher downloads/repairs missing game files automatically when you press <b>Play</b>. A Microsoft account is only needed for online-mode servers.
</details>

<details>
<summary><b>Which Minecraft versions are supported?</b></summary>
<br>
Both the Rust Edition (26.3) and any Minecraft: Java Edition version (including the latest releases and Fabric/Forge/NeoForge/Quilt).
</details>

---

## 👨‍💻 Credits

Created by **Vishva Dev**

- **GitHub:** [VishvaGIT-hub](https://github.com/VishvaGIT-hub)
- **Instagram:** [@_just.vishva](https://www.instagram.com/_just.vishva/)
- **Releases:** [VXLauncher Releases](https://github.com/VishvaGIT-hub/VXLauncher/releases)

---

<div align="center">

Licensed under the [MIT License](LICENSE).  
<sub>Unofficial fan project. Not affiliated with Mojang or Microsoft.</sub>

</div>
