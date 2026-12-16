# Zenith Data Recovery: Design Overview and Research Background

**Author:** Rejul (RJ)
**Version:** 0.2.0-alpha (draft)
**Copyright (c) 2026 Rejul (RJ). All Rights Reserved.**

---

## Abstract

Zenith Data Recovery is a Windows desktop program that finds and restores deleted
or lost files from drives and disk images. It combines two approaches: a fast
scan that reads the file-system's own records (NTFS, FAT, exFAT), and a deep scan
that carves files directly from raw data by their internal structure when the
records are gone. This paper describes how Zenith is organised, which published
research its methods draw on, how recovered data is verified, and what it does
not yet do. It makes no benchmark claims; results from real-drive testing are to
be added in a later release.

## 1. Introduction

When a file is deleted or a drive is formatted, the file's content usually stays
on disk until it is overwritten. Recovery software exploits this in two ways:

1. **Metadata recovery.** The file system's tables (for NTFS, the Master File
   Table) often still describe deleted files: their names, folders, sizes and
   where their data lives [2, 5].
2. **File carving.** If the tables are damaged or gone, the software searches raw
   data for known file signatures (headers and footers) and cuts files out
   using their internal structure [3, 4].

Zenith uses both, so that it can restore original names and folders where the
metadata survives, and still recover content where it does not.

## 2. System overview

Zenith is written in Rust with a Tauri/React desktop interface. It is built from
separate components:

| Component | Purpose |
|---|---|
| `core-io` | Raw disk and image reading, fast copy-out of recovered data, memory-adaptive buffering, SHA-256 hashing |
| `simple-scan` | Fast scan: reads NTFS, FAT and exFAT records, with the Sleuth Kit command-line tools as a supporting engine |
| `deep-scan` | Signature-based carving of raw data, container validation, resumable scanning |
| `case-db` | A SQLite database that stores everything found, so large scans do not need to fit in memory |
| `ai-byok` | Optional, user-enabled help with naming carved files (user supplies their own AI key) |
| `cli` | Command-line access to the same engine |

Found items are kept in a database and shown by folder, by type or as deleted
items, so very large results (hundreds of thousands of entries) can be browsed
without loading them all into memory.

## 3. Methods and their research background

### 3.1 Fast scan (file-system metadata)

The fast scan reads file-system records to list deleted and existing files with
their original names, folders and sizes. The value of such records for
investigation, and the way NTFS keeps a record for every file in the Master File
Table, is described in the NTFS forensics literature [2, 5]. Deleted files
commonly leave intact records from which names and data locations can be read
[5], and Zenith relies on the same fact. For FAT-family file systems Zenith also
accounts for the backup boot sectors those file systems keep.

### 3.2 Deep scan (signature carving)

The deep scan searches raw data in a single pass for the start-of-file markers
of many file types, using a multi-pattern matcher, and then checks each
candidate against the file type's own structure (for example its declared
length or end marker) before accepting it. This is the established header/footer
carving approach surveyed in [3]. Its known limitation, also noted in [3, 4],
is that simple header/footer carving works best on files stored in one piece;
Zenith therefore adds structural checks and a way to join files stored in two
pieces.

### 3.3 Video files

Video is a hard case for carving: files are large, often fragmented, and when
damaged are frequently not playable even if their bytes are found [4]. Two
published ideas are used directly in Zenith's source code:

- **Container structure check (Gloe, Fischer and Kirchner [1]).** Video container
  formats (AVI and MP4-like) have a characteristic internal layout that
  differs between devices and software. Zenith uses this layout knowledge to
  accept only candidates with a valid structure (for example, a valid AVI
  places its header list immediately after the RIFF header), which reduces
  false positives, and it can summarise a container's structure (brand,
  timescale, top-level boxes, editor traces).
- **Recovery of damaged MP4 video (Abdi et al. [4]).** Where an MP4 file's index
  (`moov`) is missing or damaged, the raw video data (`mdat`) can still be
  extracted. Zenith's `extract_mdat_stream` function follows this idea.

### 3.4 Metadata beyond the basic record (background)

Oh, Lee and Hwang [2] show that NTFS's `$LogFile` journal can be used to recover
metadata even when the usual structures are damaged, Cho and Rogers [6] show how
the records written when a folder is created yield its name and timestamps, and Kumar et al. [5]
discuss combining the backup MFT, the journal and signature scanning to rebuild
a damaged NTFS. Zenith now uses two of these ideas, written from the NTFS format
rather than taken from other tools:

