# FForge - Release Files

This repository contains the release files (binaries) for FForge, a powerful FFmpeg-based video processing application.

> **Note**: This is a release-only repository. The source code is maintained in a private repository.

## 📦 Download

Visit the [Releases](https://github.com/Yutahhhhh/FForgeApp/releases) page to download the latest version of FForge for your platform.

### Supported Platforms

- **macOS** (Intel & Apple Silicon)
  - Download the `.dmg` file from the latest release
  - Open the DMG and drag FForge to your Applications folder

- **Windows** (x64)
  - Download the installer from the latest release
  - Run the installer and follow the instructions

- **Linux** (x64)
  - Download the AppImage from the latest release
  - Make it executable: `chmod +x FForge_*.AppImage`
  - Run the AppImage

## 🔄 Auto-Updates

FForge includes built-in auto-update functionality. The app will automatically check for updates and notify you when a new version is available.

Update information is served from: [https://fforge.theblueback.com/latest.json](https://fforge.theblueback.com/latest.json)

## ⚠️ macOS Security Notice

If you encounter a "damaged and can't be opened" error on macOS, run this command in Terminal:

```bash
xattr -cr /Applications/FForge.app
```

This removes the quarantine attribute from the app. (Note: Official code signing is planned for future releases)

## 📝 Release Notes

Release notes are automatically generated for each version. Check the [Releases](https://github.com/Yutahhhhh/FForgeApp/releases) page for details on what's new in each version.

## 🐛 Bug Reports & Feature Requests

For bug reports, feature requests, or general questions, please contact the maintainer or visit the official website.

## 📄 License

See the LICENSE file in each release for details.

---

**Official Website**: [https://fforge.theblueback.com](https://fforge.theblueback.com)
