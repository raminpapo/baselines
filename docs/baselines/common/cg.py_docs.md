# Documentation: cg.py

## File Metadata

- **File Path**: `baselines/common/cg.py`
- **File Size**: 897 bytes
- **Lines of Code**: 35
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.539933

---

## Original Source Code

```python
import numpy as np
def cg(f_Ax, b, cg_iters=10, callback=None, verbose=False, residual_tol=1e-10):
    """
    Demmel p 312
    """
    p = b.copy()
    r = b.copy()
    x = np.zeros_like(b)
    rdotr = r.dot(r)

    fmtstr =  "%10i %10.3g %10.3g"
    titlestr =  "%10s %10s %10s"
    if verbose: print(titlestr % ("iter", "residual norm", "soln norm"))

    for i in range(cg_iters):
        if callback is not None:
            callback(x)
        if verbose: print(fmtstr % (i, rdotr, np.linalg.norm(x)))
        z = f_Ax(p)
        v = rdotr / p.dot(z)
        x += v*p
        r -= v*z
        newrdotr = r.dot(r)
        mu = newrdotr/rdotr
        p = r + mu*p

        rdotr = newrdotr
        if rdotr < residual_tol:
            break

    if callback is not None:
        callback(x)
    if verbose: print(fmtstr % (i+1, rdotr, np.linalg.norm(x)))  # pylint: disable=W0631
    return x

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/cg.py`




---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 1

---

## Dependencies and Imports

- `numpy`

---

## Key Components

**Function `cg(f_Ax, b, cg_iters=10, callback=None, verbose=False, residual_tol=1e-10)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [mpi_adam.py](../mpi_adam.py_docs.md)
- [retro_wrappers.py](../retro_wrappers.py_docs.md)
- [schedules.py](../schedules.py_docs.md)
- [math_util.py](../math_util.py_docs.md)
- [plot_util.py](../plot_util.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.124567Z
**Generator**: World's Best Repo Book Generator v1.0.0
