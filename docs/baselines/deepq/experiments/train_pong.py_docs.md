# Documentation: train_pong.py

## File Metadata

- **File Path**: `baselines/deepq/experiments/train_pong.py`
- **File Size**: 817 bytes
- **Lines of Code**: 35
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.585934

---

## Original Source Code

```python
from baselines import deepq
from baselines import bench
from baselines import logger
from baselines.common.atari_wrappers import make_atari


def main():
    logger.configure()
    env = make_atari('PongNoFrameskip-v4')
    env = bench.Monitor(env, logger.get_dir())
    env = deepq.wrap_atari_dqn(env)

    model = deepq.learn(
        env,
        "conv_only",
        convs=[(32, 8, 4), (64, 4, 2), (64, 3, 1)],
        hiddens=[256],
        dueling=True,
        lr=1e-4,
        total_timesteps=int(1e7),
        buffer_size=10000,
        exploration_fraction=0.1,
        exploration_final_eps=0.01,
        train_freq=4,
        learning_starts=10000,
        target_network_update_freq=1000,
        gamma=0.99,
    )

    model.save('pong_model.pkl')
    env.close()

if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/deepq/experiments/train_pong.py`

This file (train_pong.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 8

---

## Dependencies and Imports

- `baselines`
- `baselines.common.atari_wrappers`
- `bench`
- `deepq`
- `logger`
- `make_atari`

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
- [custom_cartpole.py](../custom_cartpole.py_docs.md)
- [enjoy_cartpole.py](../enjoy_cartpole.py_docs.md)
- [train_cartpole.py](../train_cartpole.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.973474Z
**Generator**: World's Best Repo Book Generator v1.0.0
