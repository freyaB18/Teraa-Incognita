# Context for AI assistants (Claude Code reads this file automatically)

This folder is a student team's code for the IPSC IT Fest 2026 "Terra Incognita" robotics
event. Students will ask you to explain, debug, calibrate or improve it. Read `README.md`,
`CODE_GUIDE.md` and `CONFIG_GUIDE.md` before making non-trivial changes. The official rules
are the PDFs in `rules/` and they override everything else.

## The task

- **Arena:** 3000 x 3000 mm, with a 1400 x 1400 mm inner square, which leaves an 800 mm
  corridor. Obstacles are 400 x 100 mm, on whole 100 mm cells, at right angles to a wall.
  The floor has black grid lines 100 mm apart and a green 300 x 300 mm start spot with an X.
- **What the robot must do:**
  - drive one lap autonomously;
  - build a 30 x 30 occupancy grid map;
  - finish as close as possible to the X;
  - do all of it within 5 minutes.
- After the run the map is shown on an HDMI monitor. Here a laptop runs
  `map_viewer/show_map.py`, which only displays what the robot sends.

## Rules you must not break when changing code

- **No pre-existing map** (Robot Specification 10.2). The map must come from sensor data
  gathered during the run. Arena dimensions may be used for navigation targets, but never
  hard-code obstacle positions or draw the map from known layouts.
- **No LIDAR** (Robot Specification 3.2). Single-point ToF sensors are allowed.
- **Fully autonomous** after the start (Rulebook 4.1). No movement commands may be sent
  during the run. The laptop must not do SLAM or control (Robot Specification 7.2).
- **A physical switch must start the robot** (Robot Specification 4.2). This robot uses its
  power switch: `AUTO_START` runs the lap `AUTO_START_DELAY_MS` after power-on.
- **The robot must fit in 200 x 200 x 200 mm** (Robot Specification 1.1).
- **The map shown must be the one generated during the run**, not edited (Rulebook 3.3).

## Hardware (see `config.h` for pins)

- **Controller:** ESP32 DevKit. Arduino framework, ESP32 core **3.x**, so use the
  `ledcAttach`/`ledcWrite` API and `driver/pulse_cnt.h`, not the old 2.x API.
- **Motors:** two N20 12 V motors with quadrature encoders, read by ESP32 hardware pulse
  counters (PCNT) at x4 decoding. 65 mm wheels, rear differential drive, front caster.
- **Motor driver:** TB6612FNG. PWMA and PWMB are tied to 3.3 V, so speed is PWM on IN1/IN2.
- **ToF sensors:** 4 x VL53L0X (front-left, front-right, left, right) behind a PCA9548A
  I2C multiplexer at 0x70. They all share address 0x29.
  - Pololu VL53L0X library.
  - Read without blocking: check the status register before reading.
  - The I2C bus runs at 100 kHz.
  - A sensor that fails init is soft-reset and retried. The sensors stay powered across an
    ESP32 reset.
- **IR array:** 5 sensors, used to detect the black grid lines.
- **GPIO cautions:**
  - GPIO 6–11 are flash; don't use them.
  - GPIO 34–39 are input-only.
  - GPIO 0, 2, 5, 12 and 15 are boot-strapping pins. GPIO12 held high at boot breaks
    flashing.

## Code map

| File | Role |
|---|---|
| `firmware/TerraIncognita_final/config.h` | **all** tunable values |
| `firmware/TerraIncognita_final/TerraIncognita_final.ino` | setup, auto-start, USB test commands |
| `firmware/TerraIncognita_final/hw.*` | the only hardware layer (motors, encoders, ToF, IR) |
| `firmware/TerraIncognita_final/pose.*` | odometry, world / body / leg frames |
| `firmware/TerraIncognita_final/nav.*` | speed control, sensor corrections, motion primitives, `lapBody()` |
| `firmware/TerraIncognita_final/gridmap.*` | hit/miss evidence grid, `mapFinalize()`, flash, map output |
| `firmware/TerraIncognita_final/pilink.*` | optional Raspberry Pi UART link (not used with the laptop) |
| `sim/` | PC simulator: real `nav/pose/gridmap` code plus a simulated `hw` (`sim_hw.cpp`) |
| `map_viewer/show_map.py` | pygame full-screen map display |

**Strategy:** two lanes, 230 mm and 570 mm from the outer wall. An obstacle can block only
one of them. When the front ToFs see an obstacle, the robot switches lane with a
45-degree dog-leg. At each corner it squares up to the wall with the two front ToFs, then
turns 90 degrees.

**Conventions:**
- World origin is the start corner; mm and radians internally.
- The pose is the midpoint of the rear axle.
- Leg frame: `s` along the leg, `c` from the outer wall.
- `g_lapDir`: +1 anticlockwise, -1 clockwise.

## How to work on this code

1. **Every tunable number goes in `config.h`** as a named `constexpr`, with a comment and
   units. No magic numbers in the logic files. This is a project rule.
2. **Never block.** Loops must call `tick()`. It reads the sensors, updates odometry and the
   speed control, applies the corrections, feeds the map, and handles the `x` abort and
   the run timeout. Don't use long `delay()` calls in navigation code.
3. **Keep `hw.h` as the only hardware boundary.** If you add or change a function in
   `hw.h`, also implement it in `sim/sim_hw.cpp`. If you add a `.cpp` file that the logic
   uses, add it to `sim/build.sh`.
4. **Test in the simulator before the robot:**
   ```
   cd sim && ./build.sh && ./terra_sim --layout example
   ./build.sh batch 30            # compare "laps completed", wrong cells, contacts, time
   ```
   - Report the before and after numbers from the same seeds.
   - One arena proves little; use the batch.
   - The `.html` replay shows the run.
5. **Then compile for the ESP32** (Arduino IDE, or
   `arduino-cli compile --fqbn esp32:esp32:esp32 firmware/TerraIncognita_final`).
6. **Keep log lines starting with `[`** (`[lap]`, `[nav]`, `[map]`). The simulator replay
   collects those lines.

## Safety (tell the student when it matters)

- **The robot drives 3 s after every power-on or reset, and uploading resets it.** Before
  any upload or reset, the wheels must be lifted, or the student must cancel by sending a
  byte on USB serial within 3 s. Never tell a student to upload with the robot on a table
  edge.
- **If the ESP32 resets whenever the motors run**, it is a power problem, not code. Advise
  capacitors on the motor supply and a separate 5 V buck converter for the ESP32.

## Known open points

- The robot this was built on is 210 mm long, over the 200 mm limit. Its geometry values in
  `config.h` must be re-measured after it is shortened.
- `INNER_FALLBACK_TO_SPEC` fills an unmeasured inner-square face from the arena size. Its
  compliance with Robot Specification 10.2 should be confirmed with the organisers.
- That a power switch counts as the start switch should be confirmed with the organisers.
- Values tagged `(MEASURE)` / `(VERIFY)` in `config.h` are estimates until calibrated.
