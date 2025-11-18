# Documentation: runners.py

## File Metadata

- **File Path**: `baselines/common/runners.py`
- **File Size**: 670 bytes
- **Lines of Code**: 20
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.568934

---

## Original Source Code

```python
import numpy as np
from abc import ABC, abstractmethod

class AbstractEnvRunner(ABC):
    def __init__(self, *, env, model, nsteps):
        self.env = env
        self.model = model
        self.nenv = nenv = env.num_envs if hasattr(env, 'num_envs') else 1
        self.batch_ob_shape = (nenv*nsteps,) + env.observation_space.shape
        self.obs = np.zeros((nenv,) + env.observation_space.shape, dtype=env.observation_space.dtype.name)
        self.obs[:] = env.reset()
        self.nsteps = nsteps
        self.states = model.initial_state
        self.dones = [False for _ in range(nenv)]

    @abstractmethod
    def run(self):
        raise NotImplementedError


```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/runners.py`

This file (runners.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 1
- Functions defined: 2
- Import statements: 3

---

## Dependencies and Imports

- `ABC`
- `abc`
- `numpy`

---

## Key Components

**Function `__init__(self, *, env, model, nsteps)`**

**Function `run(self)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [mpi_adam.py](../mpi_adam.py_docs.md)
- [retro_wrappers.py](../retro_wrappers.py_docs.md)
- [schedules.py](../schedules.py_docs.md)
- [math_util.py](../math_util.py_docs.md)
- [plot_util.py](../plot_util.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.102630Z
**Generator**: World's Best Repo Book Generator v1.0.0
