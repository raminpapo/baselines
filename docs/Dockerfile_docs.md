# Documentation: Dockerfile

## File Metadata

- **File Path**: `Dockerfile`
- **File Size**: 465 bytes
- **Lines of Code**: 19
- **File Type**: no extension
- **Last Modified**: 2025-11-18T22:36:37.530933

---

## Original Source Code

```
FROM python:3.6

RUN apt-get -y update && apt-get -y install ffmpeg
# RUN apt-get -y update && apt-get -y install git wget python-dev python3-dev libopenmpi-dev python-pip zlib1g-dev cmake python-opencv

ENV CODE_DIR /root/code

COPY . $CODE_DIR/baselines
WORKDIR $CODE_DIR/baselines

# Clean up pycache and pyc files
RUN rm -rf __pycache__ && \
    find . -name "*.pyc" -delete && \
    pip install 'tensorflow < 2' && \
    pip install -e .[test]


CMD /bin/bash

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `Dockerfile`

 RUN apt-get -y update && apt-get -y install git wget python-dev python3-dev libopenmpi-dev python-pip zlib1g-dev cmake python-opencv
 Clean up pycache and pyc files

---

## Detailed Analysis

**General File Analysis:**
- Total lines: 19
- Non-empty lines: 12

---

## Dependencies and Imports

No explicit dependencies detected.

---

## Key Components

No key components extracted (analysis available for Python files).

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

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

**Generated**: 2025-11-18T22:41:00.900807Z
**Generator**: World's Best Repo Book Generator v1.0.0
