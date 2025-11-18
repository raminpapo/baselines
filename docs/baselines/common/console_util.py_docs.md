# Documentation: console_util.py

## File Metadata

- **File Path**: `baselines/common/console_util.py`
- **File Size**: 2,179 bytes
- **Lines of Code**: 81
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.539933

---

## Original Source Code

```python
from __future__ import print_function
from contextlib import contextmanager
import numpy as np
import time
import shlex
import subprocess

# ================================================================
# Misc
# ================================================================

def fmt_row(width, row, header=False):
    out = " | ".join(fmt_item(x, width) for x in row)
    if header: out = out + "\n" + "-"*len(out)
    return out

def fmt_item(x, l):
    if isinstance(x, np.ndarray):
        assert x.ndim==0
        x = x.item()
    if isinstance(x, (float, np.float32, np.float64)):
        v = abs(x)
        if (v < 1e-4 or v > 1e+4) and v > 0:
            rep = "%7.2e" % x
        else:
            rep = "%7.5f" % x
    else: rep = str(x)
    return " "*(l - len(rep)) + rep

color2num = dict(
    gray=30,
    red=31,
    green=32,
    yellow=33,
    blue=34,
    magenta=35,
    cyan=36,
    white=37,
    crimson=38
)

def colorize(string, color='green', bold=False, highlight=False):
    attr = []
    num = color2num[color]
    if highlight: num += 10
    attr.append(str(num))
    if bold: attr.append('1')
    return '\x1b[%sm%s\x1b[0m' % (';'.join(attr), string)

def print_cmd(cmd, dry=False):
    if isinstance(cmd, str):  # for shell=True
        pass
    else:
        cmd = ' '.join(shlex.quote(arg) for arg in cmd)
    print(colorize(('CMD: ' if not dry else 'DRY: ') + cmd))


def get_git_commit(cwd=None):
    return subprocess.check_output(['git', 'rev-parse', '--short', 'HEAD'], cwd=cwd).decode('utf8')

def get_git_commit_message(cwd=None):
    return subprocess.check_output(['git', 'show', '-s', '--format=%B', 'HEAD'], cwd=cwd).decode('utf8')

def ccap(cmd, dry=False, env=None, **kwargs):
    print_cmd(cmd, dry)
    if not dry:
        subprocess.check_call(cmd, env=env, **kwargs)


MESSAGE_DEPTH = 0

@contextmanager
def timed(msg):
    global MESSAGE_DEPTH #pylint: disable=W0603
    print(colorize('\t'*MESSAGE_DEPTH + '=: ' + msg, color='magenta'))
    tstart = time.time()
    MESSAGE_DEPTH += 1
    yield
    MESSAGE_DEPTH -= 1
    print(colorize('\t'*MESSAGE_DEPTH + "done in %.3f seconds"%(time.time() - tstart), color='magenta'))

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/console_util.py`

 ================================================================
 Misc
 ================================================================

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 8
- Import statements: 8

---

## Dependencies and Imports

- `__future__`
- `contextlib`
- `contextmanager`
- `numpy`
- `print_function`
- `shlex`
- `subprocess`
- `time`

---

## Key Components

**Function `fmt_row(width, row, header=False)`**

**Function `fmt_item(x, l)`**

**Function `colorize(string, color='green', bold=False, highlight=False)`**

**Function `print_cmd(cmd, dry=False)`**

**Function `get_git_commit(cwd=None)`**

**Function `get_git_commit_message(cwd=None)`**

**Function `ccap(cmd, dry=False, env=None, **kwargs)`**

**Function `timed(msg)`**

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

**Generated**: 2025-11-18T22:41:01.086185Z
**Generator**: World's Best Repo Book Generator v1.0.0
