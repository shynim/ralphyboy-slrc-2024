# Ralphy Boy: SLRC 2024

**1st Runners-Up, SLRC 2024**

Firmware for an autonomous robot built for the Sri Lankan Robotics Challenge (SLRC) 2024. In one continuous run it follows lines in both directions, reads colours, detects metal, handles cubes, scans for towers and launches a ball.

<img src="docs/robot.jpg" alt="The Ralphy Boy robot on a colour junction" width="480">

## Mission sequence

1. **Start:** triggered by holding a hand near one of the three distance sensors.
2. **Wall:** reverses up to a wall and reads its colour, which decides a later route.
3. **Colour junction:** reads the junction colour and takes the matching branch.
4. **Circle:** drives around an object and classifies it from its ultrasonic distance profile.
5. **Semicircle:** checks boxes with the metal detector and picks up the cube.
6. **Placement:** delivers the cube.
7. **Tower scan:** sweeps a servo-mounted distance sensor at several heights to find the towers.
8. **Second cube:** returns to the semicircle for another cube and places it.
9. **Ball:** collects the ball and launches it at the target chosen by the scores gathered earlier.

## Hardware

| Part | Use |
|---|---|
| Arduino Mega 2560 | Main controller |
| 2 × 8-channel QTR arrays (front and rear) | Line following forwards and backwards |
| 2 DC motors with encoders | Drive |
| 3 × VL53L0X time-of-flight sensors | Front, rear and scanning distance |
| 2 ultrasonic sensors | Side wall and object profile |
| Colour sensor | Wall and junction colours |
| Pulse-based metal detector | Finding the metal box |
| 3-servo arm (elbow, wrist, gripper) | Cube handling |
| Scanning servo on a motorised rail | Tower detection at different heights |
| 3-servo launcher | Ball holding and release |

## Build and upload

Requires [PlatformIO](https://platformio.org). Library dependencies install automatically.

```bash
pio run -t upload
```

On power-up the robot turns in place to calibrate both line sensors and beeps when it is ready.

## Repository layout

| Path | Contents |
|---|---|
| `src/main.cpp` | Navigation and the full mission sequence |
| `lib/SensorPanel`, `lib/PID`, `lib/MotorDriver` | Line sensing and motion control |
| `lib/Lox`, `lib/Tof`, `lib/Sonic`, `lib/Radar` | Distance sensing and scanning |
| `lib/Colour`, `lib/MetalDetector` | Object identification |
| `lib/Arm`, `lib/Gun` | Mechanisms |

## Author

Nimesh Muthunayaka
