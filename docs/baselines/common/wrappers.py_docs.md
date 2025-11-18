# Documentation: wrappers.py

## File Metadata

- **File Path**: `baselines/common/wrappers.py`
- **File Size**: 946 bytes
- **Lines of Code**: 30
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.578934

---

## Original Source Code

```python
import gym

class TimeLimit(gym.Wrapper):
    def __init__(self, env, max_episode_steps=None):
        super(TimeLimit, self).__init__(env)
        self._max_episode_steps = max_episode_steps
        self._elapsed_steps = 0

    def step(self, ac):
        observation, reward, done, info = self.env.step(ac)
        self._elapsed_steps += 1
        if self._elapsed_steps >= self._max_episode_steps:
            done = True
            info['TimeLimit.truncated'] = True
        return observation, reward, done, info

    def reset(self, **kwargs):
        self._elapsed_steps = 0
        return self.env.reset(**kwargs)

class ClipActionsWrapper(gym.Wrapper):
    def step(self, action):
        import numpy as np
        action = np.nan_to_num(action)
        action = np.clip(action, self.action_space.low, self.action_space.high)
        return self.env.step(action)

    def reset(self, **kwargs):
        return self.env.reset(**kwargs)

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/wrappers.py`

This file (wrappers.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 2
- Functions defined: 5
- Import statements: 2

---

## Dependencies and Imports

- `gym`
- `numpy`

---

## Key Components

**Function `__init__(self, env, max_episode_steps=None)`**

**Function `step(self, ac)`**

**Function `reset(self, **kwargs)`**

**Function `step(self, action)`**

**Function `reset(self, **kwargs)`**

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

**Generated**: 2025-11-18T22:41:01.040284Z
**Generator**: World's Best Repo Book Generator v1.0.0
