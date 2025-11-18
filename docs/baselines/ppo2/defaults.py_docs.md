# Documentation: defaults.py

## File Metadata

- **File Path**: `baselines/ppo2/defaults.py`
- **File Size**: 518 bytes
- **Lines of Code**: 26
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.626934

---

## Original Source Code

```python
def mujoco():
    return dict(
        nsteps=2048,
        nminibatches=32,
        lam=0.95,
        gamma=0.99,
        noptepochs=10,
        log_interval=1,
        ent_coef=0.0,
        lr=lambda f: 3e-4 * f,
        cliprange=0.2,
        value_network='copy'
    )

def atari():
    return dict(
        nsteps=128, nminibatches=4,
        lam=0.95, gamma=0.99, noptepochs=4, log_interval=1,
        ent_coef=.01,
        lr=lambda f : f * 2.5e-4,
        cliprange=0.1,
    )

def retro():
    return atari()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ppo2/defaults.py`

This file (defaults.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 3
- Import statements: 0

---

## Dependencies and Imports

No explicit dependencies detected.

---

## Key Components

**Function `mujoco()`**

**Function `atari()`**

**Function `retro()`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [test_microbatches.py](../test_microbatches.py_docs.md)
- [README.md](../README.md_docs.md)
- [microbatched_model.py](../microbatched_model.py_docs.md)
- [ppo2.py](../ppo2.py_docs.md)
- [model.py](../model.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.921527Z
**Generator**: World's Best Repo Book Generator v1.0.0
