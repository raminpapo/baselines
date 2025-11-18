# Documentation: run_robotics.py

## File Metadata

- **File Path**: `baselines/ppo1/run_robotics.py`
- **File Size**: 1,293 bytes
- **Lines of Code**: 41
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.625934

---

## Original Source Code

```python
#!/usr/bin/env python3

from mpi4py import MPI
from baselines.common import set_global_seeds
from baselines import logger
from baselines.common.cmd_util import make_robotics_env, robotics_arg_parser
import mujoco_py


def train(env_id, num_timesteps, seed):
    from baselines.ppo1 import mlp_policy, pposgd_simple
    import baselines.common.tf_util as U
    rank = MPI.COMM_WORLD.Get_rank()
    sess = U.single_threaded_session()
    sess.__enter__()
    mujoco_py.ignore_mujoco_warnings().__enter__()
    workerseed = seed + 10000 * rank
    set_global_seeds(workerseed)
    env = make_robotics_env(env_id, workerseed, rank=rank)
    def policy_fn(name, ob_space, ac_space):
        return mlp_policy.MlpPolicy(name=name, ob_space=ob_space, ac_space=ac_space,
            hid_size=256, num_hid_layers=3)

    pposgd_simple.learn(env, policy_fn,
            max_timesteps=num_timesteps,
            timesteps_per_actorbatch=2048,
            clip_param=0.2, entcoeff=0.0,
            optim_epochs=5, optim_stepsize=3e-4, optim_batchsize=256,
            gamma=0.99, lam=0.95, schedule='linear',
        )
    env.close()


def main():
    args = robotics_arg_parser().parse_args()
    train(args.env, num_timesteps=args.num_timesteps, seed=args.seed)


if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ppo1/run_robotics.py`

!/usr/bin/env python3

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 3
- Import statements: 12

---

## Dependencies and Imports

- `MPI`
- `baselines`
- `baselines.common`
- `baselines.common.cmd_util`
- `baselines.common.tf_util`
- `baselines.ppo1`
- `logger`
- `make_robotics_env`
- `mlp_policy`
- `mpi4py`
- `mujoco_py`
- `set_global_seeds`

---

## Key Components

**Function `train(env_id, num_timesteps, seed)`**

**Function `policy_fn(name, ob_space, ac_space)`**

**Function `main()`**

---

## Usage Examples

This file contains executable code (check `__main__` block in source).

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [README.md](../README.md_docs.md)
- [mlp_policy.py](../mlp_policy.py_docs.md)
- [run_mujoco.py](../run_mujoco.py_docs.md)
- [cnn_policy.py](../cnn_policy.py_docs.md)
- [run_humanoid.py](../run_humanoid.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.304168Z
**Generator**: World's Best Repo Book Generator v1.0.0
