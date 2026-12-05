<div align="center">

<!-- Animated Custom Hero Banner -->
<img src="./.github/assets/hero.svg" alt="StoMount — Turn MicroSD Cards into Adopted Internal Android Storage" width="100%" />

<br/>

<!-- Animated Typing Tagline -->
<a href="https://github.com/ShelumHansana/StoMount">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=2600&pause=1000&color=38BDF8&center=true&vCenter=true&repeat=true&width=760&height=38&lines=Format+MicroSD+as+Encrypted+Adopted+Internal+Storage+%E2%9A%A1;Batch-Migrate+All+3rd-Party+Apps+%26+Media+with+1+Click+%F0%9F%9A%80;Background+Auto-Move+Daemon+Scans+Every+20+Seconds+%F0%9F%94%84;Official+Google+ADB+Bundled+Inside+%E2%80%94+Zero+Setup+Required+%F0%9F%93%A6" alt="Typing SVG" />
</a>

<p align="center">
  <a href="#-downloads"><img src="https://img.shields.io/badge/Platform-Windows_10_%7C_11-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" /></a>
  <a href="#-downloads"><img src="https://img.shields.io/badge/Release-v1.2.0-10B981?style=for-the-badge&logo=github" alt="Version v1.2.0" /></a>
  <img src="https://img.shields.io/badge/ADB-Bundled_Inside-38BDF8?style=for-the-badge&logo=android&logoColor=white" alt="ADB Included" />
  <img src="https://img.shields.io/badge/Dependencies-Python_Stdlib_Only-F59E0B?style=for-the-badge&logo=python&logoColor=white" alt="Zero Dependencies" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-8B5CF6?style=for-the-badge" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="#-downloads"><b>📥 Download v1.2.0</b></a> •
  <a href="#-features">✨ Features</a> •
  <a href="#-how-it-works-under-the-hood">⚙️ Architecture</a> •
  <a href="#-step-by-step-usage">📖 How to Use</a> •
  <a href="#-build-from-source">🛠️ Build from Source</a> •
  <a href="#-troubleshooting">❓ FAQ</a>
</p>

</div>

---

## 🌟 Why StoMount?

<table>
<tr>
<td width="16%" align="center">
  <img src="app_icon.png" alt="StoMount Icon" width="110" />
</td>
<td width="84%">

Android phones frequently run out of internal storage while high-capacity MicroSD cards sit mostly idle, restricted to photos and videos. Although Android natively supports **Adopted Storage** (mounting an SD card as unified internal storage so apps and games can live directly on it), most manufacturers hide or disable that option in Settings.

**StoMount unlocks Adopted Storage safely**—wrapping low-level Android Storage Manager (`sm`) and Package Manager (`pm`) ADB commands inside a sleek, zero-setup Windows desktop application with built-in Google ADB binaries.

</td>
</tr>
</table>

---

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💾 Step 1: Safe 1-Click SD Adoption</h3>
      <ul>
        <li>Automatically detects inserted SD card hardware disks (<code>sm list-disks</code>).</li>
        <li>Protected by strict <b>two-factor wipe confirmation</b> (checkbox + typing <code>YES</code>) to prevent accidental data loss.</li>
        <li>Formats as private storage and automatically polls for the mounted volume UUID.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🚀 Step 2: Batch App &amp; Media Migration</h3>
      <ul>
        <li>Scans all movable 3rd-party packages (<code>pm list packages -3</code>) with single-app search &amp; filter controls.</li>
        <li>Batch-transfers apps with a live progress bar and real-time ADB console stream.</li>
        <li>Runs <code>pm move-primary-storage</code> to seamlessly relocate shared media &amp; downloads.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔄 20-Second Auto-Move Daemon</h3>
      <ul>
        <li>Lightweight background monitor checks connected devices every <b>20 seconds</b> for newly installed apps.</li>
        <li>Automatically migrates new Play Store installs onto Adopted SD storage hands-free.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>↩️ Storage Revert &amp; Portable Restore</h3>
      <ul>
        <li><b>1-Click Reset:</b> Moves all 3rd-party apps and primary media back to phone internal storage (<code>internal</code>).</li>
        <li><b>Portable Reformat:</b> Converts the SD card back to standard FAT/exFAT portable storage (<code>sm partition public</code>) for PCs &amp; cameras.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 📥 Downloads

Choose the distribution package that fits your workflow (**Zero Python, Android SDK, or Admin privileges required**):

| Package | Format | Description | Download |
| :--- | :---: | :--- | :---: |
| **`StoMount_Setup.exe`** | 💿 Windows Installer | User-space setup wizard with Desktop shortcut, Start Menu entry & uninstaller. | [**Download Setup**](dist/StoMount_Setup.exe) |
| **`StoMount.exe`** | 📁 Portable Binary | Single self-contained `.exe` with embedded Google ADB—double-click & run anywhere. | [**Download Portable**](dist/StoMount.exe) |
| **`StoMount-v1.2-Windows.zip`** | 📦 Complete Bundle | Full release archive containing both Setup installer, Portable `.exe`, and icons. | [**Download v1.2 ZIP**](dist/StoMount-v1.2-Windows.zip) |

