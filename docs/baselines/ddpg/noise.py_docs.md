# Documentation: noise.py

## File Metadata

- **File Path**: `baselines/ddpg/noise.py`
- **File Size**: 2,162 bytes
- **Lines of Code**: 68
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.580934

---

## Original Source Code

```python
import numpy as np


class AdaptiveParamNoiseSpec(object):
    def __init__(self, initial_stddev=0.1, desired_action_stddev=0.1, adoption_coefficient=1.01):
        self.initial_stddev = initial_stddev
        self.desired_action_stddev = desired_action_stddev
        self.adoption_coefficient = adoption_coefficient

        self.current_stddev = initial_stddev

    def adapt(self, distance):
        if distance > self.desired_action_stddev:
            # Decrease stddev.
            self.current_stddev /= self.adoption_coefficient
        else:
            # Increase stddev.
            self.current_stddev *= self.adoption_coefficient

    def get_stats(self):
        stats = {
            'param_noise_stddev': self.current_stddev,
        }
        return stats

    def __repr__(self):
        fmt = 'AdaptiveParamNoiseSpec(initial_stddev={}, desired_action_stddev={}, adoption_coefficient={})'
        return fmt.format(self.initial_stddev, self.desired_action_stddev, self.adoption_coefficient)


class ActionNoise(object):
    def reset(self):
        pass


class NormalActionNoise(ActionNoise):
    def __init__(self, mu, sigma):
        self.mu = mu
        self.sigma = sigma

    def __call__(self):
        return np.random.normal(self.mu, self.sigma)

    def __repr__(self):
        return 'NormalActionNoise(mu={}, sigma={})'.format(self.mu, self.sigma)


# Based on http://math.stackexchange.com/questions/1287634/implementing-ornstein-uhlenbeck-in-matlab
class OrnsteinUhlenbeckActionNoise(ActionNoise):
    def __init__(self, mu, sigma, theta=.15, dt=1e-2, x0=None):
        self.theta = theta
        self.mu = mu
        self.sigma = sigma
        self.dt = dt
        self.x0 = x0
        self.reset()

    def __call__(self):
        x = self.x_prev + self.theta * (self.mu - self.x_prev) * self.dt + self.sigma * np.sqrt(self.dt) * np.random.normal(size=self.mu.shape)
        self.x_prev = x
        return x

    def reset(self):
        self.x_prev = self.x0 if self.x0 is not None else np.zeros_like(self.mu)

    def __repr__(self):
        return 'OrnsteinUhlenbeckActionNoise(mu={}, sigma={})'.format(self.mu, self.sigma)

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ddpg/noise.py`

 Decrease stddev.
 Increase stddev.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 4
- Functions defined: 12
- Import statements: 1

---

## Dependencies and Imports

- `numpy`

---

## Key Components

**Function `__init__(self, initial_stddev=0.1, desired_action_stddev=0.1, adoption_coefficient=1.01)`**

**Function `adapt(self, distance)`**

**Function `get_stats(self)`**

**Function `__repr__(self)`**

**Function `reset(self)`**

**Function `__init__(self, mu, sigma)`**

**Function `__call__(self)`**

**Function `__repr__(self)`**

**Function `__init__(self, mu, sigma, theta=.15, dt=1e-2, x0=None)`**

**Function `__call__(self)`**

**Function `reset(self)`**

**Function `__repr__(self)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [ddpg_learner.py](../ddpg_learner.py_docs.md)
- [memory.py](../memory.py_docs.md)
- [test_smoke.py](../test_smoke.py_docs.md)
- [README.md](../README.md_docs.md)
- [ddpg.py](../ddpg.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.943284Z
**Generator**: World's Best Repo Book Generator v1.0.0
