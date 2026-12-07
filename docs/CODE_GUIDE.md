# How the code works

This explains the robot code in `firmware/TerraIncognita_final/`, from the big picture down
to the individual files. Read it with the code open beside you.

## 1. The task, and the plan

The arena is a 3 m x 3 m square with a 1.4 m square block in the middle, leaving an
**800 mm wide corridor** all the way round. Obstacles are 400 x 100 mm, stand on a wall, and
stick out at right angles from it. The robot must:

1. drive **one lap** of the corridor,
2. build a **30 x 30 grid map** (100 mm cells): which cells are wall, which are free,
3. stop as close as possible to the **X** it started on,

all within 5 minutes.

The whole job runs on the ESP32. The laptop only displays the finished map.

**The key idea: two lanes.** An obstacle 400 mm long in an 800 mm corridor can only block
*half* the corridor:

```
 outer wall
 |##########|          obstacle on the outer wall fills c = 0..400 -> use the INNER lane
 |   outer lane  (c = 230)
 |          |
 |   inner lane  (c = 570)
 |##########|          obstacle on the inner square fills c = 400..800 -> use the OUTER lane
 inner square
```

So the robot normally drives in the **outer lane**, 230 mm from the outer wall. When the
front sensors see an obstacle ahead, it moves to the other lane with a **45 degree
dog-leg**: turn 45 degrees, drive diagonally, turn back. Then it carries on.

## 2. Coordinates

- **World frame.** Origin in the corner at the start spot, x and y along the two walls, in
  mm. The start spot is therefore always bottom-left on the map. The X is at (150, 150).
- **Robot pose** `g_pose = (x, y, th)`. Tracked at the **midpoint of the rear axle** (the
  point the robot turns about), not the centre mark.
- **Body frame**, for sensor positions: origin at the centre mark on top of the robot,
  +X forward, +Y left.
- **Leg frame.** Each side of the lap is a *leg*. Within a leg:
  - `s` is the distance along the leg, measured from the wall behind;
  - `c` is the distance from the outer wall.

  Everything about lanes, corners and obstacles is easiest in `(s, c)`. `legS()`, `legC()`
  and `legToWorld()` in `pose.cpp` convert between the two frames.
- **Lap direction.** `g_lapDir = +1` is anticlockwise: the outer wall is on the robot's
  right and it turns left at corners. `-1` is clockwise. It is chosen at the start from
  which side ToF sees a wall close by.

## 3. One lap, step by step (`lapBody()` in `nav.cpp`)

```
power on -> 3 s wait -> runLap()
  detect lap direction (which side wall is close)
  for each of the 4 legs:
     (after a corner) move from the corridor centre to the outer lane
     drive along the leg in the current lane up to the corner square
        obstacle ahead?   -> switch lane (45 degree dog-leg), continue
     square up to the end wall with the two front ToFs   (fixes the heading)
     turn 90 degrees
  final approach:
     go to the outer lane, steer to 150 mm from the wall, square up,
     creep forward until the front ToFs say the centre mark is over the X
  finalise the map, save it to flash, send it over USB
```

**Obstacle or end wall?** While driving a leg, the code knows how far away the end wall
should be. A front reading counts as an obstacle when both are true:
- it is closer than `OBST_TRIGGER_MM` (380 mm);
- it is at least `OBST_WALL_MARGIN` (150 mm) shorter than the expected wall distance.

A reading that matches the expected distance is just the end wall.

**Safety stops.**
- Emergency stop if something unexpected is closer than `EMERGENCY_STOP_MM`.
- The whole run stops itself at 4 min 40 s (`RUN_TIMEOUT_MS`).
- A move that takes far longer than expected ends as `STUCK`.

## 4. Knowing where it is (localisation)

The encoders give **odometry**: from how far each wheel turned, `odomUpdate()` works out the
new position and heading. Odometry drifts, so four sensors keep correcting it:

| Correction | Where in the code | What it fixes |
|---|---|---|
| Side ToF on the outer wall | `tofProcess()` | distance from the wall (`c`). The slope of several readings also gives the heading (`headingFitAdd()`). |
| Front ToFs on the end wall | `tofProcess()` | position along the leg (`s`) |
| Square-up at each corner | `squareUp()` | turns until both front ToFs read the same, then the heading is known exactly |
| IR line sensors | `irUpdate()` | the black grid lines are exactly 100 mm apart. When the IR array crosses one, `s` is snapped onto that line. |

Each correction is only accepted when it makes sense. For example, a side reading counts
only if it lands within 60 mm of where the wall should be; otherwise it's probably an
obstacle.

## 5. Building the map (`gridmap.cpp`)

**While driving**, every ToF reading is a ray from the sensor:
- the cell where the beam stopped gets a **hit**;
- the cells it passed through get a **miss** (seen free).

No mapping is done while turning in place, because the heading is least certain then. The
inner-side ToF also records where it sees the inner square's faces.