> [!TIP]
> **No Administrator Rights Needed!** `StoMount_Setup.exe` installs cleanly into `%LOCALAPPDATA%\Programs\StoMount`, making it compatible with restricted university and office PCs.

---

## ⚙️ How It Works Under the Hood

```mermaid
flowchart LR
    UI["🖥️ StoMount Win32 GUI\n(Python Standard Library)"] --> ADB["🔌 Embedded Google ADB\n(platform-tools/adb.exe)"]
    ADB -->|1. Detect & Partition| SM["💾 Storage Manager\nsm list-disks / partition private"]
    SM -->|Extract Volume UUID| PM["📦 Package Manager\npm move-package & primary-storage"]
    ADB -->|20s Background Poll| Daemon["🔄 Auto-Move Daemon\nAuto-migrates new installs"]
    ADB -->|Optional Restore| Revert["↩️ Restore Wizard\nsm partition public"]
```

---

## 📖 Step-by-Step Usage

1. **Enable USB Debugging on Android:** Go to **Settings → About Phone**, tap **Build Number** 7 times, then open **Developer Options** and enable **USB Debugging**.
2. **Connect via USB:** Plug your phone into your Windows PC, check **"Always allow from this computer"** on the phone prompt, and confirm StoMount shows **`● Connected`**.
3. **Adopt MicroSD (Step 1):** Click **⚡ Mount SD Card as Internal Storage**, confirm your backup (`YES` + checkbox), and let StoMount partition the card and capture its UUID.
4. **Migrate Apps & Media (Step 2):** Click **🚀 Move All Apps & Content to SD Card** (and optionally toggle **Auto-Move Daemon** `ON`).

> [!WARNING]
> **Backup First!** Adopting an SD card for the first time encrypts and formats the card to your phone. Copy any existing photos or files off the MicroSD card to your PC before running Step 1.

---

## 🛠️ Build from Source

StoMount is built strictly with **Python's standard library**—zero `pip` runtime packages are needed to run from source.

```powershell
# 1. Clone & run directly from Python 3.10+
git clone https://github.com/ShelumHansana/StoMount.git
cd StoMount
python stomount.py

# 2. Compile standalone portable executable (.exe)
pip install pyinstaller
pyinstaller --noconfirm --onefile --windowed `
  --icon="app_icon.ico" `
  --add-data "app_icon.ico;." `
  --add-binary "platform-tools/*;platform-tools" `
  --name "StoMount" stomount.py

# 3. Compile Windows Setup Wizard (Inno Setup 6)
& "$env:LOCALAPPDATA\Programs\Inno Setup 6\ISCC.exe" "StoMount_Setup.iss"
```

---

## 📂 Project Structure

```text
StoMount/
├── stomount.py                 # Core GUI application, ADB controller & Auto-Move daemon
├── StoMount_Setup.iss          # Inno Setup 6 installer script
├── Install-StoMount.bat        # 1-click portable batch installer
├── app_icon.ico / app_icon.png # Multi-resolution branding & taskbar icons
├── platform-tools/             # Bundled official Google Android ADB binaries
├── website/                    # Interactive product landing page & live visualizer
└── dist/                       # Compiled v1.2.0 Windows Setup, Portable EXE & ZIP
```

---

## ❓ Troubleshooting

<details>
  <summary><b>📱 Phone displays "Unauthorized" in StoMount</b></summary>
  <br/>
  Unlock your phone screen and look for Android's <i>"Allow USB debugging?"</i> security prompt. Check <b>"Always allow from this computer"</b>, tap <b>Allow</b>, and click <b>↻ Refresh</b> in StoMount.
</details>

<details>
  <summary><b>💾 No SD card disks detected in Step 1</b></summary>
  <br/>
  Ensure the MicroSD card is seated properly and readable by Android. On heavily customized OEM ROMs, also enable <b>"Force allow apps on external"</b> inside <b>Developer Options</b> and reboot.
</details>

<details>
  <summary><b>🔒 Certain banking or system apps are skipped during migration</b></summary>
  <br/>
  Apps that declare <code>android:installLocation="internalOnly"</code> (such as banking, authenticator, or core system services) are locked to internal storage by Android for security. StoMount safely skips them and continues migrating all other apps.
</details>

---

## 📄 License

Licensed under the **MIT License** — see [`LICENSE`](LICENSE) for details.

<div align="center">

<br/>

**Built with ❤️ for the Android & Windows Community by [Shelum Hansana](https://github.com/ShelumHansana)**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:060b14,50:0d1829,100:10b981&height=110&section=footer" width="100%" alt="Footer" />

</div>
