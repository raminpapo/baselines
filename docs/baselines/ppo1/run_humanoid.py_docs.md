# Documentation: run_humanoid.py

## File Metadata

- **File Path**: `baselines/ppo1/run_humanoid.py`
- **File Size**: 2,434 bytes
- **Lines of Code**: 74
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.624934

---

## Original Source Code

```python
#!/usr/bin/env python3
import os
from baselines.common.cmd_util import make_mujoco_env, mujoco_arg_parser
from baselines.common import tf_util as U
from baselines import logger

import gym

def train(num_timesteps, seed, model_path=None):
    env_id = 'Humanoid-v2'
    from baselines.ppo1 import mlp_policy, pposgd_simple
    U.make_session(num_cpu=1).__enter__()
    def policy_fn(name, ob_space, ac_space):
        return mlp_policy.MlpPolicy(name=name, ob_space=ob_space, ac_space=ac_space,
            hid_size=64, num_hid_layers=2)
    env = make_mujoco_env(env_id, seed)

    # parameters below were the best found in a simple random search
    # these are good enough to make humanoid walk, but whether those are
    # an absolute best or not is not certain
    env = RewScale(env, 0.1)
    logger.log("NOTE: reward will be scaled by a factor of 10  in logged stats. Check the monitor for unscaled reward.")
    pi = pposgd_simple.learn(env, policy_fn,
            max_timesteps=num_timesteps,
            timesteps_per_actorbatch=2048,
            clip_param=0.1, entcoeff=0.0,
            optim_epochs=10,
            optim_stepsize=1e-4,
            optim_batchsize=64,
            gamma=0.99,
            lam=0.95,
            schedule='constant',
        )
    env.close()
    if model_path:
        U.save_state(model_path)

    return pi

class RewScale(gym.RewardWrapper):
    def __init__(self, env, scale):
        gym.RewardWrapper.__init__(self, env)
        self.scale = scale
    def reward(self, r):
        return r * self.scale

def main():
    logger.configure()
    parser = mujoco_arg_parser()
    parser.add_argument('--model-path', default=os.path.join(logger.get_dir(), 'humanoid_policy'))
    parser.set_defaults(num_timesteps=int(5e7))

    args = parser.parse_args()

    if not args.play:
        # train the model
        train(num_timesteps=args.num_timesteps, seed=args.seed, model_path=args.model_path)
    else:
        # construct the model object, load pre-trained model and render
        pi = train(num_timesteps=1, seed=args.seed)
        U.load_state(args.model_path)
        env = make_mujoco_env('Humanoid-v2', seed=0)

        ob = env.reset()
        while True:
            action = pi.act(stochastic=False, ob=ob)[0]
            ob, _, done, _ =  env.step(action)
            env.render()
            if done:
                ob = env.reset()

if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ppo1/run_humanoid.py`

!/usr/bin/env python3
 parameters below were the best found in a simple random search
 these are good enough to make humanoid walk, but whether those are
 an absolute best or not is not certain

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 1
- Functions defined: 5
- Import statements: 10

---

## Dependencies and Imports

- `baselines`
- `baselines.common`
- `baselines.common.cmd_util`
- `baselines.ppo1`
- `gym`
- `logger`
- `make_mujoco_env`
- `mlp_policy`
- `os`
- `tf_util`

---

## Key Components

**Function `train(num_timesteps, seed, model_path=None)`**

**Function `policy_fn(name, ob_space, ac_space)`**

**Function `__init__(self, env, scale)`**

**Function `reward(self, r)`**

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

**Generated**: 2025-11-18T22:41:01.314899Z
**Generator**: World's Best Repo Book Generator v1.0.0
