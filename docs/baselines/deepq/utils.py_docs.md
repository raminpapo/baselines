# Documentation: utils.py

## File Metadata

- **File Path**: `baselines/deepq/utils.py`
- **File Size**: 1,885 bytes
- **Lines of Code**: 60
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.585934

---

## Original Source Code

```python
from baselines.common.input import observation_input
from baselines.common.tf_util import adjust_shape

# ================================================================
# Placeholders
# ================================================================


class TfInput(object):
    def __init__(self, name="(unnamed)"):
        """Generalized Tensorflow placeholder. The main differences are:
            - possibly uses multiple placeholders internally and returns multiple values
            - can apply light postprocessing to the value feed to placeholder.
        """
        self.name = name

    def get(self):
        """Return the tf variable(s) representing the possibly postprocessed value
        of placeholder(s).
        """
        raise NotImplementedError

    def make_feed_dict(self, data):
        """Given data input it to the placeholder(s)."""
        raise NotImplementedError


class PlaceholderTfInput(TfInput):
    def __init__(self, placeholder):
        """Wrapper for regular tensorflow placeholder."""
        super().__init__(placeholder.name)
        self._placeholder = placeholder

    def get(self):
        return self._placeholder

    def make_feed_dict(self, data):
        return {self._placeholder: adjust_shape(self._placeholder, data)}


class ObservationInput(PlaceholderTfInput):
    def __init__(self, observation_space, name=None):
        """Creates an input placeholder tailored to a specific observation space

        Parameters
        ----------

        observation_space:
                observation space of the environment. Should be one of the gym.spaces types
        name: str
                tensorflow name of the underlying placeholder
        """
        inpt, self.processed_inpt = observation_input(observation_space, name=name)
        super().__init__(inpt)

    def get(self):
        return self.processed_inpt



```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/deepq/utils.py`

 ================================================================
 Placeholders
 ================================================================
Generalized Tensorflow placeholder. The main differences are:


---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 3
- Functions defined: 8
- Import statements: 4

---

## Dependencies and Imports

- `adjust_shape`
- `baselines.common.input`
- `baselines.common.tf_util`
- `observation_input`

---

## Key Components

**Class `TfInput`**: Generalized Tensorflow placeholder. The main differences are:
            - possibly uses multiple placeholders internally and returns multiple values
            - can apply light postprocessing to t

**Class `PlaceholderTfInput`**: Wrapper for regular tensorflow placeholder.

**Class `ObservationInput`**: Creates an input placeholder tailored to a specific observation space

        Parameters
        ----------

        observation_space:
                observation space of the environment. Should be

**Function `__init__(self, name="(unnamed)`**

**Function `get(self)`**

**Function `make_feed_dict(self, data)`**

**Function `__init__(self, placeholder)`**

**Function `get(self)`**

**Function `make_feed_dict(self, data)`**

**Function `__init__(self, observation_space, name=None)`**

**Function `get(self)`**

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
- [deepq.py](../deepq.py_docs.md)
- [__init__.py](../__init__.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.958181Z
**Generator**: World's Best Repo Book Generator v1.0.0
