# DataRecover

<p align="center">
  <strong>轻量、免费的 Windows NTFS 已删除文件恢复工具</strong><br>
  <em>A free, lightweight Windows NTFS deleted-file recovery utility</em>
</p>

<p align="center">
  <a href="https://github.com/jinzema/DataRecover/releases/latest">
    <img src="https://img.shields.io/badge/Download-v1.0.5%20(MSI%20x64)-0078D4?style=for-the-badge&logo=windows" alt="Download v1.0.5 MSI">
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-blue?style=for-the-badge" alt="Windows 10/11 x64">
  <img src="https://img.shields.io/badge/License-Freeware%20(Closed%20Source)-green?style=for-the-badge" alt="Freeware (Closed Source)">
</p>

<p align="center">
  <a href="#中文说明">中文说明</a> ·
  <a href="#download--安装说明">下载与安装</a> ·
  <a href="#免责声明">免责声明</a> ·
  <a href="https://github.com/jinzema/DataRecover/wiki">问题反馈 (Wiki)</a> ·
  <a href="#english-overview">English</a>
</p>

---

> **官方渠道声明**：DataRecover 由 **马金泽（Frank Ma）** 开发，**完全免费**。本仓库（`https://github.com/jinzema/DataRecover`）是目前**唯一官方发布渠道**。为保护您的计算机与数据安全，请勿从非官方站点下载，经过篡改的安装包可能造成不可逆的系统或数据损害。
>
> **版权与闭源说明**：本软件为**免费软件（Freeware）**，**并非开源软件**，不公开源代码，保留所有权利。

![DataRecover 界面截图](assets/screenshot.png)

---

## 中文说明

### 核心特性

- **完全免费，无额度限制**：无需注册或登录账号，扫描和恢复文件没有任何容量或数量限制。
- **纯本地运行，保护隐私**：所有扫描与恢复操作均在本地磁盘完成，您的文件数据**不会上传至云端**。
- **专注 NTFS 卷恢复**：直接解析 NTFS 主文件表（MFT）及回收站记录，快速列出已删除文件和目录。
- **直观的恢复状态评估**：基于 NTFS 元数据与簇分配状态，清晰标注文件可恢复程度：
  - `EXCELLENT (E)`：常驻数据（Resident），数据完整度高
  - `GOOD (G)`：对应磁盘簇尚未被重新分配
  - `POOR (P)`：部分磁盘簇已被新数据占用
  - `OVERWRITTEN (O)`：磁盘簇已全部被覆盖
  - `RECYCLE BIN (R)`：回收站中的已删除项目
- **便捷筛选与恢复**：支持按文件名/路径关键词搜索、按恢复状态筛选、分页浏览，支持单文件一键恢复及批量勾选恢复，并支持导出扫描结果列表。

---

### Download / 安装说明

#### 最新版本：`v1.0.5`

