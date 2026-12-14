# Installation & Setup Guide — Zenith Data Recovery (`v0.1.0-alpha`)

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Privileges:** Administrator rights (required by Windows for raw volume/disk access `\\.\X:` or `\\.\PhysicalDriveN`; scanning `.img`/`.dd` image files works without admin)
- **Runtime:** WebView2 Runtime (built into Windows 11 and modern Windows 10)

---

## Option 1: Portable Edition (Recommended for Alpha)

1. Download **`ZenithDataRecovery-0.1.0-alpha-portable.zip`** from **GitHub Releases**.
2. Verify the SHA-256 checksum against [`SHA256SUMS.txt`](SHA256SUMS.txt):
   ```powershell
   Get-FileHash .\ZenithDataRecovery-0.1.0-alpha-portable.zip -Algorithm SHA256
   ```
3. Extract the `.zip` to a folder on a **different drive** than the one you plan to recover from (for example, `C:\Tools\ZenithDataRecovery`).
4. Right-click **`ZenithDataRecovery.exe`** and choose **Run as administrator** (or approve the UAC prompt).

> **Windows SmartScreen Notice:** Because `v0.1.0-alpha` is an unsigned alpha release, SmartScreen may show *"Windows protected your PC"*. After verifying the SHA-256 hash above, click **More info -> Run anyway**.

---

## Option 2: Standard Installer (When Available)

When an `.exe` / `.msi` installer is published on GitHub Releases:
1. Verify its SHA-256 checksum against `SHA256SUMS.txt`.
2. Run the installer, review [`EULA.txt`](EULA.txt), and install to a drive other than the damaged/formatted drive.

---

## Optional: PhotoRec Extra Engine Setup

Zenith Data Recovery includes **The Sleuth Kit** (`tsk`) out of the box, and supports **PhotoRec** as an optional secondary carving engine (not bundled):

1. Download TestDisk & PhotoRec from CGSecurity.
2. Extract it anywhere on your PC.
3. In Zenith Data Recovery, open **Settings -> PhotoRec**, click **Browse**, and select the folder containing `photorec_win.exe` (or its parent folder).

---

## Optional: AI Integration (BYOK)

By default, Zenith makes **zero** network requests. To optionally use AI for suggesting human-readable names for raw carved files or reassembling split text fragments:

1. Open **AI Integration** in the left sidebar.
2. Choose **Gemini**, **OpenAI**, or **Ollama (Local)**.
3. Enter your API key (saved securely in **Windows Credential Manager**) and optionally specify a model name (leave blank for Gemini auto-discovery).
4. Click **Test Connection** to verify connectivity.

---

## Safe Recovery Checklist

- **Stop writing** to the affected drive immediately after data loss.
- **Always recover to a different physical drive** (Zenith warns you if the destination is on the same drive or has insufficient free space).
- On **SSDs**, deleted blocks may be cleared by **TRIM**; test on non-critical data or a read-only disk image first.
- Use **Export Save** (`.zdr` / case DB) during long Deep Scans so you can pause and resume later.
