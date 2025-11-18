# Documentation: vec_frame_stack.py

## File Metadata

- **File Path**: `baselines/common/vec_env/vec_frame_stack.py`
- **File Size**: 1,150 bytes
- **Lines of Code**: 31
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.577934

---

## Original Source Code

```python
from .vec_env import VecEnvWrapper
import numpy as np
from gym import spaces


class VecFrameStack(VecEnvWrapper):
    def __init__(self, venv, nstack):
        self.venv = venv
        self.nstack = nstack
        wos = venv.observation_space  # wrapped ob space
        low = np.repeat(wos.low, self.nstack, axis=-1)
        high = np.repeat(wos.high, self.nstack, axis=-1)
        self.stackedobs = np.zeros((venv.num_envs,) + low.shape, low.dtype)
        observation_space = spaces.Box(low=low, high=high, dtype=venv.observation_space.dtype)
        VecEnvWrapper.__init__(self, venv, observation_space=observation_space)

    def step_wait(self):
        obs, rews, news, infos = self.venv.step_wait()
        self.stackedobs = np.roll(self.stackedobs, shift=-1, axis=-1)
        for (i, new) in enumerate(news):
            if new:
                self.stackedobs[i] = 0
        self.stackedobs[..., -obs.shape[-1]:] = obs
        return self.stackedobs, rews, news, infos

    def reset(self):
        obs = self.venv.reset()
        self.stackedobs[...] = 0
        self.stackedobs[..., -obs.shape[-1]:] = obs
        return self.stackedobs

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/vec_env/vec_frame_stack.py`

This file (vec_frame_stack.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 1
- Functions defined: 3
- Import statements: 5

---

## Dependencies and Imports

- `.vec_env`
- `VecEnvWrapper`
- `gym`
- `numpy`
- `spaces`

---

## Key Components

**Function `__init__(self, venv, nstack)`**

**Function `step_wait(self)`**

**Function `reset(self)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [vec_remove_dict_obs.py](../vec_remove_dict_obs.py_docs.md)
- [test_video_recorder.py](../test_video_recorder.py_docs.md)
- [vec_normalize.py](../vec_normalize.py_docs.md)
- [vec_video_recorder.py](../vec_video_recorder.py_docs.md)
- [test_vec_env.py](../test_vec_env.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.161769Z
**Generator**: World's Best Repo Book Generator v1.0.0
