# Documentation: vec_normalize.py

## File Metadata

- **File Path**: `baselines/common/vec_env/vec_normalize.py`
- **File Size**: 1,854 bytes
- **Lines of Code**: 48
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.578934

---

## Original Source Code

```python
from . import VecEnvWrapper
import numpy as np

class VecNormalize(VecEnvWrapper):
    """
    A vectorized wrapper that normalizes the observations
    and returns from an environment.
    """

    def __init__(self, venv, ob=True, ret=True, clipob=10., cliprew=10., gamma=0.99, epsilon=1e-8, use_tf=False):
        VecEnvWrapper.__init__(self, venv)
        if use_tf:
            from baselines.common.running_mean_std import TfRunningMeanStd
            self.ob_rms = TfRunningMeanStd(shape=self.observation_space.shape, scope='ob_rms') if ob else None
            self.ret_rms = TfRunningMeanStd(shape=(), scope='ret_rms') if ret else None
        else:
            from baselines.common.running_mean_std import RunningMeanStd
            self.ob_rms = RunningMeanStd(shape=self.observation_space.shape) if ob else None
            self.ret_rms = RunningMeanStd(shape=()) if ret else None
        self.clipob = clipob
        self.cliprew = cliprew
        self.ret = np.zeros(self.num_envs)
        self.gamma = gamma
        self.epsilon = epsilon

    def step_wait(self):
        obs, rews, news, infos = self.venv.step_wait()
        self.ret = self.ret * self.gamma + rews
        obs = self._obfilt(obs)
        if self.ret_rms:
            self.ret_rms.update(self.ret)
            rews = np.clip(rews / np.sqrt(self.ret_rms.var + self.epsilon), -self.cliprew, self.cliprew)
        self.ret[news] = 0.
        return obs, rews, news, infos

    def _obfilt(self, obs):
        if self.ob_rms:
            self.ob_rms.update(obs)
            obs = np.clip((obs - self.ob_rms.mean) / np.sqrt(self.ob_rms.var + self.epsilon), -self.clipob, self.clipob)
            return obs
        else:
            return obs

    def reset(self):
        self.ret = np.zeros(self.num_envs)
        obs = self.venv.reset()
        return self._obfilt(obs)

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/vec_env/vec_normalize.py`




---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 1
- Functions defined: 4
- Import statements: 8

---

## Dependencies and Imports

- `.`
- `RunningMeanStd`
- `TfRunningMeanStd`
- `VecEnvWrapper`
- `an`
- `baselines.common.running_mean_std`
- `numpy`

---

## Key Components

**Class `VecNormalize`**: A vectorized wrapper that normalizes the observations
    and returns from an environment.

**Function `__init__(self, venv, ob=True, ret=True, clipob=10., cliprew=10., gamma=0.99, epsilon=1e-8, use_tf=False)`**

**Function `step_wait(self)`**

**Function `_obfilt(self, obs)`**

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
- [vec_video_recorder.py](../vec_video_recorder.py_docs.md)
- [test_vec_env.py](../test_vec_env.py_docs.md)
- [vec_env.py](../vec_env.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.142701Z
**Generator**: World's Best Repo Book Generator v1.0.0
