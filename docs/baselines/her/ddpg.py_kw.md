# Keywords: ddpg.py

**File**: `baselines/her/ddpg.py`
**Total Keywords**: 52

---

## Keyword Index

- [ActorCritic](#actorcritic)
- [DDPG](#ddpg)
- [GraphKeys](#graphkeys)
- [MpiAdam](#mpiadam)
- [Normalizer](#normalizer)
- [OrderedDict](#ordereddict)
- [ReplayBuffer](#replaybuffer)
- [StagingArea](#stagingarea)
- [TensorFlow](#tensorflow)
- [__getstate__](#--getstate--)
- [__init__](#--init--)
- [__setstate__](#--setstate--)
- [_create_network](#-create-network)
- [_global_vars](#-global-vars)
- [_grads](#-grads)
- [_init_target_net](#-init-target-net)
- [_preprocess_og](#-preprocess-og)
- [_random_action](#-random-action)
- [_sync_optimizers](#-sync-optimizers)
- [_update](#-update)
- [_vars](#-vars)
- [baselines](#baselines)
- [baselines.common](#baselines.common)
- [baselines.common.mpi_adam](#baselines.common.mpi-adam)
- [baselines.her.normalizer](#baselines.her.normalizer)
- [baselines.her.replay_buffer](#baselines.her.replay-buffer)
- [baselines.her.util](#baselines.her.util)
- [clear_buffer](#clear-buffer)
- [collections](#collections)
- [data](#data)
- [dims_to_shapes](#dims-to-shapes)
- [each](#each)
- [get_actions](#get-actions)
- [get_current_buffer_size](#get-current-buffer-size)
- [init_demo_buffer](#init-demo-buffer)
- [logger](#logger)
- [logs](#logs)
- [numpy](#numpy)
- [pkl](#pkl)
- [primary](#primary)
- [sample_batch](#sample-batch)
- [save](#save)
- [stage_batch](#stage-batch)
- [step](#step)
- [store_episode](#store-episode)
- [tensorflow](#tensorflow)
- [tensorflow.contrib.staging](#tensorflow.contrib.staging)
- [tf_util](#tf-util)
- [that](#that)
- [the](#the)
- [train](#train)
- [update_target_net](#update-target-net)

---

## Keyword Definitions

### ActorCritic

**Type**: identifier  
**Line**: 38  
**Description**: Identifier found in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### DDPG

**Type**: class  
**Line**: 22  
**Description**: Class defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### GraphKeys

**Type**: identifier  
**Line**: 307  
**Description**: Identifier found in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### MpiAdam

**Type**: identifier  
**Line**: 12  
**Description**: Identifier found in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### Normalizer

**Type**: import  
**Line**: 10  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### OrderedDict

**Type**: identifier  
**Line**: 1  
**Description**: Identifier found in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### ReplayBuffer

**Type**: identifier  
**Line**: 11  
**Description**: Identifier found in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### StagingArea

**Type**: identifier  
**Line**: 5  
**Description**: Identifier found in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### TensorFlow

**Type**: identifier  
**Line**: 48  
**Description**: Identifier found in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### __getstate__

**Type**: function  
**Line**: 418  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### __init__

**Type**: function  
**Line**: 24  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### __setstate__

**Type**: function  
**Line**: 430  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### _create_network

**Type**: function  
**Line**: 315  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### _global_vars

**Type**: function  
**Line**: 311  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### _grads

**Type**: function  
**Line**: 249  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### _init_target_net

**Type**: function  
**Line**: 297  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### _preprocess_og

**Type**: function  
**Line**: 112  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### _random_action

**Type**: function  
**Line**: 109  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### _sync_optimizers

**Type**: function  
**Line**: 245  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### _update

**Type**: function  
**Line**: 259  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### _vars

**Type**: function  
**Line**: 306  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### baselines

**Type**: import  
**Line**: 7  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### baselines.common

**Type**: import  
**Line**: 13  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### baselines.common.mpi_adam

**Type**: import  
**Line**: 12  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### baselines.her.normalizer

**Type**: import  
**Line**: 10  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### baselines.her.replay_buffer

**Type**: import  
**Line**: 11  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### baselines.her.util

**Type**: import  
**Line**: 8  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### clear_buffer

**Type**: function  
**Line**: 303  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### collections

**Type**: import  
**Line**: 1  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### data

**Type**: import  
**Line**: 162  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### dims_to_shapes

**Type**: function  
**Line**: 16  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### each

**Type**: import  
**Line**: 51  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### get_actions

**Type**: function  
**Line**: 128  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### get_current_buffer_size

**Type**: function  
**Line**: 242  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### init_demo_buffer

**Type**: function  
**Line**: 160  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### logger

**Type**: import  
**Line**: 7  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### logs

**Type**: function  
**Line**: 406  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### numpy

**Type**: import  
**Line**: 3  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### pkl

**Type**: import  
**Line**: 419  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### primary

**Type**: import  
**Line**: 274  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### sample_batch

**Type**: function  
**Line**: 263  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### save

**Type**: function  
**Line**: 446  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### stage_batch

**Type**: function  
**Line**: 284  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### step

**Type**: function  
**Line**: 123  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### store_episode

**Type**: function  
**Line**: 217  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### tensorflow

**Type**: import  
**Line**: 4  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### tensorflow.contrib.staging

**Type**: import  
**Line**: 5  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### tf_util

**Type**: import  
**Line**: 13  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### that

**Type**: class  
**Line**: 38  
**Description**: Class defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### the

**Type**: import  
**Line**: 55  
**Description**: Module imported in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### train

**Type**: function  
**Line**: 290  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)

### update_target_net

**Type**: function  
**Line**: 300  
**Description**: Function defined in ddpg.py  
**File**: [ddpg.py_docs.md](ddpg.py_docs.md)


---

**Generated**: 2025-11-18T22:41:01.256765Z
