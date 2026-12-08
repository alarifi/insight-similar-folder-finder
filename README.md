<div align="center">
  <img src="./docs/assets/insight-similar-folder-finder-github-banner.png" alt="INSIGHT Similar Folder Finder Banner" width="100%" />
  <h1>INSIGHT Similar Folder Finder (v1.6.0)</h1>
  <p><strong>Content-Based Duplicate & Similar Folder Finder (SHA-256, pHash & Audio FFT)</strong></p>
  <p>
    <a href="./README.ar.md">العربية</a> ·
    <a href="https://software.insight-ye.com/software/insight-similar-folder-finder">Official Product Page</a> ·
    <a href="https://github.com/alarifi/insight-similar-folder-finder/releases">GitHub Releases</a>
  </p>
</div>

---

## Overview & Problem Solved
Finds duplicate and near-identical folders even when renamed, without relying solely on file names.

- **Version & Status:** `v1.6.0` — **Stable** (Released `2026-10-22`)

## Key Features
- Exact file matching via SHA-256 cryptographic hashing.
- Visual similarity matching for images via perceptual hashing (pHash).
- Audio similarity detection via acoustic FFT fingerprinting.
- Review-first workflow: previews groups before moving to archive/recycle.

## Practical Use Cases
- Consolidating duplicated photo/project backups across external drives.
- Identifying near-duplicate media folders before archiving.

## Interface Screenshots
- Official UI screenshots will be synced to `docs/screenshots/` upon repository rollout.

## Direct Downloads & Integrity Verification
| Edition | Download Link | File Size | SHA-256 Checksum |
|---|---|---|---|
| **Setup Installer** | [Insight_Similar_Folder_Finder_v1.6.0_Setup.exe](https://github.com/alarifi/insight-similar-folder-finder/releases/download/v1.6.0/Insight_Similar_Folder_Finder_v1.6.0_Setup.exe) | 46.96 MB (49,244,951 bytes) | `a2fd60b2201750b02ea48dd8526c1b5121b88b202f6dd32dde3c3065535492df` |
| **Portable ZIP** | [Insight_Similar_Folder_Finder_v1.6.0_Portable.zip](https://github.com/alarifi/insight-similar-folder-finder/releases/download/v1.6.0/Insight_Similar_Folder_Finder_v1.6.0_Portable.zip) | 59.81 MB (62,711,552 bytes) | `8a0fe7c2bcd1cadd3119c78d2e7922d9763f21a4dedf0ff1485c5b2114cac1f0` |

> **Note:** SHA-256 verifies file integrity against corruption or tampering; it is **not** an Authenticode digital signature. Executables are currently unsigned.

## System Requirements
Windows 10 / 11 (x64) · 4 GB RAM recommended for large media scans.

## Installation
Download Setup or Portable ZIP, verify SHA-256, and launch the application.

## Quick Usage Guide
Select target folders, choose Exact (SHA-256) or Perceptual (pHash/FFT) mode, inspect matched groups, and review before archiving.

## Known Limitations & Warnings
Perceptual pHash/FFT matching identifies visual/acoustic similarity rather than byte-for-byte identity; always review results before removing folders. Unsigned binaries.

## Frequently Asked Questions
**Q: What is the difference between SHA-256 and pHash?**
SHA-256 detects byte-identical files; pHash detects visually similar images even if resized or re-encoded.


## License & Privacy
- **License:** Freemium / Pro license terms apply.
- **Privacy:** All hashing and comparison run locally on your machine.

## Support & Official Website
- **Official Website:** [https://software.insight-ye.com/software/insight-similar-folder-finder](https://software.insight-ye.com/software/insight-similar-folder-finder)
- **Issue Tracker:** [GitHub Issues](https://github.com/alarifi/insight-similar-folder-finder/issues)
