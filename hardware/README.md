# Hardware

| Folder | Contents |
|---|---|
| `cad/` | STEP assemblies, layout script, motor layout PDF, Onshape link |
| `stl/` | Printable parts, mm, robot frame B, assembled position. The sim reads these through `tools/sync_sim.py` |
| `electronics/` | Wiring, servo bus, power, IMU board |

Current model: v0.8 STLs, v0.1 motor layout (`cad/soccat_motor_layout.pdf`).

## Exporting a new model version

1. Export every part as STL in assembled position, B frame, mm, one file per part, names as in `robot.yaml` `links:`.
2. Export the full assembly with servos at the zero pose as STEP into `cad/`.
3. Update joint points in `robot.yaml` if any axis moved, bump `model:`.
4. Run `uv run tools/sync_sim.py`.

## Remarks

- Onshape document: (add link)
- BOM: "Soccat proc" Google Sheet, following the microduck-replica BOM.
- Missing: `soccat_v0.8_assembled_zero_pose.step` (referenced by `stl/README.txt`).
