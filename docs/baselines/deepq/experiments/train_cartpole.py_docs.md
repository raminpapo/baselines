# Documentation: train_cartpole.py

## File Metadata

- **File Path**: `baselines/deepq/experiments/train_cartpole.py`
- **File Size**: 646 bytes
- **Lines of Code**: 31
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.584934

---

## Original Source Code

```python
import gym

from baselines import deepq


def callback(lcl, _glb):
    # stop training if reward exceeds 199
    is_solved = lcl['t'] > 100 and sum(lcl['episode_rewards'][-101:-1]) / 100 >= 199
    return is_solved


def main():
    env = gym.make("CartPole-v0")
    act = deepq.learn(
        env,
        network='mlp',
        lr=1e-3,
        total_timesteps=100000,
        buffer_size=50000,
        exploration_fraction=0.1,
        exploration_final_eps=0.02,
        print_freq=10,
        callback=callback
    )
    print("Saving model to cartpole_model.pkl")
    act.save("cartpole_model.pkl")


if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/deepq/experiments/train_cartpole.py`

 stop training if reward exceeds 199

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 2
- Import statements: 3

---

## Dependencies and Imports

- `baselines`
- `deepq`
- `gym`

---

## Key Components

**Function `callback(lcl, _glb)`**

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

**Generated**: 2025-11-18T22:41:00.979622Z
**Generator**: World's Best Repo Book Generator v1.0.0
