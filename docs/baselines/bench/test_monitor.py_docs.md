# Documentation: test_monitor.py

## File Metadata

- **File Path**: `baselines/bench/test_monitor.py`
- **File Size**: 861 bytes
- **Lines of Code**: 32
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.538933

---

## Original Source Code

```python
from .monitor import Monitor
import gym
import json

def test_monitor():
    import pandas
    import os
    import uuid

    env = gym.make("CartPole-v1")
    env.seed(0)
    mon_file = "/tmp/baselines-test-%s.monitor.csv" % uuid.uuid4()
    menv = Monitor(env, mon_file)
    menv.reset()
    for _ in range(1000):
        _, _, done, _ = menv.step(0)
        if done:
            menv.reset()

    f = open(mon_file, 'rt')

    firstline = f.readline()
    assert firstline.startswith('#')
    metadata = json.loads(firstline[1:])
    assert metadata['env_id'] == "CartPole-v1"
    assert set(metadata.keys()) == {'env_id', 't_start'},  "Incorrect keys in monitor metadata"

    last_logline = pandas.read_csv(f, index_col=None)
    assert set(last_logline.keys()) == {'l', 't', 'r'}, "Incorrect keys in monitor logline"
    f.close()
    os.remove(mon_file)

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/bench/test_monitor.py`

This file (test_monitor.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 7

---

## Dependencies and Imports

- `.monitor`
- `Monitor`
- `gym`
- `json`
- `os`
- `pandas`
- `uuid`

---

## Key Components

**Function `test_monitor()`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

⚠️ **Security**: Contains password/secret/key references - verify no hardcoded credentials

---

## Related Files

- [benchmarks.py](../benchmarks.py_docs.md)
- [monitor.py](../monitor.py_docs.md)
- [__init__.py](../__init__.py_docs.md)

---

## Testing

This appears to be a test file. Run with your testing framework (e.g., pytest, unittest).

---

**Generated**: 2025-11-18T22:41:01.285210Z
**Generator**: World's Best Repo Book Generator v1.0.0
