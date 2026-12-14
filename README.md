# Zenith Data Recovery (`v0.1.0-alpha`) by Rejul (RJ)

**A fast, local-first Windows data recovery desktop app — Proprietary Freeware for Evaluation & Personal Use.**

Recover deleted, formatted, or lost files from NTFS, FAT32, exFAT, and raw/unallocated drives or disk images. Zenith combines a fast filesystem metadata parser (restoring original folder trees and filenames) with a multi-threaded, sector-aligned Deep Scan carver and crash-resumable SQLite case browsing.

![Version](https://img.shields.io/badge/version-0.1.0--alpha-orange)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20(64--bit)-blue)
![License](https://img.shields.io/badge/license-Proprietary%20Freeware-lightgrey)

![Zenith Data Recovery - Recovery Source](docs/screenshots/recovery-source.jpg)

---

## Why Zenith Data Recovery?

* **Original Folder Tree Reconstruction:** Unlike basic raw carvers that dump nameless files into numbered folders, Zenith's **Simple Scan** parses NTFS (`$MFT`, `$Bitmap`, `$I30`, `$RECYCLE.BIN`), FAT32, and exFAT records to rebuild your real folder hierarchy and filenames.
* **Fast, Sector-Aligned Deep Scan:** Multi-threaded signature carving with 512-byte sector-aligned dispatch, 64 KiB zero-block skipping, bad-sector zero-fill/skip-ahead recovery, and structural container validation (JPEG, PNG, PDF with `lopdf` health/repair, MP4/MOV, AVI, ZIP/DOCX/XLSX/PPTX, RAR, 7z).
* **Local-First & Zero Cloud Dependency:** Runs 100% offline on your Windows PC. Optional Bring-Your-Own-Key (BYOK) AI naming (`Gemini`, `OpenAI`, `Ollama`) is **off by default** and stores keys in **Windows Credential Manager**.

---

## Key Features

- **Dual Scan Engines (`Simple Scan` & `Deep Scan`)**:
  - **Simple Scan (Fast):** Reconstructs live and deleted directory trees from NTFS, FAT32, and exFAT, including `$RECYCLE.BIN` original-path restoration and `$Bitmap` cluster-health checks.
  - **Deep Scan:** Single-pass raw carving across unallocated space with structural validation, `start_offset` deduplication, and **crash-resumable SQLite checkpoints** (`Pause`, `Resume`, `Export Save`, `Import Save`).
- **Explorer-Style Database Browsing**:
  - Results stay in a per-drive isolated SQLite case database rather than RAM, keeping 100,000+ file scans responsive.
  - Browse by **Path** (real folders), **Type** (grouped by file category), or **Deleted** (deleted/recoverable items only), with live search and folder-level checkboxes.

![Zenith Data Recovery - Scan & Tree](docs/screenshots/scan-and-tree.jpg)

- **Safe, Multi-Threaded Copy-Out Recovery**:
  - Adaptive memory profiling, read-ahead buffering, and pipelined writing.
  - Writes to temporary paths first, records **SHA-256 verification hashes**, resumes interrupted recoveries without re-copying completed files, and warns if the destination is on the same drive or low on space.
- **Whole-Disk & Lost-Partition Support**:
  - Native MBR and GPT partition-table reader, lost-partition gap detection, disk image scanning (`.img`, `.dd`), and hot-plug drive awareness.
- **Optional External & AI Helpers**:
  - **PhotoRec (Optional):** Point **Settings -> PhotoRec** to your own CGSecurity PhotoRec folder as a secondary engine.
  - **AI Integration (Optional, Off by Default):** Connect Gemini, OpenAI, or local Ollama to suggest filenames for carved files or join split text fragments.

![Zenith Data Recovery - AI Integration](docs/screenshots/ai-integration.jpg)

---

## Download & Install (Windows 10 / 11 — 64-bit)

Download the latest `v0.1.0-alpha` release from **[GitHub Releases](https://github.com/rejul/Zenith-Data-Recovery/releases)**:

1. **Portable Edition (Available Now):** Download **`ZenithDataRecovery-0.1.0-alpha-portable.zip`**, extract it to a **different drive** than the one you are recovering from, and run **`ZenithDataRecovery.exe`** as Administrator.
2. **Verify Checksum:** Check the SHA-256 hash against [`SHA256SUMS.txt`](SHA256SUMS.txt).
3. Follow **[INSTALL_GUIDE.md](INSTALL_GUIDE.md)** for setup details, PhotoRec configuration, and safe recovery tips.

> **Alpha Notice (Windows SmartScreen & Safety):** Pre-built `v0.1.0-alpha` executables are currently unsigned, so Windows SmartScreen may show *"Windows protected your PC"*. Verify the SHA-256 checksum against `SHA256SUMS.txt`, then click **More info -> Run anyway**. Always test on non-critical data or disk images first and recover to a **different physical drive**.

---

## Feedback, Roadmap & Sponsorship

Zenith Data Recovery is in active **Public Alpha** (`v0.1.0-alpha`) — real-world testing across NTFS, FAT32, exFAT, and formatted drives directly shapes upcoming releases:

* **Found a bug or recovery issue?** Open a ticket in **[Issues](https://github.com/rejul/Zenith-Data-Recovery/issues)** using the Bug Report template.
* **Want to suggest a file signature or feature?** Open a **[Feature Request](https://github.com/rejul/Zenith-Data-Recovery/issues)** or join Discussions.
* **Roadmap (`v0.2` → `v1.0`):**
  * Standard Windows Installer (`.exe` / `.msi`) and code-signed binaries
  * Direct ext4 / APFS filesystem tree reconstruction
  * Expanded container repair (MP4/MOV `moov` rebuild, Office/ZIP validation)

---

## License & Disclaimer

Zenith Data Recovery is **Proprietary Freeware** (Copyright &copy; 2026 **Rejul (RJ)**. All Rights Reserved).
* Free to download and run official releases for evaluation and personal use.
* Closed-source: decompiling, reverse-engineering, modifying, or redistributing official binaries without prior written permission is prohibited.
* Provided **"AS IS"** without warranty — see [`LICENSE`](LICENSE), [`EULA.txt`](EULA.txt), [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt), and [`SECURITY.md`](SECURITY.md) for full terms and third-party notices.
