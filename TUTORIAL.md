# How the code works

This is the Part-09 code from the "Line Follower Robot Coding Tutorial" YouTube series: the 8-sensor PID line follower, now with an SSD1306 OLED screen and a 3-button menu replacing the plain button-only control used in Parts 07–08.

## Pins
| Role | Pin |
|---|---|
| Motor direction (right fwd/back, left fwd/back) | A2 / 4, 5 / 6 |
| Motor speed (PWM) | 3 (right), 9 (left) |
| Multiplexer select (S0–S3) | 11, 10, 8, 7 |
| Multiplexer shared analog pin | A7 |
| OLED | I2C (SDA→A4, SCL→A5), via `U8glib` |

## Reading the sensors — `read_sensor.ino`
`selectChannel(i)` sets the 4 multiplexer select pins to the binary form of `i` (0–7), routing one physical IR sensor at a time through to the shared analog pin. Its value is compared to a per-sensor `Reference_ADC[i]` (from calibration) to get a 1/0 "on line" reading (`inverseON` flips this for inverted tracks). `sensorWight` (a weighted sum using `WeightValue` 10→80 left-to-right) and `sumOnSensor` (how many sensors see the line) together locate the line's position.

## The PID loop — `PID_Controller.ino`
- `line_position = sensorWight / sumOnSensor`
- `error = center_position (45) - line_position`, `derivative = error - previous_error`
- Each motor speed = `base_speed ± (error*kp + derivative*kd)`.

## Sharp turns — `Turns.ino`
`turnLeft`/`turnRight` spin the two motors in opposite directions until a specific off-center sensor detects the line again, for junctions the PID loop alone can't steer through. `distance()` functions drive for a timed duration to cover a fixed measured distance.

## Calibration — `SensorCalibration.ino`
Four alternating left/right spin sweeps record each sensor's highest/lowest seen value; the midpoint becomes that sensor's `Reference_ADC`, stored in EEPROM (`LoadCalibration()` restores it on boot, so you don't need to recalibrate after every power cycle).

## The OLED menu — `menu.ino` + `function_button.ino`
Up/Down buttons move between menu items (Line Follow, Calibration, Analog Value, Digital Value, Motor Test); Select launches the highlighted one. `function_button.ino`'s `button()` helper debounces each press so a single press only triggers an action once.

## Using it
1. Open the **Calibration** menu item first on your own track/lighting before using Line Follow.
2. Tune `base_speed`, `kp`, `kd` near the top of the main `.ino` file to adjust how aggressively the robot corrects.

Needs the `U8glib` library installed in the Arduino IDE.
