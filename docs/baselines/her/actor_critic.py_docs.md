# Documentation: actor_critic.py

## File Metadata

- **File Path**: `baselines/her/actor_critic.py`
- **File Size**: 1,996 bytes
- **Lines of Code**: 45
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.619934

---

## Original Source Code

```python
import tensorflow as tf
from baselines.her.util import store_args, nn


class ActorCritic:
    @store_args
    def __init__(self, inputs_tf, dimo, dimg, dimu, max_u, o_stats, g_stats, hidden, layers,
                 **kwargs):
        """The actor-critic network and related training code.

        Args:
            inputs_tf (dict of tensors): all necessary inputs for the network: the
                observation (o), the goal (g), and the action (u)
            dimo (int): the dimension of the observations
            dimg (int): the dimension of the goals
            dimu (int): the dimension of the actions
            max_u (float): the maximum magnitude of actions; action outputs will be scaled
                accordingly
            o_stats (baselines.her.Normalizer): normalizer for observations
            g_stats (baselines.her.Normalizer): normalizer for goals
            hidden (int): number of hidden units that should be used in hidden layers
            layers (int): number of hidden layers
        """
        self.o_tf = inputs_tf['o']
        self.g_tf = inputs_tf['g']
        self.u_tf = inputs_tf['u']

        # Prepare inputs for actor and critic.
        o = self.o_stats.normalize(self.o_tf)
        g = self.g_stats.normalize(self.g_tf)
        input_pi = tf.concat(axis=1, values=[o, g])  # for actor

        # Networks.
        with tf.variable_scope('pi'):
            self.pi_tf = self.max_u * tf.tanh(nn(
                input_pi, [self.hidden] * self.layers + [self.dimu]))
        with tf.variable_scope('Q'):
            # for policy training
            input_Q = tf.concat(axis=1, values=[o, g, self.pi_tf / self.max_u])
            self.Q_pi_tf = nn(input_Q, [self.hidden] * self.layers + [1])
            # for critic training
            input_Q = tf.concat(axis=1, values=[o, g, self.u_tf / self.max_u])
            self._input_Q = input_Q  # exposed for tests
            self.Q_tf = nn(input_Q, [self.hidden] * self.layers + [1], reuse=True)

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/her/actor_critic.py`

The actor-critic network and related training code.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 1
- Functions defined: 1
- Import statements: 3

---

## Dependencies and Imports

- `baselines.her.util`
- `store_args`
- `tensorflow`

---

## Key Components

**Class `ActorCritic`**: The actor-critic network and related training code.

        Args:
            inputs_tf (dict of tensors): all necessary inputs for the network: the
                observation (o), the goal (g), and

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [rollout.py](../rollout.py_docs.md)
- [README.md](../README.md_docs.md)
- [her.py](../her.py_docs.md)
- [normalizer.py](../normalizer.py_docs.md)
- [her_sampler.py](../her_sampler.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.250157Z
**Generator**: World's Best Repo Book Generator v1.0.0
