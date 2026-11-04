# Operating the Daemon

> Install, run, configure, and troubleshoot the AprilCam daemon — the single process that owns every camera and does all vision.

<!-- meta: {"order":5,"tags":["daemon","cli","config","mdns","systemd","hotplug","ops"],"updated":"2026-11-04"} -->

# Operating the AprilCam Daemon

The daemon is the single long-running process that **owns every camera**, runs
AprilTag/ArUco detection, calibration, deskew, and frame capture, and
answers all clients over gRPC — the [MCP server](https://github.com/League-Robotics/aprilcam/wiki/mcp-server), the
[robot direct API](https://github.com/League-Robotics/aprilcam/wiki/robot-direct-api), the CLI, and the viewer windows.
Clients never touch hardware or do pixel work themselves.

This page is about *running* the daemon. For the gRPC/stream contract see
[Daemon Wire Protocol](https://github.com/League-Robotics/aprilcam/wiki/daemon-interface); for a Linux host with USB
webcams see [Linux Camera Host](https://github.com/League-Robotics/aprilcam/wiki/linux-camera-host); for detection tuning
see [Tag Detection Under Variable Lighting](https://github.com/League-Robotics/aprilcam/wiki/lighting-and-detection).

## Install

Install with the `daemon` extra on the host the cameras are plugged into —
it carries OpenCV and the capture/enumeration stack
(`opencv-contrib-python`, `cv2-enumerate-cameras`, `mss`, …):

```bash
pipx install 'aprilcam[daemon]'
```

Thin clients elsewhere use the base install (see
[install tiers](https://github.com/League-Robotics/aprilcam/wiki/overview#install-tiers)).

> **A daemon without the extra starts but sees no cameras.** The failure is
> silent: `daemon status` says "running", `camera list` shows every camera
> `absent`/`unusable`. This bites especially when a pipx install *and* a repo
> checkout coexist — `aprilcam daemon start` spawns the daemon with **the same
> interpreter the CLI itself runs under** (`sys.executable -m aprilcam.daemon`),
> so whichever `aprilcam` is on `PATH` decides which venv the daemon gets. From
> a checkout, `uv run aprilcam daemon start` guarantees the repo venv. See
> [this knowledge entry](https://github.com/League-Robotics/aprilcam/blob/master/docs/knowledge/daemon-restart-launches-pipx-build-no-cameras.md).

## Run

```bash
aprilcam daemon start          # spawn the daemon in the background
aprilcam daemon status         # running/stopped, cameras, resolved dirs
aprilcam daemon stop           # SIGTERM; quiet no-op if not running
aprilcam daemon restart        # stop (if running), then start
aprilcam daemon list           # every discovered daemon, local and remote
python -m aprilcam.daemon      # run in the foreground (logs on stderr)
```

You start the daemon **explicitly**. Clients never auto-spawn one: a client
that can't find a daemon fails fast (`no local daemon answered`) instead of
launching one. Key behaviors, from
[`cli/daemon.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/cli/daemon.py),
[`client/lifecycle.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/client/lifecycle.py), and
[`daemon/lifecycle.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/daemon/lifecycle.py):

- **Singleton.** The daemon holds an exclusive `flock` on
  `<socket_dir>/daemon.lock`. A second `start` is refused with
  `a daemon is already running: pid <N>` — checked *before* spawning, without
  disturbing the running daemon.
- **Ready means ready.** The control socket is not created until the initial
  camera enumeration has finished, so the moment `daemon start` returns
  (it waits up to 90 s — a camera probe alone can take over 10 s),
  `camera list` answers correctly. A start that fails reports the daemon's
  stderr tail: `daemon process exited before becoming ready: …`.
- **`start`/`stop`/`restart` are local-only by design.**
  `aprilcam -d HOST daemon start` is refused with a message pointing at SSH —
  process lifecycle never crosses the network. `aprilcam -d HOST daemon
  status` *is* allowed: it returns the remote daemon's RPC-answered view.
- **Bare `status` also scans for orphans.** If daemon-shaped processes exist
  on this machine besides the lock holder, `status` prints an
  `orphan processes (local scan, …)` line — report only, never auto-killed.
- **What survives a restart.** Everything on disk comes back: playfield
  definitions and camera configs installed in `config_dir`, and the
  daemon-written state in `state_dir` — the camera registry, calibrations,
  lens models, flat-field maps, and **tag mount registrations**. What is
  lost: camera config pushed over RPC (`camera config <file>`,
  `set_camera_config`) and **annotations**, which live only in memory. Open
  views and streams die and must be reopened.
- **Empty is success.** Starting with zero cameras and zero configuration is
  normal, not an error.

## Connecting (local and remote)

The daemon listens on three things at once
([`daemon/__main__.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/daemon/__main__.py)):

- a **Unix socket** at `<socket_dir>/control.sock` (local clients),
- **TCP `0.0.0.0:5280`** (remote clients; unauthenticated, LAN-scoped), and
- an **mDNS advertisement** of that TCP port (below).

If port 5280 is already taken, the TCP bind failure is logged at WARNING and
the daemon continues unix-socket-only — it never fails to start over the
network, it just isn't advertised.

`-d`/`--daemon HOST` (or `HOST:PORT`; a bare host implies 5280) is a **root
option**: it goes **before** the command, and every command accepts it.
Putting it after the command is an argparse error. Target resolution,
highest wins:

1. an explicit `-d HOST`;
2. `APRILCAM_DAEMON_HOST` in the environment;
3. the local daemon on the default Unix socket.

```bash
aprilcam camera list                     # the local daemon
aprilcam -d vidar.local camera list      # a specific remote daemon
aprilcam -d vidar.local camera image 3 -o frame.jpg
aprilcam daemon list                     # every daemon on the LAN
aprilcam camera list --all               # fan a read-only command out to all of them
aprilcam camera image donald-4 -o f.jpg  # camera 4 on the daemon named donald, no -d
```

Each `--all` block is labelled with the daemon's short host name
(`gala (local):`, `buzzkill:`, `donald:`), and each row ends with the
camera's copyable address, `address=donald-4`. The root `-v` adds the
daemon's address to the label (`donald (192.168.4.60:5280):`); `-vv` and
`-vvv` set logging to INFO and DEBUG. `-v` is also accepted after the
subcommand.

### Camera addressing

Anywhere a command or MCP tool takes a camera, it can be named three ways:

- **slug**: `brio-501`;
- **persistent number**: `4` (the `[N]` column of `camera list`);
- **`HOST-N`**: `donald-4`, camera 4 on the daemon named `donald`. `N` is
  the persistent number, not the row position; the host name is matched
  case-insensitively, with `.local` and any domain suffix ignored.

For an argument shaped like `X-123`, the target daemon (`-d`, else
`APRILCAM_DAEMON_HOST`, else local) is asked first whether it has a camera
with exactly that slug or number, so a daemon named `brio` never shadows the
camera `brio-501`. Otherwise `X` is matched against the names of discovered
daemons, then tried as a host to connect to directly. An unknown host is an
error that lists the daemons found.

`HOST-N` overrides `APRILCAM_DAEMON_HOST`, but an explicit `-d` naming a
different daemon is an error (`aprilcam -d buzzkill camera image donald-4`
fails; drop one of them). `camera intrinsics` with several cameras requires
them all on one daemon, and `--all` does not resolve `HOST-N`.

`daemon list` and `--all` merge a local lock-probe (instant, no network) with
a bounded ~2 s mDNS browse; an unreachable daemon is listed and flagged, never
silently dropped, and "found nothing" is an empty result, not an error.
`--all` is accepted only on read-only commands; write commands, viewers, and
`camera tags --follow` refuse it before connecting. A hostname given to `-d`
is resolved IPv4-first, so a host with IPv6 link-local addresses does not
stall the connect.

**When UDP 5353 is taken.** The default browse binds mDNS port 5353 on every
interface. If some other process holds 5353 on any interface without
`SO_REUSEPORT` (seen on macOS: Chrome's Cast discovery, the DYMO label-printer
web service, Tailscale and VM-bridge interfaces), the browse falls back to
two instances and merges their results: a **unicast** browse (finds daemons
on the same subnet) and a **default-interface** browse (finds daemons relayed
from another subnet by an mDNS reflector). If 5353 is taken on the default
interface too, only the unicast browse runs. `-d HOST` never uses mDNS and
is unaffected.

## Configuration

Resolution lives in
[`config/directories.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/config/directories.py):
a **two-directory model** plus a runtime socket dir, each resolved once at
startup with cascade *flag > env > system default > per-user fallback*.

| Root | System default | Fallback | Env override | Owner |
|------|----------------|----------|--------------|-------|
| `config_dir` | `/etc/aprilcam` (if it exists and is readable) | `~/.config/aprilcam` | `APRILCAM_CONFIG_DIR` | **You.** Hand-authored; the daemon only reads it. |
| `state_dir` | `/var/lib/aprilcam` (if writable/creatable) | `~/.local/share/aprilcam` | `APRILCAM_STATE_DIR` | **The daemon.** Measured and regenerable state. |
| `socket_dir` | `/run/aprilcam` | `$XDG_RUNTIME_DIR/aprilcam`, else `$TMPDIR/aprilcam-<uid>` | *(none — deliberately not configurable)* | Runtime plumbing: `control.sock`, `daemon.lock`, stream sockets. |

What lives where:

```
config_dir/
  playfields/<name>.json            # playfield definitions (surveyed features, marker sizes)
  cameras/<slug>/config.json        # per-camera settings, playfield link, position
state_dir/
  aprilcamd.log                     # daemon log (rotating)
  cameras/registry.json             # persistent camera identity -> number map
  cameras/<slug>/calibration.json   # field calibration (pose or centre-point)
  cameras/<slug>/intrinsics.json    # measured lens model (camera intrinsics)
  cameras/<slug>/flatfield.npy      # flat-field gain map (+ flatfield.json metadata)
  mounts/registry.json              # tag mount registrations
```

**Config pushed over RPC is never written to disk.** The daemon cannot write
`config_dir`. To make a pushed camera config permanent, dump it
(`aprilcam camera config --dump <n> > config.json`), copy it into
`config_dir/cameras/<slug>/config.json`, and `aprilcam camera config --reset
<n>` to re-apply it live.

Which roots were chosen is never a mystery: every resolved root and its
cascade tier is logged at INFO on startup, and

```bash
aprilcam config
```

prints the resolved roots, every environment variable the cascade consults
(set/unset), every config/calibration file location (exists/missing), and —
most valuable — every **config-file load error**. At boot the daemon loads
everything under `config_dir` skip-and-warn: one malformed file is logged and
skipped, never refuses startup. The flip side is that a bad file (classic
case: a v1-shaped `config.json` with no `"name"` field) makes its camera
silently never appear; `aprilcam config` turns that into a five-second
diagnosis.

Environment variables actually read by v2 code:

| Variable | Read by | Effect |
|----------|---------|--------|
| `APRILCAM_CONFIG_DIR` | daemon + clients | Overrides `config_dir`. |
| `APRILCAM_STATE_DIR` | daemon + clients | Overrides `state_dir`. |
| `APRILCAM_DAEMON_HOST` | clients | Default `-d` target for every command. |
| `APRILCAM_LOG_LEVEL` | daemon | `DEBUG`/`INFO`/`WARNING`/`ERROR`, default `INFO`. |
| `APRILCAM_IDLE_CLOSE_S` | daemon | Seconds an unused camera stays open before its device is released; default `60`, `0` disables. See [Closing cameras](#closing-cameras). |
| `APRILCAM_CHARUCO_BOARD` | CLI, MCP | Default ChArUco board spec for lens calibration (`COLSxROWS:SQUARE_MM:MARKER_MM:DICT`). |
| `APRILCAM_CAPTURE_BACKEND` | daemon | `worker` or `opencv` forces the capture backend; default is `worker` on macOS, `opencv` elsewhere. |
| `XDG_RUNTIME_DIR` | both | Socket-dir fallback when `/run/aprilcam` is unavailable. |

(`APRILCAM_DAEMON_PORT` appears in the design docs and in `aprilcam config`'s
report, but no v2 code path reads it — the port is the fixed constant 5280.)

The daemon and its clients must resolve the **same** `socket_dir` to find each
other; since it is derived, not configured, that just means launching both
from environments with the same uid and `XDG_RUNTIME_DIR`. The spawned daemon
inherits the CLI's environment, so the `APRILCAM_*` variables always agree
across a `daemon start`.

## Cameras: identity and discovery

On first sight of a camera the daemon assigns it a **persistent number** and a
readable **slug** (the slugified device name, e.g.
`arducam-ov9782-usb-camera`), stored in `state_dir/cameras/registry.json`.
The number — not the volatile OS device index — is the stable handle
`aprilcam camera list` shows and every command accepts. A slug never changes
once assigned. Identity across re-plugs is resolved by a fallback chain
(libcamera id, hardware unique ID / USB serial, then VID:PID + USB port path,
then name + resolution) in
[`camera/identity.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/camera/identity.py);
cameras with a real serial survive port moves, identical serial-less models
are told apart by port. On Linux the name and serial come from the USB device
in sysfs, never from the V4L2 card name or the `/dev/videoN` number (see
[Linux Camera Host](https://github.com/League-Robotics/aprilcam/wiki/linux-camera-host#camera-names-and-identity-on-linux)).

`aprilcam camera list` shows one row per camera:

```
[2]  arducam-ov9281-usb-camera  present  usable    playfield=main-playfield  calibrated (pose, full)  flatfield=present  lens=measured
[4]  arducam-ov9782-usb-camera  absent   unusable  playfield=main-playfield  calibrated (pose, full)  flatfield=present  lens=measured
```

Rows for unusable cameras are hidden unless you pass `-v`; a trailing
`(N unusable cameras hidden; -v to show)` says how many.

The presence word is `present`, `absent` (unplugged), or `closed` (plugged in
but released by the daemon, see below). Other flags include `stale` (the
calibration may be out of date), `dark`, `flatfield-stale`, and
`lens-pending` (a new lens model is installed; run `playfield calibrate` to
apply it).

The daemon enumerates actively once at startup and then **watches for
hotplug** (next section). `aprilcam camera probe` forces a deep re-probe on
demand — needed only for cameras that do not announce themselves, such as
libcamera/CSI cameras on a Raspberry Pi. A probe never disturbs a camera that
is in use (see the next section for what "in use" means); anything it could
not interrogate is listed under `skipped:` with a reason.

## Hotplug and the camera lifecycle

Unplugging or re-plugging a USB camera needs **no daemon restart and no
probe**.

- **Detection in about half a second.** The daemon polls a cheap, never-opening
  presence source every 0.5 s: `/sys/class/video4linux` on Linux, AVFoundation
  on macOS. (AVFoundation only applies device events on the main thread's run
  loop, so the daemon's idle main thread pumps it; before this, cameras
  plugged in after `daemon start` were invisible on macOS.) Measured on Linux:
  absent 0.4 s after unplug, real frames 0.9 s after replug. The macOS path has
  not had a hardware acceptance run yet.
- **Three states.** A camera is `present` (device open or about to be),
  `absent` (hardware gone: device closed, config and subscribers kept), or
  `closed` (deliberately released while still plugged in).
- **Reopen restores the full stored config, frame size first.** A V4L2 camera
  reopened without it comes back at 640x480 with driver-default controls. If a
  replugged camera is suddenly low-resolution, check its config's
  `frame_width`/`frame_height`.
- **NO SIGNAL card instead of errors.** While a camera is absent (or reopening,
  or not delivering frames), `get_frame`, `aprilcam camera image`,
  `aprilcam playfield image`, and image streams return an RCA-style **NO
  SIGNAL test card** with the `placeholder` flag set, instead of an error or
  silence. The card is sized like the real frame (the deskewed output size,
  else the configured frame size, else the last real frame, else 1280x720) and
  carries no tags. A camera that is registered but unplugged when a stream is
  requested gets the card too.
- **Tag streams keep beating.** A tag stream on an absent camera sends empty
  frames with `camera_absent` set — "no signal", not "no tags". A one-shot
  `get_tags`/`camera tags` on an absent camera fails with `CameraNotPresent`.
- **Streams resume by themselves.** On replug the **same** image and tag
  streams switch back to real frames with no client action.
- **Exit code 3.** `aprilcam camera image` and `aprilcam playfield image`
  still write the card but print a warning to stderr and exit **3**
  (0 = real frame, 1 = error):

  ```bash
  aprilcam camera image 4 -o frame.jpg
  # warning: camera 4: NO SIGNAL -- wrote test card, not a camera frame
  echo $?    # 3
  ```

  The viewers (`camera view`, `playfield view`) show "NO SIGNAL" in their
  status line and keep running; `camera tags --follow` prints `camera absent`
  (and `--json` carries `"camera_absent": true`).
- **"In use" means a live stream subscriber or a read in flight** — not merely
  that the daemon holds the device open. `camera probe` tests an idle held
  camera through the daemon's own handle (a second V4L2 open would fail
  `EBUSY`), so probe and `camera list` report presence and usability honestly;
  a camera that is plugged in but stalled reports `unusable`.
- Raspberry Pi libcamera cameras have no presence source and still need
  `camera probe` to be noticed.

### Closing cameras

The daemon releases a camera's device in two ways, keeping its config and its
place in `camera list` (shown as `closed`). The next request — a frame, a new
stream, a tag query, an intrinsics session — reopens it transparently with
its full stored config.

- **Idle close.** A camera with no stream subscriber, no read in flight, and no
  intrinsics session for `APRILCAM_IDLE_CLOSE_S` seconds (default `60`; `0`
  disables) is closed. The check runs on the daemon's 15 s watchdog tick, so
  closing can lag the timeout by up to 15 s.
- **Explicit close**, to free the device for another program without
  restarting the daemon:

  ```bash
  aprilcam camera close 3            # refused while a stream or read is active
  aprilcam camera close 3 --force    # close anyway
  ```

  Without `--force` a busy camera is refused with a `CameraInUse` message
  (exit 1). A **forced close sticks**: existing subscribers keep their
  subscription but get the NO SIGNAL card, and their own demand does not
  reopen the camera — only a new request does. MCP: `close_camera`; RPC:
  `CloseCamera`.

A closed camera is not reopened by the hotplug watch, and unplugging a closed
camera just marks it `absent`.

### Testing hotplug on hardware

[`scripts/hotplug_acceptance.py`](https://github.com/League-Robotics/aprilcam/blob/master/scripts/hotplug_acceptance.py)
checks the whole behavior against one real USB camera on a **Linux** daemon
host, with no human action. It simulates unplug/replug by writing the
camera's USB id to `/sys/bus/usb/drivers/usb/unbind` and `.../bind` (so it
needs root on the host), and checks that, with an image stream and a tag
stream open: the camera is listed absent within ~2 s and the streams carry the
card / `camera_absent` heartbeats; `camera image` exits 3; after bind, real
frames resume in the same streams within ~5 s at the configured size with the
stored controls re-applied (checked with `v4l2-ctl -C`); `camera probe`
reports the held camera present and usable (no `EBUSY`); and `camera close`
shows `closed` and reopens on the next request.

```bash
# From a checkout, driving a remote daemon host over SSH:
uv run scripts/hotplug_acceptance.py --camera 2 --daemon <host> --ssh <host>

# On the daemon host itself:
sudo python3 scripts/hotplug_acceptance.py --camera 2
```

- `--camera` (number or slug) is the **only** camera touched; do not run it
  against a camera someone is using.
- `--usb-id` (e.g. `3-2.1.4`) is auto-detected from `/sys/class/video4linux`
  when omitted; `--product` helps the match.
- `--idle-close` also tests the idle reaper, by temporarily setting
  `APRILCAM_IDLE_CLOSE_S` through a systemd drop-in (removed afterwards).
- `--unplug-s` / `--replug-s` change the time limits (defaults 2 and 5 s).
- The camera is always re-bound in a `finally`. Exit 0 = pass, 1 = failure,
  0 with a `SKIP` line when not Linux, not root, or no SSH target.

It is never run by the default test suite. Findings behind the design are in
[`docs/knowledge/2026-11-01-camera-hotplug-v4l2-findings.md`](https://github.com/League-Robotics/aprilcam/blob/master/docs/knowledge/2026-11-01-camera-hotplug-v4l2-findings.md).

## Watchdogs

Two background passes run every 15 s over every open camera:

- **Control watchdog** — reads UVC controls back and re-asserts any that
  drifted from the camera's config (another process, or the camera's own
  power-on defaults, can change them under the daemon). It also reopens
  absent cameras as a backstop for platforms without a presence source.
- **Stall watchdog** — on macOS each camera's capture runs in its own worker
  process, because AVFoundation's capture state can wedge a whole process.
  The watchdog notices a worker that has produced no frame for 10 s, even with
  nothing reading the camera, and closes and reopens it, which starts a fresh
  process. With the in-process OpenCV backend (the default on Linux) this pass
  does nothing; there, a camera whose reads fail is reopened on demand by the
  next read (up to 10 attempts). `APRILCAM_CAPTURE_BACKEND` overrides the
  backend choice.

## mDNS advertisement

Once the TCP port is bound, the daemon registers `aprilcam-<hostname>` under
`_aprilcam._tcp.local.` with TXT properties `version` and `host`
([`daemon/mdns.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/daemon/mdns.py)).
The advertised address is the host's primary *routable* IPv4 (found via a UDP
route probe — deliberately not `gethostname()` resolution, which on Ubuntu
often maps to the useless loopback alias `127.0.1.1`); a dual-homed host
advertises only its default-route address. It never advertises a loopback
address: if the daemon starts before the network is up (a Wi-Fi-only host at
boot), it defers the advertisement and retries every 5 s, registers once a
routable address appears, and re-registers if the address changes. Each
registration is logged as `mdns: advertising aprilcam-<host>… at <ip>:<port>`.
Clients, for their part, skip any discovered record that carries only a
loopback address, since dialing it would reach their own local daemon.
Advertising is never
load-bearing: any mDNS failure (including UDP 5353 being held by another
process) is logged at WARNING and the daemon runs on; clients can always reach
it explicitly with `-d HOST`. The advertisement is withdrawn during shutdown,
before the listener stops accepting RPCs.

## Logs

The daemon logs to **stderr and to `state_dir/aprilcamd.log`** (rotating,
5 MB x 3 backups; if the state dir is not writable it logs to stderr only).
Under systemd stderr goes to journald. The log file exists because
`aprilcam daemon start` backgrounds the daemon and its stderr is not captured
once startup succeeds — read the file for anything after startup:

```bash
tail -f ~/.local/share/aprilcam/aprilcamd.log    # per-user state_dir
journalctl -u aprilcamd -f                        # under systemd
```

For interactive debugging run it in the foreground:

```bash
aprilcam daemon stop
APRILCAM_LOG_LEVEL=DEBUG python -m aprilcam.daemon
```

## Running as a systemd service

The repo ships a unit,
[`deploy/aprilcamd.service`](https://github.com/League-Robotics/aprilcam/blob/master/deploy/aprilcamd.service):
it runs `python -m aprilcam.daemon` (no flags) as a dedicated `aprilcam`
system user in the `video` group, from a pipx venv under
`/var/lib/aprilcam`, with `ConfigurationDirectory`/`StateDirectory`/
`RuntimeDirectory` creating `/etc/aprilcam`, `/var/lib/aprilcam`, and
`/run/aprilcam`. The cascade resolves those FHS roots automatically (it checks
access, not root), and logs land in journald.

```bash
sudo install -m 0644 deploy/aprilcamd.service /etc/systemd/system/aprilcamd.service
sudo systemctl daemon-reload
sudo systemctl enable --now aprilcamd
```

Do not wrap `aprilcam daemon start` in a unit — that command backgrounds a
child and returns, which is the opposite of what systemd wants. Host runbooks:

- **Raspberry Pi with CSI cameras** —
  [`deploy/README.md`](https://github.com/League-Robotics/aprilcam/blob/master/deploy/README.md)
  (`deploy/provision-pi.sh`, the libcamera-to-v4l2loopback bridge units).
- **Linux with USB webcams** — [Linux Camera Host](https://github.com/League-Robotics/aprilcam/wiki/linux-camera-host)
  (`deploy/provision-uvc-host.sh`, the uvcvideo bandwidth cap, pinned frame
  sizes).

Firewall: allow TCP 5280 (gRPC) and UDP 5353 (mDNS) on the LAN only — the
control plane is unauthenticated plaintext.

## Troubleshooting

- **Every camera `absent`/`unusable` after a start/restart** — the daemon is
  running from a venv without the `daemon` extra (see [Install](#install)).
  Check `pgrep -fl "python.*-m aprilcam.daemon"` to see which interpreter it
  got; stop and restart from the right environment.
- **A camera you configured never appears** — its `config.json` was rejected
  at boot (skip-and-warn). Run `aprilcam config` and read the `load errors`
  section; the classic cause is a v1-shaped document with no `"name"` field.
- **`camera image` exits 3 / the view says NO SIGNAL** — the daemon thinks the
  camera is absent. Check the cable and `camera list`; the stream recovers by
  itself when the camera returns.
- **`no frame available` from a present camera** — on Linux, check `dmesg` for
  `Not enough bandwidth` (several UVC cameras on one USB 2.0 hub; see [Linux
  Camera Host](https://github.com/League-Robotics/aprilcam/wiki/linux-camera-host#usb-20-bandwidth-the-uvcvideo-bwcap-driver)).
  On macOS the stall watchdog should restart the camera's capture worker
  within about 25 s. If reads still fail, restart the daemon and reopen any
  views.
- **Playfield view shows only the top-left quarter of the field, or a
  replugged camera is low-resolution** — the camera opened at 640x480. Pin
  `frame_width`/`frame_height` in the camera's on-disk config.
- **A config push worked, then reverted** — pushes are memory-only; a restart
  reloads `config_dir`. Copy the document into `config_dir` (see
  [Configuration](#configuration)).
- **Image nearly black but tags still detect** (`dark` flag in
  `camera list`) — exposure is wrong for the current light, or controls
  drifted. The control watchdog re-asserts the config every 15 s; if the
  config itself is wrong, re-tune it. `aprilcam camera config --dump <n>`
  shows what the daemon believes is applied, and `aprilcam camera config
  --reset <n>` re-applies the on-disk config live, no restart. Exposure is
  ambient-dependent — see [lighting and detection](https://github.com/League-Robotics/aprilcam/wiki/lighting-and-detection)
  and [the UVC-drift entry](https://github.com/League-Robotics/aprilcam/blob/master/docs/knowledge/dark-camera-image-uvc-drift-reset.md).
- **Another program can't open a camera (`EBUSY`, "device in use")** — the
  daemon holds it. `aprilcam camera close <n>` (add `--force` if a stream is
  open), or wait for the idle close.
- **A client errors `Method not found!` after upgrading** — the running
  daemon predates the code answering it. `aprilcam daemon restart` (any
  long-lived process holds imported code in memory; restart to pick up
  changes).
- **`daemon start` fails with `a daemon is already running: pid N`** — one is
  already up (use `restart`), or an orphan holds the lock: check
  `aprilcam daemon status`'s orphan-process line and kill the stray pid
  yourself — the CLI reports, never kills.
- **`daemon list` finds nothing, or misses a daemon you know is up** — the
  remote daemon may have lost the 5280 bind (port taken → no advertisement;
  check its log for `mdns:`/`TCP` warnings), multicast may be blocked, or UDP
  5353 is held by another process on the remote host (it cannot advertise) or
  on yours (the fallback browse runs; a daemon on another subnet without a
  reflector will not be found). `-d HOST` works regardless of mDNS.
