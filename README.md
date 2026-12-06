# Smart Joint Rehabilitation Tracker

A low-cost wearable that measures knee angle and exercise repetitions, with a web app that gives live feedback to the patient and shows progress over time.

> **Status:** In development (Week 1 of 8: requirements, risk analysis and parts). Nothing in this repository has been clinically validated.

## Overview

People recovering from a knee injury or surgery are usually given exercises to do at home, but nobody can see whether the exercises are done, how far the knee bends, or whether the person is improving between appointments.

This project builds a proof-of-concept device that makes home rehabilitation measurable:

- Two motion sensors (one on the thigh, one on the shin) measure the knee joint angle.
- A microcontroller processes the data and counts repetitions.
- A web app shows live angle and reps, and tracks range-of-motion progress across sessions.

## Who it is for

- **Primary user:** an adult recovering from a knee injury or surgery who exercises at home.
- **Secondary user:** a physiotherapist who wants to see measured progress between appointments.

## Features (planned)

- [ ] Knee flexion and extension angle from two motion sensors
- [ ] Calibration routine (leg straight, then fully bent)
- [ ] Automatic repetition counter
- [ ] Live angle display and target guidance in the browser
- [ ] Session history and range-of-motion progress chart
- [ ] Simple physiotherapist view (adherence and improvement)
- [ ] Accuracy validation against a goniometer

## How it works

1. **Sensing:** Two IMUs (accelerometer + gyroscope) are strapped above and below the knee.
2. **Processing:** An ESP32 reads both sensors and applies a complementary filter to reduce noise and drift, then calculates the angle between thigh and shin.
3. **Communication:** The ESP32 sends readings to the web app over Wi-Fi or Bluetooth.
4. **Display:** The web app shows the live angle, rep count and progress.

## Hardware

| Part | Purpose |
|---|---|
| 2 × MPU6050 (or BNO055) motion sensors | Measure thigh and shin orientation |
| ESP32 development board | Reads sensors, runs the filter, sends data |
| LiPo battery with charging and protection board | Portable, low-voltage power |
| Elastic straps with Velcro | Secure, adjustable sensor placement |
| Small case (3D-printed or project box) | Protects electronics |

Target hardware cost: under about £50.

## Requirements (draft)

| ID | Requirement |
|---|---|
| R1 | Measure knee flexion and extension using one sensor on the thigh and one on the shin |
| R2 | Count exercise repetitions automatically |
| R3 | Show live angle and rep count in a web app |
| R4 | Store sessions and show progress over time |
| R5 | Target angle error of 3 degrees or less against a goniometer from 0 to 120 degrees (to be tested) |
| R6 | Live display delay under about 0.5 seconds |
| R7 | Setup and calibration in under 2 minutes |
| R8 | Battery powered, low voltage, no mains connection while worn |
| R9 | Adjustable, comfortable straps with no sharp edges |
| R10 | Total hardware cost under about £50 |
| R11 | Exercise tracking only: no diagnosis or treatment claims |

## Repository structure

```
.
├── README.md
├── firmware/      # ESP32 code: sensor reading, filtering, angle calculation
├── web-app/       # Browser app: live view, history, progress charts
├── docs/          # Requirements, risk analysis, design log, test report
├── data/          # Validation measurements (no personal data)
└── hardware/      # Wiring diagrams, parts list, enclosure files
```

## Getting started

Setup instructions will be added as the firmware and web app are built.

## Validation plan

Angle readings will be compared with a goniometer (or phone angle app) at 0, 30, 60, 90 and 120 degrees, with repeated measurements. Results (average error and repeatability) will be reported in `docs/` once testing is complete.

## Project plan

| Week | Focus |
|---|---|
| 1 | Requirements, risk analysis, parts order, repository setup |
| 2 | One sensor working on the ESP32 |
| 3 | Two sensors, joint angle, calibration |
| 4 | Accuracy validation |
| 5 | Web app: live view and rep counter |
| 6 | Web app: session history and progress charts |
| 7 | Fit, comfort, enclosure and user testing |
| 8 | Documentation, demo video and write-up |

## Safety and regulatory note

This is an educational proof-of-concept for exercise tracking. It is **not** a medical device, does not diagnose or treat any condition, and must not replace advice from a qualified healthcare professional. Testing is limited to the author and consenting volunteers for demonstration purposes. No real patient data is used.

## Privacy

The project stores as little data as possible. No names or identifying information are collected, and only test data is used.

## Licence

MIT Licence (see `LICENSE`).

## Author

Raman Ghimire, BEng (Hons) Biomedical Engineering.
