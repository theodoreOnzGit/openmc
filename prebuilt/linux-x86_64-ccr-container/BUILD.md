# OpenMC v0.16.0 (617d35a), built in a Claude Code cloud container

Built 2026-12-19 as the code-to-code reference for `outram-mc-libs` in
`outram-park-backend` (gh:#2150 bank, k-estimator and track parity).

- Source: this repository at `617d35a` (OpenMC v0.16.0)
- CMAKE_BUILD_TYPE=Release; OPENMC_USE_OPENMP=ON; MPI, DAGMC, libMesh, UWUW off
- Compiler: g++ (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0
- OS: Ubuntu 24.04 (Linux 6.18, x86_64), Claude Code cloud container
- Runtime dependencies (system packages, not included): libhdf5_serial.so.103,
  libhdf5_serial_hl.so.100, libpng16, libgomp. `fmt` and `pugixml` are linked in.

Files: `libopenmc.so` and the `openmc` executable, which links against it
(set `LD_LIBRARY_PATH` to this folder).
