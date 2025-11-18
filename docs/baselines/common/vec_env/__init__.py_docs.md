# Documentation: __init__.py

## File Metadata

- **File Path**: `baselines/common/vec_env/__init__.py`
- **File Size**: 668 bytes
- **Lines of Code**: 11
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.575934

---

## Original Source Code

```python
from .vec_env import AlreadySteppingError, NotSteppingError, VecEnv, VecEnvWrapper, VecEnvObservationWrapper, CloudpickleWrapper
from .dummy_vec_env import DummyVecEnv
from .shmem_vec_env import ShmemVecEnv
from .subproc_vec_env import SubprocVecEnv
from .vec_frame_stack import VecFrameStack
from .vec_monitor import VecMonitor
from .vec_normalize import VecNormalize
from .vec_remove_dict_obs import VecExtractDictObs

__all__ = ['AlreadySteppingError', 'NotSteppingError', 'VecEnv', 'VecEnvWrapper', 'VecEnvObservationWrapper', 'CloudpickleWrapper', 'DummyVecEnv', 'ShmemVecEnv', 'SubprocVecEnv', 'VecFrameStack', 'VecMonitor', 'VecNormalize', 'VecExtractDictObs']

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/vec_env/__init__.py`

This file (__init__.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 0
- Import statements: 16

---

## Dependencies and Imports

- `.dummy_vec_env`
- `.shmem_vec_env`
- `.subproc_vec_env`
- `.vec_env`
- `.vec_frame_stack`
- `.vec_monitor`
- `.vec_normalize`
- `.vec_remove_dict_obs`
- `AlreadySteppingError`
- `DummyVecEnv`
- `ShmemVecEnv`
- `SubprocVecEnv`
- `VecExtractDictObs`
- `VecFrameStack`
- `VecMonitor`
- `VecNormalize`

---

## Key Components

No key components extracted (analysis available for Python files).

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

⚠️ **Security**: Uses pickle - be cautious with untrusted data

---

## Related Files

- [vec_remove_dict_obs.py](../vec_remove_dict_obs.py_docs.md)
- [test_video_recorder.py](../test_video_recorder.py_docs.md)
- [vec_normalize.py](../vec_normalize.py_docs.md)
- [vec_video_recorder.py](../vec_video_recorder.py_docs.md)
- [test_vec_env.py](../test_vec_env.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.165905Z
**Generator**: World's Best Repo Book Generator v1.0.0
