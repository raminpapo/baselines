# Documentation: enjoy_pong.py

## File Metadata

- **File Path**: `baselines/deepq/experiments/enjoy_pong.py`
- **File Size**: 625 bytes
- **Lines of Code**: 29
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.584934

---

## Original Source Code

```python
import gym
from baselines import deepq


def main():
    env = gym.make("PongNoFrameskip-v4")
    env = deepq.wrap_atari_dqn(env)
    model = deepq.learn(
        env,
        "conv_only",
        convs=[(32, 8, 4), (64, 4, 2), (64, 3, 1)],
        hiddens=[256],
        dueling=True,
        total_timesteps=0
    )

    while True:
        obs, done = env.reset(), False
        episode_rew = 0
        while not done:
            env.render()
            obs, rew, done, _ = env.step(model(obs[None])[0])
            episode_rew += rew
        print("Episode reward", episode_rew)


if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/deepq/experiments/enjoy_pong.py`

This file (enjoy_pong.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 3

---

## Dependencies and Imports

- `baselines`
- `deepq`
- `gym`

---

## Key Components

**Function `main()`**

---

## Usage Examples

This file contains executable code (check `__main__` block in source).

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [train_mountaincar.py](../train_mountaincar.py_docs.md)
- [enjoy_mountaincar.py](../enjoy_mountaincar.py_docs.md)
- [train_pong.py](../train_pong.py_docs.md)
- [custom_cartpole.py](../custom_cartpole.py_docs.md)
- [enjoy_cartpole.py](../enjoy_cartpole.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.981520Z
**Generator**: World's Best Repo Book Generator v1.0.0
