# Documentation: run_mujoco.py

## File Metadata

- **File Path**: `baselines/ppo1/run_mujoco.py`
- **File Size**: 1,025 bytes
- **Lines of Code**: 30
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.625934

---

## Original Source Code

```python
#!/usr/bin/env python3

from baselines.common.cmd_util import make_mujoco_env, mujoco_arg_parser
from baselines.common import tf_util as U
from baselines import logger

def train(env_id, num_timesteps, seed):
    from baselines.ppo1 import mlp_policy, pposgd_simple
    U.make_session(num_cpu=1).__enter__()
    def policy_fn(name, ob_space, ac_space):
        return mlp_policy.MlpPolicy(name=name, ob_space=ob_space, ac_space=ac_space,
            hid_size=64, num_hid_layers=2)
    env = make_mujoco_env(env_id, seed)
    pposgd_simple.learn(env, policy_fn,
            max_timesteps=num_timesteps,
            timesteps_per_actorbatch=2048,
            clip_param=0.2, entcoeff=0.0,
            optim_epochs=10, optim_stepsize=3e-4, optim_batchsize=64,
            gamma=0.99, lam=0.95, schedule='linear',
        )
    env.close()

def main():
    args = mujoco_arg_parser().parse_args()
    logger.configure()
    train(args.env, num_timesteps=args.num_timesteps, seed=args.seed)

if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ppo1/run_mujoco.py`

!/usr/bin/env python3

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 3
- Import statements: 8

---

## Dependencies and Imports

- `baselines`
- `baselines.common`
- `baselines.common.cmd_util`
- `baselines.ppo1`
- `logger`
- `make_mujoco_env`
- `mlp_policy`
- `tf_util`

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
- [cnn_policy.py](../cnn_policy.py_docs.md)
- [run_humanoid.py](../run_humanoid.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.310501Z
**Generator**: World's Best Repo Book Generator v1.0.0
