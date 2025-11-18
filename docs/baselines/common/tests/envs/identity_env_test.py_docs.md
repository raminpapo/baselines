# Documentation: identity_env_test.py

## File Metadata

- **File Path**: `baselines/common/tests/envs/identity_env_test.py`
- **File Size**: 1,034 bytes
- **Lines of Code**: 37
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.570934

---

## Original Source Code

```python
from baselines.common.tests.envs.identity_env import DiscreteIdentityEnv


def test_discrete_nodelay():
    nsteps = 100
    eplen = 50
    env = DiscreteIdentityEnv(10, episode_len=eplen)
    ob = env.reset()
    for t in range(nsteps):
        action = env.action_space.sample()
        next_ob, rew, done, info = env.step(action)
        assert rew == (1 if action == ob else 0)
        if (t + 1) % eplen == 0:
            assert done
            next_ob = env.reset()
        else:
            assert not done
        ob = next_ob

def test_discrete_delay1():
    eplen = 50
    env = DiscreteIdentityEnv(10, episode_len=eplen, delay=1)
    ob = env.reset()
    prev_ob = None
    for t in range(eplen):
        action = env.action_space.sample()
        next_ob, rew, done, info = env.step(action)
        if t > 0:
            assert rew == (1 if action == prev_ob else 0)
        else:
            assert rew == 0
        prev_ob = ob
        ob = next_ob
        if t < eplen - 1:
            assert not done
    assert done

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/tests/envs/identity_env_test.py`

This file (identity_env_test.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 2
- Import statements: 2

---

## Dependencies and Imports

- `DiscreteIdentityEnv`
- `baselines.common.tests.envs.identity_env`

---

## Key Components

**Function `test_discrete_nodelay()`**

**Function `test_discrete_delay1()`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [identity_env.py](../identity_env.py_docs.md)
- [mnist_env.py](../mnist_env.py_docs.md)
- [__init__.py](../__init__.py_docs.md)
- [fixed_sequence_env.py](../fixed_sequence_env.py_docs.md)

---

## Testing

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:01.227106Z
**Generator**: World's Best Repo Book Generator v1.0.0
