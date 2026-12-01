# Publishing an update

Every display checks [`version.json`](../version.json) in this repository every 6 hours. If the version there is newer than the one it runs, it downloads the `.bin` file the manifest points to.

## Steps

1. Raise `FW_VERSION` at the top of the sketch, e.g. `"2.9.0"`.
2. In the Arduino IDE: **Sketch → Export Compiled Binary**, with the Tools settings from [building.md](building.md). The file appears as `BusDisplay43.ino.bin` in the sketch folder (or in its `build/` subfolder).
3. Upload that file here, replacing the old `BusDisplay43.ino.bin`.
4. Edit `version.json` and set the new version:

```json
{
  "version": "2.9.0",
  "url": "BusDisplay43.ino.bin",
  "board": "jc4827w543",
  "notes": "What changed, in one line"
}
```

| Field | Meaning |
|---|---|
| `version` | Compared number by number with the display's own version: `2.10.0` is newer than `2.9.0` |
| `url` | The firmware file, relative to `version.json` or a full `https://` link |
| `board` | Must be `jc4827w543`, so a file meant for another board is never installed |
| `notes` | Shown on the web page next to the update button |

Always upload the `.bin` **before** changing `version.json`, so no display finds the new version while the file is still the old one.

## On the displays

- **System → Check for updates** on the web page checks right away, and **Install** starts it.
- Or hold the screen to open the settings screen and tap the update button.
- With **Install new versions by itself** switched on (System → Updates), a display installs by itself, but only between 2 and 5 at night or while its screen is off or dimmed. It installs in the dark, so it never lights up a screen that should be off.

The display restarts on the new version after about a minute. Settings are kept. If the download fails, it keeps running the old version and shows the reason on the web page.

The update link (**System → Updates → Update link**) defaults to this repository:

```
https://raw.githubusercontent.com/ThePotatoSensei/BusDisplay/refs/heads/main/version.json
```
