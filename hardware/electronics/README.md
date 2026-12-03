# Electronics

## Servo bus

16 x Dynamixel XL330-M288-T, daisy-chained TTL, Protocol 2.0. IDs and joints come from `robot.yaml`; this table is for wiring.

| ID | Joint | ID | Joint |
|---|---|---|---|
| 1 | left_hip_yaw | 9 | right_knee |
| 2 | left_hip_roll | 10 | right_ankle |
| 3 | left_hip_pitch | 11 | neck_yaw |
| 4 | left_knee | 12 | head_pitch |
| 5 | left_ankle | 13 | left_shoulder_pitch |
| 6 | right_hip_yaw | 14 | left_shoulder_roll |
| 7 | right_hip_roll | 15 | right_shoulder_pitch |
| 8 | right_hip_pitch | 16 | right_shoulder_roll |

## Remarks

- Compute, IMU and power follow the microduck-replica BOM. Record the actual board here once confirmed (it decides the runtime base).
- Planned: wiring diagram, chain order per limb, battery and charging via the USB tail.
