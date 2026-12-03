# Decision log

Newest first. One entry per decision: what, why, who, date.

| Date | Decision | Why | Status |
|---|---|---|---|
| 2026-12-03 | Umbrella repo with `soccat_rl` as a submodule fork of microduck_rl | Keeps upstream merges clean; non-training work lives outside the fork | Done |
| 2026-12-03 | `robot.yaml` at the root is the single robot description; sim gets a synced copy | Sim, runtime and tools must agree on joint order and signs | Done |
| 2026-12-03 | Joint index = servo ID - 1 (left leg, right leg, neck, left arm, right arm) | One ordering for sim, policy and bus | Done |
| 2026-12-03 | Web sim as a separate `web/` app, client-side MuJoCo WASM + onnxruntime-web, deployed as an HF Space | Same approach as Pollen's microduck-simulator; no server to run | Planned |
| - | Runtime base: microduck runtime vs Open_Duck_Mini_Runtime | Depends on the compute board actually bought | Open |
| - | Observation layout for SoCCat policies (16 joints, command block incl. arms) | Must be fixed before the first policy is trained | Open |
