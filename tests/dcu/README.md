# DCU target tests

Lit-style tests for the Hygon DCU (gfx936) HIP target, following the
`tests/amdgpu` layout.

- `lit.cfg`: DCU target config (`TARGET-DCU` / `TARGET-GFX936`, detects the
  installed gfx arch via `rocminfo` or KFD topology, and expands `%target` /
  `%dcu_arch`).
- `codegen/`: compile-only checks using `choreo -es -t hip -arch=gfx936 ... | FileCheck`.
  These do not need DCU hardware.
- `end2end/`: `// REQUIRES: TARGET-DCU` tests that generate a work script,
  compile with DTK `hipcc`, and run on the DCU:
  `choreo -gs %target %dcu_arch %s | bash -s -- --execute | FileCheck --match-full-lines %s`.
  Skipped automatically when no DCU device is detected.
- `check/`: expected-diagnostic tests (e.g. the current group wavefront-32
  limitation vs gfx936 wavefront 64).

## Running

```bash
cd <repo>
source /opt/dtk/env.sh
export ROCM_HOME=/opt/dtk

# Requires FileCheck (CentOS 8: dnf install -y llvm -> /usr/bin/FileCheck)
./tests/lit.sh -j4 tests/dcu/
./tests/lit.sh tests/dcu/codegen/   # codegen only, works without DCU hardware
```

`choreo` must be built with gfx936 support (`lib/Target/AMDGPU/hip_target.cpp`).
