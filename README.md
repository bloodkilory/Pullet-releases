# Pullet Official Downloads / 官方直装包下载

Official website direct-download installers for **Pullet** ([getpullet.com](https://getpullet.com)).

**Pullet** 官方直装渠道安装包仓库（[getpullet.com](https://getpullet.com)）。本仓库只发布**官网直装版本**的安装包、校验和与安装说明，应用源码保存在独立私有仓库。

## Scope / 发布范围

- **Included / 本仓库仅包含**：
  - **macOS**: Universal DMG (Apple Silicon + Intel, macOS 12+)
  - **Windows**: x64 installer (when published for a release)
  - **Android (Direct APK)**: arm64 signed direct-download APK (activation-code licensing)
- **Not hosted here / 不在本仓库提供**：
  - **iOS / App Store** and **Google Play** store builds (distributed exclusively through their official stores)
  - Legacy pre-licensing builds

## Downloads & Mirrors / 下载与国内镜像

- **Global / 海外主下载源（GitHub Releases）**: [Latest Release](https://github.com/bloodkilory/Pullet-releases/releases/latest)
- **China Mirror / 中国大陆镜像直链**: `https://getpullet.com/downloads/v<version>/<filename>` (same binaries & SHA-256 checksums as GitHub Releases)
- **Official Website / 官网**: https://getpullet.com
- **Open-Source Relay / 开源自建中继**: https://github.com/bloodkilory/Pullet-relay

## Integrity Verification / 完整性校验

Every release includes `SHA256SUMS.txt`. Verify downloaded installers before installing:

```bash
shasum -a 256 -c SHA256SUMS.txt
```
