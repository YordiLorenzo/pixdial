# Configuration

pixdial reads `~/.config/pixdial/config.toml`, or `$XDG_CONFIG_HOME/pixdial/config.toml` when set.
Use `pixdial --config PATH COMMAND` to choose another file. An explicit path must exist.

## Panels and layouts

This Linux example needs two supported panels. Replace the serial placeholders with the values from
`pixdial devices`:

```toml
theme = "warm"
layout = ["crown", "gpu:ice"]
rotate_every = 60
rotation = ["crown", "gpu", "clock"]

[[panels]]
name = "cpu"
serial = "FIRST_PANEL_SERIAL"
turn = 180
brightness = 75
max_fps = 15

[[panels]]
name = "gpu"
serial = "SECOND_PANEL_SERIAL"
```

| Key | Meaning and default |
| --- | --- |
| `theme` | `warm`, `ember` or `ice`; default `warm`. A `name:theme` layout entry overrides it. |
| `layout` | One design per panel, in panel order, or `"rotate"`. Defaults to the first designs in `pixdial list`. |
| `rotate_every` | Seconds before the next design in rotation; positive, default 60. |
| `rotation` | Design names to cycle through. Empty or omitted means every available design. |
| `panels` | One table per panel. `run` requires at least one. |

A panel's `name` identifies it in log messages and must be unique. It defaults to its position, starting at `1`.
`max_fps` caps the frames a second that panel gets: above 0 and at most 30, default 30. A design draws at its own
rate (10 to 30 frames a second), so a cap below that rate makes its motion less smooth and uses less CPU.
A still design draws at most 10 times a second, or at `max_fps` when that is lower.
`backdrop` puts a picture under its designs ([A picture under the design](#a-picture-under-the-design)).
`device` defaults to `slv3`; the remaining keys go to that device's constructor.
For `slv3`, `serial` is required, `turn` is 0, 90, 180 or 270 degrees clockwise (default 0), and `brightness`
is 0 to 100 (default 100). Rotation happens on the host before JPEG encoding.

For the two-panel config above:

```sh
pixdial show crown gpu:ice
pixdial show rotate
pixdial show
```

`show` writes a selection even if `run` is stopped. The selection survives a restart and takes precedence over
`layout` in the config. It lives at `$XDG_STATE_HOME/pixdial/layout`, defaulting to
`~/.local/state/pixdial/layout`. Different `--config` files share this state unless you also set a different
`XDG_STATE_HOME`. To select a new fixed layout, use `show` with one design per panel.
If a saved selection names a removed design or theme, or has the wrong number of panels, `show` names the state
file and prints a command to replace it with `show rotate`. A valid new selection replaces stale state directly.

## A picture under the design

A panel's `backdrop` puts your own picture under any design on that panel:

```toml
[[panels]]
serial = "FIRST_PANEL_SERIAL"
backdrop = "~/Pictures/panel.gif"
```

It takes a PNG, JPEG, GIF, APNG or WebP file. A relative path starts at the config file's folder. The picture fills
the round panel and is cut to fit, and it is dimmed, most at the edge, so the readings and gauges stay readable.
The design's glow lights the picture.

An animated GIF, APNG or WebP plays at its own speed, at most at the design's frame rate and the panel's `max_fps`.
pixdial decodes it once, when the panel first shows a design, and keeps at most 64 MB of its frames, about 133
frames at 400 × 400. A longer animation plays its first frames and loops, and the log says how many it kept.
A picture larger than 4096 × 4096 pixels is refused, and so is a file with over 100,000 frames.
Panels that name the same file share one copy.

`none` in a layout shows the picture alone, with no design over it: `pixdial show none crown`.

A backdrop needs Pillow 13.0.0 or newer; with an older Pillow, `run` and `doctor` stop with that error.
`doctor` also checks each backdrop file.

## USB permissions

Linux needs read and write access to the panel's node under `/dev/bus/usb/`. `pixdial setup` gives it: it
prints the commands, then runs them through sudo. With a local login at the machine it installs the bundled
`uaccess` rule. Where the service starts with nobody logged in at the machine (linger, or no session at its seat),
it installs the group rule below instead, and adds your user to the `pixdial` group. `pixdial setup --dry-run`
prints the commands without running them. `pixdial devices` lists the serial and access status; `pixdial doctor`
checks the configured panels without opening them.

By hand, on a server without an active local login, these Linux-only commands create `pixdial` if needed, add your
user and install the group rule:

```sh
getent group pixdial || sudo groupadd --system pixdial
sudo usermod -aG pixdial "$USER"
sudo tee /etc/udev/rules.d/60-pixdial.rules >/dev/null <<'RULE'
SUBSYSTEM=="usb", ATTRS{idVendor}=="1cbe", ATTRS{idProduct}=="0005", GROUP="pixdial", MODE="0660"
SUBSYSTEM=="usb", ATTRS{idVendor}=="1cbe", ATTRS{idProduct}=="0006", GROUP="pixdial", MODE="0660"
RULE
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=usb --action=add
```

Log out and back in before starting pixdial so your session picks up the new group. The rule gives group members
access to every panel with these USB IDs. It does not grant access to RAPL counters or other sensor files.
The second line is for the UNI FAN TL Wireless LCD (`1cbe:0006`), which pixdial supports as experimental: it uses
the SL V3 protocol, but no TL panel has been tested with pixdial yet.

## CPU power permissions

`cpu_w` in crown and flow comes from a RAPL energy counter. Linux restricts these counters because power readings
can reveal other programs' activity, including secrets (CVE-2020-8694). `pixdial setup --rapl` opts in to read access
for every member of the `pixdial` group; it is never enabled by plain `setup`. Only enable it if you trust the users
and programs in that group. See [Intel's advisory](https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00389.html).

Preview the exact commands, then apply them if you accept that trade-off:

```sh
pixdial setup --rapl --dry-run
pixdial setup --rapl
```

This installs `/etc/udev/rules.d/60-pixdial-rapl.rules`, adds your user to `pixdial`, and uses that group for the
panels too. The RAPL rule gives the group read access (mode `0440`) to `energy_uj` on `intel-rapl:*` powercap
devices, including AMD processors that use this driver. It applies now and when the devices appear after boot.
It does not change power limits or grant write access. Log out and back in for the new group; with linger, reboot.
Run `pixdial doctor` to check `source rapl`. A missing counter still needs kernel and hardware support.

## Sources

With no `sources` key, pixdial uses this list:

```toml
[[sources]]
type = "cpu"

[[sources]]
type = "rapl"

[[sources]]
type = "amdgpu"

[[sources]]
type = "nvml"

[[sources]]
type = "hwmon"
readings = { cpu_c = ["k10temp/Tctl", "coretemp/Package id 0"] }

[[sources]]
type = "corsairpsu"
```

Defining any `[[sources]]` **replaces the entire default list**. Include the defaults you want to keep.
A top-level `sources = []` disables sampling.

| Source | Reads | Options |
| --- | --- | --- |
| `cpu` | Overall and per-thread load from Linux `/proc/stat`, every 0.5 seconds | `stat`: alternate file |
| `rapl` | CPU package power from an energy counter, every second | `path`: default `/sys/class/powercap/intel-rapl:0/energy_uj`; your user must be able to read it |
| `amdgpu` | Experimental. AMD GPU power, temperature, utilisation and VRAM from the amdgpu driver's files, every second | `root`: default `/sys/class/drm` |
| `nvml` | NVIDIA GPU power, temperature and utilisation, every second | `index`: default 0; needs `libnvidia-ml.so.1` from the NVIDIA driver |
| `hwmon` | Linux hardware sensors, every second | `readings`: map of reading keys to `chip/sensor`; `root`: default `/sys/class/hwmon` |
| `corsairpsu` | Corsair HXi/RMi PSU DC output, temperature and fan speed, every second | `root`: default `/sys/class/hwmon` |
| `command` | Numbers or JSON printed by a program | `run`: argument list; `key`: optional scalar reading name; `period`: seconds, default 5 |

hwmon accepts a sensor label or file stem, such as `k10temp/Tctl` or `corsairpsu/power1`.
Run `pixdial sensors` to list every hwmon chip and sensor, including voltages, with its current value and limit.
It only reads sysfs and does not load your config or open panels. An unreadable sensor says `unavailable`;
a missing limit says `not reported`. With no hwmon chips it exits with status 1.

Each sensor includes a ready-to-copy `[[sources]]` table:

```toml
# corsairpsu/power1: 312 W; limit not reported
[[sources]]
type = "hwmon"
readings = {"corsairpsu_power1" = "corsairpsu/power1"}
```

Rename the reading key on the left to one your design uses, such as `psu_w`. Keep the default sources you need,
since any `[[sources]]` replaces the default list. The command uses file stems so duplicate labels stay distinct;
average readings use their full file name, such as `amdgpu/power1_average`.
If several chips share a name, a source reads the highest value from their matching sensors.

A list of sensors reports the highest available value and the lowest reported critical limit (or maximum when
there is no critical limit).

The default `corsairpsu` source maps `psu_w` to `power1`, `psu_c` to the higher of `temp1` and `temp2`, and
`psu_fan` to `fan1`. Temperature uses the lower critical limit the sensors report. These are the sensors exposed
by the Linux [Corsair PSU driver](https://docs.kernel.org/hwmon/corsair-psu.html) for HXi and RMi power supplies.
Without a `corsairpsu` chip it gives no readings and logs nothing, so PSU designs stay out of the default layout
and rotation. The source finds chips that appear after startup; designs are selected when `run` starts.
Other PSUs need an explicit `hwmon` mapping. Defining `[[sources]]` still replaces all defaults.

The `amdgpu` source is experimental: it is tested on copies of the driver's files, not yet on a Radeon card.
It gives `gpu_c` (the edge temperature, limit: the card's critical temperature), `gpu_w` (`power1_average`, or
`power1_input` on kernels that give only that, limit: the power cap), `gpu_use` and `gpu_vram` (VRAM in use in
GiB, limit: the total). With several AMD GPUs it reads the one with the most VRAM. On a processor's built-in GPU
(an APU) it leaves out `gpu_w`, because that power is the whole chip's, CPU included. Without an AMD GPU it gives nothing and logs nothing. It looks for the
GPU on every read, so a card whose driver loads after pixdial starts is found. It comes before `nvml` in the
default list, so on a PC with an NVIDIA card and a processor's built-in AMD GPU, the NVIDIA readings win.

CPU load and RAPL need two samples. `doctor` takes those samples one second apart. An unavailable source reports
an error and is tried again; it does not stop the other sources.

### A command source

This complete config writes a live `preview.png` using fixed example readings. Save it as `preview.toml`:

```toml
layout = ["minimal"]

[[panels]]
name = "preview"
device = "png"
path = "preview.png"

[[sources]]
type = "command"
run = ["printf", "%s", '{"cpu_c":{"value":55,"unit":"°C","max":95}}']
period = 5
```

The program runs directly, without a shell, with a timeout equal to `period`. It can print a JSON object of
numbers, non-empty arrays of numbers, or objects with `value` and optional `unit`, `max`, `warn` and `label`.
With `key` set, it must print one number instead. Commands inherit your user's permissions and can use the network.

### Try a live layout without hardware

Using `preview.toml` above:

```sh
XDG_STATE_HOME="$PWD/.preview-state" pixdial --config preview.toml doctor
XDG_STATE_HOME="$PWD/.preview-state" pixdial --config preview.toml run
```

The PNG device replaces `preview.png` on each new frame. Open it while `run` is active; Ctrl-C writes a black image
and stops. The separate state directory keeps another layout selection from overriding this preview.
This works on Linux and macOS.

## Logs

`run` logs to the standard output, which the journal keeps when `run` is a service. It logs the panels and sources
as it starts, then a line when something breaks and one when it works again.

```sh
pixdial run --debug --log-file pixdial.log
```

`--debug` also logs each USB command with its length and the time it took, when each acknowledgement came, the wait
before each new try to open a panel, and a traceback for each error. That is about 60 lines a second for each SL V3
panel at 30 frames a second. `--log-file PATH` writes the log to PATH, with the time on each line, instead of the
standard output. A log holds file paths: read it before you share it.

## Readings and ranges

Sources return `Reading` objects keyed by name. Config metadata overrides source metadata; a design uses its
fallback only when neither provides a limit. A reading becomes stale after 5 seconds or three source periods,
whichever is longer. Stale numeric measurements show a dash. Missing counts and flags use zero and false.

These are the keys the built-in designs use. Rows marked as configured data need a source you supply or map:

| Keys | Meaning | Range when no source or config limit is present |
| --- | --- | --- |
| `cpu_load`, `threads` | CPU busy percentage, overall and per thread | 0 to 100% |
| `cpu_c`, `cpu_w` | CPU temperature and package power | Temperature: 100 °C limit |
| `gpu_w`, `gpu_c`, `gpu_use` | GPU board power, temperature, utilisation | 450 W; 90 °C; 0 to 100% |
| `psu_w`, `psu_c`, `psu_fan` | PSU DC output, temperature and fan speed; automatic for `corsairpsu`, configured for other PSUs | 1,000 W; 70 °C |
| `pins`, `pin_total`, `pin_balance` | Per-pin current, total current, minimum/maximum balance ratio; configured data | 9.5 A per pin, warning at 95% of that |
| `quota`, `working`, `waiting` | Agent quota left (%), working sessions, waiting flag; configured data | Quota: 0 to 100% |

Example overrides, using the PSU rating and connector limits appropriate to your hardware:

```toml
[readings.psu_w]
max = 1000

[readings.pins]
max = 9.5
warn = 9.0
label = "12V-2x6"
```

Power and load scales change level at 15%, 50% and 85% of their maximum. Temperature levels start at 40% and 75%
of the distance from 20 °C to the limit, then at the limit itself; the ring extends 10 °C beyond it.
Per-pin current has its own warning threshold. These are display scales, not hardware protection controls.

## Run at login

```sh
pixdial service install
```

This installs the systemd user unit that the package ships, at `~/.config/systemd/user/pixdial.service`, with
`ExecStart` pointed at the pixdial you ran it with (and at the `--config` file, if you gave one). It enables the
unit and starts it, or restarts it if it was running. Run it again after you move or reinstall pixdial.

A config error (exit status 2) stops the service once, with the error in the journal. Any other exit restarts it
after 10 seconds. To inspect it, or to stop it and take the unit out again:

```sh
pixdial service status
journalctl --user -u pixdial
pixdial service remove
```

For operation after logout, enable user lingering (`loginctl enable-linger`), then run `pixdial setup` again:
the `uaccess` rule gives no access with nobody logged in, so setup replaces it with the group rule.
`pixdial service install` says so when it is needed. See [Security](../SECURITY.md) before sharing logs.
