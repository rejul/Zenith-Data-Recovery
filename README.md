# Zenith Data Recovery (`v0.2.0-alpha`)

A local-first Windows data recovery desktop utility written in Rust and TypeScript (Tauri), built around two read-only engines: filesystem metadata parsing (`NTFS`, `FAT32`, `exFAT`) and sector-aligned raw file carving (`Deep Scan`).

> **Alpha & Source Plan:** `v0.2.0-alpha` is currently distributed as freeware Windows binaries while the core recovery engines are tested on real drives and disk images. Once the engine stabilizes for `beta`, the full source code will be published under a copyleft open-source license (`GPL-3.0` / `AGPL-3.0`).

![Zenith Data Recovery - Recovery Source](docs/screenshots/recovery-source.jpg)

---

## Current Capabilities & Status

### Core (Primary Focus)
- **Simple Scan (Metadata):** Reads NTFS (`$MFT`, `$Bitmap`, `$I30`, `$RECYCLE.BIN`), FAT32, and exFAT structures to reconstruct folder trees and original filenames without dumping raw unnamed files.
- **Deep Scan (Raw Carver):** Multi-threaded, 512-byte sector-aligned carving across unallocated space with bad-sector zero-fill/skip-ahead and **Deep Fragment Reassembly** (bifragment gap carving for split JPEG, OLE2/Office, and MP4/MOV files).
- **Resumable SQLite Case DB:** Scan results stay in a per-drive SQLite database rather than RAM, supporting `Pause`, `Resume`, `Stop`, `Export Save`, and `Import Save`.
- **Explorer-Style Browsing & Preview:** Browse by `Path`, `By type`, or `Deleted`, filter by type/status, preview files inline, and copy recovered files out to a separate drive with SHA-256 verification.

![Zenith Data Recovery - Scan & Tree](docs/screenshots/scan-and-tree.jpg)

### Experimental (Seeking Hardware Testers)
These modules are implemented in `v0.2.0-alpha` and tested against synthetic/sample fixtures, and need broader real-hardware testing:
- **Cross-OS & Encrypted Volumes:** BitLocker (`-FVE-FS-`), Apple `APFS` (unencrypted + keybag unlock), `HFS / HFS+`, and Linux `ext2 / ext3 / ext4`.
- **DVR / CCTV & Mobile:** `WFS`, `Dahua (DHFS4.1)`, `Hikvision (0x01)`, and `AvTech` video carving; guided `iOS` backup and `Android` backup/SQLite deleted-record scanning.
- **File Repair:** Header/container repair for truncated `MP4 / MOV`, `JPEG / PNG / BMP`, `PDF`, and `DOCX / XLSX / PPTX / ZIP`.

### Optional Integrations (Off by Default)
- **BYOK AI Helper:** Optional filename/fragment helper (`Gemini`, `OpenAI`, or local `Ollama`), disabled by default, with keys stored in Windows Credential Manager.
- **Bundled MCP Server (`zenith-mcp.exe`):** Optional `stdio` / local `HTTP/SSE` (`127.0.0.1:4789/mcp`, Bearer-token protected) server for external automation. See [docs/MCP_SETUP.md](docs/MCP_SETUP.md).

---

## Download & Verification (Windows 10 / 11 — 64-bit)

Download from **[GitHub Releases](https://github.com/rejul/Zenith-Data-Recovery/releases)** (`v0.2.0-alpha`). Always recover to a **different physical drive** than the one being scanned, or test read-only on a virtual `.img` / `.dd` disk image first.

| File | Size | SHA-256 | VirusTotal |
| --- | --- | --- | --- |
| `ZenithDataRecovery-0.2.0-alpha-setup.exe` | 31.8 MB | `f45d772e126cb15a585a3bccc83ff4f51a9cfd3d3820a4f8a78b1ac1bade103e` | [Report](https://www.virustotal.com/gui/file/f45d772e126cb15a585a3bccc83ff4f51a9cfd3d3820a4f8a78b1ac1bade103e?nocache=1) |
| `ZenithDataRecovery-0.2.0-alpha-portable.zip` | 49.9 MB | `fc371033f1ed06bf48e883a999561e334636f8ccb351fa33cc9f24b3441faac5` | [Report](https://www.virustotal.com/gui/file/fc371033f1ed06bf48e883a999561e334636f8ccb351fa33cc9f24b3441faac5?nocache=1) |

- **Note on Unsigned Heuristic Flags (`!ml`):** Because `v0.2.0-alpha` binaries are unsigned and open raw block devices (`CreateFileW` on `\\.\PhysicalDriveN` / `\\.\X:` and `DeviceIoControl`), automated ML scanners may flag `Trojan:Script/Wacatac.C!ml` or similar generic heuristics. Verify the SHA-256 checksums above or test on a `.img` file first.
- See [INSTALL_GUIDE.md](INSTALL_GUIDE.md) and [CHANGELOG.md](CHANGELOG.md) for setup and release details.

---

## Roadmap

1. **v0.2.x-alpha:** Stabilize `NTFS / FAT32 / exFAT` and `Deep Scan` on real drives; publish reproducible `.img` test fixtures; harden experimental BitLocker / APFS / Linux / DVR modules.
2. **beta (Open-Source Release):** Publish the full Rust/TypeScript source under `GPL-3.0` / `AGPL-3.0`, add GitHub Actions builds, and open PRs.
3. **Multi-OS & v1.0:** Native Linux and macOS raw-device builds, RAID/LVM reconstruction, and `.iso` (`ISO 9660` / `UDF`) scanning.

---

## Legal

- [LICENSE](LICENSE) · [EULA.txt](EULA.txt) · [ABOUT_NOTICE.txt](ABOUT_NOTICE.txt) · [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) · [SECURITY.md](SECURITY.md)

Copyright (c) 2026 Rejul (RJ). All Rights Reserved.
