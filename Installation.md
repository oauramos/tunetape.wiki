# Installation

tunetape needs three things: **Python 3.9+**, **[mpv](https://mpv.io/)** (plays the audio; FFmpeg comes along with it) and **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** (resolves YouTube streams, also used for Spotify). KHInsider works with just mpv.

Pick the method for your OS. If you only want the fastest path, the first block in each section is it.

## macOS

### Homebrew (recommended)

```bash
brew install oauramos/tunetape/tunetape
```

`oauramos/tunetape` is a Homebrew *tap*; brew adds it the first time. The formula pulls in Python, mpv and yt-dlp for you. On newer Homebrew versions you may be asked to trust the tap once (`brew trust oauramos/tunetape`).

### Install script

Prefer not to tap? This script sets up everything under `~/.tunetape` and puts a `tunetape` command in `~/.local/bin` (added to your `PATH` if needed). It installs Homebrew, mpv and yt-dlp if they are missing.

```bash
curl -fsSL https://raw.githubusercontent.com/oauramos/tunetape/main/install.sh | bash
```

Run the same command again to update. The script is macOS-only.

## Windows

Install the two media tools, then tunetape with pip:

```powershell
winget install shinchiro.mpv
winget install yt-dlp.yt-dlp
pip install git+https://github.com/oauramos/tunetape.git
```

Notes:

- `scoop install mpv yt-dlp` works just as well.
- No `PATH` editing needed. The winget mpv package installs to `C:\Program Files\MPV Player\` without registering itself; tunetape also looks in the standard winget and scoop folders, so both tools are found either way.
- Use **Windows Terminal** (or any VT-capable console) for correct box drawing and colors.
- `pip` pulls in `pywin32` automatically on Windows (used for the mpv named pipe).
- If `pip` is not on your `PATH`, use `py -m pip install ...`.

## Linux

```bash
sudo apt install mpv yt-dlp        # Debian / Ubuntu
pip install git+https://github.com/oauramos/tunetape.git
```

Other distros: `sudo dnf install mpv yt-dlp` (Fedora), `sudo pacman -S mpv yt-dlp` (Arch). Distro packages of `yt-dlp` can lag behind YouTube's changes; if playback stalls, `pip install -U yt-dlp` gets you the latest one.

If your distro's pip refuses to install into the system Python (PEP 668), use `pipx` or `uv` below, or add `--user`.

## pipx or uv (any OS)

Both give you an isolated install and a global `tunetape` command. You still need mpv and yt-dlp from your package manager.

```bash
pipx install git+https://github.com/oauramos/tunetape.git
# or
uv tool install git+https://github.com/oauramos/tunetape.git
```

## Without git

`pip install git+...` needs `git` on your machine. Without it, install a release tarball directly:

```bash
pip install https://github.com/oauramos/tunetape/archive/refs/tags/v0.8.0.tar.gz
```

Swap in the latest tag from the [releases page](https://github.com/oauramos/tunetape/releases).

## From source

For hacking on tunetape, or if you want to run the very latest commit:

```bash
git clone https://github.com/oauramos/tunetape.git
cd tunetape
python3 -m venv .venv && source .venv/bin/activate
# Windows (PowerShell): py -m venv .venv ; .\.venv\Scripts\Activate.ps1
pip install .
```

See **[Development](Development)** for an editable install and the test suite.

## Check it works

```bash
tunetape --version
tunetape
```

The first prints the version; the second opens the menu. If you get "mpv is not installed" or "yt-dlp is not installed", see [Troubleshooting](Troubleshooting#mpv-is-not-installed-or-yt-dlp-is-not-installed).

## Upgrading

| How you installed | How to upgrade |
|-------------------|----------------|
| Homebrew | `brew upgrade tunetape` |
| Install script | Re-run the `curl ... \| bash` line |
| pip | `pip install -U git+https://github.com/oauramos/tunetape.git` |
| pipx | `pipx upgrade tunetape` |
| uv | `uv tool upgrade tunetape` |

Your history and settings live outside the install and survive every upgrade. Keep `yt-dlp` fresh too; it is the piece that tracks YouTube's changes.

## Uninstalling

| How you installed | How to remove |
|-------------------|---------------|
| Homebrew | `brew uninstall tunetape && brew untap oauramos/tunetape` |
| Install script | `curl -fsSL https://raw.githubusercontent.com/oauramos/tunetape/main/install.sh \| bash -s uninstall` |
| pip | `pip uninstall tunetape` |
| pipx | `pipx uninstall tunetape` |
| uv | `uv tool uninstall tunetape` |

None of these touch your listening history or settings. To wipe those too, delete the data folder: `~/.local/share/tunetape/` on macOS and Linux, `%LOCALAPPDATA%\tunetape\` on Windows. See [Settings](Settings#where-your-data-lives).
