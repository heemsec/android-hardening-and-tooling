# 📱 Android Hardening & Tooling: Galaxy Z Fold 8

A guide to setting up a stock, unrooted Galaxy Z Fold 8 for security work and remote access.

- 🚫 No root
- 🔒 No bootloader unlock
- 🛡️ Knox stays intact

Samsung dropped OEM bootloader unlocking, so these are off the table:

- ❌ Root
- ❌ Custom recovery
- ❌ NetHunter (Lite or full)

This guide works within that. Everything here runs at ADB-level privilege through Shizuku.

📂 Detailed write-ups for each session are in [`session-logs/`](./session-logs/).

🕐 **Last updated:** 2026-10-02

## 🧰 Tested On

- 📱 **Device:** Samsung Galaxy Z Fold 8 (stock, locked bootloader)
  - Snapdragon 8 Elite Gen 5 / Adreno 840
- 💻 **Host:** CachyOS (Arch-based)
- 📦 **App sources:**
  - F-Droid
  - IzzyOnDroid (added as an F-Droid repo)
  - Obtainium (GitHub releases)

## 🔑 What "no root" means on this phone

| Access level | Available? | Why |
|---|---|---|
| Root / Magisk | ❌ | Bootloader is locked |
| Custom kernel (NetHunter full) | ❌ | No custom recovery |
| ADB shell (uid `shell`) | ✅ | Shizuku over wireless debugging |
| Knox container (user 150) | ❌ | Hardware-backed isolation |

## ⚙️ How Shizuku fits in

- 🎯 Grants ADB-level access to apps one at a time
- ↩️ Access can be revoked per app whenever you want
- 🔁 Can auto-start after reboot when connected to trusted Wi-Fi
- ⚠️ Only goes as far as the `shell` user can, so anything needing real root still won't work

## 🗺️ The Passes

The setup is split into nine passes. Each one builds on the last, so do them in order. Pass 1 is required for everything else.

### 1️⃣ Foundation
Get ADB-level privilege working and clean up the device.
- Set up Shizuku over wireless debugging
- Install a shell app that runs through Shizuku
- Debloat with Canta
- Add IzzyOnDroid to F-Droid
- Set up 2FA (Aegis) and a password manager (KeePassDX)

### 2️⃣ Remote Access
Reach your lab from the phone and the phone from your lab.

### 3️⃣ Termux
A proper Linux userland on the phone. Install it from F-Droid, since the Play Store version is outdated.

### 4️⃣ Security Tooling
Recon, network analysis, and other tools that work without root.

### 5️⃣ Gaming / Emulation
Running Windows games through Winlator, plus native emulators.
- Winlator via Obtainium (official build)
- Working container config is in the session logs

### 6️⃣ Media
Players, downloaders, and media management.

### 7️⃣ Audio
Music and audio tools for recording and practice.

### 8️⃣ Documents & Productivity
Office, notes, and document handling.

### 9️⃣ General
Everything that doesn't fit above.

## 📌 Tested Versions

Android tooling can break between versions. These are the ones confirmed working on this device.

| App | Version | Source |
|---|---|---|
| Shizuku | 13.5 | |
| aShell You | | |
| Canta | | |
| Winlator | 11.1.0 (brunodev85, `com.winlator`) | Obtainium |
| GameNative | | |

## 🧹 Debloat

Done with Canta through Shizuku. No root needed.

**Removed without issues** 🗑️
- Bixby (agent + wakeup)
- Samsung Free
- Tips
- People Edge
- Privacy Sandbox
- Meet
- Office Hub

Keep anything you actually use. Removed packages can be restored from Canta if something breaks. Reboot after debloating and make sure the device is stable before moving on.

## ⚠️ Disclaimer

Tested on one device only. Firmware updates can change what works. Do this at your own risk.