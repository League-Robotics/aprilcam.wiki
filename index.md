# AprilCam v2 Docs

> Navigation map for the AprilCam v2 subsystem — daemon, MCP server, robot client library, and the wire protocol.

<!-- meta: {"order":1,"tags":["index","navigation"],"updated":"2026-11-01"} -->

# AprilCam v2 Documentation

AprilCam gives AI agents and robot programs a shared, real-time picture of a
robotics playfield — AprilTag/ArUco positions, orientation, velocity, and
homography — served by one daemon that owns the cameras and does all the
vision. This wiki documents **AprilCam v2**, the ground-up rebuild: a new
gRPC protocol, a world-coordinate-first tag pipeline, and thin clients that
never touch pixels. Pick your entry point:

## Start here

- **[Overview](https://github.com/League-Robotics/aprilcam/wiki/overview)** — what AprilCam v2 is, how the daemon / MCP
  server / client library / viewer fit together, the world-coordinate
  conventions, and the install tiers.

## Use it

- **[Using the MCP Server](https://github.com/League-Robotics/aprilcam/wiki/mcp-server)** — for AI agents. Run
  `aprilcam mcp`, follow the golden path, and drive the full tool catalog —
  perception, configuration, lens and field calibration, flat-field maps,
  camera close, mobile tags, and shared annotations — over the Model
  Context Protocol, including how NO SIGNAL placeholder frames are flagged.
- **[Robot Direct API (the library)](https://github.com/League-Robotics/aprilcam/wiki/robot-direct-api)** — the
  `aprilcam.client` Python library for robot control loops: discover and
  connect to the daemon, read tag positions at loop rate, subscribe to tag
  and image streams, and draw shared annotations over gRPC.
- **[Operating the Daemon](https://github.com/League-Robotics/aprilcam/wiki/daemon)** — install, run, configure, and
  troubleshoot the daemon: the `aprilcam daemon` lifecycle, `-d HOST`
  targeting, the config cascade and directory layout, camera hotplug and
  the NO SIGNAL card, idle and explicit camera close, the hardware hotplug
  test, mDNS, systemd, and the troubleshooting playbook.
- **[Linux Camera Host](https://github.com/League-Robotics/aprilcam/wiki/linux-camera-host)** — running the daemon on a
  Linux machine with several USB webcams: pinned MJPG frame sizes, the USB
  2.0 bandwidth cap (patched uvcvideo), persistent config, and camera
  identity.

## Build against it

- **[Daemon Wire Protocol](https://github.com/League-Robotics/aprilcam/wiki/daemon-interface)** — the `AprilCamV2` gRPC
  control service (including `CloseCamera`, flat-field, and intrinsics
  RPCs), the length-prefixed protobuf stream sockets and their error frame,
  and the core message schemas (`placeholder`, `camera_absent`, `closed`).
  Read this to implement a client in another language.

## Background

- **[Tag Detection Under Variable Lighting](https://github.com/League-Robotics/aprilcam/wiki/lighting-and-detection)** —
  why tags drop out under glare and low contrast, what the v2 pipeline does
  about it, how to re-tune exposure for your ambient light, and the
  flat-field gain map for uneven light.

---

*Maintainers: these pages live in this GitHub wiki and are read here. The
[League Robotics hub](https://league-robotics.github.io/) only lists the
wiki (a card linking to [Home](https://github.com/League-Robotics/aprilcam/wiki));
after editing pages, rebuild the hub from its
[Actions tab](https://github.com/League-Robotics/League-Robotics.github.io/actions)
(the "Build & deploy docs hub" workflow). The contract is
<https://league-robotics.github.io/publishing/>. The source of truth for
everything here is the code in
[League-Robotics/aprilcam](https://github.com/League-Robotics/aprilcam).*
