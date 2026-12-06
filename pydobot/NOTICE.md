# NOTICE — modified `pydobot`

This directory contains a **modified copy** of the `pydobot` library, vendored
into this repository so the lab scripts run without installing anything from
PyPI.

## Origin

| | |
|---|---|
| Upstream project | `pydobot2` 0.1.0 — https://github.com/zdenekm/pydobot |
| Original project | https://github.com/luismesas/pydobot |
| License | MIT (see `LICENSE.txt` in this directory) |
| Copyright | 2017 Luis Mesas |

The MIT license permits modification and redistribution provided the copyright
notice and license text are kept. `LICENSE.txt` is the unmodified upstream
license and must stay with these files.

## Why the stock library cannot be used

`get_pose()` was changed to return the raw protocol `Message` instead of the
upstream `Pose` named tuple. The lab scripts depend on that raw response, and
they also call helper methods (`pose()`, `move_to_J()`, `move_to_L()`) that do
not exist upstream. Installing `pydobot` or `pydobot2` from PyPI will therefore
break the scripts in this repository.

## Changes from upstream

All changes are in `dobot.py`. Every other file is byte-identical to
`pydobot2` 0.1.0.

1. **Import fix.** `from _collections import deque` → `from collections import
   deque`. The upstream private-module import fails on current CPython
   versions.

2. **Motion parameters lowered** in `__init__`, for safer movement on the lab
   units:
   - `_set_ptp_coordinate_params`: velocity and acceleration 200 → 150
   - `_set_ptp_jump_params`: jump height 10 → 20 (33 is the maximum)

3. **`get_pose()` signature changed (breaking).** It now stores the eight pose
   values on the instance (`self.x`, `self.y`, `self.z`, `self.r`, `self.j1` …
   `self.j4`), prints them, and returns the raw `Message` response rather than
   a `Pose` named tuple.

4. **`pose()` added.** Calls `get_pose()` and returns the eight values as a
   plain tuple `(x, y, z, r, j1, j2, j3, j4)`.

5. **`move_to_J(x, y, z, r)` added.** Point-to-point move in `JUMP_XYZ` mode —
   lifts, travels, lowers. Use it to clear obstacles between pick and place.

6. **`move_to_L(x, y, z, r=0.)` added.** Point-to-point move in `MOVL_XYZ`
   mode — straight line in Cartesian space.

Modifications by Inthat Soonthornsap (RE13), 2024.