- **Backup MFT.** NTFS keeps a copy of the first few MFT records in `$MFTMirr`.
  If record 0 of the `$MFT` (which says where the whole MFT lives) is unreadable
  or damaged, Zenith reads the backup copy instead of giving up on the volume.
- **Change journal.** Zenith reads the whole `$UsnJrnl:$J` stream, newest data
  first and in small pieces, to recover the names and parent folders of deleted
  or renamed files and folders whose MFT records were reused. The newest name
  wins, and a record that still exists in the MFT is never overwritten.

Zenith does **not** yet read `$LogFile`. It is cited as background and as the
basis for planned future work (Section 6).

### 3.5 Safe recovery and resuming

Recovered files are written to a temporary name and renamed only when complete;
a SHA-256 hash is recorded for verification. If the drive disconnects, the
next run skips files that already exist in the same destination with the right
size (and matching hash when one was recorded) and redoes the one that was
interrupted. Deep scans can resume from a saved point, re-scanning a short
stretch before the stop so a half-found file is rebuilt rather than lost. The
program warns when the destination is the same drive being recovered from, because
writing to it can overwrite the data being sought.

### 3.6 Optional AI assistance

Carved files have no original names. If the user chooses to enable it, Zenith can
send limited, user-approved information to an AI service the user configures
(their own key) to suggest names or help join pieces. This is off by default.

## 4. Evaluation status

Automated tests cover the core copy, browsing, resume and database logic. Larger
tests on real drives, and comparisons with other recovery tools, have not been
completed and no performance or recovery-rate figures are claimed here. The
program is an alpha release.

## 5. Limitations

- Recovery cannot succeed for data that has been overwritten, and solid-state
  drives that erase deleted blocks (TRIM) may leave nothing to recover.
- Carving cannot restore original names or folders; fast scan can only do so
  while file-system records survive.
- Heavily fragmented files may be incomplete.
- Sources are drive letters, whole physical disks (so partitions without a drive
  letter, and partitions the table no longer lists, are scanned too) and disk
  images. File systems other than NTFS, FAT and exFAT are carved, not browsed.

## 6. Future work

- Use `$LogFile` to recover the data runs, sizes and times of files whose MFT
  records were overwritten [2, 5, 6]. The plan is in `docs/LOGFILE_READER_PLAN.md`.
- Broader frame-based and fragment-aware video recovery [4].
- Published, reproducible measurements on real drives.

## References

[1] T. Gloe, A. Fischer and M. Kirchner, "Forensic analysis of video file formats,"
*Digital Investigation*, vol. 11, supplement 1, pp. S68-S76, 2014
(Proceedings of DFRWS 2014 EU, Amsterdam).

[2] J. Oh, S. Lee and H. Hwang, "Forensic Recovery of File System Metadata for
Digital Forensic Investigation," *IEEE Access*, vol. 10, pp. 111591 ff., 2022,
doi: 10.1109/ACCESS.2022.3213030.

[3] P. C. Sethi, "File Carving: Analyzing Data Retrieval in Digital Forensics,"
*International Journal of Creative Research Thoughts (IJCRT)*, vol. 12, no. 4,
April 2024, ISSN 2320-2882.

[4] A. N. E. Abdi, K. M. Mohamad, Y. M. Hasheem, R. Naseem, Jamaluddin and
M. Aamir, "Corrupted MP4 Carving Using MP4-Karver," *International Journal of
Advanced Computer Science and Applications (IJACSA)*, vol. 7, no. 3, 2016.

[5] A. Kumar, S. Ray, A. H. Mwikwabe, R. K. Singh and S. Gandh, "Forensic
Analysis of NTFS: Structure, Vulnerabilities, and Novel Recovery Techniques,"
*International Journal of Scientific Research & Engineering Trends (IJSRET)*,
vol. 11, no. 4, Jul-Aug 2025, ISSN 2395-566X.

[6] G.-S. Cho and M. K. Rogers, "Finding Forensic Information on Creating a Folder in
$LogFile of NTFS," in *Digital Forensics and Cyber Crime (ICDF2C 2011)*, Lecture
Notes of the Institute for Computer Sciences, Social Informatics and
Telecommunications Engineering, vol. 88, Springer, 2012, pp. 211-225,
doi: 10.1007/978-3-642-35515-8_18.

---

*Notes on use of the cited works.* The papers above are cited for their ideas
and published findings. No text, figures or code from them is reproduced.
Papers [1] and [2] are published under Creative Commons Attribution-
NonCommercial-NoDerivatives licenses; citing them as above is permitted, and
copies of them are not distributed with Zenith. Third-party software licenses
are listed separately in THIRD_PARTY_LICENSES.txt.
