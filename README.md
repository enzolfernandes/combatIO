# CombatIO ⚔️ — ESP32 I/O board for combat and sumo robots

I designed and programmed CombatIO, a generic I/O board built on the ESP32 DevKit V1 for the combat and sumo robot categories. It was used by the TERA robotics team in robotics competitions.

The project covers both the hardware (schematic and PCB in EasyEDA) and the firmware (C++ with PlatformIO and the Arduino framework).

![CombatIO block diagram](docs/combatio_block_diagram.png)

## Features

- **PS4 control over Bluetooth:** joystick mapping with dead zone, controller LED feedback and automatic motor stop when the controller disconnects.
- **Motor drive:** three servo-style PWM outputs at 50 Hz (left wheel, right wheel and weapon) on GPIO 25/26/27, driving bidirectional wheel ESCs and a unidirectional weapon ESC.
- **Two operating modes, chosen at compile time:** remote-controlled (combat) and autonomous (sumo), with IR remote ready/start/stop and VL53L1X LiDAR sensing.
- **Debug mode:** serial telemetry of inputs and motor commands.

## Project structure

| File | Role |
| --- | --- |
| [src/main.cpp](src/main.cpp) | Startup/loop, PWM timer allocation and mode selection |
| [include/joystick.cpp](include/joystick.cpp) | PS4 Bluetooth setup and controller connection |
| [include/controlled.cpp](include/controlled.cpp) | Joystick mapping, locomotion/weapon commands and stop on disconnection |
| [include/motors.cpp](include/motors.cpp) | PWM outputs through ESP32Servo |
| [include/autonomous.cpp](include/autonomous.cpp) | IR start/stop handling and sensor setup |
| [easyEDA/](easyEDA/) | Board schematic and PCB (EasyEDA JSON) |
| [test/test_main.cpp](test/test_main.cpp) | Hardware tests for motors, IR and LiDAR |

The remote-controlled mode is the default: `_AUTONOMOUS_` and `_DEBUG_` are commented out in `src/main.cpp`. The autonomous mode has the IR and sensor routines in place; its match strategy is still a work in progress.

## Build

Use PlatformIO Core, or VS Code with the PlatformIO extension:

```sh
git clone https://github.com/enzolfernandes/combatIO.git
cd combatIO
pio run -e esp32doit-devkit-v1
```

Before running it on a robot, check the controller pairing in `include/joystick.cpp`, the motor pins, pulse ranges and neutral commands against your hardware. The routines in `test/test_main.cpp` move the motors, so run them with the robot secured.

## Credits

The original repository lives at [roboticatera/CombatIO](https://github.com/roboticatera/CombatIO), where the TERA team used the board.

The firmware uses **PS4-esp32**, **ESP32Servo**, **Arduino-IRremote** and **vl53l1x-arduino**, included under [lib/](lib/). Their authorship and licenses remain with their maintainers.
