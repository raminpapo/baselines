# Keywords: trpo_mpi.py

**File**: `baselines/trpo_mpi/trpo_mpi.py`
**Total Keywords**: 47

---

## Keyword Index

- [ConfigProto](#configproto)
- [EpLenMean](#eplenmean)
- [EpRewMean](#eprewmean)
- [EpThisIter](#epthisiter)
- [EpisodesSoFar](#episodessofar)
- [GetFlat](#getflat)
- [GraphKeys](#graphkeys)
- [ImportError](#importerror)
- [MPI](#mpi)
- [MpiAdam](#mpiadam)
- [SetFromFlat](#setfromflat)
- [TimeElapsed](#timeelapsed)
- [TimestepsSoFar](#timestepssofar)
- [VecEnv](#vecenv)
- [add_vtarg_and_adv](#add-vtarg-and-adv)
- [allmean](#allmean)
- [baselines](#baselines)
- [baselines.common](#baselines.common)
- [baselines.common.cg](#baselines.common.cg)
- [baselines.common.input](#baselines.common.input)
- [baselines.common.mpi_adam](#baselines.common.mpi-adam)
- [baselines.common.policies](#baselines.common.policies)
- [baselines.common.tf_util](#baselines.common.tf-util)
- [build_policy](#build-policy)
- [cg](#cg)
- [collections](#collections)
- [colorize](#colorize)
- [contextlib](#contextlib)
- [contextmanager](#contextmanager)
- [deque](#deque)
- [explained_variance](#explained-variance)
- [fisher_vector_product](#fisher-vector-product)
- [flatten_lists](#flatten-lists)
- [get_pi_trainable_variables](#get-pi-trainable-variables)
- [get_trainable_variables](#get-trainable-variables)
- [get_variables](#get-variables)
- [get_vf_trainable_variables](#get-vf-trainable-variables)
- [learn](#learn)
- [logger](#logger)
- [mpi4py](#mpi4py)
- [observation_placeholder](#observation-placeholder)
- [set_global_seeds](#set-global-seeds)
- [tensorflow](#tensorflow)
- [time](#time)
- [timed](#timed)
- [timesteps_per_batch](#timesteps-per-batch)
- [traj_segment_generator](#traj-segment-generator)

---

## Keyword Definitions

### ConfigProto

**Type**: identifier  
**Line**: 161  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### EpLenMean

**Type**: identifier  
**Line**: 378  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### EpRewMean

**Type**: identifier  
**Line**: 379  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### EpThisIter

**Type**: identifier  
**Line**: 380  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### EpisodesSoFar

**Type**: identifier  
**Line**: 385  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### GetFlat

**Type**: identifier  
**Line**: 213  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### GraphKeys

**Type**: identifier  
**Line**: 398  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### ImportError

**Type**: identifier  
**Line**: 17  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### MPI

**Type**: import  
**Line**: 16  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### MpiAdam

**Type**: identifier  
**Line**: 9  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### SetFromFlat

**Type**: identifier  
**Line**: 214  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### TimeElapsed

**Type**: identifier  
**Line**: 387  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### TimestepsSoFar

**Type**: identifier  
**Line**: 386  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### VecEnv

**Type**: identifier  
**Line**: 118  
**Description**: Identifier found in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### add_vtarg_and_adv

**Type**: function  
**Line**: 76  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### allmean

**Type**: function  
**Line**: 245  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### baselines

**Type**: import  
**Line**: 2  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### baselines.common

**Type**: import  
**Line**: 1  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### baselines.common.cg

**Type**: import  
**Line**: 10  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### baselines.common.input

**Type**: import  
**Line**: 11  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### baselines.common.mpi_adam

**Type**: import  
**Line**: 9  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### baselines.common.policies

**Type**: import  
**Line**: 12  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### baselines.common.tf_util

**Type**: import  
**Line**: 3  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### build_policy

**Type**: import  
**Line**: 12  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### cg

**Type**: import  
**Line**: 10  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### collections

**Type**: import  
**Line**: 7  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### colorize

**Type**: import  
**Line**: 6  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### contextlib

**Type**: import  
**Line**: 13  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### contextmanager

**Type**: import  
**Line**: 13  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### deque

**Type**: import  
**Line**: 7  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### explained_variance

**Type**: import  
**Line**: 1  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### fisher_vector_product

**Type**: function  
**Line**: 310  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### flatten_lists

**Type**: function  
**Line**: 394  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### get_pi_trainable_variables

**Type**: function  
**Line**: 406  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### get_trainable_variables

**Type**: function  
**Line**: 400  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### get_variables

**Type**: function  
**Line**: 397  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### get_vf_trainable_variables

**Type**: function  
**Line**: 403  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### learn

**Type**: function  
**Line**: 89  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### logger

**Type**: import  
**Line**: 2  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### mpi4py

**Type**: import  
**Line**: 16  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### observation_placeholder

**Type**: import  
**Line**: 11  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### set_global_seeds

**Type**: import  
**Line**: 8  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### tensorflow

**Type**: import  
**Line**: 4  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### time

**Type**: import  
**Line**: 5  
**Description**: Module imported in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### timed

**Type**: function  
**Line**: 236  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### timesteps_per_batch

**Type**: class  
**Line**: 118  
**Description**: Class defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)

### traj_segment_generator

**Type**: function  
**Line**: 20  
**Description**: Function defined in trpo_mpi.py  
**File**: [trpo_mpi.py_docs.md](trpo_mpi.py_docs.md)


---

**Generated**: 2025-11-18T22:41:01.368620Z
