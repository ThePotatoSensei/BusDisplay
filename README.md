<p align="center">
  <img src="docs/img/banner.png" alt="BusDisplay: live departures on a 4.3 inch touchscreen" width="100%">
</p>

<p align="center">
  <b>A small departure board for your wall or desk. It shows when your bus, tram or train really leaves, delays included, and you set it up from your phone.</b>
</p>

<p align="center">
  <img alt="ESP32-S3" src="https://img.shields.io/badge/ESP32--S3-8%20MB%20PSRAM-23784A?style=flat-square">
  <img alt="Screen" src="https://img.shields.io/badge/screen-4.3%E2%80%B3%20480%C3%97272%20touch-2c3e91?style=flat-square">
  <img alt="Arduino core" src="https://img.shields.io/badge/arduino--esp32-2.0.17-00878F?style=flat-square">
  <img alt="Data" src="https://img.shields.io/badge/data-search.ch%20%7C%20transport.opendata.ch-555?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/firmware-2.10.0-eb0000?style=flat-square">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"></a>
</p>

---

BusDisplay runs on a **Guition JC4827W543**, an ESP32-S3 board with a 4.3″ IPS
touchscreen. It downloads live departures for up to six stops anywhere in
Switzerland, shows them like a station board, and counts down to each bus.
Everything is set up from a web page that the display serves itself: no app, no
account, no cloud.

## On the screen

<table>
<tr>
<td width="50%"><img src="docs/img/display-hero.png" alt="Departure board with a pinned favourite"></td>
<td width="50%"><img src="docs/img/display-follow.png" alt="Following one bus in big"></td>
</tr>
<tr>
<td><b>The board.</b> Line, destination, delay and minutes to go. Your favourite bus is pinned on top with a bar on the left.</td>
<td><b>Follow a bus.</b> Double-tap a departure and it fills the screen until it has left, with the time it arrives underneath.</td>
</tr>
</table>

**Cancelled trips** stay on the board like at the station: struck through, with the timetable time and a red tag. A cancelled favourite stays pinned so you know not to wait for it, and a bus you're following says so in big.

<table>
<tr>
<td width="50%"><img src="docs/img/display-cancelled.png" alt="Cancelled trips on the board"></td>
<td width="50%"><img src="docs/img/display-cancelled-follow.png" alt="Followed bus cancelled"></td>
</tr>
</table>

**Time on the right**: minutes, the timetable time like at the station, or both.

<table>
<tr>
<td width="33%"><img src="docs/img/display-fmt-min.png" alt="Minutes"></td>
<td width="33%"><img src="docs/img/display-fmt-clock.png" alt="Clock time"></td>
<td width="33%"><img src="docs/img/display-fmt-both.png" alt="Both"></td>
</tr>
<tr><td align="center">Minutes</td><td align="center">Clock time</td><td align="center">Both</td></tr>
</table>

**Colours**: station-board blue, amber, white, green, or your own text and background from a colour wheel. Trains get red badges, and delays get a colour that stands out on whatever you pick.

<table>
<tr>
<td width="25%"><img src="docs/img/display-theme-amber.png" alt="Amber"></td>
<td width="25%"><img src="docs/img/display-theme-white.png" alt="White"></td>
<td width="25%"><img src="docs/img/display-theme-green.png" alt="Green"></td>
<td width="25%"><img src="docs/img/display-theme-custom.png" alt="Custom colours"></td>
</tr>
<tr><td align="center">Amber</td><td align="center">White</td><td align="center">Green</td><td align="center">Custom</td></tr>
</table>

**Text size**: 6, 5 or 4 rows.

<table>
<tr>
<td width="50%"><img src="docs/img/display-size-small.png" alt="Six rows"></td>
<td width="50%"><img src="docs/img/display-size-large.png" alt="Four rows"></td>
</tr>
<tr><td align="center">6 rows</td><td align="center">4 rows</td></tr>
</table>

<sub>All screen images are drawn by the firmware's own drawing code with sample data.</sub>

### Touch

| Gesture | What it does |
|---|---|
| **Swipe left / right** | Next or previous stop |
| **Swipe up / down** | Later or earlier departures, back to the top by itself after 30 s |
| **Tap** | Keep this stop on screen for a while (1 min by default) |
| **Double-tap a departure** | Follow that bus in big; double-tap again to go back |
| **Hold** | Settings screen: brightness, WiFi QR code, updates |
| **Touch while dark or dimmed** | Full brightness for a minute (adjustable) |

The **BOOT** button works too: a short press shows the next stop, hold 3 s to open the setup hotspot, hold 10 s to erase all settings.

## The web page

<p align="center">
  <img src="docs/img/screens.png" alt="Stops, Favourites, Pin a bus, Display and On/off times" width="100%">
