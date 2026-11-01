# Daemon Wire Protocol

> The gRPC control service and length-prefixed protobuf stream sockets the aprilcam v2 daemon exposes — the wire-level contract beneath the Python client.

<!-- meta: {"order":6,"tags":["daemon","grpc","protobuf","protocol","mdns"],"updated":"2026-11-01"} -->

# AprilCam Daemon Wire Protocol

`aprilcamd` is a long-running background process that owns all cameras, runs
AprilTag/ArUco detection, and serves per-frame data to any number of clients.
It exposes one **gRPC** control service plus on-demand **length-prefixed
protobuf** stream sockets for bulk data (images, tag streams) — frame bytes
never flow over the gRPC connection itself.

This page describes the wire-level contract for someone implementing a client
in another language. If you are writing a robot program in Python, use the
[Robot Direct API](https://github.com/League-Robotics/aprilcam/wiki/robot-direct-api) client instead — it wraps everything
below. For running and configuring the daemon itself, see
[Operating the Daemon](https://github.com/League-Robotics/aprilcam/wiki/daemon); for the big picture, [Overview](https://github.com/League-Robotics/aprilcam/wiki/overview).
The authoritative schema is
[`proto/aprilcam_v2.proto`](https://github.com/League-Robotics/aprilcam/blob/master/proto/aprilcam_v2.proto).

---

## Endpoints and discovery

The control plane is the gRPC service **`aprilcam.v2.AprilCamV2`**, served on
two transports simultaneously:

| Transport | Endpoint | Notes |
|-----------|----------|-------|
| Unix socket | `<socket_dir>/control.sock` | Same-host clients. `socket_dir` resolves to `/run/aprilcam` (root) or an XDG runtime dir — see [Operating the Daemon](https://github.com/League-Robotics/aprilcam/wiki/daemon). |
| TCP | `0.0.0.0:5280` | `DEFAULT_DAEMON_PORT`, unauthenticated plaintext (`add_insecure_port`). A TCP bind failure is non-fatal: the daemon logs a warning and continues unix-socket-only. |

**mDNS discovery.** When (and only when) the TCP bind succeeds, the daemon
registers a Bonjour/zeroconf service record:

- Service type: **`_aprilcam._tcp.local.`**
- Instance name: `aprilcam-<hostname>._aprilcam._tcp.local.`
- Port: the bound gRPC TCP port (5280 by default)
- TXT properties: `version` (the aprilcam package version) and `host` (the
  daemon's `socket.gethostname()`)

Clients browse that service type to build a daemon list. The `host` TXT key is
load-bearing: the Python client compares it against its *own* hostname to drop
the local daemon's advertisement (the local daemon is found by probing the
lock file and `control.sock` directly instead). Advertising itself is never
load-bearing — a daemon whose multicast stack is broken still works over its
sockets, and a direct connect (`-d HOST`, implied port 5280) never touches
discovery at all.

**Version handshake.** `GetStatus` — the first RPC the Python client makes on
any fresh connection — echoes `protocol_version` (currently **1**,
`daemon.rpc.PROTOCOL_VERSION`). The proto file only ever grows — existing
fields are never removed or renumbered — so an older client keeps working
against a newer daemon (unknown fields are ignored per protobuf rules), and
`protocol_version` bumps only if that guarantee is ever broken. A responder
that fails `GetStatus` with `UNIMPLEMENTED` and no `aprilcam-error-type`
trailing metadata is not a v2 daemon. Note: `grpcio-reflection` is declared
as a daemon dependency, but the server does not currently register the gRPC
reflection service — use `GetStatus` (or the `.proto` file) rather than
runtime reflection.

**Camera addressing.** Every `camera` request field accepts either form
`aprilcam camera list` prints: an **all-digits token** resolves by persistent
registry number, anything else by slug (slugs always contain a non-digit, so
the forms can't collide). There is no open RPC — the daemon opens a camera on
first use, releases it after `APRILCAM_IDLE_CLOSE_S` seconds unused (default
60), and reopens it on the next request. `CloseCamera` releases one on demand.

---

## Control service RPCs

All RPCs are unary. The two `Get*Stream` RPCs return a *descriptor* of a
separate socket, never a gRPC stream.

**Cameras and status**

| RPC | Purpose |
|-----|---------|
| `ListCameras` | Every camera the registry knows (present, absent, or closed), from what the daemon already knows — never re-probes. Presence is kept current by the hotplug watch (0.5 s on Linux and macOS). |
| `ProbeCameras` | Deep re-interrogation of every backend. May be slow. A camera **in use** — a live stream subscriber or a read in flight — is never reopened: it is reported present with its held health and named in `skipped` (`"in use by a live subscriber"`, or `"... (stalled)"`). A camera the daemon holds but that is idle is tested through its own handle (a second V4L2 open would fail `EBUSY`); other cameras get a fresh open/read/close. `usable` means "delivered a frame". |
| `GetStatus` | `running`, camera states, `config_dir`, `state_dir`, `protocol_version`. |
| `GetFrame` | One raw or deskewed frame (`encoding`: `"jpeg"` default, `"png"` lossless). `deskewed=true` on an uncalibrated camera fails — never silently substitutes a raw frame. On an absent camera it returns the NO SIGNAL test card with `placeholder=true` instead of an error. |
| `CloseCamera` | Release one camera's device without restarting the daemon (`camera`, `force`). It stays listed (`CameraState.closed`) and reopens, with its full stored config, on the next request. Refused with `CameraInUse` while a stream subscriber or read is active unless `force`; a forced close sticks — existing subscribers get the NO SIGNAL card until a new request reopens the camera. |

**Tags**

| RPC | Purpose |
|-----|---------|
| `GetTags` | All tags currently detected on a camera. Triggers exactly one detection burst and appends it to the ring buffer; an empty field returns an empty `TagFrame`, never an error. An absent camera fails with `CameraNotPresent`. |
| `GetTag` | One tag by `(family, number)` — same single burst, filtered. Absent `record` means "not detected this burst", never a zero-valued record. |
| `GetTagHistory` | Recent `TagFrame`s from the ring buffer (optionally one tag, last N frames). Pure buffer read; frames where the tag was absent appear as entries with empty `tags` — gaps are never dropped. |

**Playfields, config, calibration**

| RPC | Purpose |
|-----|---------|
| `SetPlayfield` / `GetPlayfield` / `ListPlayfields` | Adopt/fetch/list playfield definitions, held in daemon memory, keyed by name. `GetPlayfield` adds derived `linked_cameras`. |
| `SetCameraConfig` / `GetCameraConfig` | Push/fetch a camera's config (playfield link, hardware settings as JSON text, camera position). An unconfigured camera is `NOT_FOUND`. |
| `ResetCameraConfig` | Discard the live override and re-apply `config_dir/cameras/<slug>/config.json` from disk — ends an experiment without a daemon restart. |
| `Calibrate` | Field calibration against the linked playfield. With a measured lens model and marker sizes in the definition, the daemon solves the camera's pose from every marker's four corners and derives the homography from it (`method="pose"`); otherwise it fits marker centres (`method="centre-point"`, `method_reason` says why). The result carries `confidence` (`full`/`reduced`/`low`) and the pose measurements. The request is just a camera name (the old `estimate_intrinsics` field 2 is reserved). No playfield link → `FAILED_PRECONDITION`. |
| `GetCalibration` | The currently-held calibration, with lens and pose provenance. Absent means "never calibrated" — never a fabricated default. |
| `CaptureFlatField` / `GetFlatField` / `ClearFlatField` | Build, inspect, or delete a camera's flat-field gain map (per-pixel, per-channel correction for uneven lighting). Capture takes optional `exposure`/`frames` and `force`/`dry_run`; a quality-gate refusal is a normal `FlatFieldResult(succeeded=false, reason)`, not an error. No calibration and no detectable corner markers → `NoFieldMask`. |
| `StartIntrinsics` / `GetIntrinsicsStatus` / `FinishIntrinsics` / `AbortIntrinsics` | A ChArUco-board lens calibration session held in the daemon. Start (optional `board` spec), poll status (`banner`, `next_hint`, coverage, `good`), then finish (`install`, `force`) or abort. A session with no status poll for 120 s aborts itself. An installed lens applies without a restart; `CameraState.lens_pending` stays true until the next `Calibrate`. |

**Annotations, features, mobile tags, guides**

| RPC | Purpose |
|-----|---------|
| `PutAnnotation` / `RemoveAnnotation` / `ReplaceLayer` / `ClearAnnotations` / `GetAnnotations` | The playfield-addressed annotation store (world-cm drawings the daemon stores and embeds in deskewed frames — it never renders). Upsert by `(layer, id)`, last write wins; `ReplaceLayer` swaps a layer atomically. In-memory only — a restart yields an empty set at revision 0. |
| `FindFeature` | Fuzzy-match free text ("blue dot") against a playfield's surveyed features. No camera, no calibration needed; no match → empty list. |
| `RegisterTag` / `UnregisterTag` / `ListTagParameters` | The mobile-tag registry: how a tag is mounted on its robot (size, offset, height, yaw). Persisted to `state_dir/mounts/registry.json` and reloaded at startup; corrections are applied inside the daemon before a `TagRecord` is serialized — the math never crosses the wire. |
| `GetGuide` | The packaged agent/robot usage guide text (`"agent"` default, `"robot"`). |

**Stream endpoints**

| RPC | Purpose |
|-----|---------|
| `GetImageStream` | Allocate (or reuse) the raw-socket endpoint for a camera's image stream, raw or `deskewed`. |
| `GetTagStream` | Same, for a camera's tag stream. |

### Error mapping

The daemon's typed errors cross the wire as a gRPC status code plus **trailing
metadata**, so a client can reconstruct the same typed exception instead of
parsing status text. Every error carries `aprilcam-error-type` (the exception
class name); specific types add fields:

| Error | Status code | Extra metadata keys |
|-------|-------------|---------------------|
| `UnknownCamera`, `UnknownPlayfield`, `UnknownGuide` | `NOT_FOUND` | `aprilcam-requested`, `aprilcam-available` (comma-joined) |
| `CameraNotPresent`, `CameraInUse` | `FAILED_PRECONDITION` | `aprilcam-slug` |
| `NotCalibrated` | `FAILED_PRECONDITION` | — |
| `NoPlayfieldLinked`, `NoFieldMask` | `FAILED_PRECONDITION` | `aprilcam-camera` |
| `IntrinsicsSessionActive` | `ALREADY_EXISTS` | `aprilcam-camera` |
| `NoIntrinsicsSession` | `NOT_FOUND` | `aprilcam-camera` |
| other intrinsics errors | `FAILED_PRECONDITION` | — |
| `AlreadyRunning` | `ALREADY_EXISTS` | `aprilcam-holder` |
| `AnnotationLimitExceeded` | `RESOURCE_EXHAUSTED` | `aprilcam-kind`, `aprilcam-bound`, `aprilcam-actual` |
| `UnsupportedSetting` | `INVALID_ARGUMENT` | `aprilcam-key`, `aprilcam-reason` |
| anything else | `INTERNAL` | — |

---

## Key message schemas

A wire-wide convention: **absence is meaningful**. proto3 `optional` fields
distinguish "not applicable" from a legitimate zero — an uncalibrated tag
record has *no* `world` field, never a `(0, 0)` placeholder. Check `HasField`
(or your language's presence API) rather than testing for zero.

### CameraState (cameras)

`ListCameras`, `ProbeCameras`, and `GetStatus` carry one per camera:

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Slug. |
| `number` | optional int32 | Persistent registry number (absent only before registration). |
| `present` | bool | Hardware is plugged in. `false` with a config still held is normal. |
| `usable` | bool | Present *and* delivering frames. `present=true, usable=false` is "plugged in and broken". |
| `closed` | bool | The daemon released the device (idle close or `CloseCamera`) while it is still plugged in; reopens on next use. Distinct from `present=false`. |
| `playfield` | optional string | Linked playfield. |
| `calibrated`, `calibration_stale` | bool | Calibration held, and whether it may be out of date. |
| `calibration_method`, `calibration_confidence` | string | `pose`/`centre-point` and `full`/`reduced`/`low`; empty = unknown. |
| `frame_dark` | bool | Recent frames are nearly black. |
| `flatfield_present`, `flatfield_stale` | bool | Flat-field gain map applied, and whether it may be stale (still applied). |
| `lens_model`, `lens_pending` | string, bool | Lens provenance (`measured`/`estimated`/`legacy`/`absent`), and whether an installed lens is waiting for the next `Calibrate`. |

### TagRecord / TagFrame

`GetTags`, `GetTag`, `GetTagHistory`, the tag stream, and the `tags` embed in
`GetFrameResponse` all carry the same records:

| Field | Type | Description |
|-------|------|-------------|
| `tag` | `TagId` | `family` (`APRILTAG` \| `ARUCO`) + `number` (the family's own non-negative id). |
| `world` | optional `WorldPoint` | Position in cm, A1-centred, +x east +y north. Absent when uncalibrated. |
| `heading_rad`, `speed` | optional double | Velocity heading and speed (world units). |
| `world_velocity` | optional `WorldPoint` | Velocity components, cm/s. |
| `timestamp` | double | Capture time. |
| `pixel` | optional `PixelPoint` | Center pixel, origin top-left. |
| `calibrated` | bool | Whether world fields could be populated. |
| `yaw_rad` | optional double | Tag orientation. |
| `world_corners` / `pixel_corners` | repeated points | Exactly 4 when present (front-left, front-right, back-right, back-left); empty = absent. |
| `image_yaw_deg` | optional double | Diagnostic pixel-space orientation, set whenever `pixel_corners` is, calibrated or not: 0 = front edge toward the top of the raw image, clockwise-positive on screen (the opposite sense from `yaw_rad`). |

`TagFrame` wraps `repeated TagRecord tags` with `timestamp`, `frame_index`,
`calibration_stale`, and `camera_absent`. `camera_absent=true` marks a
tag-stream heartbeat sent while the camera is unplugged or not delivering
frames: `tags` is empty because there is no signal, not because the field is
clear. For a registered mobile tag, `world`/`yaw_rad` are
already the *robot's* pose — parallax/offset correction runs inside the daemon.

### GetFrameResponse (frames)

| Field | Type | Description |
|-------|------|-------------|
| `data` | bytes | Encoded image (`jpeg` or `png`). |
| `width`, `height` | int32 | Pixel dimensions. |
| `encoding` | string | What was actually produced. |
| `timestamp` | double | Capture time. |
| `deskewed`, `calibration_stale`, `frame_dark` | bool | Frame flags. |
| `tags` | optional `TagFrame` | The burst nearest this frame's capture. Absent = detection has never run; present-but-empty = ran and saw nothing. `GetFrame` never triggers a burst itself. |
| `px_per_cm` | optional double | Deskewed frames only: derived scale (`frame_width / field_width_cm`). |
| `world_extent` | optional `WorldExtent` | Deskewed only: field size `(width_cm, height_cm)`. |
| `annotations` | optional `AnnotationSet` | Deskewed only, and *always* set on that branch (even empty, revision 0). Never on a raw frame — raw means raw. |
| `placeholder` | bool | `true` when `data` is the daemon's NO SIGNAL test card standing in for an absent camera, `false` for a real frame. A card carries no `tags`; it is sized like the real frame (deskewed output size, else configured frame size, else last real frame, else 1280x720). Older clients ignore the field. |

One deskewed frame therefore carries everything needed to render a fully
annotated view.

### PlayfieldDefinition (playfield)

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | The playfield's key. |
| `width_cm`, `height_cm` | double | Field dimensions. |
| `april_tags`, `aruco_tags`, `rectangles`, `dots` | repeated `PlayfieldFeatureEntry` | Surveyed features by section. |

`PlayfieldDefinition` also has optional `marker_size_mm` (the default
physical marker size, needed for pose calibration) and optional
`calibration_target` (a ChArUco board laid on the field: `kind`, `board`,
`centre_x_cm`, `centre_y_cm`, `rotation_deg`).

Each `PlayfieldFeatureEntry`: `slug`, `x`, `y` (world cm), optional `id` (tag
sections only — the calibration ground truth), optional `colour`
(rectangles/dots only), `height_cm` above the field plane (plain field —
`0.0` means on the plane), and for markers optional `size_mm` (overrides
`marker_size_mm`) and `policy` (`required`, the default, or `helpful`).
Marker orientation is detected during calibration, not declared. `FindFeature` answers with the more abstract
`FeatureMatch` shape (`slug`, `kind`, `position`, optional `colour`,
`height_cm` — no numeric id).

### CameraConfig (config)

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Camera slug. |
| `playfield` | optional string | Link to a held playfield. |
| `settings_json` | string | Hardware settings as JSON object text (e.g. `"{}"`), stored and echoed verbatim. |
| `camera_position` | optional `CameraPosition` | `nadir` (`WorldPoint` under the lens) + `height_cm` — the inputs for tall-tag parallax correction. Absent = not configured. |

### Calibration

`Calibration`: `stale`, `calibrated_at`, `playfield`, `homography` (the solved
pixel→world 3×3 matrix as exactly 9 row-major doubles, applied to
**undistorted** pixels), `matched_ids`, optional `reprojection_error_cm`,
`camera_matrix` (9 row-major doubles) and `dist_coeffs` when a lens model is
embedded (empty = none), lens provenance (`lens_source`, `lens_views`,
`lens_rms_px`, `lens_residual_px`, `lens_installed_at`), and pose provenance
(`method`, `confidence`, `camera_height_cm`, `camera_nadir_x_cm`/`_y_cm`,
`camera_tilt_deg`, `reprojection_error_px`, `corner_count`,
`scale_agreement`). A fresh pose calibration also supplies the camera
position used for tall-tag parallax correction, so `mount_z` works without
`camera locate`.

`CalibrationResult` (from `Calibrate`) reports `succeeded`, `matched_ids`,
`missing_ids` (always the exact ids, never a count), optional `reason`,
`lens_model_source` / `lens_warning`, and the pose measurements: `method`,
`method_reason`, `confidence`, `corner_count`, `reprojection_error_px`,
`scale_agreement`, `angular_spread_deg`, `layout_extent_ratio`, camera
height/nadir/tilt, `notes`, `helpful_missing_ids`, and the leave-one-out
residuals (`leave_one_out_worst_id`/`_cm`, `leave_one_out_ids`/`_cm`).

---

## Stream sockets

`GetImageStream` and `GetTagStream` allocate — or **reuse**, one listener per
`(camera, deskewed)` / `camera` key — a raw socket and return where to connect:

```proto
message StreamEndpoint {
  optional string socket_path = 1;  // unix socket, same-host clients
  optional int32  tcp_port    = 2;  // TCP on 0.0.0.0, OS-assigned ephemeral port
}
```

Unix stream sockets are bound at `<socket_dir>/stream-<key>.sock`
(`stream-images-raw-<camera>.sock`, `stream-images-deskewed-<camera>.sock`,
`stream-tags-<camera>.sock`; a name that would exceed the OS socket-path
limit, as on macOS, is shortened — always use the returned path). Either
field may be absent if that transport
failed to bind; the Python client prefers the unix path when the daemon is
local and falls back to TCP.

Allocation is cheap and starts nothing: capture, deskew, and detection begin
only when the **first connection is accepted**, and stop when the last
subscriber disconnects. There is no unsubscribe RPC — closing your socket *is*
the unsubscribe. Preconditions (unknown camera, deskewed stream on an
uncalibrated camera) are checked at first connect, not at allocation: a bad
request gets a socket that connects, receives one **error frame**, and
closes (below).

**Unplugged cameras do not end a stream.** A stream on a camera that is
absent — unplugged mid-stream, or registered but unplugged when you connect —
stays open. Image streams send the NO SIGNAL card (`placeholder=true`); tag
streams send an immediate, then once-a-second, empty `TagFrame` with
`camera_absent=true`. When the camera returns, the same connection switches
back to real frames (the first real tag frame is published immediately).
After a forced `CloseCamera`, existing streams keep getting the card until a
new request reopens the camera.

### Wire framing

Both stream types use the same framing (`src/aprilcam/framing.py`):

```
[4 bytes: big-endian uint32 length][<length> bytes: protobuf payload]
```

Read exactly 4 bytes, then exactly that many payload bytes, and parse with the
appropriate message type. A short read means the daemon closed the stream.

**Error frame.** If a subscription fails, the daemon sends one frame whose
payload is the byte `0x00` followed by a serialized `StreamError` (`kind` —
`"NotCalibrated"`, `"UnknownCamera"`, `"CameraNotPresent"`, or another
error class name — plus `message`, `subject`, `available`), then closes.
`0x00` can never begin a valid protobuf message, so check the first payload
byte before parsing. A close with no error frame is a clean end of stream.

### Payloads

- **Image stream** — each message is a serialized **`GetFrameResponse`**,
  byte-for-byte identical to what the one-shot `GetFrame` RPC returns for the
  same frame (tags/px_per_cm/annotations embeds included). Published
  unconditionally at a steady cadence (~15 Hz), always JPEG.
- **Tag stream** — each message is a serialized **`TagFrame`** (the same shape
  as `GetTagsResponse.tags`; there is no `oneof` wrapper message in v2).
  Detection runs at ~30 Hz while subscribed; frames are published on
  meaningful change (0.5 cm world / 8 px uncalibrated, and always when a tag
  appears or disappears), rate-capped at 20 Hz, with an unchanged-frame
  heartbeat every 1 s. The rate is fixed server-side — requests carry no
  `max_hz` field.

**Backpressure is silent drop.** Each subscriber has its own bounded queue
(depth 2); a slow reader loses frames rather than building a backlog — you
always get the latest available frame. N subscribers to the same key share
one producer: one capture, one warp, one detection per tick, fanned out.

The client-side reference implementation is
[`src/aprilcam/client/streams.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/client/streams.py)
(`SocketImageStream` / `SocketTagStream`); the daemon side is
[`src/aprilcam/daemon/stream_transport.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/daemon/stream_transport.py)
and
[`src/aprilcam/daemon/streaming.py`](https://github.com/League-Robotics/aprilcam/blob/master/src/aprilcam/daemon/streaming.py).

