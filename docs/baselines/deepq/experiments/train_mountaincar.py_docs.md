# Documentation: train_mountaincar.py

## File Metadata

- **File Path**: `baselines/deepq/experiments/train_mountaincar.py`
- **File Size**: 616 bytes
- **Lines of Code**: 27
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.584934

---

## Original Source Code

```python
import gym

from baselines import deepq
from baselines.common import models


def main():
    env = gym.make("MountainCar-v0")
    # Enabling layer_norm here is import for parameter space noise!
    act = deepq.learn(
        env,
        network=models.mlp(num_hidden=64, num_layers=1),
        lr=1e-3,
        total_timesteps=100000,
        buffer_size=50000,
        exploration_fraction=0.1,
        exploration_final_eps=0.1,
        print_freq=10,
        param_noise=True
    )
    print("Saving model to mountaincar_model.pkl")
    act.save("mountaincar_model.pkl")


if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/deepq/experiments/train_mountaincar.py`

 Enabling layer_norm here is import for parameter space noise!

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 6

---

## Dependencies and Imports

- `baselines`
- `baselines.common`
- `deepq`
- `for`
- `gym`
- `models`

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

- [enjoy_mountaincar.py](../enjoy_mountaincar.py_docs.md)
- [train_pong.py](../train_pong.py_docs.md)
- [custom_cartpole.py](../custom_cartpole.py_docs.md)
- [enjoy_cartpole.py](../enjoy_cartpole.py_docs.md)
- [train_cartpole.py](../train_cartpole.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.969504Z
**Generator**: World's Best Repo Book Generator v1.0.0
