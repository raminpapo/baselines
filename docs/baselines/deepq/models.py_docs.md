# Documentation: models.py

## File Metadata

- **File Path**: `baselines/deepq/models.py`
- **File Size**: 2,194 bytes
- **Lines of Code**: 46
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.585934

---

## Original Source Code

```python
import tensorflow as tf
import tensorflow.contrib.layers as layers


def build_q_func(network, hiddens=[256], dueling=True, layer_norm=False, **network_kwargs):
    if isinstance(network, str):
        from baselines.common.models import get_network_builder
        network = get_network_builder(network)(**network_kwargs)

    def q_func_builder(input_placeholder, num_actions, scope, reuse=False):
        with tf.variable_scope(scope, reuse=reuse):
            latent = network(input_placeholder)
            if isinstance(latent, tuple):
                if latent[1] is not None:
                    raise NotImplementedError("DQN is not compatible with recurrent policies yet")
                latent = latent[0]

            latent = layers.flatten(latent)

            with tf.variable_scope("action_value"):
                action_out = latent
                for hidden in hiddens:
                    action_out = layers.fully_connected(action_out, num_outputs=hidden, activation_fn=None)
                    if layer_norm:
                        action_out = layers.layer_norm(action_out, center=True, scale=True)
                    action_out = tf.nn.relu(action_out)
                action_scores = layers.fully_connected(action_out, num_outputs=num_actions, activation_fn=None)

            if dueling:
                with tf.variable_scope("state_value"):
                    state_out = latent
                    for hidden in hiddens:
                        state_out = layers.fully_connected(state_out, num_outputs=hidden, activation_fn=None)
                        if layer_norm:
                            state_out = layers.layer_norm(state_out, center=True, scale=True)
                        state_out = tf.nn.relu(state_out)
                    state_score = layers.fully_connected(state_out, num_outputs=1, activation_fn=None)
                action_scores_mean = tf.reduce_mean(action_scores, 1)
                action_scores_centered = action_scores - tf.expand_dims(action_scores_mean, 1)
                q_out = state_score + action_scores_centered
            else:
                q_out = action_scores
            return q_out

    return q_func_builder

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/deepq/models.py`

This file (models.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 2
- Import statements: 4

---

## Dependencies and Imports

- `baselines.common.models`
- `get_network_builder`
- `tensorflow`
- `tensorflow.contrib.layers`

---

## Key Components

**Function `build_q_func(network, hiddens=[256], dueling=True, layer_norm=False, **network_kwargs)`**

**Function `q_func_builder(input_placeholder, num_actions, scope, reuse=False)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [README.md](../README.md_docs.md)
- [defaults.py](../defaults.py_docs.md)
- [build_graph.py](../build_graph.py_docs.md)
- [utils.py](../utils.py_docs.md)
- [deepq.py](../deepq.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.965068Z
**Generator**: World's Best Repo Book Generator v1.0.0
