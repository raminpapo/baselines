# Documentation: enjoy_cartpole.py

## File Metadata

- **File Path**: `baselines/deepq/experiments/enjoy_cartpole.py`
- **File Size**: 486 bytes
- **Lines of Code**: 22
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.584934

---

## Original Source Code

```python
import gym

from baselines import deepq


def main():
    env = gym.make("CartPole-v0")
    act = deepq.learn(env, network='mlp', total_timesteps=0, load_path="cartpole_model.pkl")

    while True:
        obs, done = env.reset(), False
        episode_rew = 0
        while not done:
            env.render()
            obs, rew, done, _ = env.step(act(obs[None])[0])
            episode_rew += rew
        print("Episode reward", episode_rew)


if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/deepq/experiments/enjoy_cartpole.py`

This file (enjoy_cartpole.py) is a .py file in the repository.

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
- [train_cartpole.py](../train_cartpole.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.977596Z
**Generator**: World's Best Repo Book Generator v1.0.0
