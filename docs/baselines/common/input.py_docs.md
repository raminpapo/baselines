# Documentation: input.py

## File Metadata

- **File Path**: `baselines/common/input.py`
- **File Size**: 2,071 bytes
- **Lines of Code**: 65
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.540933

---

## Original Source Code

```python
import numpy as np
import tensorflow as tf
from gym.spaces import Discrete, Box, MultiDiscrete

def observation_placeholder(ob_space, batch_size=None, name='Ob'):
    '''
    Create placeholder to feed observations into of the size appropriate to the observation space

    Parameters:
    ----------

    ob_space: gym.Space     observation space

    batch_size: int         size of the batch to be fed into input. Can be left None in most cases.

    name: str               name of the placeholder

    Returns:
    -------

    tensorflow placeholder tensor
    '''

    assert isinstance(ob_space, Discrete) or isinstance(ob_space, Box) or isinstance(ob_space, MultiDiscrete), \
        'Can only deal with Discrete and Box observation spaces for now'

    dtype = ob_space.dtype
    if dtype == np.int8:
        dtype = np.uint8

    return tf.placeholder(shape=(batch_size,) + ob_space.shape, dtype=dtype, name=name)


def observation_input(ob_space, batch_size=None, name='Ob'):
    '''
    Create placeholder to feed observations into of the size appropriate to the observation space, and add input
    encoder of the appropriate type.
    '''

    placeholder = observation_placeholder(ob_space, batch_size, name)
    return placeholder, encode_observation(ob_space, placeholder)

def encode_observation(ob_space, placeholder):
    '''
    Encode input in the way that is appropriate to the observation space

    Parameters:
    ----------

    ob_space: gym.Space             observation space

    placeholder: tf.placeholder     observation input placeholder
    '''
    if isinstance(ob_space, Discrete):
        return tf.to_float(tf.one_hot(placeholder, ob_space.n))
    elif isinstance(ob_space, Box):
        return tf.to_float(placeholder)
    elif isinstance(ob_space, MultiDiscrete):
        placeholder = tf.cast(placeholder, tf.int32)
        one_hots = [tf.to_float(tf.one_hot(placeholder[..., i], ob_space.nvec[i])) for i in range(placeholder.shape[-1])]
        return tf.concat(one_hots, axis=-1)
    else:
        raise NotImplementedError


```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/input.py`



---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 3
- Import statements: 4

---

## Dependencies and Imports

- `Discrete`
- `gym.spaces`
- `numpy`
- `tensorflow`

---

## Key Components

**Function `observation_placeholder(ob_space, batch_size=None, name='Ob')`**

**Function `observation_input(ob_space, batch_size=None, name='Ob')`**

**Function `encode_observation(ob_space, placeholder)`**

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

**Generated**: 2025-11-18T22:41:01.093793Z
**Generator**: World's Best Repo Book Generator v1.0.0
