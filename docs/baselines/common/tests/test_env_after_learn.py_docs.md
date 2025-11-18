# Documentation: test_env_after_learn.py

## File Metadata

- **File Path**: `baselines/common/tests/test_env_after_learn.py`
- **File Size**: 865 bytes
- **Lines of Code**: 28
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.571934

---

## Original Source Code

```python
import pytest
import gym
import tensorflow as tf

from baselines.common.vec_env.subproc_vec_env import SubprocVecEnv
from baselines.run import get_learn_function
from baselines.common.tf_util import make_session

algos = ['a2c', 'acer', 'acktr', 'deepq', 'ppo2', 'trpo_mpi']

@pytest.mark.parametrize('algo', algos)
def test_env_after_learn(algo):
    def make_env():
        # acktr requires too much RAM, fails on travis
        env = gym.make('CartPole-v1' if algo == 'acktr' else 'PongNoFrameskip-v4')
        return env

    make_session(make_default=True, graph=tf.Graph())
    env = SubprocVecEnv([make_env])

    learn = get_learn_function(algo)

    # Commenting out the following line resolves the issue, though crash happens at env.reset().
    learn(network='mlp', env=env, total_timesteps=0, load_path=None, seed=None)

    env.reset()
    env.close()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/tests/test_env_after_learn.py`

 acktr requires too much RAM, fails on travis

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 2
- Import statements: 9

---

## Dependencies and Imports

- `SubprocVecEnv`
- `baselines.common.tf_util`
- `baselines.common.vec_env.subproc_vec_env`
- `baselines.run`
- `get_learn_function`
- `gym`
- `make_session`
- `pytest`
- `tensorflow`

---

## Key Components

**Function `test_env_after_learn(algo)`**

**Function `make_env()`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [test_doc_examples.py](../test_doc_examples.py_docs.md)
- [test_plot_util.py](../test_plot_util.py_docs.md)
- [test_fixed_sequence.py](../test_fixed_sequence.py_docs.md)
- [test_tf_util.py](../test_tf_util.py_docs.md)
- [test_cartpole.py](../test_cartpole.py_docs.md)

---

## Testing

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:01.210729Z
**Generator**: World's Best Repo Book Generator v1.0.0
