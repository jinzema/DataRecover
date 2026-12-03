<p align="center">
  <img src="assets/hero-banner.svg" alt="DataRecover — Windows NTFS 已删除文件恢复工具" width="100%">
</p>

<p align="center">
  <a href="https://github.com/jinzema/DataRecover/releases/download/v1.0.5/DataRecover-1.0.5-x64.msi">
    <img src="https://img.shields.io/badge/%E7%AB%8B%E5%8D%B3%E4%B8%8B%E8%BD%BD-DataRecover%20v1.0.5%20(MSI%20x64)-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="立即下载 DataRecover v1.0.5 MSI">
  </a>
  &nbsp;
  <a href="https://github.com/jinzema/DataRecover/releases">
    <img src="https://img.shields.io/badge/%E5%8E%86%E5%8F%B2%E7%89%88%E6%9C%AC-Releases-1F2937?style=for-the-badge&logo=github" alt="查看 Releases">
  </a>
  &nbsp;
  <a href="https://github.com/jinzema/DataRecover/wiki">
    <img src="https://img.shields.io/badge/%E9%97%AE%E9%A2%98%E5%8F%8D%E9%A6%88-Project%20Wiki-0F766E?style=for-the-badge&logo=gitbook&logoColor=white" alt="项目 Wiki">
  </a>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#产品界面">产品界面</a> ·
  <a href="#核心特性">核心特性</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="#免责声明">免责声明</a>
</p>

---

> [!IMPORTANT]
> **官方渠道与版权声明**
> - **DataRecover** 由 **马金泽（Frank Ma）** 开发，**完全免费**，无需登录，恢复数据没有额度限制。
> - 本仓库（`https://github.com/jinzema/DataRecover`）是目前**唯一官方发布渠道**。为保护您的计算机与数据安全，请勿从非官方站点下载；经过篡改的安装包可能造成不可逆的系统或数据损害。
> - 本软件为**闭源免费软件（Proprietary Freeware）**，**并非开源软件**，不公开源代码，保留所有权利。

---

## 产品界面

<p align="center">
  <img src="assets/screenshot.png" alt="DataRecover 主界面截图" width="96%">
</p>

<p align="center">
  <sub>现代 Windows 桌面界面 · 实时汇总扫描数量与可恢复状态 · 支持按文件名/路径筛选与单文件/批量一键恢复</sub>
</p>

---

## 核心特性

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🆓 完全免费，无额度限制</h3>
      <p>无需注册或登录账号，无 VIP 付费墙，扫描与恢复文件没有任何容量或数量上限。</p>
    </td>
    <td width="50%" valign="top">
      <h3>🔒 纯本地运行，隐私安全</h3>
      <p>全部磁盘读取与文件恢复流程均在本地计算机完成，您的文件数据<strong>绝不会上传至云端</strong>。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ 专注 NTFS 卷与回收站</h3>
      <p>直接解析 NTFS 主文件表（MFT）与回收站记录，快速扫描出海量已删除文件与目录结构。</p>
    </td>
    <td width="50%" valign="top">
      <h3>🎯 直观的恢复状态评估</h3>
      <p>依据 NTFS 元数据与簇分配情况，清晰标记 <code>EXCELLENT</code> / <code>GOOD</code> / <code>POOR</code> / <code>OVERWRITTEN</code> / <code>RECYCLE BIN</code>，恢复前一目了然。</p>
    </td>
  </tr>
</table>

---

## 快速开始

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <h4>01 · 选择目标卷</h4>
      <p>以管理员权限启动 DataRecover，在下拉列表中选择误删文件所在的 NTFS 分区。</p>
    </td>
    <td width="33%" align="center" valign="top">
      <h4>02 · 扫描与筛选</h4>
      <p>点击<strong>「开始找回文件」</strong>，可通过文件名、路径关键词或状态标签快速定位目标文件。</p>
    </td>
    <td width="33%" align="center" valign="top">
      <h4>03 · 恢复到其他磁盘</h4>
      <p>点击单行<strong>「恢复」</strong>或勾选多个文件批量恢复，并将输出目录设为<strong>另一块磁盘/分区</strong>。</p>
    </td>
  </tr>
</table>

> [!WARNING]
> **恢复前安全提示（请务必阅读）**
> 1. **立即停止向目标分区写入数据**：发生误删后，继续下载、安装软件或保存文件可能会覆盖已删除数据占用的磁盘空间。
> 2. **切勿恢复到正在扫描的同一分区**：请务必将恢复输出目录选择在**另一块物理磁盘或其他分区**，防止覆盖待恢复文件。
> 3. **适用范围说明**：目前仅支持 **NTFS** 文件系统；暂不支持 NTFS 压缩文件、EFS 加密文件、备用数据流（ADS）及复杂稀疏文件恢复。

---

## 下载与安装