</p>

Open **http://busdisplay.local** (or the IP shown on the settings screen) and log in.

- **Stops:** live search as you type, pick lines and directions, set a walking time so buses you can't catch are hidden. The same stop can be added twice, for example once with only your bus and once with all lines.
- **Favourites:** tap the bus you take every day, pick the days and how many minutes before it gets pinned. While it's pinned the display turns fully on, even at off times, and stays on that stop until the bus has left.
- **Display:** a live preview of the screen with your settings, colours, time format, text size, brightness and whether stops switch by themselves.
- **On/off times:** a plan for every day: always on, on at set times with the rest dimmed or off, dimmed all day, or off all day.
- **WiFi and System:** change networks, the password and the update settings. Touch calibration and a live touch test are under Display.

Dark mode is the default; there's a switch in the header.

## Features

<table>
<tr><td valign="top" width="50%">

**Departures**
- Up to 6 stops, each with its own line, direction and walking-time filters
- Real-time delays, and cancelled trips shown in red
- The stop on screen refreshes as often as you set (30 s or more); the others at least every minute
- Dimmed or off: every 2 minutes, and the stop on screen updates the moment the display turns on
- Scroll to later departures, up to 30 per stop

</td><td valign="top" width="50%">

**Your day**
- Up to 8 favourite buses, pinned on top of their stop on the days you pick
- Follow any bus in big until it leaves, refreshed every 30 s
- Per-day schedule with dimming instead of switching off
- A touch wakes the screen; the schedule takes over again after

</td></tr>
<tr><td valign="top">

**Keeps working**
- If search.ch is down or its daily allowance runs low, it switches to transport.opendata.ch and back again later
- Gives up on a dead connection within seconds instead of minutes, so the web page doesn't freeze
- Reconnects WiFi after 15 min without data, restarts after an hour
- Keeps the clock through a restart, so a screen that should be off stays off
- Clear error on screen instead of a code

</td><td valign="top">

**Updates over WiFi**
- Checks this repository every 6 hours
- Install from the web page or from the settings screen with one tap
- Or automatically, only at night or while the screen is off or dimmed
- Settings are kept through every update

</td></tr>
</table>

## How it works

```mermaid
flowchart LR
  subgraph Home
    Phone([Phone or laptop]) -->|web page, login| D
    D[BusDisplay<br/>ESP32-S3 + 4.3″ touch]
  end
  D -->|departures + cancellations| B[(search.ch)]
  D -.->|backup| API[(transport.opendata.ch)]
  D -->|every 6 h| GH[version.json<br/>in this repo]
  GH -->|new version| BIN[BusDisplay43.ino.bin]
```

## Getting started

**Hardware:** a Guition **JC4827W543** (ESP32-S3, 8 MB PSRAM, 4 MB flash, 4.3″ 480×272 IPS with an NV3041A driver, GT911 capacitive touch) and a USB-C cable for power. Nothing else to wire.

1. **Flash the firmware** once over USB from the Arduino IDE. The exact settings and libraries are in [docs/building.md](docs/building.md).
2. **Touch calibration:** on first start, tap the four dots so touches land where you press.
3. **Connect:** the display opens a WiFi hotspot called `BusDisplay-XXXX` and shows its password and a QR code. Join it with your phone; the setup page opens by itself.
4. **Set it up:** choose your home WiFi, set your own password, add your stops. The display restarts on your network.
5. **Later:** open `http://busdisplay.local` from any device on the same WiFi. On a new network, hold the BOOT button for 3 s to get the hotspot back.

## Updates

The display reads [`version.json`](version.json) in this repository. When the version there is newer than its own, it offers the update and downloads `BusDisplay43.ino.bin`. How to publish a new version: [docs/updates.md](docs/updates.md).

## Data and credits

- Departures come from the free [search.ch timetable API](https://search.ch/timetable/api/help.html), the only one of the two that reports cancelled trips, with [transport.opendata.ch](https://transport.opendata.ch) by Opendata.ch as a backup. search.ch allows 10,080 departure boards a day; the display stays below 9,000 and switches to the backup for the rest of the day if it gets there. Both are free services shared by many apps, so please don't set the refresh faster than you need.
- search.ch doesn't document how it marks a cancelled trip. The display reads an `X` in the delay field (the same thing other apps rely on); if that ever changes, cancelled trips simply look like normal departures again.
- This is a personal project. It is not affiliated with SBB CFF FFS, search.ch or any transport company; the blue theme is simply inspired by Swiss station boards.
- Built with [GFX Library for Arduino](https://github.com/moononournation/Arduino_GFX), [U8g2](https://github.com/olikraus/u8g2) fonts and [ArduinoJson](https://arduinojson.org).

## License

[MIT](LICENSE) © 2026 Filippo Cei
