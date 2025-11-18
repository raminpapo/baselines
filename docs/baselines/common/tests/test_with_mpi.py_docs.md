# Documentation: test_with_mpi.py

## File Metadata

- **File Path**: `baselines/common/tests/test_with_mpi.py`
- **File Size**: 997 bytes
- **Lines of Code**: 39
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.574934

---

## Original Source Code

```python
import os
import sys
import subprocess
import cloudpickle
import base64
import pytest
from functools import wraps

try:
    from mpi4py import MPI
except ImportError:
    MPI = None

def with_mpi(nproc=2, timeout=30, skip_if_no_mpi=True):
    def outer_thunk(fn):
        @wraps(fn)
        def thunk(*args, **kwargs):
            serialized_fn = base64.b64encode(cloudpickle.dumps(lambda: fn(*args, **kwargs)))
            subprocess.check_call([
                'mpiexec','-n', str(nproc),
                sys.executable,
                '-m', 'baselines.common.tests.test_with_mpi',
                serialized_fn
            ], env=os.environ, timeout=timeout)

        if skip_if_no_mpi:
            return pytest.mark.skipif(MPI is None, reason="MPI not present")(thunk)
        else:
            return thunk

    return outer_thunk


if __name__ == '__main__':
    if len(sys.argv) > 1:
        fn = cloudpickle.loads(base64.b64decode(sys.argv[1]))
        assert callable(fn)
        fn()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/tests/test_with_mpi.py`

This file (test_with_mpi.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 3
- Import statements: 10

---

## Dependencies and Imports

- `MPI`
- `base64`
- `cloudpickle`
- `functools`
- `mpi4py`
- `os`
- `pytest`
- `subprocess`
- `sys`
- `wraps`

---

## Key Components

**Function `with_mpi(nproc=2, timeout=30, skip_if_no_mpi=True)`**

**Function `outer_thunk(fn)`**

**Function `thunk(*args, **kwargs)`**

---

## Usage Examples

This file contains executable code (check `__main__` block in source).

---

## Performance and Security Notes

⚠️ **Security**: Uses pickle - be cautious with untrusted data

---

## Related Files

- [test_doc_examples.py](../test_doc_examples.py_docs.md)
- [test_plot_util.py](../test_plot_util.py_docs.md)
- [test_fixed_sequence.py](../test_fixed_sequence.py_docs.md)
- [test_tf_util.py](../test_tf_util.py_docs.md)
- [test_cartpole.py](../test_cartpole.py_docs.md)

---

## Testing

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:01.205079Z
**Generator**: World's Best Repo Book Generator v1.0.0
