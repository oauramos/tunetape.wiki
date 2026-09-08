# Development

Everything you need to run tunetape from a checkout, run the tests, and understand how the pieces fit.

## Run from source

```bash
git clone https://github.com/oauramos/tunetape.git
cd tunetape
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[test]"
tunetape
```

`-e` makes the install editable: changes in `tunetape/` take effect on the next launch. You still need `mpv` and `yt-dlp` on your `PATH` (see [Installation](Installation)).

To have a global `tunetape` command that tracks your checkout without activating a venv:

```bash
uv tool install --editable .
```

## Tests

```bash
pytest -q
```

The suite is fast and offline: URL detection, the Spotify and KHInsider page parsers (against fixture HTML in `tests/fixtures/`), yt-dlp argument building, history and config persistence, playlist logic, the AI reply parser, and UI formatting helpers. By default nothing in the tests talks to the network or starts mpv. A set of live playback tests exists for checking real URLs end to end; they are skipped unless you opt in:

```bash
TUNETAPE_NETWORK_TESTS=1 pytest tests/test_network.py
```

CI runs the same suite on every push and pull request across Ubuntu, macOS and Windows on Python 3.9 and 3.13 (macOS on 3.10 and 3.13, since the arm64 runners have no 3.9 build).

## Project layout

| Module | Role |
|--------|------|
| `tunetape/__main__.py` | Entry point and the menu loop; wires screens to sources |
| `tunetape/ui.py` | Every screen, drawn with [rich](https://github.com/Textualize/rich): menu, prompts, player, history, settings, help, debug |
| `tunetape/art.py` | The cassette-carrying tuna and the accent palette |
| `tunetape/player.py` | YouTube URL detection, `yt-dlp` resolution, dependency checks, and `MPVController` (drives mpv over IPC) |
| `tunetape/ipc.py` | The IPC transport: Unix socket on macOS/Linux, named pipe on Windows |
| `tunetape/keyboard.py` | Raw-mode single-key input, cross-platform (termios/tty vs msvcrt) |
| `tunetape/playlist.py` | Playlist position, next/prev, and a temporary track cache |
| `tunetape/models.py` | `Track` and `Album`, the source-agnostic data model |
| `tunetape/spotify.py` | Spotify link parsing, public embed-page scraping, YouTube search resolution |
| `tunetape/khinsider.py` | KHInsider album page parsing and CDN track resolution |
| `tunetape/ai.py` | Discover: provider config, request building, reply parsing |
| `tunetape/history.py` | Recently played persistence |
| `tunetape/config.py` | Settings persistence and defaults |
| `tunetape/paths.py` | Data directory resolution and atomic JSON writes |
| `tunetape/debug.py` | The in-memory session log behind the Debug screen |

Source adapters build `Album`/`Track` objects; everything downstream (`Playlist`, `MPVController`, `PlayerUI`) is shared. Adding a new source means: a URL matcher, a fetcher that returns an `Album`, and a resolver that turns a `Track` into a stream URL.

## Playback pipeline

1. A URL is matched to a source.
2. The source fetches metadata (playlist titles, album track list) and, per track, resolves a stream URL: `yt-dlp` for YouTube and Spotify-via-YouTube, direct CDN links for KHInsider.
3. `MPVController` launches `mpv` with no video, an IPC socket, the saved volume, and (if enabled) the `dynaudnorm` filter. The UI polls position, duration, pause and volume over IPC twice a second and sends seek/volume/pause commands back.
4. When mpv exits, playlist mode moves to the next track; single tracks return to the menu.

## Releasing

Releases are tagged on GitHub and shipped through the Homebrew tap [`oauramos/homebrew-tunetape`](https://github.com/oauramos/homebrew-tunetape). The checklist lives at the top of `Formula/tunetape.rb`:

1. Bump `version` in `pyproject.toml`, commit, push.
2. Tag (`git tag -a vX.Y.Z`), push the tag, create the GitHub release.
3. Compute the tarball digest and update `url` and `sha256` in `Formula/tunetape.rb`:
   ```bash
   curl -fsSL https://github.com/oauramos/tunetape/archive/refs/tags/vX.Y.Z.tar.gz | shasum -a 256
   ```
4. Refresh the Python resource blocks if `rich`'s dependency tree changed: `brew update-python-resources Formula/tunetape.rb`.
5. Copy the formula into the tap repo under `Formula/` and push. That copy is what `brew install` uses.

`__version__` is read from the installed package metadata, so `pyproject.toml` is the only place the version lives.

## Screenshots

The images in the README and this wiki are not hand-taken. They are rendered from the real `ui.py` screen functions into a recording `rich` Console (108 columns, with fake history, fake config and a fake player controller patched in so nothing real leaks), exported as SVG with `Console.export_svg`, and rasterised at 2x with headless Chrome. Regenerate them the same way after a UI change so the docs never drift from the app.

## Contributing

Issues and pull requests are welcome at <https://github.com/oauramos/tunetape>. Keep changes small and focused, add or update a test where it makes sense, and make sure `pytest -q` passes on your platform before opening a PR. CI covers the other two.
