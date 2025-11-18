# Documentation: run_atari.py

## File Metadata

- **File Path**: `baselines/ppo1/run_atari.py`
- **File Size**: 1,583 bytes
- **Lines of Code**: 49
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.624934

---

## Original Source Code

```python
#!/usr/bin/env python3

from mpi4py import MPI
from baselines.common import set_global_seeds
from baselines import bench
import os.path as osp
from baselines import logger
from baselines.common.atari_wrappers import make_atari, wrap_deepmind
from baselines.common.cmd_util import atari_arg_parser

def train(env_id, num_timesteps, seed):
    from baselines.ppo1 import pposgd_simple, cnn_policy
    import baselines.common.tf_util as U
    rank = MPI.COMM_WORLD.Get_rank()
    sess = U.single_threaded_session()
    sess.__enter__()
    if rank == 0:
        logger.configure()
    else:
        logger.configure(format_strs=[])
    workerseed = seed + 10000 * MPI.COMM_WORLD.Get_rank() if seed is not None else None
    set_global_seeds(workerseed)
    env = make_atari(env_id)
    def policy_fn(name, ob_space, ac_space): #pylint: disable=W0613
        return cnn_policy.CnnPolicy(name=name, ob_space=ob_space, ac_space=ac_space)
    env = bench.Monitor(env, logger.get_dir() and
        osp.join(logger.get_dir(), str(rank)))
    env.seed(workerseed)

    env = wrap_deepmind(env)
    env.seed(workerseed)

    pposgd_simple.learn(env, policy_fn,
        max_timesteps=int(num_timesteps * 1.1),
        timesteps_per_actorbatch=256,
        clip_param=0.2, entcoeff=0.01,
        optim_epochs=4, optim_stepsize=1e-3, optim_batchsize=64,
        gamma=0.99, lam=0.95,
        schedule='linear'
    )
    env.close()

def main():
    args = atari_arg_parser().parse_args()
    train(args.env, num_timesteps=args.num_timesteps, seed=args.seed)

if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ppo1/run_atari.py`

!/usr/bin/env python3

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 3
- Import statements: 16

---

## Dependencies and Imports

- `MPI`
- `atari_arg_parser`
- `baselines`
- `baselines.common`
- `baselines.common.atari_wrappers`
- `baselines.common.cmd_util`
- `baselines.common.tf_util`
- `baselines.ppo1`
- `bench`
- `logger`
- `make_atari`
- `mpi4py`
- `os.path`
- `pposgd_simple`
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

- [run_robotics.py](../run_robotics.py_docs.md)
- [README.md](../README.md_docs.md)
- [mlp_policy.py](../mlp_policy.py_docs.md)
- [run_mujoco.py](../run_mujoco.py_docs.md)
- [cnn_policy.py](../cnn_policy.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.316890Z
**Generator**: World's Best Repo Book Generator v1.0.0
