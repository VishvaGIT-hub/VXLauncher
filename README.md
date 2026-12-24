<div align="center">

<img src="launcher/assets/vxlauncher-banner.jpg" alt="VXLauncher" width="600" />

# VXLauncher

**A fast, Rust-powered Minecraft launcher & client for Windows PC and Android.**  
Play offline or online, auto-install missing game files on Play, customize 3D skins & capes, and enjoy native GPU performance with zero ads.

[![Release](https://img.shields.io/github/v/release/VishvaGIT-hub/VXLauncher?style=for-the-badge&color=6B4BFF&label=Latest%20Release)](https://github.com/VishvaGIT-hub/VXLauncher/releases)
[![Version](https://img.shields.io/badge/Version-1.1.5-16152A?style=for-the-badge&labelColor=6B4BFF)](https://github.com/VishvaGIT-hub/VXLauncher/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Android-blueviolet?style=for-the-badge)](https://github.com/VishvaGIT-hub/VXLauncher/releases)
[![License](https://img.shields.io/github/license/VishvaGIT-hub/VXLauncher?style=for-the-badge&color=2A2470)](LICENSE)

[Downloads](#-downloads) • [PC Features](#-windows-pc-edition) • [Android Features](#-vxlauncher-android-mobile-edition) • [Tutorial](#-video-tutorial) • [Installation](#-installation) • [File Locations](#-file-locations-windows) • [FAQ](#-faq)

</div>

---

## 🌟 Overview

**VXLauncher** is built from the ground up for speed, convenience, and clean gameplay across both desktop and mobile:

- **No bloat, no ads, no sponsor popups:** Clean interface with zero pre-added servers and zero third-party ad cards.
- **Play your way:** Jump straight into singleplayer and offline servers with your own username, skin, and cape — or sign in with a Microsoft account for online-mode servers.
- **Cross-platform experience:** Shared **Midnight Glass** (`#0A0919` / `#6B4BFF`) visual theme, opening banner animation, and full mod/shader/resource-pack support on both **Windows PC** and **Android**.

---

## 📦 Downloads

| Platform | Installer / Package | Architecture & Requirements |
| :--- | :--- | :--- |
| **Windows PC** | [`VXLauncher-Setup-v1.1.5.exe`](https://github.com/VishvaGIT-hub/VXLauncher/releases) | Windows 10 / 11 (64-bit), modern GPU driver |
| **Android** | [`VXLauncher-Android-v1.1.5.apk`](https://github.com/VishvaGIT-hub/VXLauncher/releases) | Android 8.0+ (`arm64-v8a`), Vulkan 1.1 or OpenGL ES |

> [!TIP]
> Always download the latest official installers from the **[GitHub Releases](https://github.com/VishvaGIT-hub/VXLauncher/releases)** page.

---

## 🖥️ Windows PC Edition

| Feature | Details |
| :--- | :--- |
| ⚡ **Rust-Powered Launcher** | Native GPU interface built in Rust & GPUI for instant startup, low RAM usage, and smooth animations. |
| 🎮 **Rust & Java Editions** | Switch between the ultra-fast **Rust Edition (26.3)** and **any Minecraft: Java Edition version** (latest releases, Fabric, Forge, NeoForge, and Quilt). |
| 📥 **Auto-Download & Repair on Play** | No external launcher required. If `.minecraft` or any client jar, library, native file, or asset index is missing, VXLauncher automatically downloads and repairs it when you click **Play**. |
| 🎨 **3D Wardrobe (Skins & Capes)** | Upload any classic or slim skin PNG and custom cape PNG, preview them on an interactive **3D character model**, and toggle capes anytime with the **Cape On/Off** switch — saved across restarts. |
| 📦 **Smart Folder & Jar Detection** | Automatically detects existing `.minecraft` or third-party launcher folders, or lets you pick a custom jar via **Choose jar…** on Home. |
| 🌐 **Servers & Play with Friends** | Host local/dedicated servers or invite friends using shareable invite codes with no port forwarding required, plus a clean Multiplayer list with zero pre-added servers. |
| 🔧 **Mods, Shaders & Instances** | Built-in Modrinth browser for mods, resource packs, and shaders, with completely isolated instance folders. |

---

## 📱 VXLauncher Android (Mobile Edition)

Designed specifically for phones and tablets with the same **VXLauncher Midnight Glass** look and opening banner animation:

| Feature | Details |
| :--- | :--- |
| 🎬 **Midnight Glass UI & Splash** | Features the signature `#0A0919` / `#6B4BFF` theme, layered dusk backdrop, and VXLauncher opening banner animation. |
| 🕹️ **Touch & Controller Support** | Customizable on-screen touch layout, gyro look, vibration feedback, camera-cutout safe zones, and full Bluetooth/USB gamepad support (with 360° & D-pad movement modes). |
| 🚀 **Vulkan 1.1 & OpenGL ES** | Runs on Vulkan 1.1 by default with an easy **OpenGL ES / Auto** graphics switcher in **Diagnostics** for budget or older mobile GPUs. |
| 📊 **Built-in Performance Calibration** | Automatically tests rendering modes on your phone's GPU and selects the fastest configuration for smooth FPS. |
| 🧩 **Native Mods, Shaders & Packs** | Built-in catalog to browse and install mods, resource packs, and mobile-ready shader packs directly on your device, plus custom GPU driver package support (`.adpkg`). |
| 👤 **Accounts & Mobile Wardrobe** | Switch between **Microsoft**, **Ely.by**, and **Offline** profiles, import custom 64×64 / 64×32 skins and capes, and preview them in 3D. |
| 🩺 **Diagnostics & Recovery** | Long-press the app icon → **Diagnostics** to view logs, switch graphics APIs, reset GPU drivers, or export a diagnostic ZIP if your device has trouble starting. |

---

## 🎬 Video Tutorial

Watch the full setup & gameplay walkthrough on Google Drive:

👉 **[Watch the VXLauncher Setup & Gameplay Tutorial](https://drive.google.com/file/d/1wc3gE50GK2pHbGkrMM0FZ2UNccRBk9lX/view?usp=sharing)**

---

## 🚀 Installation

### Windows PC
1. Download **`VXLauncher-Setup-v1.1.5.exe`** from the [Releases](https://github.com/VishvaGIT-hub/VXLauncher/releases) page.
2. Run the installer — installs cleanly per-user to `%LOCALAPPDATA%\Programs\VXLauncher` with Start Menu and Desktop shortcuts *(no administrator rights required)*.
3. Open **VXLauncher**, choose **Rust Edition** or any **Java Edition** version, customize your skin & cape in **Wardrobe** *(optional)*, and press **Play**.
4. Missing game files are downloaded and verified automatically.

### Android
1. Download **`VXLauncher-Android-v1.1.5.apk`** from the [Releases](https://github.com/VishvaGIT-hub/VXLauncher/releases) page.
2. Tap the downloaded `.apk` on your Android device and allow **Install unknown apps** if prompted.
3. Open **VXLauncher Android**, pick your account mode (Offline / Microsoft / Ely.by), set up your game files, and start playing.
4. *(Tip for budget 2–3 GB RAM devices)* Keep render distance between 2–6 chunks for smooth performance; if a device has Vulkan driver issues, long-press the app icon → **Diagnostics** → switch to **OpenGL ES**.

---

## 📂 File Locations (Windows)

- **Minecraft game files (versions, libraries, assets):** `%APPDATA%\vxlauncher\minecraft`
  - For **Rust Edition (26.3)**, if `%APPDATA%\.minecraft` already exists and has 26.3, VXLauncher uses it directly and automatically repairs any missing files; otherwise it downloads into `%APPDATA%\vxlauncher\minecraft`.
  - For **Java Edition** instances (any version), files are downloaded and stored in `%APPDATA%\vxlauncher\minecraft`.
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
No. On PC, you can play offline with your own username, skin, and cape, and VXLauncher downloads/repairs missing game files automatically when you press <b>Play</b>. A Microsoft account is only required for joining online-mode servers.
</details>

<details>
<summary><b>Which Minecraft versions are supported?</b></summary>
<br>
On Windows PC, VXLauncher supports both the <b>Rust Edition (26.3)</b> and <b>any Minecraft: Java Edition version</b> (including the latest releases and Fabric, Forge, NeoForge, and Quilt). VXLauncher Android runs Minecraft 26.3 natively on mobile.
</details>

<details>
<summary><b>Which Android phones are supported?</b></summary>
<br>
The main APK (<code>arm64-v8a</code>) works on almost all 64-bit Android phones and tablets running <b>Android 8.0 or newer</b> with Vulkan 1.1 or OpenGL ES support.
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
