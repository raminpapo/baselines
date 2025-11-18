# Documentation: mpi_fork.py

## File Metadata

- **File Path**: `baselines/common/mpi_fork.py`
- **File Size**: 667 bytes
- **Lines of Code**: 24
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.542933

---

## Original Source Code

```python
import os, subprocess, sys

def mpi_fork(n, bind_to_core=False):
    """Re-launches the current script with workers
    Returns "parent" for original parent, "child" for MPI children
    """
    if n<=1:
        return "child"
    if os.getenv("IN_MPI") is None:
        env = os.environ.copy()
        env.update(
            MKL_NUM_THREADS="1",
            OMP_NUM_THREADS="1",
            IN_MPI="1"
        )
        args = ["mpirun", "-np", str(n)]
        if bind_to_core:
            args += ["-bind-to", "core"]
        args += [sys.executable] + sys.argv
        subprocess.check_call(args, env=env)
        return "parent"
    else:
        return "child"

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/mpi_fork.py`

Re-launches the current script with workers


---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 1

---

## Dependencies and Imports

- `os`

---

## Key Components

**Function `mpi_fork(n, bind_to_core=False)`**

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

**Generated**: 2025-11-18T22:41:01.047844Z
**Generator**: World's Best Repo Book Generator v1.0.0
