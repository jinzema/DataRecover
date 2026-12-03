<p align="center">
  <img src="assets/hero-banner.svg" alt="DataRecover — Windows NTFS Deleted-File Recovery" width="100%">
</p>

<p align="center">
  <a href="https://github.com/jinzema/DataRecover/releases/download/v1.0.5/DataRecover-1.0.5-x64.msi">
    <img src="https://img.shields.io/badge/Download-DataRecover%20v1.0.5%20(MSI%20x64)-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download DataRecover v1.0.5 MSI">
  </a>
  &nbsp;
  <a href="https://github.com/jinzema/DataRecover/releases">
    <img src="https://img.shields.io/badge/All%20Versions-Releases-1F2937?style=for-the-badge&logo=github" alt="Releases">
  </a>
  &nbsp;
  <a href="https://github.com/jinzema/DataRecover/wiki">
    <img src="https://img.shields.io/badge/Support%20%26%20Feedback-Project%20Wiki-0F766E?style=for-the-badge&logo=gitbook&logoColor=white" alt="Project Wiki">
  </a>
</p>

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

---

> [!IMPORTANT]
> **Official Distribution & License Notice**
> - **DataRecover** is developed by **Frank Ma (马金泽)** and is **100% free** — no account required, no recovery quota.
> - This repository (`https://github.com/jinzema/DataRecover`) is the **sole official distribution channel**. Do not download binaries from unofficial websites.
> - DataRecover is **proprietary closed-source freeware** and is **NOT open-source software**. All rights reserved.

---

## Product Preview

<p align="center">
  <img src="assets/screenshot.png" alt="DataRecover Desktop Interface" width="96%">
</p>

---

## Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🆓 Free with No Quota</h3>
      <p>No sign-in, no subscription, and no file size or file count limits.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🔒 100% Local & Private</h3>
      <p>All scanning and recovery operations run locally on your machine. Your files are <strong>never uploaded to the cloud</strong>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ NTFS MFT & Recycle Bin</h3>
      <p>Reads NTFS Master File Table records and Recycle Bin entries directly for fast deleted-file discovery.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🎯 Clear Recovery Estimates</h3>
      <p>Displays estimated recoverability — <code>EXCELLENT</code>, <code>GOOD</code>, <code>POOR</code>, <code>OVERWRITTEN</code>, and <code>RECYCLE BIN</code> — before you restore.</p>
    </td>
  </tr>
</table>

---

## Download & System Requirements

| Item | Details |
| :--- | :--- |
| **Latest Version** | **`v1.0.5`** |
| **Installer** | [`DataRecover-1.0.5-x64.msi`](https://github.com/jinzema/DataRecover/releases/download/v1.0.5/DataRecover-1.0.5-x64.msi) (~31.5 MB) |
| **Platform** | Windows 10 / Windows 11 (64-bit x64) |
| **Privileges** | Administrator privileges required for raw NTFS volume reads |
| **License** | Proprietary Freeware (Closed Source, All Rights Reserved) |
| **SHA-256** | `2D409A4D93EEF8252178E946D73F0329CBA1805D9A21747166BF1551F471E2E5` |

> [!WARNING]
> **Before You Recover**
> 1. Stop writing to the affected drive immediately to avoid overwriting deleted clusters.
> 2. Always recover files to a **different physical drive or partition**, never the volume being scanned.
> 3. NTFS only. Compressed, encrypted (EFS), alternate data stream (ADS), and complex sparse files are currently not supported.

---

## Support & Feedback

For questions, bug reports, or feedback, please visit and submit them on the **[Project Wiki](https://github.com/jinzema/DataRecover/wiki)**.

---

## Disclaimer

> [!CAUTION]
> By downloading or using DataRecover, you agree to the following terms:

DataRecover is provided **"AS IS"**, without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, or data recovery success. Recovery status indicators are estimates based on NTFS metadata and cluster allocation and do not guarantee intact recovery (especially on TRIM-enabled SSDs). To the maximum extent permitted by applicable law, **Frank Ma (马金泽)** shall not be liable for any direct, indirect, incidental, special, or consequential damages — including data loss, file corruption, or system damage — arising from the use or inability to use this software. Use at your own risk.

---

<p align="center">
  <sub>Copyright © 2026 Frank Ma (马金泽). All Rights Reserved. · <a href="LICENSE">License</a> · <a href="https://github.com/jinzema/DataRecover/wiki">Project Wiki</a></sub>
</p>
