# Documentation: test_segment_tree.py

## File Metadata

- **File Path**: `baselines/common/tests/test_segment_tree.py`
- **File Size**: 2,691 bytes
- **Lines of Code**: 104
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.573934

---

## Original Source Code

```python
import numpy as np

from baselines.common.segment_tree import SumSegmentTree, MinSegmentTree


def test_tree_set():
    tree = SumSegmentTree(4)

    tree[2] = 1.0
    tree[3] = 3.0

    assert np.isclose(tree.sum(), 4.0)
    assert np.isclose(tree.sum(0, 2), 0.0)
    assert np.isclose(tree.sum(0, 3), 1.0)
    assert np.isclose(tree.sum(2, 3), 1.0)
    assert np.isclose(tree.sum(2, -1), 1.0)
    assert np.isclose(tree.sum(2, 4), 4.0)


def test_tree_set_overlap():
    tree = SumSegmentTree(4)

    tree[2] = 1.0
    tree[2] = 3.0

    assert np.isclose(tree.sum(), 3.0)
    assert np.isclose(tree.sum(2, 3), 3.0)
    assert np.isclose(tree.sum(2, -1), 3.0)
    assert np.isclose(tree.sum(2, 4), 3.0)
    assert np.isclose(tree.sum(1, 2), 0.0)


def test_prefixsum_idx():
    tree = SumSegmentTree(4)

    tree[2] = 1.0
    tree[3] = 3.0

    assert tree.find_prefixsum_idx(0.0) == 2
    assert tree.find_prefixsum_idx(0.5) == 2
    assert tree.find_prefixsum_idx(0.99) == 2
    assert tree.find_prefixsum_idx(1.01) == 3
    assert tree.find_prefixsum_idx(3.00) == 3
    assert tree.find_prefixsum_idx(4.00) == 3


def test_prefixsum_idx2():
    tree = SumSegmentTree(4)

    tree[0] = 0.5
    tree[1] = 1.0
    tree[2] = 1.0
    tree[3] = 3.0

    assert tree.find_prefixsum_idx(0.00) == 0
    assert tree.find_prefixsum_idx(0.55) == 1
    assert tree.find_prefixsum_idx(0.99) == 1
    assert tree.find_prefixsum_idx(1.51) == 2
    assert tree.find_prefixsum_idx(3.00) == 3
    assert tree.find_prefixsum_idx(5.50) == 3


def test_max_interval_tree():
    tree = MinSegmentTree(4)

    tree[0] = 1.0
    tree[2] = 0.5
    tree[3] = 3.0

    assert np.isclose(tree.min(), 0.5)
    assert np.isclose(tree.min(0, 2), 1.0)
    assert np.isclose(tree.min(0, 3), 0.5)
    assert np.isclose(tree.min(0, -1), 0.5)
    assert np.isclose(tree.min(2, 4), 0.5)
    assert np.isclose(tree.min(3, 4), 3.0)

    tree[2] = 0.7

    assert np.isclose(tree.min(), 0.7)
    assert np.isclose(tree.min(0, 2), 1.0)
    assert np.isclose(tree.min(0, 3), 0.7)
    assert np.isclose(tree.min(0, -1), 0.7)
    assert np.isclose(tree.min(2, 4), 0.7)
    assert np.isclose(tree.min(3, 4), 3.0)

    tree[2] = 4.0

    assert np.isclose(tree.min(), 1.0)
    assert np.isclose(tree.min(0, 2), 1.0)
    assert np.isclose(tree.min(0, 3), 1.0)
    assert np.isclose(tree.min(0, -1), 1.0)
    assert np.isclose(tree.min(2, 4), 3.0)
    assert np.isclose(tree.min(2, 3), 4.0)
    assert np.isclose(tree.min(2, -1), 4.0)
    assert np.isclose(tree.min(3, 4), 3.0)


if __name__ == '__main__':
    test_tree_set()
    test_tree_set_overlap()
    test_prefixsum_idx()
    test_prefixsum_idx2()
    test_max_interval_tree()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/tests/test_segment_tree.py`

This file (test_segment_tree.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 5
- Import statements: 3

---

## Dependencies and Imports

- `SumSegmentTree`
- `baselines.common.segment_tree`
- `numpy`

---

## Key Components

**Function `test_tree_set()`**

**Function `test_tree_set_overlap()`**

**Function `test_prefixsum_idx()`**

**Function `test_prefixsum_idx2()`**

**Function `test_max_interval_tree()`**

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
- [test_tf_util.py](../test_tf_util.py_docs.md)
- [test_cartpole.py](../test_cartpole.py_docs.md)

---

## Testing

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:01.207850Z
**Generator**: World's Best Repo Book Generator v1.0.0
