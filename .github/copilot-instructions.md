# SpiderBot Copilot Instructions

## Project Overview
SpiderBot is a MuJoCo-based robotics simulation project. The simulation is defined via MuJoCo's XML (MJCF) format and driven through the `mujoco` Python bindings.

## Environment Setup
Use the local venv:
```bash
source venv/bin/activate
python src/main.py
```

## Key Dependencies
- `mujoco 3.5.0` — physics engine; models are defined in MJCF XML strings or files
- `numpy` — array manipulation for simulation state (`data.qpos`, `data.qvel`, `data.ctrl`)
- `matplotlib` / `mediapy` — rendering and visualization
- `glfw` / `PyOpenGL` — interactive viewer support

## Architecture
All source lives in `src/`. The core loop pattern is:
1. Define robot/world in MJCF XML → `mujoco.MjModel.from_xml_string(xml)` (or `from_xml_path`)
2. Create `mujoco.MjData(model)` to hold simulation state
3. Step the simulation with `mujoco.mj_step(model, data)` or compute forward kinematics with `mujoco.mj_forward(model, data)`
4. Render via `mujoco.Renderer` (offscreen) or `mujoco.viewer` (interactive)

## MuJoCo Conventions
- MJCF XML uses `<worldbody>` for geometry, `<actuator>` for motors, `<sensor>` for observations
- `data.ctrl` sets actuator inputs (length = `model.nu`)
- `data.qpos` / `data.qvel` are the full generalized position/velocity state
- `model.body_pos`, `model.geom_pos`, etc. are arrays indexed by body/geom ID; use `mujoco.mj_name2id(model, mujoco.mjtObj.mjOBJ_BODY, "name")` to look up IDs by name
