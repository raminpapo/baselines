# Documentation: statistics.py

## File Metadata

- **File Path**: `baselines/gail/statistics.py`
- **File Size**: 1,802 bytes
- **Lines of Code**: 46
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.618934

---

## Original Source Code

```python
'''
This code is highly based on https://github.com/carpedm20/deep-rl-tensorflow/blob/master/agents/statistic.py
'''

import tensorflow as tf
import numpy as np

import baselines.common.tf_util as U


class stats():

    def __init__(self, scalar_keys=[], histogram_keys=[]):
        self.scalar_keys = scalar_keys
        self.histogram_keys = histogram_keys
        self.scalar_summaries = []
        self.scalar_summaries_ph = []
        self.histogram_summaries_ph = []
        self.histogram_summaries = []
        with tf.variable_scope('summary'):
            for k in scalar_keys:
                ph = tf.placeholder('float32', None, name=k+'.scalar.summary')
                sm = tf.summary.scalar(k+'.scalar.summary', ph)
                self.scalar_summaries_ph.append(ph)
                self.scalar_summaries.append(sm)
            for k in histogram_keys:
                ph = tf.placeholder('float32', None, name=k+'.histogram.summary')
                sm = tf.summary.scalar(k+'.histogram.summary', ph)
                self.histogram_summaries_ph.append(ph)
                self.histogram_summaries.append(sm)

        self.summaries = tf.summary.merge(self.scalar_summaries+self.histogram_summaries)

    def add_all_summary(self, writer, values, iter):
        # Note that the order of the incoming ```values``` should be the same as the that of the
        #            ```scalar_keys``` given in ```__init__```
        if np.sum(np.isnan(values)+0) != 0:
            return
        sess = U.get_session()
        keys = self.scalar_summaries_ph + self.histogram_summaries_ph
        feed_dict = {}
        for k, v in zip(keys, values):
            feed_dict.update({k: v})
        summaries_str = sess.run(self.summaries, feed_dict)
        writer.add_summary(summaries_str, iter)

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/gail/statistics.py`




---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 1
- Functions defined: 2
- Import statements: 3

---

## Dependencies and Imports

- `baselines.common.tf_util`
- `numpy`
- `tensorflow`

---

## Key Components

**Function `__init__(self, scalar_keys=[], histogram_keys=[])`**

**Function `add_all_summary(self, writer, values, iter)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

⚠️ **Security**: Contains password/secret/key references - verify no hardcoded credentials

---

## Related Files

- [trpo_mpi.py](../trpo_mpi.py_docs.md)
- [behavior_clone.py](../behavior_clone.py_docs.md)
- [gail-eval.py](../gail-eval.py_docs.md)
- [adversary.py](../adversary.py_docs.md)
- [README.md](../README.md_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.354479Z
**Generator**: World's Best Repo Book Generator v1.0.0
