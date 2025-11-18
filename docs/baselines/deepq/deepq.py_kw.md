# Keywords: deepq.py

**File**: `baselines/deepq/deepq.py`
**Total Keywords**: 38

---

## Keyword Index

- [1.](#1.)
- [ActWrapper](#actwrapper)
- [AdamOptimizer](#adamoptimizer)
- [LinearSchedule](#linearschedule)
- [ObservationInput](#observationinput)
- [PrioritizedReplayBuffer](#prioritizedreplaybuffer)
- [ReplayBuffer](#replaybuffer)
- [TemporaryDirectory](#temporarydirectory)
- [ZipFile](#zipfile)
- [__call__](#--call--)
- [__init__](#--init--)
- [baselines](#baselines)
- [baselines.common](#baselines.common)
- [baselines.common.schedules](#baselines.common.schedules)
- [baselines.common.tf_util](#baselines.common.tf-util)
- [baselines.deepq.models](#baselines.deepq.models)
- [baselines.deepq.replay_buffer](#baselines.deepq.replay-buffer)
- [baselines.deepq.utils](#baselines.deepq.utils)
- [build_q_func](#build-q-func)
- [cloudpickle](#cloudpickle)
- [deepq](#deepq)
- [get_session](#get-session)
- [initial](#initial)
- [learn](#learn)
- [load_act](#load-act)
- [load_variables](#load-variables)
- [logger](#logger)
- [make_obs_ph](#make-obs-ph)
- [numpy](#numpy)
- [os](#os)
- [replay](#replay)
- [save](#save)
- [save_act](#save-act)
- [set_global_seeds](#set-global-seeds)
- [step](#step)
- [tempfile](#tempfile)
- [tensorflow](#tensorflow)
- [zipfile](#zipfile)

---

## Keyword Definitions

### 1.

**Type**: import  
**Line**: 230  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### ActWrapper

**Type**: class  
**Line**: 23  
**Description**: Class defined in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### AdamOptimizer

**Type**: identifier  
**Line**: 205  
**Description**: Identifier found in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### LinearSchedule

**Type**: identifier  
**Line**: 12  
**Description**: Identifier found in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### ObservationInput

**Type**: identifier  
**Line**: 17  
**Description**: Identifier found in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### PrioritizedReplayBuffer

**Type**: identifier  
**Line**: 16  
**Description**: Identifier found in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### ReplayBuffer

**Type**: identifier  
**Line**: 16  
**Description**: Identifier found in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### TemporaryDirectory

**Type**: identifier  
**Line**: 36  
**Description**: Identifier found in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### ZipFile

**Type**: identifier  
**Line**: 41  
**Description**: Identifier found in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### __call__

**Type**: function  
**Line**: 46  
**Description**: Function defined in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### __init__

**Type**: function  
**Line**: 24  
**Description**: Function defined in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### baselines

**Type**: import  
**Line**: 11  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### baselines.common

**Type**: import  
**Line**: 13  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### baselines.common.schedules

**Type**: import  
**Line**: 12  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### baselines.common.tf_util

**Type**: import  
**Line**: 9  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### baselines.deepq.models

**Type**: import  
**Line**: 20  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### baselines.deepq.replay_buffer

**Type**: import  
**Line**: 16  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### baselines.deepq.utils

**Type**: import  
**Line**: 17  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### build_q_func

**Type**: import  
**Line**: 20  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### cloudpickle

**Type**: import  
**Line**: 6  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### deepq

**Type**: import  
**Line**: 15  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### get_session

**Type**: import  
**Line**: 19  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### initial

**Type**: import  
**Line**: 167  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### learn

**Type**: function  
**Line**: 95  
**Description**: Function defined in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### load_act

**Type**: function  
**Line**: 78  
**Description**: Function defined in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### load_variables

**Type**: import  
**Line**: 10  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### logger

**Type**: import  
**Line**: 11  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### make_obs_ph

**Type**: function  
**Line**: 198  
**Description**: Function defined in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### numpy

**Type**: import  
**Line**: 7  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### os

**Type**: import  
**Line**: 1  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### replay

**Type**: import  
**Line**: 146  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### save

**Type**: function  
**Line**: 74  
**Description**: Function defined in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### save_act

**Type**: function  
**Line**: 55  
**Description**: Function defined in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### set_global_seeds

**Type**: import  
**Line**: 13  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### step

**Type**: function  
**Line**: 49  
**Description**: Function defined in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### tempfile

**Type**: import  
**Line**: 2  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### tensorflow

**Type**: import  
**Line**: 4  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)

### zipfile

**Type**: import  
**Line**: 5  
**Description**: Module imported in deepq.py  
**File**: [deepq.py_docs.md](deepq.py_docs.md)


---

**Generated**: 2025-11-18T22:41:00.961172Z
