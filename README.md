# Zenith Data Recovery

**Get your deleted files back. Fast scan for names and folders, deep scan for everything else.**

![Version](https://img.shields.io/badge/version-0.1.0--alpha-orange)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-blue)
![Built with](https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri%202%20%2B%20React-informational)
![License](https://img.shields.io/badge/license-proprietary%20freeware-lightgrey)

Zenith Data Recovery is a Windows desktop app that finds and restores deleted
or lost files from drives and disk images. It reads the file system's own
records when they survive (so you get your original file and folder names back),
and falls back to carving files out of raw data when they do not.

> **Status: alpha (v0.1.0).** Expect rough edges. Test on non-critical data
> first, and always recover to a **different drive** than the one you are
> scanning.

---

## Features

- **Fast scan** - reads NTFS, FAT and exFAT records to list deleted files with
  their original names, folders and sizes.
- **Deep scan** - single-pass signature carving of raw data with structural
  checks, so files are found even after a format or when the file system is
  damaged. Scans can be paused and **resumed**, even after a crash.
- **Browse like Explorer** - results live in a database, not in memory, so scans
  with hundreds of thousands of files stay smooth. Browse by folder, by file
  type ("Recover by Type") or by deleted items, with search and checkboxes.
- **Recover exactly what you pick** - select files or whole folders and see the
  total size before you start. Live progress shows the current folder, file,
  speed and time left.
- **Safe recovery**
  - Files are written under a temporary name and renamed only when complete.
  - A SHA-256 hash is recorded for verification.
  - If a drive disconnects, run Recover again and finished files are skipped
    while the interrupted one is redone.
  - Warns you if the destination is the same drive you are recovering from, or
    if it is too small.
- **Fast copy-out** - multi-threaded, adaptive to your free RAM, with read-ahead
  and pipelined writing for large files.
- **Drive hot-plug awareness** - the drive list refreshes when you plug or
  unplug a drive, and a running scan pauses with a clear message if its drive
  disappears.
- **Video aware** - structural checks for AVI/MP4-style containers and recovery
  of raw video data from damaged MP4 files.
- **Optional AI help (off by default)** - bring your own key (Gemini, OpenAI or a
  local Ollama) to suggest names for carved files or join split pieces. Nothing
  is sent unless you turn it on and consent.
- **Disk images** - scan raw images as well as live drives.
- **Save and import scans** - save a scan and come back to it later.

## How it works

| Stage | What it does |
|---|---|
| Fast scan | Reads file-system records (and uses The Sleuth Kit tools as a supporting engine) to list deleted files with real names and locations |
| Deep scan | Searches raw data for file signatures and validates each candidate against the file type's structure |
| Recovery | Copies the chosen files out, verifies them, and lets you resume if interrupted |

For the design and the published research behind it, see
[`docs/ZENITH_TECHNICAL_PAPER.md`](docs/ZENITH_TECHNICAL_PAPER.md).

## Quick start

1. Run Zenith (it asks for administrator rights, which Windows requires for
   reading raw drives).
2. On **Recovery Source**, pick the drive or image to scan.
3. Choose **Fast Scan** or **Deep Scan** and start.
4. In **Scan & Tree**, tick the files or folders you want.
5. Press **Recover**, pick a folder on **another drive**, and wait for it to finish.

**Tips for best results**

- Stop using the affected drive as soon as you notice the loss - new writes can
  overwrite deleted data.
- Always recover to a different physical drive.
- On SSDs, deleted data may already be erased by TRIM; recovery is not guaranteed.

## Build from source

Requirements: Windows 10/11, Rust (stable), Node.js and npm.

```powershell
cd apps\desktop
npm install
npm run release:portable
```

This produces a portable build in `release\portable`. See
[`BUILDING.md`](BUILDING.md) for full details, and run the Rust tests with
`cargo test` from the repository root.

### Project layout

```
apps/desktop        Tauri 2 + React/TypeScript app
crates/core-io      Raw disk I/O, fast copy-out, hashing, memory profiling
crates/case-db      SQLite case database and folder browsing
crates/simple-scan  Fast scan (NTFS / FAT / exFAT)
crates/deep-scan    Signature carving and resumable deep scan
crates/ai-byok      Optional bring-your-own-key AI helper
crates/cli          Command-line front end
```

## Optional tools

- **The Sleuth Kit** is included and run as separate programs.
- **PhotoRec** is **not** included. If you want to use it as an extra engine,
  download it yourself from its publisher and point Zenith at the folder
  (Settings > PhotoRec).

## Limitations

- Overwritten data cannot be recovered.
- Carved files have no original names or folders.
- Heavily fragmented files may be incomplete.
- Currently covers lettered Windows drives and disk images only.
- No benchmark numbers are published yet; real-drive testing is ongoing.

## Support the project

If Zenith saved your files, you can say thanks at
**buymeacoffee.com/rejul**.

## Legal

Zenith Data Recovery is proprietary freeware; see `EULA.txt`. Third-party
software and licenses are listed in `THIRD_PARTY_LICENSES.txt`.
Use is at your own risk. Always keep backups.

Copyright (c) 2026 Rejul (RJ). All Rights Reserved.
