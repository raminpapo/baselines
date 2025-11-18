# Documentation: defaults.py

## File Metadata

- **File Path**: `baselines/deepq/defaults.py`
- **File Size**: 480 bytes
- **Lines of Code**: 22
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.582934

---

## Original Source Code

```python
def atari():
    return dict(
        network='conv_only',
        lr=1e-4,
        buffer_size=10000,
        exploration_fraction=0.1,
        exploration_final_eps=0.01,
        train_freq=4,
        learning_starts=10000,
        target_network_update_freq=1000,
        gamma=0.99,
        prioritized_replay=True,
        prioritized_replay_alpha=0.6,
        checkpoint_freq=10000,
        checkpoint_path=None,
        dueling=True
    )

def retro():
    return atari()


```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/deepq/defaults.py`

This file (defaults.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 2
- Import statements: 0

---

## Dependencies and Imports

No explicit dependencies detected.

---

## Key Components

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

- [README.md](../README.md_docs.md)
- [build_graph.py](../build_graph.py_docs.md)
- [utils.py](../utils.py_docs.md)
- [deepq.py](../deepq.py_docs.md)
- [__init__.py](../__init__.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.953353Z
**Generator**: World's Best Repo Book Generator v1.0.0
