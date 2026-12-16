# Zenith Data Recovery (`v0.2.0-alpha`) by Rejul (RJ)

**A fast, local-first Windows data recovery desktop app with Cross-OS Filesystems, BitLocker Decryption, DVR/Mobile Recovery, File Repair, and Built-in MCP Agent Integration.**

Recover deleted, formatted, or lost files from **NTFS, FAT32, exFAT, BitLocker, APFS, HFS/HFS+, Linux (`ext2/3/4`), DVR/CCTV (`WFS`, `Hikvision`, `Dahua`, `AvTech`), iOS/Android backups**, and raw/unallocated drives or disk images.

![Version](https://img.shields.io/badge/version-0.2.0--alpha-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20(64--bit)-blue)
![License](https://img.shields.io/badge/license-Proprietary%20Freeware-lightgrey)
![MCP](https://img.shields.io/badge/MCP-Stdio%20%26%20HTTP%2FSSE-10B981)

![Zenith Data Recovery - Recovery Source](docs/screenshots/recovery-source.jpg)

> [!IMPORTANT]
> **Roadmap & Open-Source Plan (Alpha -> Beta):**
> Current `v0.2.0-alpha` builds are released as closed-source freeware binaries while we stabilize the core recovery engines (BitLocker, encrypted APFS, Deep Fragment Reassembly, DVR/mobile carving) and finalize licensing. **Once the project reaches a stable `beta`, the full source code will be published under an open-source copyleft license (`GPL-3.0` / `AGPL-3.0`).**
>
> **Safe Testing & Verification Right Now:**
> - **Checksums (`SHA256SUMS.txt`):**
>   - `ZenithDataRecovery-0.2.0-alpha-setup.exe` (`31.8 MB`): `f45d772e126cb15a585a3bccc83ff4f51a9cfd3d3820a4f8a78b1ac1bade103e`
>   - `ZenithDataRecovery-0.2.0-alpha-portable.zip` (`49.9 MB`): `fc371033f1ed06bf48e883a999561e334636f8ccb351fa33cc9f24b3441faac5`
> - **VirusTotal Scans:** [Setup `.exe` Report](https://www.virustotal.com/gui/file/f45d772e126cb15a585a3bccc83ff4f51a9cfd3d3820a4f8a78b1ac1bade103e?nocache=1) · [Portable `.zip` Report](https://www.virustotal.com/gui/file/fc371033f1ed06bf48e883a999561e334636f8ccb351fa33cc9f24b3441faac5?nocache=1)
>   - *Note on Heuristic Flags (`!ml`):* Unsigned disk-recovery binaries and NSIS installers that bundle embedded executables and open raw block devices (`CreateFileW` on `\\.\PhysicalDriveN` / `\\.\X:` and `DeviceIoControl` sector-geometry queries) can trigger generic ML heuristic flags such as `Trojan:Script/Wacatac.C!ml` or `Generic.ml`. The `!ml` suffix indicates a machine-learning heuristic on an unsigned binary rather than a verified signature. Verify the SHA-256 hash above before running, or test read-only on a virtual `.img` / `.dd` disk image first.
> - **Safe Virtual Disk Testing:** Test read-only on a virtual `.img` / `.dd` disk image first — no need to risk a live physical drive.
>
> **Cautious about running closed-source alpha builds?** **Star & Watch** this repository to get notified the moment the auditable `beta` source code drops!
>
> See **[CHANGELOG.md](CHANGELOG.md)** for the full `v0.2.0-alpha` release notes.

---

## What's New in `v0.2.0-alpha`

* **New Deep-Navy Desktop UI:** Collapsible `#0F172A` sidebar, standard `Target:` topbar selector, static pinned `Recover →` footer bar, soft-elevation buttons, Windows Explorer Icon/List/Details views, and inline File Preview (double-click or right-click).
* **Bundled MCP Server (`zenith-mcp.exe`) with Token Auth & HTTP/SSE:** Connect **Antigravity, Claude Desktop, Cursor, Windsurf, or external/cloud AI agents** directly from **AI Integration -> MCP & Agent Access**. Supports both local `stdio` (`ZENITH_MCP_TOKEN`) and local **HTTP/SSE** (`http://127.0.0.1:4789/mcp` with `Authorization: Bearer <token>`). See **[docs/MCP_SETUP.md](docs/MCP_SETUP.md)**.
* **BitLocker (`-FVE-FS-`) Decryption:** Unlock encrypted Windows volumes and `.img`/`.dd` images with your 48-digit recovery key or password.
* **Apple & Linux Support:** Recover from **APFS** (including encrypted volumes), **HFS / HFS+**, and **Linux `ext2/ext3/ext4`**.
* **DVR/CCTV & Mobile Recovery:** Support for **Dahua**, **Hikvision (`0x01` / Brainaire)**, and **AvTech** DVRs, plus a guided **iOS & Android** recovery workflow with SQLite Delete Record carving.
* **File Repair:** Repair truncated **MP4/MOV/H.264**, **JPEG/PNG/BMP**, **PDF**, and **DOCX/XLSX/PPTX/ZIP** files.

---

## Key Features

- **Dual Scan Engines (`Simple Scan` & `Deep Scan`) + Deep Fragment Reassembler:**
  - **Simple Scan (Fast):** Reconstructs live and deleted directory trees across NTFS (`$MFT`, `$Bitmap`, `$I30`, `$RECYCLE.BIN`), FAT32, exFAT, APFS, HFS/HFS+, and ext2/3/4.
  - **Deep Scan & Deep Fragment Reassembly:** Multi-threaded sector-aligned raw carving (`380+` formats) with **Deep Fragment Reassembler** (bifragment gap carving & split-file reassembly for fragmented JPEGs, OLE2/Office documents, MP4/MOV, and DVR streams across cluster gaps), significantly increasing the chance of recovering intact, openable files, backed by crash-resumable SQLite checkpoints (`Pause`, `Resume`, `Export Save`, `Import Save`).
- **Explorer-Style Case Browsing:**
  - Browse by **Path**, **By type**, or **Deleted**, with live search, type/status filter chips, folder checkboxes, and Icon / List / Details views.

![Zenith Data Recovery - Scan & Tree](docs/screenshots/scan-and-tree.jpg)

- **Safe Copy-Out Recovery:**
  - Multi-threaded recovery with SHA-256 verification, bad-sector handling, and same-drive / low-space warnings.
- **Local-First AI & MCP Integration:**
  - Optional BYOK AI (`Gemini`, `OpenAI`, `Ollama`) stored in **Windows Credential Manager**.
  - Built-in **MCP Server** (`stdio` + `HTTP/SSE`) exposing 10 recovery, partition-search, repair, and mobile tools.

---

## Download & Install (Windows 10 / 11 — 64-bit)

Download the latest `v0.2.0-alpha` release from **[GitHub Releases](https://github.com/rejul/Zenith-Data-Recovery/releases)**:

1. **Portable Edition:** Download **`ZenithDataRecovery-0.2.0-alpha-portable.zip`**, extract it to a **different drive** than the one you are recovering from, and run **`ZenithDataRecovery.exe`** as Administrator (`zenith-mcp.exe` is included right beside it).
2. **Windows Installer:** Run the NSIS setup `.exe` (`zenith-mcp.exe` is installed under `resources\mcp\`).
3. **Verify Checksum:** Check the SHA-256 hash against [`SHA256SUMS.txt`](SHA256SUMS.txt).
4. Follow **[INSTALL_GUIDE.md](INSTALL_GUIDE.md)** and **[docs/MCP_SETUP.md](docs/MCP_SETUP.md)** for setup details.

---

## Platform Support

Zenith runs on **Windows 10 / 11 (64-bit)** today. Support for other operating systems is planned (see the roadmap below).

| Operating system | Status | Notes |
| --- | --- | --- |
| **Windows 10 / 11 (64-bit)** | Available (`alpha`) | Installer and portable build. Run as Administrator to read physical drives. |
| **Linux (x86-64)** | Planned | Packages such as AppImage and `.deb`. Reads block devices like `/dev/sdX` and `/dev/nvmeXnY`, which needs root. |
| **macOS (Apple Silicon and Intel)** | Planned | Signed `.dmg`. Reads `/dev/diskN` and needs Full Disk Access. |

**What "multi-OS" means here:**
- **Where the app runs.** The desktop app is built with Tauri, which can target Windows, Linux and macOS. The planned work is the raw-disk access layer, the permission prompts and the installers for each system.
- **What Zenith can already read.** Reading `APFS`, `HFS+` and Linux `ext2/3/4` volumes already works from Windows. It does not need a Mac or Linux machine.
- **Same engines everywhere.** The scan and recovery engines are meant to behave the same on every system, so a case saved on one OS opens on another.
- **The safety rules stay the same.** Source drives are opened read-only, and recovered files go to a different drive.

---

## Future Roadmap

Items below are plans, not promises. Order and scope may change based on testing and feedback.

- **Phase 1 — `v0.2.x-alpha` (Current: Hardware QA & Stabilization):**
  - Community testing and edge-case hardening across **BitLocker**, **encrypted APFS**, **Linux `ext2/3/4`**, **Dahua/Hikvision/AvTech DVRs**, and **iOS/Android Mobile Recovery**.
  - Publish safe sample `.img` test fixtures so testers can verify recovery and Deep Fragment Reassembly without risking physical drives.
  - Deeper NTFS recovery of recently deleted files from the filesystem's own journals (`$MFTMirr`, change journal and the `$LogFile` transaction log), with results clearly marked as found in the journal.
- **Phase 2 — Multi-OS Support:**
  - **Linux build:** raw block-device access, root / `pkexec` elevation, AppImage and `.deb` packages, and a Linux build of the bundled MCP server.
  - **macOS build:** `/dev/diskN` access, Full Disk Access guidance, and a signed and notarized `.dmg` for Apple Silicon and Intel.
  - One shared test suite that runs the same disk-image fixtures on all three systems before each release.
  - Per-OS install guides and checksums published next to the Windows ones.
- **Phase 3 — `beta` Milestone (Open-Source Release):**
  - Publish the **full source code** under a copyleft open-source license (**`GPL-3.0`** / **`AGPL-3.0`**) for full security auditability and community PRs.
  - Set up automated GitHub Actions release builds for every supported OS, checksum generation, and contributor guidelines.
- **Phase 4 — `v1.0` & Beyond:**
  - Expanded RAID / LVM / Storage Spaces reconstruction, deeper mobile & encrypted container support, and broader MCP agent automation workflows.
  - Wider file-repair coverage and more DVR/CCTV vendor formats.
  - Command-line recovery mode for scripting and headless servers.

---

## Licensing, Open-Source Roadmap & Legal

- **Open-Source Roadmap:** Zenith Data Recovery is currently released as proprietary freeware during `alpha` testing. **Once the software reaches a mature, high-level `beta` milestone, the source code will be open-sourced.**
- **[LICENSE](LICENSE)** — Proprietary Freeware License
- **[EULA.txt](EULA.txt)** — End User License Agreement (`v0.2.0-alpha`)
- **[ABOUT_NOTICE.txt](ABOUT_NOTICE.txt)** — About & Alpha Safety Notice
- **[THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)** — Open-source & third-party component notices
- **[SECURITY.md](SECURITY.md)** — Security & vulnerability reporting policy
