# Documentation: mpi_moments.py

## File Metadata

- **File Path**: `baselines/common/mpi_moments.py`
- **File Size**: 2,018 bytes
- **Lines of Code**: 62
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.566934

---

## Original Source Code

```python
from mpi4py import MPI
import numpy as np
from baselines.common import zipsame


def mpi_mean(x, axis=0, comm=None, keepdims=False):
    x = np.asarray(x)
    assert x.ndim > 0
    if comm is None: comm = MPI.COMM_WORLD
    xsum = x.sum(axis=axis, keepdims=keepdims)
    n = xsum.size
    localsum = np.zeros(n+1, x.dtype)
    localsum[:n] = xsum.ravel()
    localsum[n] = x.shape[axis]
    # globalsum = np.zeros_like(localsum)
    # comm.Allreduce(localsum, globalsum, op=MPI.SUM)
    globalsum = comm.allreduce(localsum, op=MPI.SUM)
    return globalsum[:n].reshape(xsum.shape) / globalsum[n], globalsum[n]

def mpi_moments(x, axis=0, comm=None, keepdims=False):
    x = np.asarray(x)
    assert x.ndim > 0
    mean, count = mpi_mean(x, axis=axis, comm=comm, keepdims=True)
    sqdiffs = np.square(x - mean)
    meansqdiff, count1 = mpi_mean(sqdiffs, axis=axis, comm=comm, keepdims=True)
    assert count1 == count
    std = np.sqrt(meansqdiff)
    if not keepdims:
        newshape = mean.shape[:axis] + mean.shape[axis+1:]
        mean = mean.reshape(newshape)
        std = std.reshape(newshape)
    return mean, std, count


def test_runningmeanstd():
    import subprocess
    subprocess.check_call(['mpirun', '-np', '3',
        'python','-c',
        'from baselines.common.mpi_moments import _helper_runningmeanstd; _helper_runningmeanstd()'])

def _helper_runningmeanstd():
    comm = MPI.COMM_WORLD
    np.random.seed(0)
    for (triple,axis) in [
        ((np.random.randn(3), np.random.randn(4), np.random.randn(5)),0),
        ((np.random.randn(3,2), np.random.randn(4,2), np.random.randn(5,2)),0),
        ((np.random.randn(2,3), np.random.randn(2,4), np.random.randn(2,4)),1),
        ]:


        x = np.concatenate(triple, axis=axis)
        ms1 = [x.mean(axis=axis), x.std(axis=axis), x.shape[axis]]


        ms2 = mpi_moments(triple[comm.Get_rank()],axis=axis)

        for (a1,a2) in zipsame(ms1, ms2):
            print(a1, a2)
            assert np.allclose(a1, a2)
            print("ok!")


```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/mpi_moments.py`

 globalsum = np.zeros_like(localsum)
 comm.Allreduce(localsum, globalsum, op=MPI.SUM)

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 4
- Import statements: 8

---

## Dependencies and Imports

- `MPI`
- `_helper_runningmeanstd`
- `baselines.common`
- `baselines.common.mpi_moments`
- `mpi4py`
- `numpy`
- `subprocess`
- `zipsame`

---

## Key Components

**Function `mpi_mean(x, axis=0, comm=None, keepdims=False)`**

**Function `mpi_moments(x, axis=0, comm=None, keepdims=False)`**

**Function `test_runningmeanstd()`**

**Function `_helper_runningmeanstd()`**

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

**Generated**: 2025-11-18T22:41:01.051530Z
**Generator**: World's Best Repo Book Generator v1.0.0
