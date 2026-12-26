# sentry

A foam-dart turret that follows a person with a camera and a radar, waits at the doorway when they leave the room, and only fires when it is safe to.

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

## Status

Early stage. There is no code, hardware or data yet, so there are no results.

- **Done:** the plan, the safety rules and the parts list.
- **Not done yet:** the mount, the sensing, the fusion and the aiming. The [roadmap](#roadmap) shows the order.

## The idea

A camera on its own loses a person the moment they walk out of view. This turret adds a small 24 GHz radar, the HLK-LD2450, which reports the position and speed of up to three moving people, out to about 6 m ([ESPHome documentation](https://esphome.io/components/sensor/ld2450/)). The camera and the radar both feed one estimate of where the person is, kept up to date by a Kalman filter.

When the person leaves the room, the turret remembers the doorway they left through, keeps aiming there, and fires as soon as they step back into view.

Brick and concrete walls block cheap 24 GHz radar, so the turret does not track people through walls. An optional second phase adds small ESP32-S3 boards in the other rooms. They use WiFi sensing (changes in the WiFi signal's channel state information) to tell which room someone is in, and feed that into the same estimate.

This project asks:

1. How accurately and how quickly can a camera and a radar, fused in one Kalman filter, aim at a person?
2. How reliably does the turret predict the doorway someone comes back through?
3. Phase 2: how well can WiFi sensing on ESP32 boards tell which room someone is in, through brick walls, and how often does it raise false alarms?

## Safety

It fires foam darts only, by design. The firing rules are part of the build, not an afterthought:

- **Arm switch:** a physical switch cuts power to the blaster. Off means it cannot fire.
- **Line of sight:** it only fires when the camera sees the person. Radar or WiFi alone never triggers a shot.
- **Torso only:** it aims below the shoulders, using pose keypoints, never at the head.
- **Tested:** each rule gets its own test, and the test log will be published in this repo.

Wear safety glasses while testing: even a foam dart can hurt an eye.

## How it works

All parts below are planned (dashed); none is built yet.

```mermaid
flowchart LR
  subgraph Sensing
    webcam["Webcam: pose detection<br/>and ByteTrack"]
    radar["HLK-LD2450 radar"]
    wifi["WiFi rooms: ESP32-S3<br/>(phase 2)"]
  end
  subgraph Fusion
    estimate["Person estimate<br/>(Kalman filter)"]
    doorway["Doorway memory"]
  end
  subgraph Control
    aim["Aim control loop"]
    rules["Firing rules"]
  end
  subgraph Hardware
    servos["Servos and MOSFET on ESP32"]
    mount["Pan-tilt mount"]
    blaster["Foam-dart blaster"]
    arm["Arm switch"]
  end
  webcam -->|bearing, torso point| estimate
  radar -->|x, y, speed| estimate
  wifi -.->|room| estimate
  estimate -->|track lost at a door| doorway
  estimate -->|position| aim
  doorway -->|re-entry point| aim
  aim -->|angles| servos
  servos --> mount
  mount --> blaster
  webcam -->|line of sight| rules
  arm -->|armed| rules
  rules -->|fire| servos
  class webcam,radar,wifi,estimate,doorway,aim,rules,servos,mount,blaster,arm planned
  classDef planned fill:#f1f3f5,stroke:#868e96,color:#343a40,stroke-dasharray:4 4
```

1. **Camera.** A webcam feed runs through a YOLO pose model on a laptop. ByteTrack keeps the same identity on the same person from frame to frame. The torso point, between the shoulders and the hips, is the aim point.
2. **Radar.** The HLK-LD2450 sends the x/y position and speed of each moving person to an ESP32 microcontroller over a serial link.
3. **Fusion.** A Kalman filter combines the camera's bearing and the radar's position into one estimate of where the person is and how they move. The camera's pixel-to-angle mapping and the radar's offset from the turret are calibrated first.
4. **Doorway memory.** When the track is lost near a door, that door becomes the predicted place of return, and the turret aims there.
5. **Aim and fire.** A control loop turns the estimate into pan and tilt angles for the servos. A shot needs all three firing rules to pass.

## Hardware

Planned parts:

- Webcam, with detection running on a laptop that sends servo commands to the ESP32 over USB
- ESP32-S3 development board
- HLK-LD2450 24 GHz radar module
- Nerf Elite 2.0 Phoenix, a flywheel foam-dart blaster
- Two MG996R servos for pan and tilt, on a turntable bearing that carries the weight
- A micro servo that pulls the trigger, and a MOSFET module that spins up the flywheels
- 5.5 V power supply (Mean Well LRS-50-5) for the servos and flywheels, kept separate from the ESP32's supply
- Arm switch
- 3D-printed pan-tilt mount, modelled in CadQuery (the source will be in this repo)

## Roadmap

- [ ] **M1 Hardware:** pan-tilt mount, blaster, servos, power supply and arm switch
- [ ] **M2 Sensing:** pose tracking on the webcam, radar positions logged on the ESP32
- [ ] **M3 Fusion:** one person estimate (Kalman filter) and doorway memory
- [ ] **M4 Aim and fire:** aim control loop, firing rules and safety tests; target aim error within 3° at 3 m
- [ ] **M5 Write-up:** method, results and a demo video in this README
- [ ] **M6 WiFi rooms (optional):** ESP32-S3 boards in other rooms feeding the same estimate

## Repository layout

```
sentry/
├── README.md        this file
├── LICENSE          MIT licence
├── .gitignore       keeps the virtual environment, caches and local data out of Git
└── .gitattributes   line-ending settings
```

The Python code for detection, fusion and aiming will sit at the top level, and the ESP32 firmware in a `firmware/` folder.

## Getting started

There is no code yet, so there is nothing to install or run. Windows steps (virtual environment, install, run) will be added here with the first script.

## Data

There is no data yet. All data will be recorded for this project: radar logs, tracking logs and test videos. No third-party datasets are used.

Recordings stay out of Git in a local `.data/` folder, which `.gitignore` excludes. Video files are large, and videos of people stay private.

## References

- Zhang, Y., Sun, P., Jiang, Y., Yu, D., Weng, F., Yuan, Z., Luo, P., Liu, W., & Wang, X. (2022). ByteTrack: Multi-object tracking by associating every detection box. *European Conference on Computer Vision (ECCV)*. https://arxiv.org/abs/2110.06864
- Li, S., Luo, H., Shao, T., & Hishiyama, R. (2024). A mmWave sensor and camera fusion system for indoor occupancy detection and tracking. *IEICE Transactions on Information and Systems*, E107-D(9), 1192. https://doi.org/10.1587/transinf.2023EDP7106
- Zeng, Y., Wu, D., Xiong, J., Yi, E., Gao, R., & Zhang, D. (2019). FarSense: Pushing the range limit of WiFi-based respiration sensing with CSI ratio of two antennas. *Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies*, article 121. https://doi.org/10.1145/3351279
- RuView: WiFi sensing with ESP32 nodes (open-source software, starting point for phase 2). https://github.com/ruvnet/RuView

## Licence

MIT. See [LICENSE](LICENSE).

Author: [AA-ron2](https://github.com/AA-ron2)
