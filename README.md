# Terra Incognita — IPSC IT Fest 2026

Organiser-facing source repository for the Terra Incognita autonomous robot project.

## Submission package

The complete source package, including the ESP32 firmware, PC simulator, map viewer and official competition reference PDFs, is available as a ZIP archive here:

**[Download submission.zip](https://github.com/freyaB18/Teraa-Incognita-MGD-School/blob/main/submission.zip)**

The ZIP is the authoritative complete package. It preserves the files exactly as supplied for this submission.

## Project overview

The robot uses an ESP32-based controller to navigate the competition arena, build a 30 × 30 occupancy grid from onboard sensors, return to the start marker, and display the resulting map on a connected computer.

## Package contents

After extracting `submission.zip`, the directory structure is:

```text
submission/
├── README.md
├── firmware/
│   └── TerraIncognita_final/
│       ├── TerraIncognita_final.ino
│       ├── config.h
│       ├── hw.cpp / hw.h
│       ├── nav.cpp / nav.h
│       ├── pose.cpp / pose.h
│       ├── gridmap.cpp / gridmap.h
│       └── pilink.cpp / pilink.h
├── sim/                  C++ simulator and replay support
├── map_viewer/           Python map visualisation
├── rules/                Rulebook and technical specifications (PDF)
├── CODE_GUIDE.md         Architecture and code walkthrough
└── CONFIG_GUIDE.md       Hardware calibration and configuration guide
```

## Documentation

- [Code guide](docs/CODE_GUIDE.md) — architecture, localisation, mapping, navigation and simulator.
- [Configuration guide](docs/CONFIG_GUIDE.md) — pin mapping, calibration and tuning reference.
- [Complete submission ZIP](https://github.com/freyaB18/Teraa-Incognita-MGD-School/blob/main/submission.zip) — all source files and competition PDFs.

## Firmware environment

The submitted firmware targets an ESP32 Dev Module and uses the Pololu VL53L0X library. Refer to the configuration guide and the included `config.h` before building or wiring hardware.

## Important submission notes

- The ZIP contains the full source tree and official reference PDFs; use it when reviewing or building the project.
- The documentation describes the submitted implementation and its stated limitations. It should not be interpreted as independent verification of competition compliance or physical performance.
- Confirm the physical robot dimensions, start-switch interpretation and any rule-dependent mapping assumptions with the organisers.

## Repository organisation

This branch is the organiser-facing documentation view. The original `main` branch is unchanged.
