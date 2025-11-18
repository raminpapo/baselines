# Documentation: test_fetchreach.py

## File Metadata

- **File Path**: `baselines/common/tests/test_fetchreach.py`
- **File Size**: 860 bytes
- **Lines of Code**: 41
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.571934

---

## Original Source Code

```python
import pytest
import gym

from baselines.run import get_learn_function
from baselines.common.tests.util import reward_per_episode_test
from baselines.common.tests import mark_slow

pytest.importorskip('mujoco_py')

common_kwargs = dict(
    network='mlp',
    seed=0,
)

learn_kwargs = {
    'her': dict(total_timesteps=2000)
}

@mark_slow
@pytest.mark.parametrize("alg", learn_kwargs.keys())
def test_fetchreach(alg):
    '''
    Test if the algorithm (with an mlp policy)
    can learn the FetchReach task
    '''

    kwargs = common_kwargs.copy()
    kwargs.update(learn_kwargs[alg])

    learn_fn = lambda e: get_learn_function(alg)(env=e, **kwargs)
    def env_fn():

        env = gym.make('FetchReach-v1')
        env.seed(0)
        return env

    reward_per_episode_test(env_fn, learn_fn, -15)

if __name__ == '__main__':
    test_fetchreach('her')

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/tests/test_fetchreach.py`

This file (test_fetchreach.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 2
- Import statements: 8

---

## Dependencies and Imports

- `baselines.common.tests`
- `baselines.common.tests.util`
- `baselines.run`
- `get_learn_function`
- `gym`
- `mark_slow`
- `pytest`
- `reward_per_episode_test`

---

## Key Components

**Function `test_fetchreach(alg)`**

**Function `env_fn()`**

---

## Usage Examples

This file contains executable code (check `__main__` block in source).

---

## Performance and Security Notes

⚠️ **Security**: Contains password/secret/key references - verify no hardcoded credentials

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

**Generated**: 2025-11-18T22:41:01.213409Z
**Generator**: World's Best Repo Book Generator v1.0.0
