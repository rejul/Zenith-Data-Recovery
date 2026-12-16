# Changelog

All notable changes to **Zenith Data Recovery** are documented in this file.

---

## [v0.2.0-alpha] — 2026-12-16

### Highlights & New Features
- **Bundled MCP Server (`zenith-mcp.exe`) with Token Auth & HTTP/SSE Transport:**
  - Bundled `zenith-mcp.exe` directly into both the **Portable** and **NSIS Installer** releases.
  - Added **MCP & Agent Access** inside **AI Integration**: generate/revoke `zn_live_...` access tokens (stored in Windows Credential Manager), start/stop a local **HTTP/SSE** server (`http://127.0.0.1:<port>/mcp` with `Authorization: Bearer <token>`), and copy pre-filled **Stdio** or **HTTP/SSE** JSON configs for **Claude Desktop, Antigravity, Cursor, Windsurf, or external/cloud agents**.
  - Exposes 10 MCP tools (`list_drives`, `scan_unknown_partitions`, `probe_bitlocker`, `scan_drive_or_image`, `select_by_type`, `search_recovered_files`, `recover_files`, `repair_corrupted_file`, `list_mobile_sources`, `scan_mobile_source`).
- **Redesigned Professional UI:**
  - Deep Navy collapsible sidebar (`#0F172A`) with dual App + Engine version footer (`v0.2.0-alpha • Engine v1.12`).
  - Standard rectangular `Target:` dropdown in the topbar, soft-elevation button system, static pinned `Recover →` footer bar, and consistent non-shrinking desktop card layouts.
  - **Scan & Tree:** Scoped progress bar + `Deep Scan recommended` banner inside **Scan & Tree**, Windows Explorer-style **Icon View**, **List View**, and **Details View**, fast search & type/status filter chips, bottom selection summary bar, and inline **File Preview** (double-click or right-click).
- **Windows BitLocker (`-FVE-FS-`) Decryption:**
  - Unlock and scan BitLocker-encrypted Windows drives and disk images using a 48-digit recovery key or password.
- **Apple & Linux Filesystem Support:**
  - Added **APFS** (including encrypted APFS volume support with password / 24-character recovery key / institutional key), **HFS / HFS+**, and **Linux `ext2` / `ext3` / `ext4`** recovery.
- **DVR / CCTV Forensics:**
  - Added **Dahua (`DHFS4.1`)**, **Hikvision (`0x01` / Brainaire)**, and **AvTech** DVR video recovery & frame carving.
- **Mobile Recovery (Android & iOS):**
  - Guided step-by-step **Mobile Recovery** wizard supporting **iOS** (`Manifest.db` / `idevicebackup2`) and **Android** (ADB Root/Normal on-demand + backup folder scanning) with **SQLite Delete Record** carving.
- **File Repair & Deep Fragment Reassembler:**
  - **Deep Fragment Reassembly** (bifragment gap carving & split-file reassembly across cluster gaps for fragmented JPEGs, OLE2/Office files, MP4/MOV, and DVR streams, plus optional AI-enhanced split-file restoration) to maximize intact file recovery.
  - Repair truncated/corrupted **MP4 / MOV / H.264** (`untrunc`-style `mdat` + reference `moov` repair), **JPEG / PNG / BMP**, **PDF**, and **DOCX / XLSX / PPTX / ZIP**.
- **Open-Source Roadmap:**
  - Zenith Data Recovery will be **open-sourced** once it reaches a mature, high-level **beta** milestone.

---

## [v0.1.0-alpha] — Initial Alpha Release
- Core **Simple Scan** (`NTFS`, `FAT32`, `exFAT`, `$MFT`, `$RECYCLE.BIN`) and **Deep Scan** (`380+` raw signatures).
- Per-drive isolated SQLite Case DB browsing, crash-resumable checkpoints, and SHA-256 verified copy-out recovery.
- Optional BYOK AI filename/fragment helper (`Gemini`, `OpenAI`, `Ollama`) and optional CGSecurity PhotoRec integration.
