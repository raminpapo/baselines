# Documentation: models.py

## File Metadata

- **File Path**: `baselines/ddpg/models.py`
- **File Size**: 1,941 bytes
- **Lines of Code**: 52
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.580934

---

## Original Source Code

```python
import tensorflow as tf
from baselines.common.models import get_network_builder


class Model(object):
    def __init__(self, name, network='mlp', **network_kwargs):
        self.name = name
        self.network_builder = get_network_builder(network)(**network_kwargs)

    @property
    def vars(self):
        return tf.get_collection(tf.GraphKeys.GLOBAL_VARIABLES, scope=self.name)

    @property
    def trainable_vars(self):
        return tf.get_collection(tf.GraphKeys.TRAINABLE_VARIABLES, scope=self.name)

    @property
    def perturbable_vars(self):
        return [var for var in self.trainable_vars if 'LayerNorm' not in var.name]


class Actor(Model):
    def __init__(self, nb_actions, name='actor', network='mlp', **network_kwargs):
        super().__init__(name=name, network=network, **network_kwargs)
        self.nb_actions = nb_actions

    def __call__(self, obs, reuse=False):
        with tf.variable_scope(self.name, reuse=tf.AUTO_REUSE):
            x = self.network_builder(obs)
            x = tf.layers.dense(x, self.nb_actions, kernel_initializer=tf.random_uniform_initializer(minval=-3e-3, maxval=3e-3))
            x = tf.nn.tanh(x)
        return x


class Critic(Model):
    def __init__(self, name='critic', network='mlp', **network_kwargs):
        super().__init__(name=name, network=network, **network_kwargs)
        self.layer_norm = True

    def __call__(self, obs, action, reuse=False):
        with tf.variable_scope(self.name, reuse=tf.AUTO_REUSE):
            x = tf.concat([obs, action], axis=-1) # this assumes observation and action can be concatenated
            x = self.network_builder(x)
            x = tf.layers.dense(x, 1, kernel_initializer=tf.random_uniform_initializer(minval=-3e-3, maxval=3e-3), name='output')
        return x

    @property
    def output_vars(self):
        output_vars = [var for var in self.trainable_vars if 'output' in var.name]
        return output_vars

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/ddpg/models.py`

This file (models.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 3
- Functions defined: 9
- Import statements: 3

---

## Dependencies and Imports

- `baselines.common.models`
- `get_network_builder`
- `tensorflow`

---

## Key Components

**Function `__init__(self, name, network='mlp', **network_kwargs)`**

**Function `vars(self)`**

**Function `trainable_vars(self)`**

**Function `perturbable_vars(self)`**

**Function `__init__(self, nb_actions, name='actor', network='mlp', **network_kwargs)`**

**Function `__call__(self, obs, reuse=False)`**

**Function `__init__(self, name='critic', network='mlp', **network_kwargs)`**

**Function `__call__(self, obs, action, reuse=False)`**

**Function `output_vars(self)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

⚠️ **Security**: Contains password/secret/key references - verify no hardcoded credentials

---

## Related Files

- [ddpg_learner.py](../ddpg_learner.py_docs.md)
- [memory.py](../memory.py_docs.md)
- [test_smoke.py](../test_smoke.py_docs.md)
- [README.md](../README.md_docs.md)
- [noise.py](../noise.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.949644Z
**Generator**: World's Best Repo Book Generator v1.0.0