- **下载页面**：[GitHub Releases — v1.0.5](https://github.com/jinzema/DataRecover/releases/tag/v1.0.5)
- **安装包文件名**：`DataRecover-1.0.5-x64.msi`（约 31.5 MB）
- **SHA-256 校验码**：
  ```text
  2D409A4D93EEF8252178E946D73F0329CBA1805D9A21747166BF1551F471E2E5
  ```

#### 系统要求

- **操作系统**：Windows 10 / Windows 11（64 位 x64）
- **权限要求**：需要 **管理员权限**（读取原始 NTFS 卷信息必需）
- **文件系统**：NTFS 卷

#### 安装与校验步骤

1. 从 [Releases](https://github.com/jinzema/DataRecover/releases/latest) 下载 `DataRecover-1.0.5-x64.msi`。
2. （可选）在 PowerShell 中验证文件完整性：
   ```powershell
   Get-FileHash .\DataRecover-1.0.5-x64.msi -Algorithm SHA256
   ```
   确认输出与上方 SHA-256 校验码一致。
3. 双击运行 `.msi` 安装包完成安装。
   > **关于 Windows SmartScreen 提示**：由于个人免费软件暂未购买商业代码签名证书，Windows 首次运行时可能会弹出“Windows 已保护你的电脑”提示。确认安装包下载自本官方仓库且 SHA-256 校验一致后，可点击 **“更多信息” → “仍要运行”** 继续安装。

---

### 安全恢复建议（开始前必读）

1. **立即停止向目标分区写入数据**：发生误删后，继续安装软件、下载文件或保存数据都可能覆盖已删除文件占用的磁盘空间。
2. **切勿将文件恢复到正在扫描的同一分区**：请务必选择**另一块物理磁盘或另一个分区**作为输出目录，避免覆盖待恢复的数据。
3. **当前限制说明**：
   - 仅支持 **NTFS** 文件系统。
   - 暂不支持 NTFS 压缩文件、EFS 加密文件、备用数据流（ADS）及复杂稀疏文件的恢复。
   - 恢复状态仅为基于当前 NTFS 元数据与 `$Bitmap` 簇分配信息的估算，**不能保证文件 100% 完整恢复**。

---

### 支持与问题反馈

如在使用过程中遇到问题、错误或有改进建议，请前往本项目的 **[Wiki](https://github.com/jinzema/DataRecover/wiki)** 查看文档或提交反馈。

---

### 许可协议

DataRecover 是**闭源免费软件（Proprietary Freeware）**，版权归 **马金泽（Frank Ma）** 所有，保留所有权利。

- 允许免费下载、安装与使用本软件。
- 未经作者明确书面许可，禁止对本软件进行反编译、逆向工程、修改、二次打包或以商业盈利为目的的再分发。
- 详见 [LICENSE](LICENSE)。

---

### 免责声明

1. **按“现状”提供**：本软件按“现状”（AS IS）免费提供，不附带任何明示或暗示的担保，包括但不限于适销性、特定用途适用性、数据完整性或不侵权的担保。
2. **不保证恢复结果**：数据恢复受文件系统状态、磁盘写入覆盖、SSD TRIM 机制及硬件健康状况等多种因素影响。本软件仅提供尽力而为的扫描与恢复功能，**不保证能够找回全部或部分已删除文件，亦不保证恢复后的文件完全可用**。
3. **风险自担与责任免除**：使用本软件所产生的全部风险由用户自行承担。在适用法律允许的最大范围内，无论因使用或无法使用本软件而导致的任何直接、间接、偶然、特殊或后果性损失（包括但不限于数据永久丢失、文件损坏、系统故障、业务中断或利润损失），开发者 **马金泽（Frank Ma）** 均不承担任何法律或经济赔偿责任。
4. **重要数据提醒**：对于极其重要或涉及硬件故障的存储介质，请立即断电/停止操作，并优先联系专业数据恢复机构处理。

---

## English Overview

**DataRecover** is a **free, closed-source** Windows NTFS deleted-file recovery utility developed by **Frank Ma (马金泽)**.

- **Freeware & Proprietary**: Free to use with no account required and no recovery quota. **This is NOT open-source software**; all rights are reserved. See [LICENSE](LICENSE).
- **100% Local**: Scanning and recovery run entirely on your machine. No file data is ever uploaded to the cloud.
- **Official Distribution Only**: `https://github.com/jinzema/DataRecover` is the sole official download channel.
- **Download**: Get the latest Windows x64 MSI installer (`DataRecover-1.0.5-x64.msi`) from [GitHub Releases](https://github.com/jinzema/DataRecover/releases/latest).
- **System Requirements**: Windows 10/11 (x64), Administrator privileges, NTFS volumes.
- **Support**: For questions or issue reports, please submit them via the **[Project Wiki](https://github.com/jinzema/DataRecover/wiki)**.

### Safety Reminders

- Stop writing to the affected drive immediately after accidental deletion.
- Always recover files to a **different drive/partition** than the one being scanned.
- Compressed, encrypted, alternate data stream (ADS), and complex sparse files are currently not supported.

### Disclaimer

DataRecover is provided **"AS IS"**, without warranty of any kind, express or implied. Recovery status indicators are estimates based on NTFS metadata and cluster allocation and do not guarantee successful or intact recovery. To the maximum extent permitted by applicable law, the author (Frank Ma) shall not be liable for any direct, indirect, incidental, special, or consequential damages — including data loss, file corruption, or system damage — arising out of the use or inability to use this software. Use at your own risk.