**After the lap**, `mapFinalize()` turns the hit and miss counts into the final map:
1. **Outer walls** are not cells; the map is the 30 x 30 inside.
2. **Inner square.** It is filled between the faces the robot measured (the median of the
   samples, rounded to whole cells). A face that was never measured falls back to the arena
   dimensions if `INNER_FALLBACK_TO_SPEC` is `true`.
3. **Obstacles.** Every possible 4 x 1 strip standing on a wall is scored: 3 per hit, minus
   1 per miss. Strips whose cells were often seen free are rejected. The best strips are
   accepted first. A strip is skipped if it overlaps one already accepted or sits within 2
   cells of it, because that is usually the sensor cone smearing one obstacle, not a second.
4. **The start spot** is always free (an arena rule).

The map is saved to flash (`mapSave()`) and sent as text:

```
MAP 30 30
000000000000000000000000000000      <- 30 rows, top row first, '1' = wall
...
END <checksum>
```

`map_viewer/show_map.py` asks for this frame with `MAP?` and draws it.

## 6. Driving (`nav.cpp`)

The control works in layers, from wheels up to the lap:

1. **Wheel speed** (`speedUpdate()`, every 20 ms): a feed-forward plus PI controller per
   wheel turns a target speed in mm/s into a PWM value.
2. **Primitives**, each returning a `MoveResult` (`DONE`, `OBSTACLE`, `EMERGENCY`, `STUCK`, ...):
   - `rotateTo(heading)`: turn in place;
   - `driveDist(mm)`: drive straight;
   - `driveAlong(leg, s, lane)`: drive a leg holding a lane, watching for obstacles;
   - `laneChange()`: the 45 degree dog-leg;
   - `squareUp()`: face a wall squarely;
   - `creepToFront()`: inch forward to a given front reading.
3. **The lap** (`lapBody()`): the sequence in section 3.

**`tick()`** is called constantly inside every loop. It:
- reads the sensors,
- updates odometry and the wheel controllers,
- applies the corrections,
- feeds the map,
- watches for an `x` on USB (abort) and for the run timeout.

Nothing blocks for long without calling `tick()`.

## 7. Files

| File | What it does |
|---|---|
| `config.h` | **every** tunable number: pins, sizes, speeds, gains, thresholds. See `CONFIG_GUIDE.md`. |
| `TerraIncognita_final.ino` | `setup()` and `loop()`: start-up, the automatic start, the USB test commands |
| `hw.h / hw.cpp` | hardware only: motor PWM, encoders (ESP32 hardware pulse counters), the ToF sensors through the I2C multiplexer, the IR array |
| `pose.h / pose.cpp` | the pose, odometry, body / world / leg frame conversions, sensor positions in the world |
| `nav.h / nav.cpp` | wheel speed control, sensor corrections, motion primitives, the lap |
| `gridmap.h / gridmap.cpp` | hit and miss grid, final map, flash storage, map output |
| `pilink.h / pilink.cpp` | optional serial link to a Raspberry Pi display (UART2, pins 16/17). Unused when the map is shown from a laptop over USB. |

## 8. USB test commands

Open the Serial Monitor at 115200 baud and press Enter within 3 s of a reset (cancels the
automatic start). Then:

| Command | Use |
|---|---|
| `help` | list all commands |
| `tof` | ToF readings for 5 s. Cover one sensor to check which is which. |
| `ir` | IR pattern for 5 s. Move it over a black line. |
| `enc` | encoder counts for 15 s. Turn a wheel by hand. |
| `pose` | current position estimate |
| `pwm <l> <r> <ms>` | raw motor power, -255..255 (check wiring and direction) |
| `spd <mm/s> <ms>` | both wheels at a speed, using the speed controller |
| `fwd <mm>` | drive straight |
| `rot <deg>` | turn in place (+ = left) |
| `sq` | square up to the wall in front |
| `straight <mm>` | drive one leg from the start with mapping (tuning) |
| `run` | full lap |
| `map` | print the stored map |
| `ev` | print the raw hit/miss evidence |
| `erase` | delete the stored map |
| `x` | stop the current movement |

## 9. The simulator (`sim/`)

The simulator builds the real `nav.cpp`, `pose.cpp` and `gridmap.cpp` with a **fake
`hw.cpp`** (`sim/sim_hw.cpp`). That file models the motors, the encoders, the ToF sensors
(including their 25 degree cone) and the IR lines inside a virtual arena. The robot's logic
cannot tell the difference, so a change that works in the simulator is a good first sign.

The simulated robot has deliberate faults, set in `sim/sim.h`:
- wheels 1% and 0.5% off size, and the track 3 mm off;
- 1% wheel slip;
- 3% ToF noise and 1% failed readings;
- placement error on the X.

Random arenas follow the rules: obstacles on whole cells, at right angles to a wall.

Useful options:
- `--layout example`: the fixed example arena.
- `--seed N`: a random arena.
- `--obstacles N`: how many obstacles in a random arena.
- `--gap N`: the minimum cells between obstacles.
- `--ideal`: no faults.
- `SIMDBG=1 ./terra_sim ...`: print the true and estimated pose every 250 ms.
