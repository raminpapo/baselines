# Documentation: identity_env.py

## File Metadata

- **File Path**: `baselines/common/tests/envs/identity_env.py`
- **File Size**: 2,444 bytes
- **Lines of Code**: 91
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.570934

---

## Original Source Code

```python
import numpy as np
from abc import abstractmethod
from gym import Env
from gym.spaces import MultiDiscrete, Discrete, Box
from collections import deque

class IdentityEnv(Env):
    def __init__(
            self,
            episode_len=None,
            delay=0,
            zero_first_rewards=True
    ):

        self.observation_space = self.action_space
        self.episode_len = episode_len
        self.time = 0
        self.delay = delay
        self.zero_first_rewards = zero_first_rewards
        self.q = deque(maxlen=delay+1)

    def reset(self):
        self.q.clear()
        for _ in range(self.delay + 1):
            self.q.append(self.action_space.sample())
        self.time = 0

        return self.q[-1]

    def step(self, actions):
        rew = self._get_reward(self.q.popleft(), actions)
        if self.zero_first_rewards and self.time < self.delay:
            rew = 0
        self.q.append(self.action_space.sample())
        self.time += 1
        done = self.episode_len is not None and self.time >= self.episode_len
        return self.q[-1], rew, done, {}

    def seed(self, seed=None):
        self.action_space.seed(seed)

    @abstractmethod
    def _get_reward(self, state, actions):
        raise NotImplementedError


class DiscreteIdentityEnv(IdentityEnv):
    def __init__(
            self,
            dim,
            episode_len=None,
            delay=0,
            zero_first_rewards=True
    ):

        self.action_space = Discrete(dim)
        super().__init__(episode_len=episode_len, delay=delay, zero_first_rewards=zero_first_rewards)

    def _get_reward(self, state, actions):
        return 1 if state == actions else 0

class MultiDiscreteIdentityEnv(IdentityEnv):
    def __init__(
            self,
            dims,
            episode_len=None,
            delay=0,
    ):

        self.action_space = MultiDiscrete(dims)
        super().__init__(episode_len=episode_len, delay=delay)

    def _get_reward(self, state, actions):
        return 1 if all(state == actions) else 0


class BoxIdentityEnv(IdentityEnv):
    def __init__(
            self,
            shape,
            episode_len=None,
    ):

        self.action_space = Box(low=-1.0, high=1.0, shape=shape, dtype=np.float32)
        super().__init__(episode_len=episode_len)

    def _get_reward(self, state, actions):
        diff = actions - state
        diff = diff[:]
        return -0.5 * np.dot(diff, diff)

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/tests/envs/identity_env.py`

This file (identity_env.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 4
- Functions defined: 11
- Import statements: 9

---

## Dependencies and Imports

- `Env`
- `MultiDiscrete`
- `abc`
- `abstractmethod`
- `collections`
- `deque`
- `gym`
- `gym.spaces`
- `numpy`

---

## Key Components

**Function `reset(self)`**

**Function `step(self, actions)`**

**Function `seed(self, seed=None)`**

**Function `_get_reward(self, state, actions)`**

**Function `_get_reward(self, state, actions)`**

**Function `_get_reward(self, state, actions)`**

**Function `_get_reward(self, state, actions)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [identity_env_test.py](../identity_env_test.py_docs.md)
- [mnist_env.py](../mnist_env.py_docs.md)
- [__init__.py](../__init__.py_docs.md)
- [fixed_sequence_env.py](../fixed_sequence_env.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.230426Z
**Generator**: World's Best Repo Book Generator v1.0.0
