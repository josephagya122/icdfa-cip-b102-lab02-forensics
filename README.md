# Sleuth Kit FAT12 Digital Forensics & Artifact Recovery

[![Course](https://img.shields.io/badge/Course-ICDFA%20CIP--B102-0f2942)](https://github.com) [![Toolset](https://img.shields.io/badge/Toolset-The%20Sleuth%20Kit%20v4.14.0-1e3a5f)](https://www.sleuthkit.org/) [![Platform](https://img.shields.io/badge/Platform-Kali%20Linux%202026.3-2b6cb0)](https://www.kali.org/)

**Examiner:** Joseph Agyapong\
**Course:** ICDFA CIP-B102 — Foundations of Computer and Digital Forensics (Practical Lab 02)\
**Date:** December 16, 2026

---

## Overview

This repository contains the complete forensic examination report and supporting evidence artifacts for **Practical Lab 02**, focusing on command-line filesystem analysis and deleted file recovery using **The Sleuth Kit (TSK)** on Kali Linux.

The investigation examined a partitionless **FAT12** disk image (`Ch01InChap01.dd`) under strict read-only preservation controls to enumerate deleted directory entries, recover unallocated correspondence (`letter1.txt`), inspect sector slack space, and validate multi-tool artifact extraction (`INCOME.XLS`).

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `README.md` | Project summary, evidence verification records, and methodology overview |
| `CIP-B102-Lab02-Joseph-Agyapong.pdf` | Formal 9-section forensic examination report with command outputs, sector analysis, and three-way hash verification |
| `CIP-B102-Lab02-Joseph-Agyapong.zip` | Archived lab deliverables containing `reports/` (raw CLI command logs & hash digests), `recovered/` (extracted files), and `screenshots/` (terminal captures) |

> **Note on Evidence Handling:** The raw source disk image (`Ch01InChap01.dd`) is excluded from this repository to maintain proper evidence handling practices. All cryptographic hashes and command outputs are preserved in the report and archived logs.

---

## Evidence Register & Integrity Verification

The source image was locked with read-only permissions (`0444`) prior to examination, and its cryptographic integrity was verified before and after analysis (`sha256sum -c` → `OK`).

| Attribute | Recorded Value |
| :--- | :--- |
| **Target Image** | `Ch01InChap01.dd` |
| **Filesystem** | `FAT12` (Partitionless raw volume; 2,880 sectors × 512 bytes) |
| **Exact Size** | `1,474,560` bytes |
| **MD5 Hash** | `a117773bcf1fc88ec0ab8e0a349fbbcb` |
| **SHA-256 Hash** | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |

---

## Investigation Summary & Key Findings

### 1. Volume & Filesystem Analysis

* **`img_stat` & `mmls`:** Confirmed a `1,474,560`-byte raw image with `512`-byte sectors and no partition table (`mmls` returns empty output on partitionless floppy volumes).
* **`fsstat`:** Identified a `FAT12` volume (`512`-byte sectors/clusters, sectors `0–2879`, clusters `2–2848`).
* **`fls -r -d`:** Enumerated **4 deleted directory entries** (`*`): `Billing Letter.doc` (`8`), `confirmation.txt` (`11`), `letter1.txt` (`15`), and `Regrets.doc` (`17`).

### 2. Deleted File Recovery & Slack Analysis (`letter1.txt`)

* **Metadata (`istat 15`):** `Not Allocated`, logical size `121` bytes, stored at **Sector `312`** (`Cluster: 281`, independently verified via `blkstat`).
* **Recovery (`icat -r`):** Extracted `121` bytes of ASCII text (`SHA-256: 341065f2c3c2168e246aa9a346439dfa4e6e4c55de4b1b8ecc78e4b83206545f`).
* **Sector Slack (`blkcat` + `xxd`):** Raw inspection of Sector `312` (`512` bytes) confirmed `121` bytes of active file data followed by `391` bytes of zero-padded slack space.

### 3. Three-Way Integrity Verification (`INCOME.XLS`)

`INCOME.XLS` (`istat 13`, `Allocated`, `13,824` bytes, sectors `285–311`) was extracted via three independent Sleuth Kit utilities, yielding identical byte sizes and SHA-256 digests:

| Method | Tool Command | Size | SHA-256 Digest |
| :--- | :--- | :--- | :--- |
| Metadata Stream | `icat` | `13,824` B | `8d7cd7204d3dae161a8fa879e184065b3bc4a57a4e608abd522a9ff03f62252d` |
| Raw Sector Carve | `blkcat` + `head -c 13824` | `13,824` B | `8d7cd7204d3dae161a8fa879e184065b3bc4a57a4e608abd522a9ff03f62252d` |
| Automated Recovery | `tsk_recover -e` | `13,824` B | `8d7cd7204d3dae161a8fa879e184065b3bc4a57a4e608abd522a9ff03f62252d` |

---

## Tools Used

* **The Sleuth Kit (`4.14.0`):** `img_stat`, `mmls`, `fsstat`, `fls`, `istat`, `icat`, `blkcat`, `blkstat`, `tsk_recover`
* **Linux Utilities:** `sha256sum`, `md5sum`, `xxd`, `file`, `head`, `zip`
