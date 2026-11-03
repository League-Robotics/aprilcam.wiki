# AprilCam v2

> Rebuilt MCP server and gRPC daemon for AprilTag/ArUco perception on robotics playfields — one daemon owns the cameras and all vision; agents and robot control loops read tag positions, orientation, velocity, and homography through thin clients.

<!-- subsystem: {"org":"League-Robotics","title":"AprilCam v2","blurb":"Rebuilt MCP server and gRPC daemon for AprilTag/ArUco perception on robotics playfields \u2014 one daemon owns the cameras and all vision; agents and robot control loops read tag positions, orientation, velocity, and homography through thin clients.","order":100} -->

> 🔒 **Internal:** which garage machines run AprilCam, their cameras and how to reach them → [robot-garage.home/aprilcam](http://robot-garage.home/aprilcam) (League network only)

- [Daemon Wire Protocol](https://github.com/League-Robotics/aprilcam/wiki/daemon-interface) — The gRPC control service and length-prefixed protobuf stream sockets the aprilcam v2 daemon exposes — the wire-level contract beneath the Python client.
- [Operating the Daemon](https://github.com/League-Robotics/aprilcam/wiki/daemon) — Install, run, configure, and troubleshoot the AprilCam daemon — the single process that owns every camera and does all vision.
- [AprilCam v2 Docs](https://github.com/League-Robotics/aprilcam/wiki/index) — Navigation map for the AprilCam v2 subsystem — daemon, MCP server, robot client library, and the wire protocol.
- [Tag Detection Under Variable Lighting](https://github.com/League-Robotics/aprilcam/wiki/lighting-and-detection) — Why tags drop out under glare and low contrast, what the v2 pipeline does about it, and how to tune exposure for your ambient light.
- [Linux Camera Host](https://github.com/League-Robotics/aprilcam/wiki/linux-camera-host) — Running the daemon on a Linux machine with several USB webcams — MJPG and pinned frame sizes, USB 2.0 bandwidth and the patched uvcvideo driver, persistent config, and camera identity.
- [Using the MCP Server](https://github.com/League-Robotics/aprilcam/wiki/mcp-server) — How an AI agent drives AprilCam over the Model Context Protocol — running the server, the golden path, the full tool catalog, and error behavior.
- [Overview](https://github.com/League-Robotics/aprilcam/wiki/overview) — What AprilCam v2 is, how the daemon / MCP server / client library / viewer fit together, the install tiers, and where to start.
- [Robot Direct API](https://github.com/League-Robotics/aprilcam/wiki/robot-direct-api) — The Python client library for robot control loops — discover and connect to the daemon, read tag positions at loop rate, subscribe to streams, and draw shared annotations.
---
