# How to change `config.h`

Every number the robot uses is in `firmware/TerraIncognita_final/config.h`: pins, sizes,
speeds, controller gains and thresholds. You should not need to edit any other file to
calibrate or tune the robot.

## The rules of thumb

1. **Change one thing at a time.** Upload, test, write down the result.
2. **Keep a log** of what you changed, from what, to what, and what happened.
3. **Use the simulator for logic and tuning changes** (`cd sim && ./build.sh batch 30`).
   It uses the same `config.h`. Calibration values (pins, signs, wheel size) only matter
   on the real robot.
4. Units are **mm, mm/s, degrees and milliseconds** unless the comment says otherwise.
5. The comment tags tell you what each value needs:
   - `(MEASURE)`: an estimate. Measure it on your robot.
   - `(VERIFY)`: a guess about wiring or direction. Check it with a test command.
   - `(TUNE)`: a gain or threshold. Adjust it during practice.
   - `info only`: not used by the code.

To test on the bench, open the Serial Monitor at 115200 baud and press Enter within 3 s of
a reset. This cancels the automatic start. **Lift the wheels** for motor tests.

## Step 1: wiring and directions (do this first)

| Setting | How to check | How to fix |
|---|---|---|
| `PIN_...` | compare with your wiring | set the GPIO numbers. **Avoid GPIO 6–11** (flash). **GPIO 34–39 are input-only.** **GPIO 0, 2, 5, 12, 15 affect booting:** GPIO12 pulled high at power-on stops uploads. |
| `TOF_MUX_CH` | `tof`, then cover one sensor with your hand. Its reading should drop. | the order is front-left, front-right, left, right. Put each sensor's multiplexer channel (0–7) in its place. |
| `MOTOR1_IS_LEFT` | `pwm 120 0 1000`: the **left** wheel should turn | flip `true`/`false` |
| `MOTOR1_FWD_SIGN`, `MOTOR2_FWD_SIGN` | `pwm 120 120 1000`: both wheels should turn **forwards** | change `+1` to `-1` (or back) for the wheel going backwards |
| `ENC1_SIGN`, `ENC2_SIGN` | `enc`, then turn each wheel forwards by hand: its count must **go up** | change `+1` to `-1` for a count that goes down |
| `IR_BLACK_LEVEL` | `ir`, then hold the robot over a black line: those sensors should show `#` | swap `HIGH` and `LOW` if it shows `#` on white |

## Step 2: measure the robot

Measure these from the **centre mark** on top of the robot: +X forward, +Y to the left.

| Setting | What it is | How to measure |
|---|---|---|
| `AXLE_X_FROM_CENTER` | rear axle position | tape measure, centre mark to the wheel axle. Negative = behind the mark. |
| `TOF_MOUNT_X`, `TOF_MOUNT_Y` | the face of each ToF | tape measure. The front sensors are about +105 mm forward and ±38.5 mm sideways. |
| `TOF_MOUNT_DEG` | which way each ToF points | 0 = forward, 90 = left, -90 = right |
| `IR_X_FROM_CENTER` | the IR sensors | tape measure along X |
| `COUNTS_PER_WHEEL_REV` | encoder counts per wheel turn | `enc`, mark the wheel, turn it **10 full turns** by hand, then divide the count by 10 |
| `WHEEL_DIAMETER_MM` | the effective wheel size | on the floor, `fwd 1000`, then measure how far it really went. New value = old × actual ÷ 1000. |
| `TRACK_WIDTH_MM` | distance between the two wheels' contact points | mark the robot's heading on the floor, then `rot 180` twice (one command turns at most 180°). Measure the total it really turned, e.g. 372°. New value = old × 360 ÷ actual. (It turned too far → make it smaller.) |
| `PWM_DEADBAND` | lowest PWM that moves the wheel | `pwm 20 20 1000`, then 25, 30, ... until the wheels just turn |
| `WHEEL_MAX_SPEED` | top speed at full power, on the floor | `pwm 255 255 1000`, measure the distance in mm. That number is mm/s. |
| `TOF_OFFSET_MM` | fixed error of each ToF | hold a flat board exactly 200 mm from the sensor, read `tof`. Offset = 200 − reading. |

Repeat `fwd 1000` and the two `rot 180` turns after changing a value. Aim for about ±10 mm and ±2 degrees.

## Step 3: tune the driving

