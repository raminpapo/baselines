# Documentation: memory.py

## File Metadata

- **File Path**: `baselines/ddpg/memory.py`
- **File Size**: 2,708 bytes
- **Lines of Code**: 84
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.580934

---

## Original Source Code

```python
import numpy as np


class RingBuffer(object):
    def __init__(self, maxlen, shape, dtype='float32'):
        self.maxlen = maxlen
        self.start = 0
        self.length = 0
        self.data = np.zeros((maxlen,) + shape).astype(dtype)

    def __len__(self):
        return self.length

    def __getitem__(self, idx):
        if idx < 0 or idx >= self.length:
            raise KeyError()
        return self.data[(self.start + idx) % self.maxlen]

    def get_batch(self, idxs):
        return self.data[(self.start + idxs) % self.maxlen]

    def append(self, v):
        if self.length < self.maxlen:
            # We have space, simply increase the length.
            self.length += 1
        elif self.length == self.maxlen:
            # No space, "remove" the first item.
            self.start = (self.start + 1) % self.maxlen
        else:
            # This should never happen.
            raise RuntimeError()
        self.data[(self.start + self.length - 1) % self.maxlen] = v


def array_min2d(x):
    x = np.array(x)
    if x.ndim >= 2:
        return x
    return x.reshape(-1, 1)


class Memory(object):
    def __init__(self, limit, action_shape, observation_shape):
        self.limit = limit

        self.observations0 = RingBuffer(limit, shape=observation_shape)
        self.actions = RingBuffer(limit, shape=action_shape)
        self.rewards = RingBuffer(limit, shape=(1,))
        self.terminals1 = RingBuffer(limit, shape=(1,))
        self.observations1 = RingBuffer(limit, shape=observation_shape)

    def sample(self, batch_size):
        # Draw such that we always have a proceeding element.
        batch_idxs = np.random.randint(self.nb_entries - 2, size=batch_size)

        obs0_batch = self.observations0.get_batch(batch_idxs)
        obs1_batch = self.observations1.get_batch(batch_idxs)
        action_batch = self.actions.get_batch(batch_idxs)
        reward_batch = self.rewards.get_batch(batch_idxs)
        terminal1_batch = self.terminals1.get_batch(batch_idxs)

        result = {
            'obs0': array_min2d(obs0_batch),
            'obs1': array_min2d(obs1_batch),
            'rewards': array_min2d(reward_batch),
            'actions': array_min2d(action_batch),
            'terminals1': array_min2d(terminal1_batch),
        }
        return result

    def append(self, obs0, action, reward, obs1, terminal1, training=True):
        if not training:
            return

        self.observations0.append(obs0)
        self.actions.append(action)
        self.rewards.append(reward)
        self.observations1.append(obs1)
        self.terminals1.append(terminal1)

    @property
    def nb_entries(self):
        return len(self.observations0)

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ddpg/memory.py`

This file (memory.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 2
- Functions defined: 10
- Import statements: 1

---

## Dependencies and Imports

- `numpy`

---

## Key Components

**Function `__init__(self, maxlen, shape, dtype='float32')`**

**Function `__len__(self)`**

**Function `__getitem__(self, idx)`**

**Function `get_batch(self, idxs)`**

**Function `append(self, v)`**

**Function `array_min2d(x)`**

**Function `__init__(self, limit, action_shape, observation_shape)`**

**Function `sample(self, batch_size)`**

**Function `append(self, obs0, action, reward, obs1, terminal1, training=True)`**

**Function `nb_entries(self)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

⚠️ **Security**: Contains password/secret/key references - verify no hardcoded credentials

---

## Related Files

- [ddpg_learner.py](../ddpg_learner.py_docs.md)
- [test_smoke.py](../test_smoke.py_docs.md)
- [README.md](../README.md_docs.md)
- [noise.py](../noise.py_docs.md)
- [ddpg.py](../ddpg.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.936934Z
**Generator**: World's Best Repo Book Generator v1.0.0
