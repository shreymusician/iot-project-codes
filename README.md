# ESP32 Rover Control & Experiments

Sketches for a wirelessly driven 4WD rover, plus the bring-up tests behind it.

## How it works

A joystick-equipped ESP32 reads the stick and sends drive commands over **ESP-NOW** (peer to peer, no router needed). A second ESP32 on the rover receives them and drives the left and right motor channels with PWM.

## Contents

| Folder | Purpose |
|---|---|
| `newdrivecontrol` | Controller: joystick to ESP-NOW commands |
| `newdriverecieve` | Rover: receives commands and drives the motors |
| `espnowtest_control`, `espnowtest_recieve` | Minimal ESP-NOW link test |
| `espmac` | Prints a board's MAC address for peer pairing |
| `joy_cali_plot`, `joy_cali_final` | Joystick calibration |
| `newdrivecartest`, `newdrivecartm` | Motor driver tests |
| `mictest` | I2S MEMS microphone capture (wiring photo included) |
| `speech-to-text` | Python script that records ESP32 audio over serial for transcription |
| `libraries` | Arduino libraries used |

## Getting started

1. Open a sketch in the Arduino IDE with ESP32 board support installed.
2. Run `espmac` on the rover board and put its MAC address in the controller sketch.
3. Upload the receiver to the rover and the controller to the joystick board.
4. Lift the wheels off the ground for the first motor test.
