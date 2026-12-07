# UNICORN Racing fork

Branch `unicorn` = upstream `f1tenth/range_libc` `humble-devel` at f55480a, plus the changes the UNICORN racing stack
(HMCL-UNIST/unicorn-racing-stack, `race_utils/raycaster/range_libc`) made while it vendored this library:

- Python wrapper with **pybind11** (`pywrapper/range_libc_pybind.cpp`, `pyproject.toml`, `setup.py`) instead of Cython.
  `pywrapper/RangeLibc.pyx` stays in the tree but is no longer built. `PyOMap(path, scale)` takes the path as `str` (the Cython wrapper took `bytes`); `PyOMap(occupancy_array)` and `PyOMap(OccupancyGrid msg)` as before.
- The stack built it with pip, not colcon (it had a `COLCON_IGNORE`; not added here).

Build the Python module (CPU methods): `cd pywrapper && pip install .`. The GPU method (`rmgpu`) needs a separate CUDA build (`pywrapper/setup.py` header).

## Fixes taken from kctess5/range_libc (2026-12-07)

The original author cleaned up the library on 2026-12-05/06. Taken here, as cherry-picks:

- `cb252c4` Clamp CDDT ranges to max_range (kctess5#11). Before: with max_range 200 px (10 m at 5 cm), 2362 of 20000
  random rays on `maps/synthetic.map.png` came back above max_range (up to 958). After: 0.
- `b3f2f81` A CDDT ray that starts inside an obstacle returns 0, like Bresenham (only `includes/RangeLib.h`; its
  `pywrapper/test.py` rewrite is not taken).

Not taken: kctess5#6 (non-square ndarray maps) is a bug of the Cython wrapper; the pybind11 wrapper here gives the same
ranges for a 60x140 map and the same map padded to 140x140. The Python 3 / packaging / CUDA build changes of the
"Facelift" (kctess5#18) target the Cython wrapper and CMake build, which this branch replaced with pybind11.

License: `license.txt`, Apache-2.0 notice (Copyright 2017 Corey H. Walsh), unchanged and the same as upstream. Upstream
has no full Apache text file, which is why GitHub shows no license.
