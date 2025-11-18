# Documentation: setup.py

## File Metadata

- **File Path**: `setup.py`
- **File Size**: 1,670 bytes
- **Lines of Code**: 61
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.641934

---

## Original Source Code

```python
import re
from setuptools import setup, find_packages
import sys

if sys.version_info.major != 3:
    print('This Python is only compatible with Python 3, but you are running '
          'Python {}. The installation will likely fail.'.format(sys.version_info.major))


extras = {
    'test': [
        'filelock',
        'pytest',
        'pytest-forked',
        'atari-py',
        'matplotlib',
        'pandas'
    ],
    'mpi': [
        'mpi4py'
    ]
}

all_deps = []
for group_name in extras:
    all_deps += extras[group_name]

extras['all'] = all_deps

setup(name='baselines',
      packages=[package for package in find_packages()
                if package.startswith('baselines')],
      install_requires=[
          'gym>=0.15.4, <0.16.0',
          'scipy',
          'tqdm',
          'joblib',
          'cloudpickle',
          'click',
          'opencv-python'
      ],
      extras_require=extras,
      description='OpenAI baselines: high quality implementations of reinforcement learning algorithms',
      author='OpenAI',
      url='https://github.com/openai/baselines',
      author_email='gym@openai.com',
      version='0.1.6')


# ensure there is some tensorflow build with version above 1.4
import pkg_resources
tf_pkg = None
for tf_pkg_name in ['tensorflow', 'tensorflow-gpu', 'tf-nightly', 'tf-nightly-gpu']:
    try:
        tf_pkg = pkg_resources.get_distribution(tf_pkg_name)
    except pkg_resources.DistributionNotFound:
        pass
assert tf_pkg is not None, 'TensorFlow needed, of version above 1.4'
from distutils.version import LooseVersion
assert LooseVersion(re.sub(r'-?rc\d+$', '', tf_pkg.version)) >= LooseVersion('1.4.0')

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `setup.py`

This file (setup.py) is a .py file in the repository.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 0
- Import statements: 7

---

## Dependencies and Imports

- `LooseVersion`
- `distutils.version`
- `pkg_resources`
- `re`
- `setup`
- `setuptools`
- `sys`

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

- [.benchmark_pattern](../.benchmark_pattern_docs.md)
- [README.md](../README.md_docs.md)
- [.gitignore](../.gitignore_docs.md)
- [setup.cfg](../setup.cfg_docs.md)
- [benchmarks_mujoco1M.htm](../benchmarks_mujoco1M.htm_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:00.903215Z
**Generator**: World's Best Repo Book Generator v1.0.0