| Setting | What it does | If you see this... | ...try this |
|---|---|---|---|
| `CRUISE_SPEED` | normal driving speed | lap too slow / bumps into things | raise it a little at a time / lower it |
| `SPD_KP`, `SPD_KI` | wheel speed controller | wheel speed oscillates or jerks / responds too slowly | lower / raise |
| `HEAD_KP` | how hard it holds its heading | wobbles left-right / drifts off line | lower / raise |
| `LAT_KP_DEG_PER_MM`, `MAX_STEER_DEG` | steering back into the lane | swings across the lane / slow to return | lower / raise |
| `ROT_KP`, `ROT_MAX_WHEEL`, `ROT_TOL_DEG` | turning in place | overshoots turns / slow turns | lower `ROT_KP` or `ROT_MAX_WHEEL` / raise them |
| `LANE_OUTER_C`, `LANE_INNER_C` | lane positions, mm from the outer wall to the robot's centre line | scrapes the wall / scrapes the inner square or obstacle tips | move the lane away from what it touches. Obstacle tips are at 400. |
| `OBST_TRIGGER_MM` | how far ahead an obstacle makes it change lane | hits obstacles while changing lane / changes lane too early | raise / lower |
| `EMERGENCY_STOP_MM` | stop if something is this close | | only lower it if you know why |
| `LANE_CHANGE_ANGLE_DEG` | angle of the dog-leg | | 45 tested best. 90 was tried and was worse. |
| `RUN_TIMEOUT_MS` | stops the run before the 5-minute limit | | leave some margin below 300000 |

## Step 4: localisation and mapping (advanced)

Only change these if the simulator or test runs show a specific problem.

- **`SIDE_WALL_GAIN`, `HEAD_FIT_GAIN`, `FRONT_WALL_GAIN`, `IR_SNAP_GAIN`**: how strongly each
  sensor corrects the position estimate, from 0 (ignored) to 1 (trusted fully).
  - Higher values make the robot follow its sensors and jump on noisy readings.
  - Lower values make it follow its odometry and drift.
- **`SIDE_WALL_ACCEPT_MM`, `FRONT_WALL_ACCEPT_MM`, `IR_SNAP_MAX_MM`**: how far from the
  expected value a reading may be and still be used for a correction.
  - Too small: real readings get thrown away.
  - Too large: obstacles get mistaken for walls.
- **`MAP_ACCEPT_SCORE`, `MAP_MIN_HITS`**: how much evidence an obstacle needs.
  - Raise them if the map shows obstacles that aren't there.
  - Lower them if it misses real ones.
- **`MAP_VETO_MISSES`, `MAP_VETO_RATIO`**: when "seen free" evidence cancels an obstacle.
- **`MAP_MIN_OBST_GAP_CELLS`**: no second obstacle this close to an accepted one. This
  removes ghost copies next to real obstacles.
- **`MAP_WALL_IGNORE_MM`**: hits this close to an outer wall count as the wall itself.
- **`INNER_FALLBACK_TO_SPEC`**: fill an unmeasured inner-square face from the arena size.
  Check with the organisers that this is allowed.

## Step 5: start and safety settings

| Setting | Meaning |
|---|---|
| `AUTO_START` | `true`: the lap starts by itself after power-on (competition). `false`: wait for `run` over USB (bench). |
| `AUTO_START_DELAY_MS` | wait after power-on before driving |
| `MAP_SAVE_MIN_TRAVEL_MM` | if the robot moved less than this (motors off?) and a map is already saved, the saved map is kept. Any real run replaces it, even a short failed one. |
| `AUTO_DETECT_LAP_DIR`, `LAP_DIR_DEFAULT` | pick the lap direction from the side ToFs, or force one |
| `I2C_FREQ_HZ` | 100 kHz is reliable with long sensor wires. 400 kHz was not. |
| `TOF_INIT_TRIES` | retries (with a sensor reset) if a ToF fails at start-up |

## Do not change (arena rules)

These come from the Arena Specification. Leave them alone unless the rules change:
- `ARENA_MM`, `CELL_MM`, `GRID_N`, `PATH_WIDTH_MM`;
- `START_SPOT_MM`, `START_CENTER_MM`, `OBSTACLE_LEN_CELLS`;
- `INNER_FACE_NOMINAL_C`, `LINE_HALF_WIDTH_MM`.

Values computed from other values (`MM_PER_COUNT`, `SPD_KFF`, `CORNER_TURN_S`, `FINAL_*`,
`FRONT_TOF_SPACING`) update themselves.
