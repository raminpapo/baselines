# Documentation: fixed_sequence_env.py

## File Metadata

- **File Path**: `baselines/common/tests/envs/fixed_sequence_env.py`
- **File Size**: 1,054 bytes
- **Lines of Code**: 44
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.570934

---

## Original Source Code

```python
import numpy as np
from gym import Env
from gym.spaces import Discrete


class FixedSequenceEnv(Env):
    def __init__(
            self,
            n_actions=10,
            episode_len=100
    ):
        self.action_space = Discrete(n_actions)
        self.observation_space = Discrete(1)
        self.np_random = np.random.RandomState(0)
        self.episode_len = episode_len
        self.sequence = [self.np_random.randint(0, self.action_space.n)
            for _ in range(self.episode_len)]
        self.time = 0


    def reset(self):
        self.time = 0
        return 0

    def step(self, actions):
        rew = self._get_reward(actions)
        self._choose_next_state()
        done = False
        if self.episode_len and self.time >= self.episode_len:
            done = True

        return 0, rew, done, {}

    def seed(self, seed=None):
        self.np_random.seed(seed)

    def _choose_next_state(self):
        self.time += 1

    def _get_reward(self, actions):
        return 1 if actions == self.sequence[self.time] else 0



```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/tests/envs/fixed_sequence_env.py`

This file (fixed_sequence_env.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 1
- Functions defined: 6
- Import statements: 5

---

## Dependencies and Imports

- `Discrete`
- `Env`
- `gym`
- `gym.spaces`
- `numpy`

---

## Key Components

**Function `reset(self)`**

**Function `step(self, actions)`**

**Function `seed(self, seed=None)`**

**Function `_choose_next_state(self)`**

**Function `_get_reward(self, actions)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [identity_env_test.py](../identity_env_test.py_docs.md)
- [identity_env.py](../identity_env.py_docs.md)
- [mnist_env.py](../mnist_env.py_docs.md)
- [__init__.py](../__init__.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.237096Z
**Generator**: World's Best Repo Book Generator v1.0.0
