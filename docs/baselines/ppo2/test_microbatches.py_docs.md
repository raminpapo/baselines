# Documentation: test_microbatches.py

## File Metadata

- **File Path**: `baselines/ppo2/test_microbatches.py`
- **File Size**: 1,152 bytes
- **Lines of Code**: 36
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.627934

---

## Original Source Code

```python
import gym
import tensorflow as tf
import numpy as np
from functools import partial

from baselines.common.vec_env.dummy_vec_env import DummyVecEnv
from baselines.common.tf_util import make_session
from baselines.ppo2.ppo2 import learn

from baselines.ppo2.microbatched_model import MicrobatchedModel

def test_microbatches():
    def env_fn():
        env = gym.make('CartPole-v0')
        env.seed(0)
        return env

    learn_fn = partial(learn, network='mlp', nsteps=32, total_timesteps=32, seed=0)

    env_ref = DummyVecEnv([env_fn])
    sess_ref = make_session(make_default=True, graph=tf.Graph())
    learn_fn(env=env_ref)
    vars_ref = {v.name: sess_ref.run(v) for v in tf.trainable_variables()}

    env_test = DummyVecEnv([env_fn])
    sess_test = make_session(make_default=True, graph=tf.Graph())
    learn_fn(env=env_test, model_fn=partial(MicrobatchedModel, microbatch_size=2))
    # learn_fn(env=env_test)
    vars_test = {v.name: sess_test.run(v) for v in tf.trainable_variables()}

    for v in vars_ref:
        np.testing.assert_allclose(vars_ref[v], vars_test[v], atol=3e-3)

if __name__ == '__main__':
    test_microbatches()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ppo2/test_microbatches.py`

This file (test_microbatches.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 2
- Import statements: 13

---

## Dependencies and Imports

- `DummyVecEnv`
- `MicrobatchedModel`
- `baselines.common.tf_util`
- `baselines.common.vec_env.dummy_vec_env`
- `baselines.ppo2.microbatched_model`
- `baselines.ppo2.ppo2`
- `functools`
- `gym`
- `learn`
- `make_session`
- `numpy`
- `partial`
- `tensorflow`

---

## Key Components

**Function `test_microbatches()`**

**Function `env_fn()`**

---

## Usage Examples

This file contains executable code (check `__main__` block in source).

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [README.md](../README.md_docs.md)
- [microbatched_model.py](../microbatched_model.py_docs.md)
- [defaults.py](../defaults.py_docs.md)
- [ppo2.py](../ppo2.py_docs.md)
- [model.py](../model.py_docs.md)

---

## Testing

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:00.916072Z
**Generator**: World's Best Repo Book Generator v1.0.0
