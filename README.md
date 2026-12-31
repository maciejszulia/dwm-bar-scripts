# dwm bar scripts

[Polski](README.pl.md)

Shell scripts used by the local
[dwmblocks configuration](https://github.com/maciejszulia/dwmblocks/blob/master/blocks.h).
They read cached usage/forecast data or query desktop tools. Several controls
also change desktop state; this is a workstation configuration, not a portable installer.

![Four repositories make one desktop. Scripts feed dwmblocks, dwmblocks writes the status text, dwm draws it and sends each click back as a signal; st is the terminal.](desktop-stack.svg)

## Scripts and dependencies

| Script | Behaviour | Additional requirements |
|---|---|---|
| `weather` | Reads forecast JSON/JSONL directly and rotates compact facts next to the 3 days of `forecast3`; the whole weather section stays 80 characters wide. Sparklines of the next 24 h (12 bars of 2 h, U+2581–U+2588) for temperature, rain or snow and gusts join the rotation when they fit whole. IMGW-PIB level 1 warnings (strong wind, severe frost, heavy snow, freezing rain, heavy rain, ground frost in spring) and sudden forecast turns blink until clicked; `--facts`, `--ack` and `--turn` control the display. | `jq`, GNU `date`, forecast files, `next3` from `energy fetch` for the warnings of the next 3 days; `pkill` for bar refresh; optional `~/.config/dwm-bar/location` with one line `lat lon` for the sun times. |
| `ping-artix` | Prints a cached result and starts a background measurement, at most once per configured interval. | `ping`, `awk`; network access to `PING_HOST` (default `artixlinux.org`). |
| `cc-usage` | Reads the last cached Claude limits, marking passed reset times with `?`. | `jq`, GNU `date`, `~/.claude/rate_limits.json`. |
| `codex-usage` | Searches the 20 newest rollout files for the last matching primary-limit entry. | `jq`, GNU `find`/`date`, local Codex logs; supports the recorded payload shape, not every CLI version. |
| `cpu` | Shows CPU temperature, utilisation deltas and frequency. The temperature is yellow from 80 °C and red from 90 °C. The fan readings and the clicks that write a fan-control request are off for now (owner, 27.11.2026); one line in `cpu` and signal 17 in `blocks.h` bring them back. | Linux `/proc` and sysfs. |
| `gpu` | Prints GPU temperature and utilisation. Prints `eco` when the NVIDIA driver is not loaded and the kernel command line has `tryb=eco`. The script tests for the driver first, because `nvidia-smi` without a driver takes 0.7 s to 1.5 s to fail and stalls the whole bar. | NVIDIA driver and `nvidia-smi`. |
| `volume` | Reads volume; clicks change volume or mute through `BUTTON`. | `pactl`, a compatible audio server, GNU `grep -P`. |
| `brightness` | Reads sysfs; wheel events change brightness. | A single matching backlight device; `brightnessctl` and write permission for changes. |
| `brightness-up` / `brightness-down` | Changes brightness and signals `dwmblocks`. | `brightnessctl`, `pkill`. |
| `brightness-external` | Copies the laptop panel's brightness percentage to the external monitor over DDC/CI. The brightness keys and the wheel on the bar block start it in the background. Without a monitor only the laptop panel changes. | `ddcutil`, the `i2c-dev` module, `flock`; DDC/CI enabled in the monitor menu. |
| `pogoda` | Forwards arguments to `~/agrocamping-recepcja/scripts/pogoda.mjs`. | Node.js and the separate reception checkout; may fetch weather according to the arguments. |
| `energy` | Power for the house, the campsite and its tenant behind one Energa meter (G12w); the house is Energa "Mój Licznik" minus the SUPLA sub-meter. Its own bar block rotates kWh and zł per period, a 14-day sparkline, 7- and 30-day forecasts with an 80 % band and deviations from the previous day's forecast. `energy bar [N]` prints 1 fact every 30 s from a cache that `energy` recomputes after 300 s; N moves the rotation N facts, so the mouse wheel on the block steps the facts. `energy backtest` picks the forecast method per horizon walk-forward, and the meter's forecast is the house plus the campsite. `energy season start/end` marks guest periods; outside them the tenant is the whole campsite. `energy json` prints the model and the rates per kWh as JSON, and `energy fetch` writes the same JSON to `panel.json` in the state directory. Documentation (Polish): [docs/energy.pl.md](docs/energy.pl.md). | Python 3 stdlib; `~/.config/energa/credentials` and `~/.config/supla/token` (mode 600); optional `~/.config/dwm-bar/location` and `weather-model`; the `energy` runit service runs `energy fetch` hourly. |
| `energy-charts` | Writes a printable A4 power report (`report.html`, `report.pdf`) in grayscale for a mono laser: monthly and daily charts, forecast bands, deviations, the tenant section and an invoice check. `energy-charts --test` checks the report's numbers against `energy`. | Python 3 stdlib, `chromium` for the PDF, state from `energy fetch`. |
| `forecast3` | The next 3 days in English and compact: weekday, 3-letter sky word, daily minimum/maximum, rain in mm or snow in cm and the strongest gust in m/s, e.g. `Mon OVC -6/-1 2mm 11`; a value below its threshold is left out. Coloured by dwm schemes 6 snow, 7 rain, 8 sun; click signals in `blocks.h` start at 9. `forecast3 --test` runs its checks. | `jq`, `next3` from `energy fetch`. |

`weather` defaults to `~/.local/state/agrocamping-recepcja/pogoda.json` and the
adjacent `.jsonl` history. It does not call `pogoda` or fetch forecasts itself.
A separate service must maintain those files; this repository does not install
or prove that service's schedule. `WEATHER_CACHE`, `WEATHER_LOG` and
`WEATHER_FACTS` can point at other files.

## The Power list (`energy facts`)

The power block shows one line of `energy facts` and moves to the next line every 30 s. A right click on the power block shows every line in a "Power" notification. Every number in this section is an example. When a `stove` program is in `PATH`, the lines of `stove facts` follow the power lines.

### Sites

| Site | What it counts |
|---|---|
| `all` | The Energa meter: the house, the campsite and szkutnik together. |
| `house` | The meter minus SUPLA, separately in zone 1 and zone 2. |
| `camp` | The campsite as SUPLA measures it, szkutnik included. |
| `szkutnik` | The tenant. Outside the guest periods szkutnik is the whole `camp`; inside them `energy` counts him from readings of his analog meter. |

As long as SUPLA measured no more than the meter, `house` + `camp` = `all` in every period.

### Lines of each site

Each site has its lines in this order, here for the house:

| Line | Meaning |
|---|---|
| `house today 10.0kWh 8.00zł` | Use and cost since 00:00. The `all` line ends with `@HH:MM`, the hour Energa's data reach. |
| `house week 70.0kWh 70.0zł` | Since Monday, so on a Monday `week` equals `today`. |
| `house month 360kWh 350zł` | Since the 1st of the month. |
| `house year 3600kWh 3600zł` | Since 1 January. When szkutnik's data start later in the current year, the line reads `szkutnik since DD.MM`. |
| `house ▁▂▄▆█▆▄▂▁▂▄▆▅▃ 6-14kWh` | The last 14 complete days, oldest on the left. `▁` is the least use (6 kWh), `█` the most (14 kWh); a space is a day without complete data. |
| `house +7d 90.0kWh 90.0zł 80-105` | Forecast for the next 7 days: kWh, zł and the 80 % band of the cost (80 to 105 zł). |
| `house +30d 370kWh 360zł 330-400` | The same for the next 30 days. |
| `house dev1d -3.0kWh -2.0zł -30%` | Deviation: actual use minus the forecast made the day before, in kWh, zł and % of the forecast. The number before `d` counts the days that have a stored forecast. |

`energy` shows the deviation over 1, 7 and 30 days and skips a line whose day count equals the one before it. In the first 7 days of stored forecasts the bar shows `dev2d`, `dev3d` and so on instead of `dev7d`.

### Lines that look odd

- The zł figures include the fixed charges (subscription, fixed network fee and capacity fee). `energy` spreads each month's fixed charges evenly over its days, and each site pays the share of a day that its kWh have of the meter's. So zł do not grow in step with kWh.
- A space in the `house` or `camp` sparkline marks a day on which SUPLA missed more than 30 minutes. The `all` sparkline keeps its bar, because it uses only the Energa meter.
- After a change of the site definitions or the season marks, the `dev` lines compare reality with forecasts made under the old definition. They compare at most 30 days, so the old forecasts drop out after 30 days.
- `stale since DD.MM HH:MM` means the site's data are older than 6 h; check the log of the `energy` service.

## Offline check

`weather --test` uses synthetic forecast files and also runs `forecast3 --test`.
It puts a stub `pkill` first in `PATH`, so the click handlers it exercises do not
signal a running bar; a separate process namespace isolates it further.
On Linux with unprivileged user namespaces enabled:

```sh
unshare --user --map-root-user --pid --fork --mount-proc --net \
  env TZ=Europe/Warsaw ./weather --test
```

On 29 November 2026 this returned **78 checks passed** (10 of them from
`forecast3`), with no failures. It validates forecast formatting, sparklines,
section width, rotation, warnings and alerts, not hardware or live services.
The explicit timezone is required by the sunrise/sunset fixtures.

`cpu --test` redirects its state to a temporary home but still reads hardware;
it is not a synthetic hardware test. The audit ran its six assertions against
a temporary copy with all hardware paths redirected to fixtures: six passed.

## Installation and scope

Review paths and dependencies, then install only the scripts you need and adjust
`blocks.h` to their locations. Do not replace your entire `~/.local/bin` directory.
The companion CPU block uses signal `0`, so it receives no mouse actions.
If separately wired for clicks, `cpu` uses buttons 1/3 to write
`~/.local/state/wiatrak/manual`; the directory and its consumer must be configured.
The separate `wiatrak` service controls how that request affects cooling and is
not included here. This helper does not verify its thermal-safety policy.
Set `XDG_RUNTIME_DIR` to a writable per-user directory for measurement caches;
otherwise they use `/tmp`. Hardware and external services still require host setup.

The repository uses an allowlist in [.gitignore](.gitignore), originally to track
selected files inside `~/.local/bin`. Add a new script to that allowlist before
staging it, then check `git ls-files`. This prevents accidental additions, but
is not a secret scanner. Do not commit usage logs, cache files or credentials.

## License

MIT. See [LICENSE](LICENSE).
