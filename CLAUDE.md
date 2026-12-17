# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Webots simulation of **Cury**, a backdrivable leg prototype for bipedal robots driven by two
linear (ball-screw) actuators, from the IROS 2024 paper "Preliminary Result of Cury: A
Backdrivable Leg Design Using Linear Actuators". The leg sits on a test bench and can only
jump vertically. The repository contains the Webots world, the robot PROTO/URDF and a simple
Python jumping controller; there is no build step and no learning component.

## Layout

- `worlds/Cury.wbt` -- Webots R2024a world (5 ms basic time step) with the Cury robot
  already inlined (two closed kinematic chains closed with `SolidReference`), floor and
  background (`EXTERNPROTO`s pinned to a Webots commit on raw.githubusercontent.com).
  `worlds/meshes/*.STL` are the meshes.
- `protos/Cury.proto` -- the robot as a PROTO (converted with urdf2webots, manually edited
  for the closed chains); not needed by the world.
- `URDF/Cury.urdf` -- SolidWorks export (sw_urdf_exporter).
- `controllers/my_controller/my_controller.py` -- the robot controller: enables the hip and
  shank joint sensors, the two screw `LinearMotor`s (with force feedback) and their position
  sensors; records everything for 2 s of settling, then repeats a jumping trace of
  `period = [100, 4]` steps (100 steps = 0.5 s smooth sine crouch, 4 steps = 20 ms extension
  of both screws) and saves the 0-10 s record to `record.npy` (in the controller folder).
- `controllers/my_controller/plot.py` -- loads `record.npy`, keeps samples `[603:1019]`,
  converts screw force to torque (`F * pitch / (2*pi*eta)`, pitch 16 mm, eta 0.9), differentiates
  screw positions, and plots angles, torques, screw velocities and forces (`plt.show()`).
- `record.npy` / `record-back.npy` -- identical bundled recordings (1999 samples x 6 channels).

## Run (native)

Open `worlds/Cury.wbt` in Webots R2024a (or later; R2025a works) with Python 3 + numpy;
then `python3 controllers/my_controller/plot.py` (needs matplotlib).

## Docker (replication)

- `Dockerfile` -- `FROM cyberbotics/webots:R2025a-ubuntu22.04` (no R2024a image or .deb is
  published any more), adds numpy/matplotlib, copies the repo to `/opt/cury`, runs as user
  `cury`, and runs the demo once at build time so Webots caches the world's EXTERNPROTOs
  (the demo then also works with `--network none`).
- `docker/run_demo.py` (default `CMD`) -- copies worlds/protos/controllers to a work dir
  (`DEMO_OUTPUT_DIR` or a tempfile dir), appends the `jump_monitor` supervisor to the world
  copy, runs `webots --batch --mode=fast --no-rendering` under `xvfb-run`, then analyses the
  new `record.npy` with the upstream `plot.py` helpers (PNG figures), compares it with the
  bundled `record.npy`, counts jumps from the base height and prints `[demo] RESULT: PASS|FAIL`.
- `docker/jump_monitor/jump_monitor.py` -- supervisor that logs the robot base height to
  `base_height.csv` (`JUMP_MONITOR_CSV`) and quits Webots at `JUMP_MONITOR_STOP` (10.5 s).

```
docker build -t osrr/horychen__curylegwebotsimulation:demo .
docker run --rm --name osrr_cury -e NVIDIA_VISIBLE_DEVICES=void osrr/horychen__curylegwebotsimulation:demo
```

CPU only: Webots renders with Mesa llvmpipe under Xvfb; a 10 s simulation takes about 10 s.
