# EdgeTX Log Studio

**Offline viewer for the telemetry logs that EdgeTX and OpenTX radios write to their SD card (`.csv`).** Radio link, power, attitude, GPS track, sticks, switches and channels on one shared time axis, with aircraft profiles built from the radio's SD card and the flight controller's `diff all` (INAV or Betaflight). A Windows app and a web app that works without a network connection. Your logs never leave your computer.

## Start here

| | |
|---|---|
| [Installation](Installation) | Windows app, web app, single HTML file; updates |
| [Radio logging setup](Radio-logging-setup) | Turning on SD logging in EdgeTX: the *SD Logs* function, the interval, the sensors |
| [Opening logs](Opening-logs) | Drag & drop, several logs in tabs, logs in several parts |
| [Aircraft profiles](Aircraft-profiles) | Importing the radio's SD card, adding the flight controller's `diff all` |

## The pages

| | |
|---|---|
| [Flight pages](Flight-pages) | Overview, Radio link, Power, Attitude, GPS & altitude; zoom, cursor, flight mode strip |
| [Radio pages](Radio-pages) | Sticks & switches, Channels |
| [Explorer](Explorer) | Any column of the log on one chart |

## Background

- [Privacy](Privacy): what stays on your machine and the two optional network accesses.
- [FAQ](FAQ): common questions and troubleshooting.
- [Development](Development): architecture, tests, releases.

The source of these pages is the [`docs/`](https://github.com/MrScothh/edgetx-log-studio/tree/main/docs) folder of the repository; corrections are welcome as pull requests.
