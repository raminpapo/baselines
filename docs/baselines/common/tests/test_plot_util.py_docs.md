# Documentation: test_plot_util.py

## File Metadata

- **File Path**: `baselines/common/tests/test_plot_util.py`
- **File Size**: 717 bytes
- **Lines of Code**: 18
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.572934

---

## Original Source Code

```python
# smoke tests of plot_util
from baselines.common import plot_util as pu
from baselines.common.tests.util import smoketest


def test_plot_util():
    nruns = 4
    logdirs = [smoketest('--alg=ppo2 --env=CartPole-v0 --num_timesteps=10000') for _ in range(nruns)]
    data = pu.load_results(logdirs)
    assert len(data) == 4

    _, axes = pu.plot_results(data[:1]); assert len(axes) == 1
    _, axes = pu.plot_results(data, tiling='vertical'); assert axes.shape==(4,1)
    _, axes = pu.plot_results(data, tiling='horizontal'); assert axes.shape==(1,4)
    _, axes = pu.plot_results(data, tiling='symmetric'); assert axes.shape==(2,2)
    _, axes = pu.plot_results(data, split_fn=lambda _: ''); assert len(axes) == 1


```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/tests/test_plot_util.py`

 smoke tests of plot_util

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 4

---

## Dependencies and Imports

- `baselines.common`
- `baselines.common.tests.util`
- `plot_util`
- `smoketest`

---

## Key Components

**Function `test_plot_util()`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [test_doc_examples.py](../test_doc_examples.py_docs.md)
- [test_fixed_sequence.py](../test_fixed_sequence.py_docs.md)
- [test_tf_util.py](../test_tf_util.py_docs.md)
- [test_cartpole.py](../test_cartpole.py_docs.md)
- [test_serialization.py](../test_serialization.py_docs.md)

---

## Testing

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:01.183082Z
**Generator**: World's Best Repo Book Generator v1.0.0
