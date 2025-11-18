# Documentation: test_tf_util.py

## File Metadata

- **File Path**: `baselines/common/tests/test_tf_util.py`
- **File Size**: 1,072 bytes
- **Lines of Code**: 43
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.573934

---

## Original Source Code

```python
# tests for tf_util
import tensorflow as tf
from baselines.common.tf_util import (
    function,
    initialize,
    single_threaded_session
)


def test_function():
    with tf.Graph().as_default():
        x = tf.placeholder(tf.int32, (), name="x")
        y = tf.placeholder(tf.int32, (), name="y")
        z = 3 * x + 2 * y
        lin = function([x, y], z, givens={y: 0})

        with single_threaded_session():
            initialize()

            assert lin(2) == 6
            assert lin(x=3) == 9
            assert lin(2, 2) == 10
            assert lin(x=2, y=3) == 12


def test_multikwargs():
    with tf.Graph().as_default():
        x = tf.placeholder(tf.int32, (), name="x")
        with tf.variable_scope("other"):
            x2 = tf.placeholder(tf.int32, (), name="x")
        z = 3 * x + 2 * x2

        lin = function([x, x2], z, givens={x2: 0})
        with single_threaded_session():
            initialize()
            assert lin(2) == 6
            assert lin(2, 2) == 10


if __name__ == '__main__':
    test_function()
    test_multikwargs()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/tests/test_tf_util.py`

 tests for tf_util

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 2
- Import statements: 3

---

## Dependencies and Imports

- `baselines.common.tf_util`
- `tensorflow`

---

## Key Components

**Function `test_function()`**

**Function `test_multikwargs()`**

---

## Usage Examples

This file contains executable code (check `__main__` block in source).

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [test_doc_examples.py](../test_doc_examples.py_docs.md)
- [test_plot_util.py](../test_plot_util.py_docs.md)
- [test_fixed_sequence.py](../test_fixed_sequence.py_docs.md)
- [test_cartpole.py](../test_cartpole.py_docs.md)
- [test_serialization.py](../test_serialization.py_docs.md)

---

## Testing

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:01.190203Z
**Generator**: World's Best Repo Book Generator v1.0.0
