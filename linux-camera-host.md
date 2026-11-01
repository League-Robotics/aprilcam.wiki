# Linux Camera Host (USB/UVC Cameras)

> Running the daemon on a Linux machine with several USB webcams — MJPG and pinned frame sizes, USB 2.0 bandwidth and the patched uvcvideo driver, persistent config, and camera identity.

<!-- meta: {"order":8,"tags":["daemon","linux","uvc","v4l2","usb","deploy","ops"],"updated":"2026-11-01"} -->

# Running the Daemon on a Linux Host with USB (UVC) Cameras

A Linux x86 host with several USB webcams on one hub behaves differently
from the same cameras on a Mac, and differently from a Raspberry Pi with
CSI cameras. The cameras that worked on macOS came up on Linux with the
wrong names, at the wrong resolution, and with only one of three
delivering frames. This page lists what you have to set up and what to
check. General daemon operation is in [Operating the Daemon](https://github.com/League-Robotics/aprilcam/wiki/daemon);
the Raspberry Pi (CSI camera) runbook is
[`deploy/README.md`](https://github.com/League-Robotics/aprilcam/blob/master/deploy/README.md).

The evidence behind each item is in
[`docs/knowledge/2026-10-31-linux-uvc-daemon-host-buzzkill.md`](https://github.com/League-Robotics/aprilcam/blob/master/docs/knowledge/2026-10-31-linux-uvc-daemon-host-buzzkill.md).

## Setup, in order

1. **Provision the host** from a dev machine (or on the host with
   `--local`). The script is idempotent:

   ```bash
   ./deploy/provision-uvc-host.sh <user>@<host>
   sudo ./deploy/provision-uvc-host.sh --local     # on the host itself
   ```

   It installs `v4l-utils`, `pipx`, `dkms`, build tools and the running
   kernel's headers; creates the `aprilcam` system user (home
   `/var/lib/aprilcam`) and adds it and you to the `video` group; builds
   and installs the patched `uvcvideo` driver through DKMS (below); and
   installs `/etc/modprobe.d/uvcvideo-bwcap.conf`. It never installs the
   wheel, the unit, or `/etc/aprilcam`, and it never swaps the driver
   under a running daemon — it prints the commands (or tells you to
   reboot) instead.
2. **Install the wheel** as the `aprilcam` user with pipx, and
   **install `deploy/aprilcamd.service`**, as in steps 3 and 5 of
   [`deploy/README.md`](https://github.com/League-Robotics/aprilcam/blob/master/deploy/README.md).
   A USB host needs no bridge units.
3. **Copy the camera and playfield configs to `/etc/aprilcam`** (the
   repo keeps them in `config/aprilcam/`). This is the step that makes
   settings survive a restart — see [Config pushes are not
   persisted](#config-pushes-are-not-persisted).
4. Check from any machine: `aprilcam -d <host> camera list` should show
   every camera `present usable`.

## Pin MJPG frame size in every camera config

The daemon opens V4L2 cameras in **MJPG**: OpenCV's default (uncompressed
YUYV) uses so much USB bandwidth that only one camera on a hub streams.
But switching to MJPG resets the size to **640x480**, which matches none
of the native-resolution calibrations, lens models, or flat-field maps.
Symptoms:

- the playfield view shows only the **top-left quarter** of the field
  (640x480 frames warped by a 1920x1080 calibration);
- the daemon log skips flat-field maps with "shape ... does not match
  frame shape (480, 640, 3)".

Fix: set `frame_width`/`frame_height` in each camera's `settings`:

```json
{
  "name": "arducam-ov9782-usb-camera",
  "playfield": "main-playfield",
  "settings": {
    "frame_width": 1280,
    "frame_height": 800,
    "auto_exposure": 1,
    "exposure": 60,
    "gain": 2,
    "auto_white_balance": 0,
    "white_balance_temperature": 4600
  }
}
```

The daemon applies the frame size first, then the other controls, every
time it opens or reopens a camera (including after a replug — see
[hotplug](https://github.com/League-Robotics/aprilcam/wiki/daemon#hotplug-and-the-camera-lifecycle)).

## Set auto_exposure before exposure (OV9782)

On V4L2 a freshly plugged OV9782 starts in auto exposure, and the driver
rejects a manual `exposure` while auto is on — so a config that sets only
`exposure` makes the daemon refuse to open the camera. Set
`"auto_exposure": 1` (manual) alongside `exposure`, as in the example
above. The daemon orders the writes for you (auto off before the manual
value); it cannot invent the missing key. The same rule applies to
`auto_white_balance: 0` before `white_balance_temperature`. Exposure
values are per-host and per-lighting; see [Tag Detection Under Variable
Lighting](https://github.com/League-Robotics/aprilcam/wiki/lighting-and-detection).

## USB 2.0 bandwidth: the uvcvideo-bwcap driver

Even in MJPG, three cameras on one USB 2.0 hub do not fit with the stock
driver. A UVC camera reserves an isochronous altsetting sized for its
worst case, not its actual JPEG rate; every camera measured asks for its
largest altsetting (about 3 KB per microframe) regardless of size or frame
rate. Three of them oversubscribe a high-speed link, so only the first
camera opened streams. macOS does not hard-reserve this bandwidth, which
is why the same hub works on a Mac. Lowering the frame rate does not help,
and uvcvideo's `quirks=0x80` skips compressed formats.

The kernel says so plainly; the daemon only reports `no frame available
from camera ...`. **Check `dmesg` first**:

```
usb 3-2.1.2: Not enough bandwidth for new device state.
usb 3-2.1.2: Not enough bandwidth for altsetting 11
```

The fix is a patched `uvcvideo` with a `max_payload` parameter that caps
the bandwidth each camera may request
([`deploy/uvcvideo-bwcap/`](https://github.com/League-Robotics/aprilcam/tree/master/deploy/uvcvideo-bwcap),
installed by `provision-uvc-host.sh` as DKMS module `uvcvideo-bwcap/1.0`),
configured in `/etc/modprobe.d/uvcvideo-bwcap.conf`:

```
options uvcvideo max_payload=1600
```

The driver picks the smallest altsetting **at or above** the cap. 1600
gives the Arducam cameras and the HD camera 2x800 B each (about 4800 B
total), and all three stream at once with clean frames. 1984 is too high:
it rounds up to 2400 on the Arducams and the third camera still does not
fit.

- Tune live: `echo N | sudo tee /sys/module/uvcvideo/parameters/max_payload`,
  then restart the daemon (the cap applies at each camera's next stream
  start).
- Check what each camera got: poll
  `/sys/bus/usb/devices/<port>/<port>:1.1/bAlternateSetting` while it
  streams.
- **After a kernel upgrade**, DKMS rebuilds the module. If that fails the
  stock driver comes back and the bandwidth errors return; rerun
  `deploy/provision-uvc-host.sh`, which fetches the uvc source for the
  running kernel and rebuilds.
- The modprobe file is harmless on a host without the patch (the stock
  driver ignores the unknown parameter). Remove everything with
  `sudo dkms remove uvcvideo-bwcap/1.0 --all` and delete the file.

## Config pushes are not persisted

`aprilcam -d HOST camera config <file>` (and MCP `set_camera_config`)
applies a document **live, in memory only**. The daemon never writes
`/etc/aprilcam`. After the next restart it reloads whatever is on disk —
which is how a host ends up back at 640x480 and a quarter view. Make a
working config permanent by copying the file into
`/etc/aprilcam/cameras/<slug>/config.json` (`camera config --dump <n>`
prints the live document), then `camera config --reset <n>` to re-apply
it without a restart.

## Camera names and identity on Linux

- **Names come from the USB device, not the V4L2 card name.** Recent
  uvcvideo kernels name a node `"<product>: <entity>"`, truncated to 31
  characters, which would give slugs like
  `arducam-ov9782-usb-camera-ardu`. The daemon reads the USB device's
  `product` behind `/sys/class/video4linux/videoN/device`, so slugs match
  the macOS ones and existing config/calibration directories carry over.
- **`/dev/videoN` is not an identity.** Node numbers change with plug
  order, reboots, and every replug. Identity is the USB `serial` when the
  camera has one, else VID:PID plus the USB port path (e.g. `3-2.1.2`). A
  camera with a serial keeps its number, config, and calibration when
  moved to another port.
- Check what a host sees:

  ```bash
  for n in /sys/class/video4linux/video*; do
    u=$(readlink -f $n/device/..); echo "$(basename $n) $(cat $u/product) $(cat $u/serial)"
  done
  ```

- A `cameras/registry.json` written before an identity-key change never
  matches again. Stop the daemon and edit the registry (new keys, old
  numbers) rather than letting it allocate new numbers.

## Other notes

- **Hotplug works on Linux without a restart or probe**: the daemon
  watches `/sys/class/video4linux` every 0.5 s. A replugged camera gets a
  new `/dev/videoN` and comes back with its stored config. Details in
  [Operating the Daemon](https://github.com/League-Robotics/aprilcam/wiki/daemon#hotplug-and-the-camera-lifecycle).
- **Only one process can hold a camera.** A second open of a V4L2 node the daemon
  holds fails with `EBUSY`. Use `aprilcam camera close <n>` to release a
  camera for another program (it reopens on the next request), or wait
  for the idle close.
- **Dual-homed hosts** advertise only their default-route address over
  mDNS. Clients on the other network must use the host name for that
  interface with `-d`.
- On Ubuntu 26.04 / Python 3.14 the pipx install of `aprilcam[daemon]`
  pulled opencv-contrib 5.0, which imported without extra `libgl1`
  packages. Older or minimal images may need `libgl1`/`libx11-6`.
- The hardware hotplug test, `scripts/hotplug_acceptance.py`, is
  Linux-only and runs against a host like this one — see [Testing hotplug
  on hardware](https://github.com/League-Robotics/aprilcam/wiki/daemon#testing-hotplug-on-hardware).
