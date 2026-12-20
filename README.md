# Phantasy Code downloads

Public downloads and update feed for **Phantasy Code**, the Phantasy desktop app for running coding agents and companions.

- **Windows and Linux:** [latest release](https://github.com/phantasy-bot/phantasy-code-releases/releases/latest)
- **macOS (Apple Silicon):** [Phantasy 0.1.92 `.dmg`](https://github.com/phantasy-bot/phantasy-code-releases/releases/download/v0.1.92/Phantasy-0.1.92-arm64.dmg). Builds are not signed with an Apple Developer ID or notarized yet, so macOS blocks the first launch ("Apple could not verify…"). Control-click → **Open** no longer works on macOS 15 Sequoia and later. Use one of these instead:
  - Try to open **Phantasy** once, then go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
  - Or run this in Terminal after dragging the app to Applications:
    ```sh
    /usr/bin/xattr -dr com.apple.quarantine /Applications/Phantasy.app
    ```
- **Windows:** `.exe` installer. Windows may show "Windows protected your PC" because the installer is not code-signed yet: choose **More info → Run anyway**.
- **Linux:** `.AppImage` (`chmod +x` then run) or `.deb`.

Windows and Linux builds update themselves from this repository. macOS updates are manual until the app is notarized.

## Command line

Installs the `t3` command to `~/.local/bin` (macOS on Apple Silicon, Linux x64, Windows x64):

```sh
curl -fsSL https://github.com/phantasy-bot/phantasy-code-releases/releases/latest/download/install.sh | sh
```

```powershell
irm https://github.com/phantasy-bot/phantasy-code-releases/releases/latest/download/install.ps1 | iex
```

Run `t3` to start Phantasy and open it in your browser.

Report problems in [Issues](https://github.com/phantasy-bot/phantasy-code-releases/issues). Source code is not published here.

Phantasy Code is an independent fork of [T3 Code](https://github.com/pingdotgg/t3code) (MIT). It is not affiliated with or endorsed by T3 Tools, Inc.
