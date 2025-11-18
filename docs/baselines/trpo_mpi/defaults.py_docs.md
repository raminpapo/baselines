# Documentation: defaults.py

## File Metadata

- **File Path**: `baselines/trpo_mpi/defaults.py`
- **File Size**: 638 bytes
- **Lines of Code**: 31
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.628934

---

## Original Source Code

```python
from baselines.common.models import mlp, cnn_small


def atari():
    return dict(
        network = cnn_small(),
        timesteps_per_batch=512,
        max_kl=0.001,
        cg_iters=10,
        cg_damping=1e-3,
        gamma=0.98,
        lam=1.0,
        vf_iters=3,
        vf_stepsize=1e-4,
        entcoeff=0.00,
    )

def mujoco():
    return dict(
        network = mlp(num_hidden=32, num_layers=2),
        timesteps_per_batch=1024,
        max_kl=0.01,
        cg_iters=10,
        cg_damping=0.1,
        gamma=0.99,
        lam=0.98,
        vf_iters=5,
        vf_stepsize=1e-3,
        normalize_observations=True,
    )

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/trpo_mpi/defaults.py`

This file (defaults.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 2
- Import statements: 2

---

## Dependencies and Imports

- `baselines.common.models`
- `mlp`

---

## Key Components

**Function `atari()`**

**Function `mujoco()`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [trpo_mpi.py](../trpo_mpi.py_docs.md)
- [README.md](../README.md_docs.md)
- [__init__.py](../__init__.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.371583Z
**Generator**: World's Best Repo Book Generator v1.0.0
