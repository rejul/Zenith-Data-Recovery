# Zenith Data Recovery (`v0.2.0-alpha`) by Rejul (RJ)

**A fast, local-first Windows data recovery desktop app with Cross-OS Filesystems, BitLocker Decryption, DVR/Mobile Recovery, File Repair, and Built-in MCP Agent Integration.**

Recover deleted, formatted, or lost files from **NTFS, FAT32, exFAT, BitLocker, APFS, HFS/HFS+, Linux (`ext2/3/4`), DVR/CCTV (`WFS`, `Hikvision`, `Dahua`, `AvTech`), iOS/Android backups**, and raw/unallocated drives or disk images.

![Version](https://img.shields.io/badge/version-0.2.0--alpha-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20(64--bit)-blue)
![License](https://img.shields.io/badge/license-Proprietary%20Freeware-lightgrey)
![MCP](https://img.shields.io/badge/MCP-Stdio%20%26%20HTTP%2FSSE-10B981)

![Zenith Data Recovery - Recovery Source](docs/screenshots/recovery-source.jpg)

> **Open-Source Plan:** Zenith Data Recovery is currently released as freeware binaries during `alpha` testing. **Once it reaches a high-level `beta`, we will upload and open-source the full source code.**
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

## Licensing, Open-Source Roadmap & Legal

- **Open-Source Roadmap:** Zenith Data Recovery is currently released as proprietary freeware during `alpha` testing. **Once the software reaches a mature, high-level `beta` milestone, the source code will be open-sourced.**
- **[LICENSE](LICENSE)** — Proprietary Freeware License
- **[EULA.txt](EULA.txt)** — End User License Agreement (`v0.2.0-alpha`)
- **[ABOUT_NOTICE.txt](ABOUT_NOTICE.txt)** — About & Alpha Safety Notice
- **[THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)** — Open-source & third-party component notices
- **[SECURITY.md](SECURITY.md)** — Security & vulnerability reporting policy
