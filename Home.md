<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/menu.png" alt="tunetape welcome screen with the ASCII tuna and the menu buttons" width="760">
</p>

# Welcome to the tunetape wiki

**tunetape** is a small audio player that runs in your terminal. Paste a YouTube, Spotify or KHInsider link, press Enter, and it plays through [mpv](https://mpv.io/) behind a btop-style interface: live audio levels, stream stats, a queue, and controls you can press or click. Nothing is downloaded or stored: it streams, remembers what you played, and gets out of the way.

> **Heads-up:** these pages describe the new interface from [pull request #6](https://github.com/oauramos/tunetape/pull/6), which ships with the next release. tunetape 0.8.1 and earlier still have the original interface.

This wiki is the long-form companion to the [README](https://github.com/oauramos/tunetape#readme). The README gets you installed in one command; the pages here explain everything else.

## Quick start

1. Install tunetape for your OS. See **[Installation](Installation)** (macOS is one `brew install`).
2. Run it:
   ```bash
   tunetape
   ```
3. Press **1**, paste a link, press Enter. Use `space` to pause, the arrows to seek and change volume, `h` for help, `b` to go back and `q` to quit. The mouse works too.

## Pages

| Page | What you will find |
|------|--------------------|
| **[Installation](Installation)** | Every install method (Homebrew, winget/scoop, apt, install script, from source, `uv`/`pipx`), upgrading and uninstalling |
| **[Usage and Controls](Usage-and-Controls)** | A tour of each screen with screenshots, the keys and the mouse |
| **[Sources](Sources)** | Which YouTube, Spotify and KHInsider links work, and how each one is streamed |
| **[AI Discovery](AI-Discovery)** | Setting up the Discover feature with Anthropic, OpenAI-compatible endpoints or a local model |
| **[Settings](Settings)** | Volume normalization, themes, remembered volume, and where your data lives |
| **[Troubleshooting](Troubleshooting)** | Playback stuck at 0:00, missing tools, Windows notes, the Debug screen |
| **[FAQ](FAQ)** | Short answers to common questions |
| **[Development](Development)** | Running from source, tests, how the interface is built, how releases are cut |

## What it looks like

| Play a link | Now playing |
|:-----------:|:-----------:|
| <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/play.png" alt="Play prompt" width="420"> | <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/player.png" alt="Player dashboard" width="420"> |

| Recently played | Discover (AI) |
|:---------------:|:-------------:|
| <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/history.png" alt="Recently played" width="420"> | <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/discover.png" alt="AI suggestions" width="420"> |

## Links

- [Repository](https://github.com/oauramos/tunetape)
- [Releases](https://github.com/oauramos/tunetape/releases)
- [Report a bug or request a feature](https://github.com/oauramos/tunetape/issues)
- [Homebrew tap](https://github.com/oauramos/homebrew-tunetape)
