# Android room reconstruction with external ToF: reported Claude-written VL53L5CX firmware and ARCore meshing

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-06
Stage: Needs verification

At 15:40:29 Beijing time on December 6, 2026, a poster relays a Claude Code-assisted external depth-sensor setup for Android, intended to scan room furniture and reconstruct exportable 3D meshes. Hardware includes an approximately $15 VL53L5CX multizone ToF sensor, an RP2040 or ESP32-S3 USB controller, magnetic ring and 3D-printed enclosure. The $15 refers only to the sensor, not the complete system.

The software has three stages: controller firmware reads 8 × 8 depth frames at 15 Hz and streams them over USB serial; a Kotlin Android app overlays a colored depth map on camera preview; and ARCore poses fuse frames into a 3D mesh with a recording button and .obj export. The post credits Claude with the software and claims Android phones supporting USB-C and ARCore can run it. Code, device matrices, USB compatibility logs, calibration, errors and scan examples were not obtained.

The headline's comparison with a $1,199 Apple device is promotional, not equivalence between this 8 × 8 ToF approach and Apple LiDAR in range, density, accuracy or fusion stability. This is a concrete reported AI-assisted implementation reconstructing room geometry from sensor observations, not reverse engineering Apple's chip or protocol. This collection obtained no firmware, ran no app, connected no sensor and inspected no OBJ. Completion and universal compatibility remain independently unverified; REA is unmentioned.

December 6 candidate snapshot: 2 likes, 48 views, 0 reposts, 2 replies. The 15 Hz and 8 × 8 specifications come from the post, not measurements here.

## Sources

- [Claude Code, VL53L5CX and ARCore room-mesh reconstruction introduction, December 6, 2026 at 15:40:29 Beijing time](https://x.com/i/status/2129481087462379665)

[中文](../claude-vl53l5cx-android-arcore-room-mesh-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
