<img src="docs/banner.png" alt="Robot Arm Control" width="100%">

# Robot Arm Control

A Flutter app and an Arduino sketch to drive a four-servo robotic arm over Bluetooth.

**Live demo:** [mohamedbenhmida-robotarm.web.app](https://mohamedbenhmida-robotarm.web.app)

> The web demo shows the interface only. Bluetooth control needs the Android app and the hardware.

<p align="center">
  <img src="docs/screenshots/robotarm_desktop.png" alt="Robot Arm Control on desktop" width="70%">
  <img src="docs/screenshots/robotarm_mobile.png" alt="Robot Arm Control on mobile" width="24%">
</p>

## How it works

1. The app scans for Bluetooth devices and connects to the arm's HC-05 or HC-06 module.
2. Four sliders set the angle of each joint: **base** (rotation), **pince** (gripper), **left** and **right**.
3. On send, the app writes one JSON line with the four angles.
4. The Arduino reads the line at 9600 baud, parses it and moves each servo.

## Repository

| Path | Contents |
|---|---|
| `flutter/` | Flutter app: device scan and connection, sliders, send and disconnect |
| `arduino/robot.ino` | Arduino sketch: Bluetooth serial, JSON parsing, servo control |

## Hardware

- Servo-based robotic arm with four servos
- Arduino board (Uno, Mega or similar)
- HC-05 or HC-06 Bluetooth module

| Servo | Pin |
|---|---|
| Base | 9 |
| Pince (gripper) | 10 |
| Left | 11 |
| Right | 12 |

## Setup

**App**

```sh
git clone https://github.com/mohamedbnhmida/RobotArmControl.git
cd RobotArmControl/flutter
flutter pub get
flutter run
```

**Arduino**

1. Wire the Bluetooth module to the serial pins and the servos to the pins above.
2. Open `arduino/robot.ino` in the Arduino IDE and upload it.
3. Pair the Bluetooth module with the phone, then connect from the app.

## Author

Mohamed Ben Hmida
