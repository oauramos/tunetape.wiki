# Settings

Press **4** on the main menu. Every option here is a single keypress.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/settings.png" alt="Settings screen" width="760">
</p>

## 1. Volume normalization

**Default: on.** Evens out loudness across tracks and sources, so a quiet KHInsider rip and a loud YouTube upload sit at a similar level. It is mpv's built-in `dynaudnorm` FFmpeg filter, applied live to the stream; nothing is re-encoded. Press `1` to toggle it. The change applies to the next track you play.

## 2. Accent color

Press `2` to open the picker. The whole interface (the cassette, buttons, progress bar, meter) takes the color you choose, and the cassette redraws immediately so you can preview it.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/colors.png" alt="Accent color picker" width="760">
</p>

Available colors: `cyan` (default), `bright_cyan`, `green`, `yellow`, `magenta`, `bright_magenta`, `blue`, `red`. How each one looks depends on your terminal's color theme.

## 3. AI discovery

Press `3` to open the AI settings: provider, API key, model, endpoint and auth mode. This is a page of its own: **[AI Discovery](AI-Discovery)**.

## Remembered volume

Not a switch, but worth knowing: whatever volume you leave the player at is saved when the track ends or you go back, and restored on the next launch. Inside a playlist the volume carries over from track to track. The range is 0% to 130%.

## Where your data lives

tunetape keeps its state outside the install location, so it survives upgrades and uninstalls.

| OS | Directory |
|----|-----------|
| macOS / Linux | `~/.local/share/tunetape/` (honors `$XDG_DATA_HOME` when it is set to an absolute path) |
| Windows | `%LOCALAPPDATA%\tunetape\` (usually `C:\Users\you\AppData\Local\tunetape\`) |

The exact path for your machine is printed on the **Debug / Logs** screen (`d` on the main menu).

Two files live there:

| File | Contents |
|------|----------|
| `config.json` | Your settings (below) |
| `history.json` | Recently played, up to 50 entries |

Both are plain JSON, written atomically, and a missing or corrupt file just falls back to defaults rather than breaking startup.

### config.json keys

| Key | Default | Meaning |
|-----|---------|---------|
| `normalize_volume` | `true` | Volume normalization on/off |
| `accent_color` | `"cyan"` | Interface accent color |
| `volume` | `100` | Last playback volume, in percent |
| `ai_api_key` | `""` | API key for Discover (blank means "use the environment variable") |
| `ai_provider` | `""` | `"anthropic"` (default when blank) or `"openai"` |
| `ai_model` | `""` | Model id; blank means the provider's default |
| `ai_base_url` | `""` | Endpoint base URL; blank means the provider's default |
| `ai_auth_mode` | `""` | `"x-api-key"` (default when blank) or `"bearer"`, Anthropic provider only |

### Resetting

Delete `config.json` to go back to defaults, or `history.json` to forget everything you have played. Deleting the whole folder does both. The **Recently played** screen also has `c` to clear history from inside the app.
