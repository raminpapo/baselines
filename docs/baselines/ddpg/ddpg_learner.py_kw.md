# Keywords: ddpg_learner.py

**File**: `baselines/ddpg/ddpg_learner.py`
**Total Keywords**: 38

---

## Keyword Index

- [DDPG](#ddpg)
- [ImportError](#importerror)
- [MPI](#mpi)
- [MpiAdam](#mpiadam)
- [RunningMeanStd](#runningmeanstd)
- [__init__](#--init--)
- [adapt_param_noise](#adapt-param-noise)
- [baselines](#baselines)
- [baselines.common.mpi_adam](#baselines.common.mpi-adam)
- [baselines.common.mpi_running_mean_std](#baselines.common.mpi-running-mean-std)
- [baselines.common.tf_util](#baselines.common.tf-util)
- [copy](#copy)
- [denormalize](#denormalize)
- [functools](#functools)
- [get_perturbed_actor_updates](#get-perturbed-actor-updates)
- [get_stats](#get-stats)
- [get_target_updates](#get-target-updates)
- [initialize](#initialize)
- [logger](#logger)
- [mpi4py](#mpi4py)
- [normalize](#normalize)
- [numpy](#numpy)
- [reduce](#reduce)
- [reduce_std](#reduce-std)
- [reduce_var](#reduce-var)
- [reset](#reset)
- [setup_actor_optimizer](#setup-actor-optimizer)
- [setup_critic_optimizer](#setup-critic-optimizer)
- [setup_param_noise](#setup-param-noise)
- [setup_popart](#setup-popart)
- [setup_stats](#setup-stats)
- [setup_target_network_updates](#setup-target-network-updates)
- [step](#step)
- [store_transition](#store-transition)
- [tensorflow](#tensorflow)
- [tensorflow.contrib](#tensorflow.contrib)
- [train](#train)
- [update_target_net](#update-target-net)

---

## Keyword Definitions

### DDPG

**Type**: class  
**Line**: 66  
**Description**: Class defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### ImportError

**Type**: identifier  
**Line**: 14  
**Description**: Identifier found in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### MPI

**Type**: import  
**Line**: 13  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### MpiAdam

**Type**: identifier  
**Line**: 9  
**Description**: Identifier found in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### RunningMeanStd

**Type**: identifier  
**Line**: 11  
**Description**: Identifier found in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### __init__

**Type**: function  
**Line**: 67  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### adapt_param_noise

**Type**: function  
**Line**: 362  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### baselines

**Type**: import  
**Line**: 8  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### baselines.common.mpi_adam

**Type**: import  
**Line**: 9  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### baselines.common.mpi_running_mean_std

**Type**: import  
**Line**: 11  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### baselines.common.tf_util

**Type**: import  
**Line**: 10  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### copy

**Type**: import  
**Line**: 1  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### denormalize

**Type**: function  
**Line**: 23  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### functools

**Type**: import  
**Line**: 2  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### get_perturbed_actor_updates

**Type**: function  
**Line**: 50  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### get_stats

**Type**: function  
**Line**: 343  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### get_target_updates

**Type**: function  
**Line**: 36  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### initialize

**Type**: function  
**Line**: 333  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### logger

**Type**: import  
**Line**: 8  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### mpi4py

**Type**: import  
**Line**: 13  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### normalize

**Type**: function  
**Line**: 17  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### numpy

**Type**: import  
**Line**: 4  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### reduce

**Type**: import  
**Line**: 2  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### reduce_std

**Type**: function  
**Line**: 28  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### reduce_var

**Type**: function  
**Line**: 31  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### reset

**Type**: function  
**Line**: 389  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### setup_actor_optimizer

**Type**: function  
**Line**: 172  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### setup_critic_optimizer

**Type**: function  
**Line**: 183  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### setup_param_noise

**Type**: function  
**Line**: 155  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### setup_popart

**Type**: function  
**Line**: 205  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### setup_stats

**Type**: function  
**Line**: 223  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### setup_target_network_updates

**Type**: function  
**Line**: 149  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### step

**Type**: function  
**Line**: 259  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### store_transition

**Type**: function  
**Line**: 280  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### tensorflow

**Type**: import  
**Line**: 5  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### tensorflow.contrib

**Type**: import  
**Line**: 6  
**Description**: Module imported in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### train

**Type**: function  
**Line**: 289  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)

### update_target_net

**Type**: function  
**Line**: 340  
**Description**: Function defined in ddpg_learner.py  
**File**: [ddpg_learner.py_docs.md](ddpg_learner.py_docs.md)


---

**Generated**: 2025-11-18T22:41:00.934805Z
