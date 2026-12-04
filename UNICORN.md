# UNICORN Racing fork

Branch `unicorn` = upstream `f1tenth/range_libc` `humble-devel` at f55480a, plus the changes the UNICORN racing stack
(HMCL-UNIST/unicorn-racing-stack, `race_utils/raycaster/range_libc`) made while it vendored this library:

- Python wrapper with **pybind11** (`pywrapper/range_libc_pybind.cpp`, `pyproject.toml`, `setup.py`) instead of Cython.
  `pywrapper/RangeLibc.pyx` stays in the tree but is no longer built. `PyOMap(path, scale)` takes the path as `str` (the Cython wrapper took `bytes`); `PyOMap(occupancy_array)` and `PyOMap(OccupancyGrid msg)` as before.
- The stack built it with pip, not colcon (it had a `COLCON_IGNORE`; not added here).

Build the Python module (CPU methods): `cd pywrapper && pip install .`. The GPU method (`rmgpu`) needs a separate CUDA build (`pywrapper/setup.py` header).
