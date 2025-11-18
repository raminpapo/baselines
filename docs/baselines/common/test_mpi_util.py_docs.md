# Documentation: test_mpi_util.py

## File Metadata

- **File Path**: `baselines/common/test_mpi_util.py`
- **File Size**: 986 bytes
- **Lines of Code**: 30
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.568934

---

## Original Source Code

```python
from baselines.common import mpi_util
from baselines import logger
from baselines.common.tests.test_with_mpi import with_mpi
try:
    from mpi4py import MPI
except ImportError:
    MPI = None

@with_mpi()
def test_mpi_weighted_mean():
    comm = MPI.COMM_WORLD
    with logger.scoped_configure(comm=comm):
        if comm.rank == 0:
            name2valcount = {'a' : (10, 2), 'b' : (20,3)}
        elif comm.rank == 1:
            name2valcount = {'a' : (19, 1), 'c' : (42,3)}
        else:
            raise NotImplementedError
        d = mpi_util.mpi_weighted_mean(comm, name2valcount)
        correctval = {'a' : (10 * 2 + 19) / 3.0, 'b' : 20, 'c' : 42}
        if comm.rank == 0:
            assert d == correctval, '{} != {}'.format(d, correctval)

        for name, (val, count) in name2valcount.items():
            for _ in range(count):
                logger.logkv_mean(name, val)
        d2 = logger.dumpkvs()
        if comm.rank == 0:
            assert d2 == correctval

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/test_mpi_util.py`

This file (test_mpi_util.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 8

---

## Dependencies and Imports

- `MPI`
- `baselines`
- `baselines.common`
- `baselines.common.tests.test_with_mpi`
- `logger`
- `mpi4py`
- `mpi_util`
- `with_mpi`

---

## Key Components

**Function `test_mpi_weighted_mean()`**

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

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:01.090065Z
**Generator**: World's Best Repo Book Generator v1.0.0
