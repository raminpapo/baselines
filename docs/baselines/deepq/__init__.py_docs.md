# Documentation: __init__.py

## File Metadata

- **File Path**: `baselines/deepq/__init__.py`
- **File Size**: 409 bytes
- **Lines of Code**: 9
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.581934

---

## Original Source Code

```python
from baselines.deepq import models  # noqa
from baselines.deepq.build_graph import build_act, build_train  # noqa
from baselines.deepq.deepq import learn, load_act  # noqa
from baselines.deepq.replay_buffer import ReplayBuffer, PrioritizedReplayBuffer  # noqa

def wrap_atari_dqn(env):
    from baselines.common.atari_wrappers import wrap_deepmind
    return wrap_deepmind(env, frame_stack=True, scale=False)

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/deepq/__init__.py`

This file (__init__.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 10

---

## Dependencies and Imports

- `ReplayBuffer`
- `baselines.common.atari_wrappers`
- `baselines.deepq`
- `baselines.deepq.build_graph`
- `baselines.deepq.deepq`
- `baselines.deepq.replay_buffer`
- `build_act`
- `learn`
- `models`
- `wrap_deepmind`

---

## Key Components

**Function `wrap_atari_dqn(env)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [README.md](../README.md_docs.md)
- [defaults.py](../defaults.py_docs.md)
- [build_graph.py](../build_graph.py_docs.md)
- [utils.py](../utils.py_docs.md)
- [deepq.py](../deepq.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.962784Z
**Generator**: World's Best Repo Book Generator v1.0.0
