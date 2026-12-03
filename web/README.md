# Web simulator

A browser sandbox where anyone can drive SoCCat with a keyboard or gamepad, deployed as a Hugging Face Space. Modelled on Pollen's [Microduck Sandbox](https://huggingface.co/spaces/pollen-robotics/microduck-simulator).

This needs code. A Space only hosts it: Pollen's is a Docker Space that builds a static Vite app and serves it with nginx on port 8080. Everything runs client-side, so there is no backend to operate.

## How Pollen's works (and what we reuse)

| Piece | Microduck Sandbox | SoCCat |
|---|---|---|
| Physics | MuJoCo compiled to WebAssembly (`@mujoco/mujoco`) | Same, loading `robot_soccat.xml` |
| Policy | onnxruntime-web at 50 Hz, 61D obs, 14 targets | Same, with SoCCat's obs layout and 16 targets |
| Rendering | three.js rig from `kinematics.json` + decimated STLs, driven by `qpos` | Same, `kinematics.json` exported from `robot.yaml` |
| UI | Vite + React + MUI, react-three-fiber, zustand | Reuse |
| Deploy | Dockerfile: node build, gzip, nginx-unprivileged :8080 | Reuse |

Their code is Apache 2.0, so the plan is to fork the Space repo here rather than write from scratch.

## Plan

1. Fork `pollen-robotics/microduck-simulator` into `web/` (or as a submodule pointing at our own Space repo).
2. Add `tools/export_web.py`: from `robot.yaml` and `hardware/stl`, write `public/` assets: the MJCF, `kinematics.json`, decimated STLs.
3. Change the observation builder and joint count in `app/src/game/` to match the SoCCat policy manifest.
4. Drop in the first walking policy from `policies/`.
5. Create the Space (`sdk: docker`, `app_port: 8080`) and push.

## Remarks

- Blocked on a trained walking policy and a fixed observation layout. The model viewer part (steps 1-2) can start now.
- Meshes, GLBs and ONNX files go through Git LFS, as in Pollen's Space.
- HF Space repos are git remotes, so `web/` can be a submodule whose remote is the Space itself; pushing deploys.
