# Terra Incognita robot: code package

Code for the IPSC IT Fest 2026 "Terra Incognita" event. An ESP32 robot drives one lap of
the 3 m x 3 m arena, builds a 30 x 30 grid map from its own sensors, returns to the X, and
the map is shown on a monitor afterwards.

**Read this file first.** Then:

| File | Read it when |
|---|---|
| [`CODE_GUIDE.md`](CODE_GUIDE.md) | you want to understand how the code works |
| [`CONFIG_GUIDE.md`](CONFIG_GUIDE.md) | you want to calibrate or tune the robot (`config.h`) |
| [`CLAUDE.md`](CLAUDE.md) | you use Claude (or another AI assistant) to change the code: it reads this automatically |
| `rules/` | the official Rulebook, Robot Specification and Arena Specification |

## What is in this folder

```
firmware/TerraIncognita_final/   the robot code (Arduino sketch for the ESP32)
sim/                             PC simulator: runs the same code on a virtual robot and arena
map_viewer/show_map.py           shows the robot's map full screen on a laptop / monitor
rules/                           competition rules (PDF)
```

## The hardware this code expects

| Part | Details |
|---|---|
| Controller | ESP32 DevKit (30 pin) |
| Motors | 2 x N20 12 V 120 rpm with encoders, 65 mm wheels, rear drive + front caster |
| Motor driver | TB6612FNG, PWMA/PWMB tied to 3.3 V (speed is PWM on the IN pins) |
| Distance sensors | 4 x VL53L0X ToF: front-left, front-right, left, right |
| I2C multiplexer | PCA9548A at address 0x70 (all four ToFs have the same address) |
| Line sensors | IR array, 5 centre sensors used |
| Start | the power switch (see "Starting the robot") |

Pins and every other number are in `firmware/TerraIncognita_final/config.h`. If your wiring
is different, change it there; see `CONFIG_GUIDE.md`.

## Software you need

- **Arduino IDE 2** (or `arduino-cli`) with:
  - board package **esp32 by Espressif**, version 3.x (board: "ESP32 Dev Module");
  - library **VL53L0X by Pololu** (Library Manager).
- For the simulator: a C++ compiler (`g++`), on Linux or macOS (on Windows use WSL).
- For the map viewer: Python 3 with `pip install pygame pyserial`.

## Upload the code

1. Open `firmware/TerraIncognita_final/TerraIncognita_final.ino` in the Arduino IDE.
2. Board: ESP32 Dev Module. Port: your ESP32 (Linux `/dev/ttyUSB0`, Windows `COMx`).
3. Upload. If the upload fails with "chip stopped responding", set Upload Speed to 460800.

> **Safety:** the robot starts driving **3 seconds after every power-on or reset**, and
> uploading resets it. Lift the wheels off the table before uploading, or cancel the start
> (next section).

## Starting the robot

The rules require "a physical switch that starts the robot" (Robot Specification 4.2).
This robot has no start button: **the power switch is the start switch.**

1. Put the robot on the X, centre mark over the crossing, facing out of the corner along one
   of the two walls (that wall close beside it). Either wall works: the robot sees which side
   the wall is on and picks the lap direction itself.
2. Switch on. After 3 seconds it drives the lap once, then stops on the X and saves the map.

**Bench use (no lap):** open the Serial Monitor at **115200** baud and press Enter within
3 seconds of a reset. That cancels the automatic start. Type `help` to list the test
commands, `run` to start a lap by hand, `x` to stop any movement.

Ask the organisers before the event to confirm that a power switch is accepted as the
start switch.

## Showing the map after the run

Keep the robot switched on, plug its USB into the laptop, and run:

```
python3 map_viewer/show_map.py --port /dev/ttyUSB0     # Windows: --port COM5
```

The map fills the screen (start spot bottom-left). Mirror the laptop to the HDMI monitor.
The map is also kept in the ESP32's flash, so it survives switching off. If the ESP32
restarts while its motors have no power, it does not overwrite the saved map.

## Try it without a robot: the simulator

The simulator compiles the real navigation and mapping code and runs it on a virtual robot
with realistic faults (wheels slightly different sizes, wheel slip, noisy sensors).

```
cd sim
./build.sh                       # build ./terra_sim
./terra_sim --layout example     # fixed example arena
./terra_sim --seed 7             # random arena that follows the rules
./build.sh batch 30              # 30 random arenas and a summary
```

Each run prints a `RESULT` line (lap completed, wrong map cells out of 900, distance from
the X, wall contacts, time) and writes `sim_<name>.svg` and `sim_<name>.html`. Open the
`.html` in a browser and press Play to watch the run.

**Always test a change in the simulator before trying it on the robot.**

## How well it does now (simulator, 30 random arenas)

| Obstacles at least... | Laps completed | Perfect maps | Average wrong cells (of 900) | Wall contacts |
|---|---|---|---|---|
| 300 mm apart (`--gap 3`) | 9 / 30 | 7 / 30 | 9.4 | 16 |
| 800 mm apart (`--gap 8`) | 14 / 30 | 7 / 30 | 12.6 | 9 |

Completed laps finish about 5-20 mm from the X. Most failures are an obstacle in a corner
square, two obstacles close together (zig-zags), or an obstacle next to the start spot.
These are good things to improve. Run `./build.sh batch 30` before and after a change to
see whether it really helped.

## Known issues to fix

- **Robot length.** The robot this was built on is 210 mm long. The rules allow at most
  200 mm (Robot Specification 1.1). After shortening it, re-measure the positions the code
  uses: `AXLE_X_FROM_CENTER`, `TOF_MOUNT_X/Y`, `IR_X_FROM_CENTER` (see `CONFIG_GUIDE.md`).
- **Motor power resets the ESP32.** If the ESP32 restarts as soon as the motors run, add a
  470-1000 uF (25 V) capacitor plus a 0.1 uF ceramic across the motor driver's VM and GND,
  a 0.1 uF ceramic across each motor, and power the ESP32 from a 5 V buck converter on the
  robot's battery.
- **Values marked `(MEASURE)` in `config.h` are estimates.** Calibrate them; see
  `CONFIG_GUIDE.md`.
- **Inner square fallback.** If the robot never measured a face of the inner square, it
  fills that face from the arena dimensions (`INNER_FALLBACK_TO_SPEC`). Check with the
  organisers that this is allowed; otherwise set it to `false`.