| 项目 | 说明 |
| :--- | :--- |
| **当前版本** | **`v1.0.5`**（Latest） |
| **安装包** | [`DataRecover-1.0.5-x64.msi`](https://github.com/jinzema/DataRecover/releases/download/v1.0.5/DataRecover-1.0.5-x64.msi)（约 31.5 MB） |
| **适用系统** | Windows 10 / Windows 11（64 位 x64） |
| **运行权限** | 管理员权限（读取底层 NTFS 卷数据必需） |
| **软件性质** | 闭源免费软件（Proprietary Freeware） |
| **SHA-256** | `2D409A4D93EEF8252178E946D73F0329CBA1805D9A21747166BF1551F471E2E5` |

<details>
<summary><strong>点击查看：SHA-256 完整性校验与 Windows SmartScreen 安装说明</strong></summary>

#### 1. 校验安装包完整性（推荐）
下载后可在 PowerShell 中运行以下命令，确认输出结果与上方 SHA-256 校验码完全一致：

```powershell
Get-FileHash .\DataRecover-1.0.5-x64.msi -Algorithm SHA256
```

#### 2. 关于 Windows SmartScreen 提示
由于本软件为个人免费发布，暂未购买商业代码签名证书，首次双击 `.msi` 安装时 Windows 可能会弹出“Windows 已保护你的电脑”提示。确认文件下载自本官方 GitHub 仓库且 SHA-256 校验一致后，点击 **「更多信息」→「仍要运行」** 即可完成安装。

</details>

---

## 常见问题

<details>
<summary><strong>恢复状态 E / G / P / O / R 分别代表什么？</strong></summary>

- **`EXCELLENT (E)`**：文件数据常驻于 MFT 记录中（Resident），通常完整度最高。
- **`GOOD (G)`**：文件所占用的磁盘簇当前均未被重新分配。
- **`POOR (P)`**：部分磁盘簇已被新数据占用，恢复后文件可能不完整。
- **`OVERWRITTEN (O)`**：磁盘簇已全部被覆盖，通常难以完整恢复。
- **`RECYCLE BIN (R)`**：位于系统回收站中的已删除项目。

> 恢复状态是基于当前 NTFS 元数据与 `$Bitmap` 簇分配信息作出的估算，不能保证 100% 完整恢复（尤其在开启 TRIM 的固态硬盘上）。

</details>

<details>
<summary><strong>使用中遇到问题或有建议，在哪里反馈？</strong></summary>

请前往本项目的 **[Wiki 页面](https://github.com/jinzema/DataRecover/wiki)** 查看帮助信息或提交问题反馈。

</details>

<details>
<summary><strong>这是开源软件吗？可以修改或二次分发吗？</strong></summary>

**不是。** DataRecover 是由 **马金泽（Frank Ma）** 开发的**闭源免费软件（Proprietary Freeware）**，保留所有权利。您可以免费下载和使用官方安装包，但未经作者明确书面许可，不得反编译、逆向工程、修改、二次打包或进行商业再分发。详见 [LICENSE](LICENSE)。

</details>

---

## 支持与问题反馈

如在使用过程中遇到任何问题、异常或功能建议，欢迎前往项目 **[Wiki](https://github.com/jinzema/DataRecover/wiki)** 提交和交流。

---

## 免责声明

> [!CAUTION]
> 使用本软件前请仔细阅读以下条款，下载或使用本软件即视为您已充分理解并同意接受本免责声明：

1. **按“现状”提供**：本软件按“现状”（AS IS）免费提供，不附带任何明示或暗示的担保，包括但不限于适销性、特定用途适用性、数据完整性或不侵权的担保。
2. **不保证恢复结果**：数据恢复成功率受文件系统状态、磁盘写入覆盖、SSD TRIM 机制及硬件健康状况等多种不可控因素影响。本软件仅提供尽力而为的扫描与恢复功能，**不保证能够找回全部或部分已删除文件，亦不保证恢复后的文件完全可用**。
3. **风险自担与责任免除**：使用本软件所产生的全部风险由用户自行承担。在适用法律允许的最大范围内，因使用或无法使用本软件导致的任何直接、间接、偶然、特殊或后果性损失（包括但不限于数据永久丢失、文件损坏、系统故障、业务中断或利润损失），开发者 **马金泽（Frank Ma）** 均不承担任何法律或经济赔偿责任。
4. **重要数据建议**：对于极其重要或疑似存在物理损坏的存储设备，请立即停止通电与读写操作，优先寻求专业数据恢复机构协助。

---

<p align="center">
  <sub>Copyright © 2026 马金泽（Frank Ma）. All Rights Reserved. · Proprietary Freeware · <a href="LICENSE">许可协议</a> · <a href="https://github.com/jinzema/DataRecover/wiki">项目 Wiki</a></sub>
</p>
