# Documentation: test_smoke.py

## File Metadata

- **File Path**: `baselines/ddpg/test_smoke.py`
- **File Size**: 413 bytes
- **Lines of Code**: 17
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.581934

---

## Original Source Code

```python
from baselines.common.tests.util import smoketest
def _run(argstr):
    smoketest('--alg=ddpg --env=Pendulum-v0 --num_timesteps=0 ' + argstr)

def test_popart():
    _run('--normalize_returns=True --popart=True')

def test_noise_normal():
    _run('--noise_type=normal_0.1')

def test_noise_ou():
    _run('--noise_type=ou_0.1')

def test_noise_adaptive():
    _run('--noise_type=adaptive-param_0.2,normal_0.1')


```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ddpg/test_smoke.py`

This file (test_smoke.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 5
- Import statements: 2

---

## Dependencies and Imports

- `baselines.common.tests.util`
- `smoketest`

---

## Key Components

**Function `_run(argstr)`**

**Function `test_popart()`**

**Function `test_noise_normal()`**

**Function `test_noise_ou()`**

**Function `test_noise_adaptive()`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [ddpg_learner.py](../ddpg_learner.py_docs.md)
- [memory.py](../memory.py_docs.md)
- [README.md](../README.md_docs.md)
- [noise.py](../noise.py_docs.md)
- [ddpg.py](../ddpg.py_docs.md)

---

## Testing

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:00.938704Z
**Generator**: World's Best Repo Book Generator v1.0.0
