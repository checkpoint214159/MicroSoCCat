# Architecture

```
hardware/stl ─┐
              ├─ tools/sync_sim.py ──> soccat_rl (MJCF, envs, PPO) ──> ONNX + manifest ──> policies/
robot.yaml ───┘                                                                     │
      │                                                                             ├──> runtime/ (robot)
      └───────────────> runtime/config (joint map) <── tools/calibrate (offsets)    └──> web/ (browser sim)
```

Three contracts hold this together. Anything that crosses a folder boundary goes through one of them.

## 1. Robot description (`robot.yaml`)

Joint names, servo IDs, axis directions, limits, link meshes, masses and named poses. Read by the MJCF builder, the runtime joint map, the servo setup tool and the web sim. Joint index everywhere (sim, policy, runtime) is servo ID - 1.

## 2. Policy contract (`policies/`)

Each exported policy carries a manifest with: observation layout and size, action layout and scaling, control rate, default pose, command slots and their ranges, and provenance (training run, checkpoint, robot.yaml model version). Format follows Microduck's `docs/policy-manifest.md` (schema 2), extended for 16 joints. One observation layout is shared by every SoCCat policy so the runtime can hot-swap them.

## 3. Per-robot calibration (`runtime/config/<robot>.yaml`)

Servo zero offsets, IMU mounting, measured masses. Belongs to one physical build. Never copied into the sim; the sim randomises around nominal values instead.

## Remarks

- Open decision: runtime base. Pollen's `microduck` runtime (Rust, Rockchip RK3566) vs `Open_Duck_Mini_Runtime` (Python, Pi Zero 2W). The v0.1 layout assumes a Pi Zero 2W; confirm against the purchased board before forking either. See `docs/decisions.md`.
