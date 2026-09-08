# Usage and Controls

A tour of every tunetape screen, with the keys that work on each one. Two keys work almost everywhere: **`b`** goes back one screen and **`q`** quits tunetape.

## Main menu

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/menu.png" alt="Main menu" width="760">
</p>

The menu is single-key: press a key, no Enter needed. The cassette shimmers while it waits.

| Key | Action |
|:---:|--------|
| `1` | **Play**: paste a YouTube, Spotify or KHInsider link |
| `2` | **History**: the Recently played list |
| `3` | **Discover**: describe a vibe and let an AI suggest songs |
| `4` | **Settings** |
| `h` | Help: the full command reference |
| `d` | Debug / Logs for this session |
| `q` | Quit |

## Play

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/play.png" alt="Play prompt" width="760">
</p>

Paste any supported link and press Enter. The source is detected from the URL, so there is one Play entry for everything. See **[Sources](Sources)** for the exact URL shapes that work. Press Enter on an empty line or type `b` to go back, `q` to quit.

## Player

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/player.png" alt="Player" width="760">
</p>

The player shows the title, a progress bar with elapsed and total time, the play state, and a volume meter. Everything is one keypress.

| Key | Action |
|:---:|--------|
| `space` | Play / pause |
| `→` | Seek forward 10 seconds |
| `←` | Seek backward 10 seconds |
| `.` | Seek forward 30 seconds |
| `,` | Seek backward 30 seconds |
| `↑` or `+` | Volume up 5% |
| `↓` or `-` | Volume down 5% |
| `m` | Mute / unmute |
| `h` | Toggle the help overlay |
| `b` | Stop and go back to the menu |
| `q` | Quit tunetape |

Volume goes from 0% to 130% (mpv's software gain). The level you leave it at is saved and restored next time.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/player-paused.png" alt="Player paused" width="760">
</p>

## Playlist mode

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/playlist.png" alt="Player in playlist mode" width="760">
</p>

Spotify playlists and albums, YouTube playlists and KHInsider albums all open in playlist mode. You get a `Track 12/64` line and two extra keys:

| Key | Action |
|:---:|--------|
| `n` | Next track |
| `p` | Previous track |

Tracks advance automatically when they finish. If a track cannot be loaded (a dead link, a region block), tunetape skips forward instead of stopping; after five failures in a row it gives up and returns to the menu. Your position in the playlist is saved as you go, so **Recently played** can resume it later.

## Help overlay

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/player-help.png" alt="Help overlay inside the player" width="760">
</p>

Press `h` inside the player to swap the button row for the full command table, and `h` again to hide it. The same table is available from the main menu with `h`.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/help.png" alt="Help screen" width="760">
</p>

## Recently played

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/history.png" alt="Recently played" width="760">
</p>

Every track, playlist and album you play is recorded here (most recent first, up to 50 entries). Each line shows a source tag, the title, how many times you played it and when.

| Tag | Source |
|:---:|--------|
| `YT` | YouTube video |
| `PL` | YouTube playlist |
| `SP` | Spotify track, playlist or album |
| `KH` | KHInsider album |
| `AI` | A song played from Discover, or a saved Discover request (marked `· search`) |

Playlists and albums show `resume 4/24`: picking them starts at that track. A finished playlist starts over from the top.

| Key | Action |
|:---:|--------|
| a number | Play that entry |
| `d` then a number (`d 3`) | Delete entry 3 |
| `c` | Clear all history (asks for confirmation) |
| `b` or Enter | Back |
| `q` | Quit |

AI entries replay in two ways. A played song (`Kavinsky – Nightcall`) plays that track again. A saved request (`upbeat 80s synthwave · search`) re-runs Discover and gives you a fresh list.

## Discover (AI)

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/discover-prompt.png" alt="Discover prompt" width="760">
</p>

Type what you want to hear in plain words. tunetape checks that the AI is reachable before you type, so a bad key or endpoint is caught up front (with a shortcut to the AI settings).

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/discover.png" alt="AI suggestions" width="760">
</p>

| Key | Action |
|:---:|--------|
| a number | Play that suggestion (streamed from YouTube) |
| `r` | New request |
| `b` or Enter | Back to the menu |
| `q` | Quit |

After a song ends you land back on the suggestion list, so you can keep exploring. Setup, providers and local models are covered in **[AI Discovery](AI-Discovery)**.

## Settings

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/settings.png" alt="Settings" width="760">
</p>

Single-key, like the menu: `1` toggles volume normalization, `2` opens the accent color picker, `3` opens AI discovery. Details are on the **[Settings](Settings)** page.

## Debug / Logs

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/debug.png" alt="Debug / Logs" width="760">
</p>

Press `d` on the main menu. It shows the tunetape version, whether `mpv` and `yt-dlp` were found, where your data lives, and everything logged this session, including what mpv reported when a stream failed to open. `c` clears the log. This is the first place to look when something does not play; see **[Troubleshooting](Troubleshooting)**.

## Errors

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/oauramos/tunetape/images/error.png" alt="Error panel" width="760">
</p>

Problems show up as a red panel with a plain-language message. Press Enter to go back to where you were.
