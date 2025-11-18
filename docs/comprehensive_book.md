# baselines: Comprehensive Documentation Book

**Repository**: baselines
**Commit**: ea25b9e8b234e6ee1bca43083f8f3cf974143998
**Generated**: 2025-11-18T22:41:02.014943Z

This book contains complete documentation for all files and folders in the repository.

---

# Table of Contents

1. [Introduction](#introduction)
2. [Repository Structure](#repository-structure)
3. [Folder Documentation](#folder-documentation)
4. [File Documentation](#file-documentation)

---

# Introduction

**Status:** Maintenance (expect bug fixes and minor updates)

<img src="data/logo.jpg" width=25% align="right" /> [![Build status](https://travis-ci.org/openai/baselines.svg?branch=master)](https://travis-ci.org/openai/baselines)

# Baselines

OpenAI Baselines is a set of high-quality implementations of reinforcement learning algorithms.

These algorithms will make it easier for the research community to replicate, refine, and identify new ideas, and will create good baselines to build research on top of. Our DQN implementation and its variants are roughly on par with the scores in published papers. We expect they will be used as a base around which new ideas can be added, and as a tool for comparing a new approach against existing ones. 

## Prerequisites 
Baselines requires python3 (>=3.5) with the development headers. You'll also need system packages CMake, OpenMPI and zlib. Those can be installed as follows
### Ubuntu 
    
```bash
sudo apt-get update && sudo apt-get install cmake libopenmpi-dev python3-dev zlib1g-dev
```
    
### Mac OS X
Installation of system packages on Mac requires [Homebrew](https://brew.sh). With Homebrew installed, run the following:
```bash
brew install cmake openmpi
```
    
## Virtual environment
From the general python package sanity perspective, it is a good idea to use virtual environments (virtualenvs) to make sure packages from different projects do not interfere with each other. You can install virtualenv (which is itself a pip package) via
```bash
pip install virtualenv
```
Virtualenvs are essentially folders that have copies of python executable and all python packages.
To create a virtualenv called venv with python3, one runs 
```bash
virtualenv /path/to/venv --python=python3
```
To activate a virtualenv: 
```
. /path/to/venv/bin/activate
```
More thorough tutorial on virtualenvs and options can be found [here](https://virtualenv.pypa.io/en/stable/) 


## Tensorflow versions
The master branch supports Tensorflow from version 1.4 to 1.14. For Tensorflow 2.0 support, please use tf2 branch.

## Installation
- Clone the repo and cd into it:
    ```bash
    git clone https://github.com/openai/baselines.git
    cd baselines
    ```
- If you don't have TensorFlow installed already, install your favourite flavor of TensorFlow. In most cases, you may use
    ```bash 
    pip install tensorflow-gpu==1.14 # if you have a CUDA-compatible gpu and proper drivers
    ```
    or 
    ```bash
    pip install tensorflow==1.14
    ```
    to install Tensorflow 1.14, which is the latest version of Tensorflow supported by the master branch. Refer to [TensorFlow installation guide](https://www.tensorflow.org/install/)
    for more details. 

- Install baselines package
    ```bash
    pip install -e .
    ```

### MuJoCo
Some of the baselines examples use [MuJoCo](http://www.mujoco.org) (multi-joint dynamics in contact) physics simulator, which is proprietary and requires binaries and a license (temporary 30-day license can be obtained from [www.mujoco.org](http://www.mujoco.org)). Instructions on setting up MuJoCo can be found [here](https://github.com/openai/mujoco-py)

## Testing the installation
All unit tests in baselines can be run using pytest runner:
```
pip install pytest
pytest
```

## Training models
Most of the algorithms in baselines repo are used as follows:
```bash
python -m baselines.run --alg=<name of the algorithm> --env=<environment_id> [additional arguments]
```
### Example 1. PPO with MuJoCo Humanoid
For instance, to train a fully-connected network controlling MuJoCo humanoid using PPO2 for 20M timesteps
```bash
python -m baselines.run --alg=ppo2 --env=Humanoid-v2 --network=mlp --num_timesteps=2e7
```
Note that for mujoco environments fully-connected network is default, so we can omit `--network=mlp`
The hyperparameters for both network and the learning algorithm can be controlled via the command line, for instance:
```bash
python -m baselines.run --alg=ppo2 --env=Humanoid-v2 --network=mlp --num_timesteps=2e7 --ent_coef=0.1 --num_hidden=32 --num_layers=3 --value_network=copy
```
will set entropy coefficient to 0.1, and construct fully connected network with 3 layers with 32 hidden units in each, and create a separate network for value function estimation (so that its parameters are not shared with the policy network, but the structure is the same)

See docstrings in [common/models.py](baselines/common/models.py) for description of network parameters for each type of model, and 
docstring for [baselines/ppo2/ppo2.py/learn()](baselines/ppo2/ppo2.py#L152) for the description of the ppo2 hyperparameters. 

### Example 2. DQN on Atari 
DQN with Atari is at this point a classics of benchmarks. To run the baselines implementation of DQN on Atari Pong:
```
python -m baselines.run --alg=deepq --env=PongNoFrameskip-v4 --num_timesteps=1e6
```

## Saving, loading and visualizing models

### Saving and loading the model
The algorithms serialization API is not properly unified yet; however, there is a simple method to save / restore trained models. 
`--save_path` and `--load_path` command-line option loads the tensorflow state from a given path before training, and saves it after the training, respectively. 
Let's imagine you'd like to train ppo2 on Atari Pong,  save the model and then later visualize what has it learnt.
```bash
python -m baselines.run --alg=ppo2 --env=PongNoFrameskip-v4 --num_timesteps=2e7 --save_path=~/models/pong_20M_ppo2
```
This should get to the mean reward per episode about 20. To load and visualize the model, we'll do the following - load the model, train it for 0 steps, and then visualize: 
```bash
python -m baselines.run --alg=ppo2 --env=PongNoFrameskip-v4 --num_timesteps=0 --load_path=~/models/pong_20M_ppo2 --play
```

*NOTE:* Mujoco environments require normalization to work properly, so we wrap them with VecNormalize wrapper. Currently, to ensure the models are saved with normalization (so that trained models can be restored and run without further training) the normalization coefficients are saved as tensorflow variables. This can decrease the performance somewhat, so if you require high-throughput steps with Mujoco and do not need saving/restoring the models, it may make sense to use numpy normalization instead. To do that, set 'use_tf=False` in [baselines/run.py](baselines/run.py#L116). 

### Logging and vizualizing learning curves and other training metrics
By default, all summary data, including progress, standard output, is saved to a unique directory in a temp folder, specified by a call to Python's [tempfile.gettempdir()](https://docs.python.org/3/library/tempfile.html#tempfile.gettempdir).
The directory can be changed with the `--log_path` command-line option.
```bash
python -m baselines.run --alg=ppo2 --env=PongNoFrameskip-v4 --num_timesteps=2e7 --save_path=~/models/pong_20M_ppo2 --log_path=~/logs/Pong/
```
*NOTE:* Please be aware that the logger will overwrite files of the same name in an existing directory, thus it's recommended that folder names be given a unique timestamp to prevent overwritten logs.

Another way the temp directory can be changed is through the use of the `$OPENAI_LOGDIR` environment variable.

For examples on how to load and display the training data, see [here](docs/viz/viz.ipynb).

## Subpackages

- [A2C](baselines/a2c)
- [ACER](baselines/acer)
- [ACKTR](baselines/acktr)
- [DDPG](baselines/ddpg)
- [DQN](baselines/deepq)
- [GAIL](baselines/gail)
- [HER](baselines/her)
- [PPO1](baselines/ppo1) (obsolete version, left here temporarily)
- [PPO2](baselines/ppo2) 
- [TRPO](baselines/trpo_mpi)



## Benchmarks
Results of benchmarks on Mujoco (1M timesteps) and Atari (10M timesteps) are available 
[here for Mujoco](https://htmlpreview.github.com/?https://github.com/openai/baselines/blob/master/benchmarks_mujoco1M.htm) 
and
[here for Atari](https://htmlpreview.github.com/?https://github.com/openai/baselines/blob/master/benchmarks_atari10M.htm) 
respectively. Note that these results may be not on the latest version of the code, particular commit hash with which results were obtained is specified on the benchmarks page. 

To cite this repository in publications:

    @misc{baselines,
      author = {Dhariwal, Prafulla and Hesse, Christopher and Klimov, Oleg and Nichol, Alex and Plappert, Matthias and Radford, Alec and Schulman, John and Sidor, Szymon and Wu, Yuhuai and Zhokhov, Peter},
      title = {OpenAI Baselines},
      year = {2017},
      publisher = {GitHub},
      journal = {GitHub repository},
      howpublished = {\url{https://github.com/openai/baselines}},
    }



---

# Repository Structure


# Folder Documentation


## Folder: baselines

# Documentation: baselines

**Path**: `baselines`
**Generated**: 2025-11-18T22:41:01.402428Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder (baselines) contains related components of the project.

---

## Contents

This folder contains files and subdirectories related to baselines.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/a2c

# Documentation: baselines/a2c

**Path**: `baselines/a2c`
**Generated**: 2025-11-18T22:41:01.434226Z

---

## Overview

This folder is part of the `baselines` repository structure.

# A2C
- Original paper: https://arxiv.org/abs/1602.01783
- Baselines blog post: https://blog.openai.com/baselines-acktr-a2c/
- `python -m baselines.run --alg=a2c --env=PongNoFrameskip-v4` runs the algorithm for 40M frames = 10M timesteps on an Atari Pong. See help (`-h`) for more options
- also refer to the repo-wide [README.md](../../README.md#training-models)

---

## Contents

This folder contains files and subdirectories related to baselines/a2c.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/acer

# Documentation: baselines/acer

**Path**: `baselines/acer`
**Generated**: 2025-11-18T22:41:01.464253Z

---

## Overview

This folder is part of the `baselines` repository structure.

# ACER
- Original paper: https://arxiv.org/abs/1611.01224
- `python -m baselines.run --alg=acer --env=PongNoFrameskip-v4` runs the algorithm for 40M frames = 10M timesteps on an Atari Pong. See help (`-h`) for more options.
- also refer to the repo-wide [README.md](../../README.md#training-models)

---

## Contents

This folder contains files and subdirectories related to baselines/acer.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/acktr

# Documentation: baselines/acktr

**Path**: `baselines/acktr`
**Generated**: 2025-11-18T22:41:01.492764Z

---

## Overview

This folder is part of the `baselines` repository structure.

# ACKTR
- Original paper: https://arxiv.org/abs/1708.05144
- Baselines blog post: https://blog.openai.com/baselines-acktr-a2c/
- `python -m baselines.run --alg=acktr --env=PongNoFrameskip-v4` runs the algorithm for 40M frames = 10M timesteps on an Atari Pong. See help (`-h`) for more options.
- also refer to the repo-wide [README.md](../../README.md#training-models)

---

## Contents

This folder contains files and subdirectories related to baselines/acktr.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/bench

# Documentation: baselines/bench

**Path**: `baselines/bench`
**Generated**: 2025-11-18T22:41:01.519772Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder (bench) contains related components of the project.

---

## Contents

This folder contains files and subdirectories related to baselines/bench.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/common

# Documentation: baselines/common

**Path**: `baselines/common`
**Generated**: 2025-11-18T22:41:01.548631Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder contains common utilities and shared code.

---

## Contents

This folder contains files and subdirectories related to baselines/common.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/common/tests

# Documentation: baselines/common/tests

**Path**: `baselines/common/tests`
**Generated**: 2025-11-18T22:41:01.576998Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder contains test files and testing utilities.

---

## Contents

This folder contains files and subdirectories related to baselines/common/tests.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/common/tests/envs

# Documentation: baselines/common/tests/envs

**Path**: `baselines/common/tests/envs`
**Generated**: 2025-11-18T22:41:01.605829Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder (envs) contains related components of the project.

---

## Contents

This folder contains files and subdirectories related to baselines/common/tests/envs.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/common/vec_env

# Documentation: baselines/common/vec_env

**Path**: `baselines/common/vec_env`
**Generated**: 2025-11-18T22:41:01.633759Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder (vec_env) contains related components of the project.

---

## Contents

This folder contains files and subdirectories related to baselines/common/vec_env.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/ddpg

# Documentation: baselines/ddpg

**Path**: `baselines/ddpg`
**Generated**: 2025-11-18T22:41:01.660032Z

---

## Overview

This folder is part of the `baselines` repository structure.

# DDPG
- Original paper: https://arxiv.org/abs/1509.02971
- Baselines post: https://blog.openai.com/better-exploration-with-parameter-noise/
- `python -m baselines.run --alg=ddpg --env=HalfCheetah-v2 --num_timesteps=1e6` runs the algorithm for 1M frames = 10M timesteps on a Mujoco environment. See help (`-h`) for more options.

---

## Contents

This folder contains files and subdirectories related to baselines/ddpg.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/deepq

# Documentation: baselines/deepq

**Path**: `baselines/deepq`
**Generated**: 2025-11-18T22:41:01.687056Z

---

## Overview

This folder is part of the `baselines` repository structure.

## If you are curious.
##### Train a Cartpole agent and watch it play once it converges!
Here's a list of commands to run to quickly get a working example:
<img src="../../data/cartpole.gif" width="25%" />
```bash

---

## Contents

This folder contains files and subdirectories related to baselines/deepq.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/deepq/experiments

# Documentation: baselines/deepq/experiments

**Path**: `baselines/deepq/experiments`
**Generated**: 2025-11-18T22:41:01.714059Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder (experiments) contains related components of the project.

---

## Contents

This folder contains files and subdirectories related to baselines/deepq/experiments.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/gail

# Documentation: baselines/gail

**Path**: `baselines/gail`
**Generated**: 2025-11-18T22:41:01.741993Z

---

## Overview

This folder is part of the `baselines` repository structure.

# Generative Adversarial Imitation Learning (GAIL)
- Original paper: https://arxiv.org/abs/1606.03476
For results benchmarking on MuJoCo, please navigate to [here](result/gail-result.md)
## If you want to train an imitation learning agent
### Step 1: Download expert data

---

## Contents

This folder contains files and subdirectories related to baselines/gail.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/gail/dataset

# Documentation: baselines/gail/dataset

**Path**: `baselines/gail/dataset`
**Generated**: 2025-11-18T22:41:01.768984Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder (dataset) contains related components of the project.

---

## Contents

This folder contains files and subdirectories related to baselines/gail/dataset.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/gail/result

# Documentation: baselines/gail/result

**Path**: `baselines/gail/result`
**Generated**: 2025-11-18T22:41:01.799355Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder (result) contains related components of the project.

---

## Contents

This folder contains files and subdirectories related to baselines/gail/result.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/her

# Documentation: baselines/her

**Path**: `baselines/her`
**Generated**: 2025-11-18T22:41:01.827687Z

---

## Overview

This folder is part of the `baselines` repository structure.

# Hindsight Experience Replay
For details on Hindsight Experience Replay (HER), please read the [paper](https://arxiv.org/abs/1707.01495).
## How to use Hindsight Experience Replay
### Getting started
Training an agent is very simple:

---

## Contents

This folder contains files and subdirectories related to baselines/her.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/her/experiment

# Documentation: baselines/her/experiment

**Path**: `baselines/her/experiment`
**Generated**: 2025-11-18T22:41:01.855368Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder (experiment) contains related components of the project.

---

## Contents

This folder contains files and subdirectories related to baselines/her/experiment.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/her/experiment/data_generation

# Documentation: baselines/her/experiment/data_generation

**Path**: `baselines/her/experiment/data_generation`
**Generated**: 2025-11-18T22:41:01.881917Z

---

## Overview

This folder is part of the `baselines` repository structure.

This folder (data_generation) contains related components of the project.

---

## Contents

This folder contains files and subdirectories related to baselines/her/experiment/data_generation.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/ppo1

# Documentation: baselines/ppo1

**Path**: `baselines/ppo1`
**Generated**: 2025-11-18T22:41:01.909234Z

---

## Overview

This folder is part of the `baselines` repository structure.

# PPOSGD
- Original paper: https://arxiv.org/abs/1707.06347
- Baselines blog post: https://blog.openai.com/openai-baselines-ppo/
- `mpirun -np 8 python -m baselines.ppo1.run_atari` runs the algorithm for 40M frames = 10M timesteps on an Atari game. See help (`-h`) for more options.
- `python -m baselines.ppo1.run_mujoco` runs the algorithm for 1M frames on a Mujoco environment.

---

## Contents

This folder contains files and subdirectories related to baselines/ppo1.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/ppo2

# Documentation: baselines/ppo2

**Path**: `baselines/ppo2`
**Generated**: 2025-11-18T22:41:01.937727Z

---

## Overview

This folder is part of the `baselines` repository structure.

# PPO2
- Original paper: https://arxiv.org/abs/1707.06347
- Baselines blog post: https://blog.openai.com/openai-baselines-ppo/
- `python -m baselines.run --alg=ppo2 --env=PongNoFrameskip-v4` runs the algorithm for 40M frames = 10M timesteps on an Atari Pong. See help (`-h`) for more options.
- `python -m baselines.run --alg=ppo2 --env=Ant-v2 --num_timesteps=1e6` runs the algorithm for 1M frames on a Mujoco Ant environment.

---

## Contents

This folder contains files and subdirectories related to baselines/ppo2.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


## Folder: baselines/trpo_mpi

# Documentation: baselines/trpo_mpi

**Path**: `baselines/trpo_mpi`
**Generated**: 2025-11-18T22:41:01.964639Z

---

## Overview

This folder is part of the `baselines` repository structure.

# trpo_mpi
- Original paper: https://arxiv.org/abs/1502.05477
- Baselines blog post https://blog.openai.com/openai-baselines-ppo/
- `mpirun -np 16 python -m baselines.run --alg=trpo_mpi --env=PongNoFrameskip-v4` runs the algorithm for 40M frames = 10M timesteps on an Atari Pong. See help (`-h`) for more options.
- `python -m baselines.run --alg=trpo_mpi --env=Ant-v2 --num_timesteps=1e6` runs the algorithm for 1M timesteps on a Mujoco Ant environment. 

---

## Contents

This folder contains files and subdirectories related to baselines/trpo_mpi.

See [index.md](index.md) for a complete listing.

---

## Role in Repository

This folder organizes related files and maintains project structure.

---

## Key Concepts

Key concepts and patterns used in this folder are documented in individual file documentation.

---

**Navigation**: [Index](index.md) | [Keywords](sub.md)


---


# File Documentation Summary

*For full file documentation, see individual file _docs.md files.*

## .benchmark_pattern

- **Path**: `.benchmark_pattern`
- **Size**: 1 bytes
- **Documentation**: [.benchmark_pattern_docs.md](./.benchmark_pattern_docs.md)
- **Keywords**: [.benchmark_pattern_kw.md](./.benchmark_pattern_kw.md)

## .gitignore

- **Path**: `.gitignore`
- **Size**: 283 bytes
- **Documentation**: [.gitignore_docs.md](./.gitignore_docs.md)
- **Keywords**: [.gitignore_kw.md](./.gitignore_kw.md)

## .travis.yml

- **Path**: `.travis.yml`
- **Size**: 243 bytes
- **Documentation**: [.travis.yml_docs.md](./.travis.yml_docs.md)
- **Keywords**: [.travis.yml_kw.md](./.travis.yml_kw.md)

## Dockerfile

- **Path**: `Dockerfile`
- **Size**: 465 bytes
- **Documentation**: [Dockerfile_docs.md](./Dockerfile_docs.md)
- **Keywords**: [Dockerfile_kw.md](./Dockerfile_kw.md)

## LICENSE

- **Path**: `LICENSE`
- **Size**: 1,087 bytes
- **Documentation**: [LICENSE_docs.md](./LICENSE_docs.md)
- **Keywords**: [LICENSE_kw.md](./LICENSE_kw.md)

## README.md

- **Path**: `README.md`
- **Size**: 8,617 bytes
- **Documentation**: [README.md_docs.md](./README.md_docs.md)
- **Keywords**: [README.md_kw.md](./README.md_kw.md)

## baselines/__init__.py

- **Path**: `baselines/__init__.py`
- **Size**: 0 bytes
- **Documentation**: [__init__.py_docs.md](baselines/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/__init__.py_kw.md)

## baselines/a2c/README.md

- **Path**: `baselines/a2c/README.md`
- **Size**: 833 bytes
- **Documentation**: [README.md_docs.md](baselines/a2c/README.md_docs.md)
- **Keywords**: [README.md_kw.md](baselines/a2c/README.md_kw.md)

## baselines/a2c/__init__.py

- **Path**: `baselines/a2c/__init__.py`
- **Size**: 0 bytes
- **Documentation**: [__init__.py_docs.md](baselines/a2c/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/a2c/__init__.py_kw.md)

## baselines/a2c/a2c.py

- **Path**: `baselines/a2c/a2c.py`
- **Size**: 9,451 bytes
- **Documentation**: [a2c.py_docs.md](baselines/a2c/a2c.py_docs.md)
- **Keywords**: [a2c.py_kw.md](baselines/a2c/a2c.py_kw.md)

## baselines/a2c/runner.py

- **Path**: `baselines/a2c/runner.py`
- **Size**: 3,241 bytes
- **Documentation**: [runner.py_docs.md](baselines/a2c/runner.py_docs.md)
- **Keywords**: [runner.py_kw.md](baselines/a2c/runner.py_kw.md)

## baselines/a2c/utils.py

- **Path**: `baselines/a2c/utils.py`
- **Size**: 9,348 bytes
- **Documentation**: [utils.py_docs.md](baselines/a2c/utils.py_docs.md)
- **Keywords**: [utils.py_kw.md](baselines/a2c/utils.py_kw.md)

## baselines/acer/README.md

- **Path**: `baselines/acer/README.md`
- **Size**: 301 bytes
- **Documentation**: [README.md_docs.md](baselines/acer/README.md_docs.md)
- **Keywords**: [README.md_kw.md](baselines/acer/README.md_kw.md)

## baselines/acer/__init__.py

- **Path**: `baselines/acer/__init__.py`
- **Size**: 0 bytes
- **Documentation**: [__init__.py_docs.md](baselines/acer/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/acer/__init__.py_kw.md)

## baselines/acer/acer.py

- **Path**: `baselines/acer/acer.py`
- **Size**: 18,596 bytes
- **Documentation**: [acer.py_docs.md](baselines/acer/acer.py_docs.md)
- **Keywords**: [acer.py_kw.md](baselines/acer/acer.py_kw.md)

## baselines/acer/buffer.py

- **Path**: `baselines/acer/buffer.py`
- **Size**: 5,881 bytes
- **Documentation**: [buffer.py_docs.md](baselines/acer/buffer.py_docs.md)
- **Keywords**: [buffer.py_kw.md](baselines/acer/buffer.py_kw.md)

## baselines/acer/defaults.py

- **Path**: `baselines/acer/defaults.py`
- **Size**: 66 bytes
- **Documentation**: [defaults.py_docs.md](baselines/acer/defaults.py_docs.md)
- **Keywords**: [defaults.py_kw.md](baselines/acer/defaults.py_kw.md)

## baselines/acer/policies.py

- **Path**: `baselines/acer/policies.py`
- **Size**: 2,807 bytes
- **Documentation**: [policies.py_docs.md](baselines/acer/policies.py_docs.md)
- **Keywords**: [policies.py_kw.md](baselines/acer/policies.py_kw.md)

## baselines/acer/runner.py

- **Path**: `baselines/acer/runner.py`
- **Size**: 2,689 bytes
- **Documentation**: [runner.py_docs.md](baselines/acer/runner.py_docs.md)
- **Keywords**: [runner.py_kw.md](baselines/acer/runner.py_kw.md)

## baselines/acktr/README.md

- **Path**: `baselines/acktr/README.md`
- **Size**: 893 bytes
- **Documentation**: [README.md_docs.md](baselines/acktr/README.md_docs.md)
- **Keywords**: [README.md_kw.md](baselines/acktr/README.md_kw.md)

## baselines/acktr/__init__.py

- **Path**: `baselines/acktr/__init__.py`
- **Size**: 0 bytes
- **Documentation**: [__init__.py_docs.md](baselines/acktr/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/acktr/__init__.py_kw.md)

## baselines/acktr/acktr.py

- **Path**: `baselines/acktr/acktr.py`
- **Size**: 7,037 bytes
- **Documentation**: [acktr.py_docs.md](baselines/acktr/acktr.py_docs.md)
- **Keywords**: [acktr.py_kw.md](baselines/acktr/acktr.py_kw.md)

## baselines/acktr/defaults.py

- **Path**: `baselines/acktr/defaults.py`
- **Size**: 87 bytes
- **Documentation**: [defaults.py_docs.md](baselines/acktr/defaults.py_docs.md)
- **Keywords**: [defaults.py_kw.md](baselines/acktr/defaults.py_kw.md)

## baselines/acktr/kfac.py

- **Path**: `baselines/acktr/kfac.py`
- **Size**: 45,679 bytes
- **Documentation**: [kfac.py_docs.md](baselines/acktr/kfac.py_docs.md)
- **Keywords**: [kfac.py_kw.md](baselines/acktr/kfac.py_kw.md)

## baselines/acktr/kfac_utils.py

- **Path**: `baselines/acktr/kfac_utils.py`
- **Size**: 3,389 bytes
- **Documentation**: [kfac_utils.py_docs.md](baselines/acktr/kfac_utils.py_docs.md)
- **Keywords**: [kfac_utils.py_kw.md](baselines/acktr/kfac_utils.py_kw.md)

## baselines/acktr/utils.py

- **Path**: `baselines/acktr/utils.py`
- **Size**: 1,322 bytes
- **Documentation**: [utils.py_docs.md](baselines/acktr/utils.py_docs.md)
- **Keywords**: [utils.py_kw.md](baselines/acktr/utils.py_kw.md)

## baselines/bench/__init__.py

- **Path**: `baselines/bench/__init__.py`
- **Size**: 99 bytes
- **Documentation**: [__init__.py_docs.md](baselines/bench/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/bench/__init__.py_kw.md)

## baselines/bench/benchmarks.py

- **Path**: `baselines/bench/benchmarks.py`
- **Size**: 6,102 bytes
- **Documentation**: [benchmarks.py_docs.md](baselines/bench/benchmarks.py_docs.md)
- **Keywords**: [benchmarks.py_kw.md](baselines/bench/benchmarks.py_kw.md)

## baselines/bench/monitor.py

- **Path**: `baselines/bench/monitor.py`
- **Size**: 5,741 bytes
- **Documentation**: [monitor.py_docs.md](baselines/bench/monitor.py_docs.md)
- **Keywords**: [monitor.py_kw.md](baselines/bench/monitor.py_kw.md)

## baselines/bench/test_monitor.py

- **Path**: `baselines/bench/test_monitor.py`
- **Size**: 861 bytes
- **Documentation**: [test_monitor.py_docs.md](baselines/bench/test_monitor.py_docs.md)
- **Keywords**: [test_monitor.py_kw.md](baselines/bench/test_monitor.py_kw.md)

## baselines/common/__init__.py

- **Path**: `baselines/common/__init__.py`
- **Size**: 191 bytes
- **Documentation**: [__init__.py_docs.md](baselines/common/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/common/__init__.py_kw.md)

## baselines/common/atari_wrappers.py

- **Path**: `baselines/common/atari_wrappers.py`
- **Size**: 9,686 bytes
- **Documentation**: [atari_wrappers.py_docs.md](baselines/common/atari_wrappers.py_docs.md)
- **Keywords**: [atari_wrappers.py_kw.md](baselines/common/atari_wrappers.py_kw.md)

## baselines/common/cg.py

- **Path**: `baselines/common/cg.py`
- **Size**: 897 bytes
- **Documentation**: [cg.py_docs.md](baselines/common/cg.py_docs.md)
- **Keywords**: [cg.py_kw.md](baselines/common/cg.py_kw.md)

## baselines/common/cmd_util.py

- **Path**: `baselines/common/cmd_util.py`
- **Size**: 7,922 bytes
- **Documentation**: [cmd_util.py_docs.md](baselines/common/cmd_util.py_docs.md)
- **Keywords**: [cmd_util.py_kw.md](baselines/common/cmd_util.py_kw.md)

## baselines/common/console_util.py

- **Path**: `baselines/common/console_util.py`
- **Size**: 2,179 bytes
- **Documentation**: [console_util.py_docs.md](baselines/common/console_util.py_docs.md)
- **Keywords**: [console_util.py_kw.md](baselines/common/console_util.py_kw.md)

## baselines/common/dataset.py

- **Path**: `baselines/common/dataset.py`
- **Size**: 2,132 bytes
- **Documentation**: [dataset.py_docs.md](baselines/common/dataset.py_docs.md)
- **Keywords**: [dataset.py_kw.md](baselines/common/dataset.py_kw.md)

## baselines/common/distributions.py

- **Path**: `baselines/common/distributions.py`
- **Size**: 13,595 bytes
- **Documentation**: [distributions.py_docs.md](baselines/common/distributions.py_docs.md)
- **Keywords**: [distributions.py_kw.md](baselines/common/distributions.py_kw.md)

## baselines/common/input.py

- **Path**: `baselines/common/input.py`
- **Size**: 2,071 bytes
- **Documentation**: [input.py_docs.md](baselines/common/input.py_docs.md)
- **Keywords**: [input.py_kw.md](baselines/common/input.py_kw.md)

## baselines/common/math_util.py

- **Path**: `baselines/common/math_util.py`
- **Size**: 2,094 bytes
- **Documentation**: [math_util.py_docs.md](baselines/common/math_util.py_docs.md)
- **Keywords**: [math_util.py_kw.md](baselines/common/math_util.py_kw.md)

## baselines/common/misc_util.py

- **Path**: `baselines/common/misc_util.py`
- **Size**: 7,166 bytes
- **Documentation**: [misc_util.py_docs.md](baselines/common/misc_util.py_docs.md)
- **Keywords**: [misc_util.py_kw.md](baselines/common/misc_util.py_kw.md)

## baselines/common/models.py

- **Path**: `baselines/common/models.py`
- **Size**: 8,557 bytes
- **Documentation**: [models.py_docs.md](baselines/common/models.py_docs.md)
- **Keywords**: [models.py_kw.md](baselines/common/models.py_kw.md)

## baselines/common/mpi_adam.py

- **Path**: `baselines/common/mpi_adam.py`
- **Size**: 3,296 bytes
- **Documentation**: [mpi_adam.py_docs.md](baselines/common/mpi_adam.py_docs.md)
- **Keywords**: [mpi_adam.py_kw.md](baselines/common/mpi_adam.py_kw.md)

## baselines/common/mpi_adam_optimizer.py

- **Path**: `baselines/common/mpi_adam_optimizer.py`
- **Size**: 3,976 bytes
- **Documentation**: [mpi_adam_optimizer.py_docs.md](baselines/common/mpi_adam_optimizer.py_docs.md)
- **Keywords**: [mpi_adam_optimizer.py_kw.md](baselines/common/mpi_adam_optimizer.py_kw.md)

## baselines/common/mpi_fork.py

- **Path**: `baselines/common/mpi_fork.py`
- **Size**: 667 bytes
- **Documentation**: [mpi_fork.py_docs.md](baselines/common/mpi_fork.py_docs.md)
- **Keywords**: [mpi_fork.py_kw.md](baselines/common/mpi_fork.py_kw.md)

## baselines/common/mpi_moments.py

- **Path**: `baselines/common/mpi_moments.py`
- **Size**: 2,018 bytes
- **Documentation**: [mpi_moments.py_docs.md](baselines/common/mpi_moments.py_docs.md)
- **Keywords**: [mpi_moments.py_kw.md](baselines/common/mpi_moments.py_kw.md)

## baselines/common/mpi_running_mean_std.py

- **Path**: `baselines/common/mpi_running_mean_std.py`
- **Size**: 3,706 bytes
- **Documentation**: [mpi_running_mean_std.py_docs.md](baselines/common/mpi_running_mean_std.py_docs.md)
- **Keywords**: [mpi_running_mean_std.py_kw.md](baselines/common/mpi_running_mean_std.py_kw.md)

## baselines/common/mpi_util.py

- **Path**: `baselines/common/mpi_util.py`
- **Size**: 4,259 bytes
- **Documentation**: [mpi_util.py_docs.md](baselines/common/mpi_util.py_docs.md)
- **Keywords**: [mpi_util.py_kw.md](baselines/common/mpi_util.py_kw.md)

## baselines/common/plot_util.py

- **Path**: `baselines/common/plot_util.py`
- **Size**: 18,930 bytes
- **Documentation**: [plot_util.py_docs.md](baselines/common/plot_util.py_docs.md)
- **Keywords**: [plot_util.py_kw.md](baselines/common/plot_util.py_kw.md)

## baselines/common/policies.py

- **Path**: `baselines/common/policies.py`
- **Size**: 6,652 bytes
- **Documentation**: [policies.py_docs.md](baselines/common/policies.py_docs.md)
- **Keywords**: [policies.py_kw.md](baselines/common/policies.py_kw.md)

## baselines/common/retro_wrappers.py

- **Path**: `baselines/common/retro_wrappers.py`
- **Size**: 9,752 bytes
- **Documentation**: [retro_wrappers.py_docs.md](baselines/common/retro_wrappers.py_docs.md)
- **Keywords**: [retro_wrappers.py_kw.md](baselines/common/retro_wrappers.py_kw.md)

## baselines/common/runners.py

- **Path**: `baselines/common/runners.py`
- **Size**: 670 bytes
- **Documentation**: [runners.py_docs.md](baselines/common/runners.py_docs.md)
- **Keywords**: [runners.py_kw.md](baselines/common/runners.py_kw.md)

## baselines/common/running_mean_std.py

- **Path**: `baselines/common/running_mean_std.py`
- **Size**: 6,081 bytes
- **Documentation**: [running_mean_std.py_docs.md](baselines/common/running_mean_std.py_docs.md)
- **Keywords**: [running_mean_std.py_kw.md](baselines/common/running_mean_std.py_kw.md)

## baselines/common/schedules.py

- **Path**: `baselines/common/schedules.py`
- **Size**: 3,702 bytes
- **Documentation**: [schedules.py_docs.md](baselines/common/schedules.py_docs.md)
- **Keywords**: [schedules.py_kw.md](baselines/common/schedules.py_kw.md)

## baselines/common/segment_tree.py

- **Path**: `baselines/common/segment_tree.py`
- **Size**: 4,899 bytes
- **Documentation**: [segment_tree.py_docs.md](baselines/common/segment_tree.py_docs.md)
- **Keywords**: [segment_tree.py_kw.md](baselines/common/segment_tree.py_kw.md)

## baselines/common/test_mpi_util.py

- **Path**: `baselines/common/test_mpi_util.py`
- **Size**: 986 bytes
- **Documentation**: [test_mpi_util.py_docs.md](baselines/common/test_mpi_util.py_docs.md)
- **Keywords**: [test_mpi_util.py_kw.md](baselines/common/test_mpi_util.py_kw.md)

## baselines/common/tests/__init__.py

- **Path**: `baselines/common/tests/__init__.py`
- **Size**: 89 bytes
- **Documentation**: [__init__.py_docs.md](baselines/common/tests/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/common/tests/__init__.py_kw.md)

## baselines/common/tests/envs/__init__.py

- **Path**: `baselines/common/tests/envs/__init__.py`
- **Size**: 0 bytes
- **Documentation**: [__init__.py_docs.md](baselines/common/tests/envs/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/common/tests/envs/__init__.py_kw.md)

## baselines/common/tests/envs/fixed_sequence_env.py

- **Path**: `baselines/common/tests/envs/fixed_sequence_env.py`
- **Size**: 1,054 bytes
- **Documentation**: [fixed_sequence_env.py_docs.md](baselines/common/tests/envs/fixed_sequence_env.py_docs.md)
- **Keywords**: [fixed_sequence_env.py_kw.md](baselines/common/tests/envs/fixed_sequence_env.py_kw.md)

## baselines/common/tests/envs/identity_env.py

- **Path**: `baselines/common/tests/envs/identity_env.py`
- **Size**: 2,444 bytes
- **Documentation**: [identity_env.py_docs.md](baselines/common/tests/envs/identity_env.py_docs.md)
- **Keywords**: [identity_env.py_kw.md](baselines/common/tests/envs/identity_env.py_kw.md)

## baselines/common/tests/envs/identity_env_test.py

- **Path**: `baselines/common/tests/envs/identity_env_test.py`
- **Size**: 1,034 bytes
- **Documentation**: [identity_env_test.py_docs.md](baselines/common/tests/envs/identity_env_test.py_docs.md)
- **Keywords**: [identity_env_test.py_kw.md](baselines/common/tests/envs/identity_env_test.py_kw.md)

## baselines/common/tests/envs/mnist_env.py

- **Path**: `baselines/common/tests/envs/mnist_env.py`
- **Size**: 2,110 bytes
- **Documentation**: [mnist_env.py_docs.md](baselines/common/tests/envs/mnist_env.py_docs.md)
- **Keywords**: [mnist_env.py_kw.md](baselines/common/tests/envs/mnist_env.py_kw.md)

## baselines/common/tests/test_cartpole.py

- **Path**: `baselines/common/tests/test_cartpole.py`
- **Size**: 1,098 bytes
- **Documentation**: [test_cartpole.py_docs.md](baselines/common/tests/test_cartpole.py_docs.md)
- **Keywords**: [test_cartpole.py_kw.md](baselines/common/tests/test_cartpole.py_kw.md)

## baselines/common/tests/test_doc_examples.py

- **Path**: `baselines/common/tests/test_doc_examples.py`
- **Size**: 1,351 bytes
- **Documentation**: [test_doc_examples.py_docs.md](baselines/common/tests/test_doc_examples.py_docs.md)
- **Keywords**: [test_doc_examples.py_kw.md](baselines/common/tests/test_doc_examples.py_kw.md)

## baselines/common/tests/test_env_after_learn.py

- **Path**: `baselines/common/tests/test_env_after_learn.py`
- **Size**: 865 bytes
- **Documentation**: [test_env_after_learn.py_docs.md](baselines/common/tests/test_env_after_learn.py_docs.md)
- **Keywords**: [test_env_after_learn.py_kw.md](baselines/common/tests/test_env_after_learn.py_kw.md)

## baselines/common/tests/test_fetchreach.py

- **Path**: `baselines/common/tests/test_fetchreach.py`
- **Size**: 860 bytes
- **Documentation**: [test_fetchreach.py_docs.md](baselines/common/tests/test_fetchreach.py_docs.md)
- **Keywords**: [test_fetchreach.py_kw.md](baselines/common/tests/test_fetchreach.py_kw.md)

## baselines/common/tests/test_fixed_sequence.py

- **Path**: `baselines/common/tests/test_fixed_sequence.py`
- **Size**: 1,389 bytes
- **Documentation**: [test_fixed_sequence.py_docs.md](baselines/common/tests/test_fixed_sequence.py_docs.md)
- **Keywords**: [test_fixed_sequence.py_kw.md](baselines/common/tests/test_fixed_sequence.py_kw.md)

## baselines/common/tests/test_identity.py

- **Path**: `baselines/common/tests/test_identity.py`
- **Size**: 2,304 bytes
- **Documentation**: [test_identity.py_docs.md](baselines/common/tests/test_identity.py_docs.md)
- **Keywords**: [test_identity.py_kw.md](baselines/common/tests/test_identity.py_kw.md)

## baselines/common/tests/test_mnist.py

- **Path**: `baselines/common/tests/test_mnist.py`
- **Size**: 1,515 bytes
- **Documentation**: [test_mnist.py_docs.md](baselines/common/tests/test_mnist.py_docs.md)
- **Keywords**: [test_mnist.py_kw.md](baselines/common/tests/test_mnist.py_kw.md)

## baselines/common/tests/test_plot_util.py

- **Path**: `baselines/common/tests/test_plot_util.py`
- **Size**: 717 bytes
- **Documentation**: [test_plot_util.py_docs.md](baselines/common/tests/test_plot_util.py_docs.md)
- **Keywords**: [test_plot_util.py_kw.md](baselines/common/tests/test_plot_util.py_kw.md)

## baselines/common/tests/test_schedules.py

- **Path**: `baselines/common/tests/test_schedules.py`
- **Size**: 823 bytes
- **Documentation**: [test_schedules.py_docs.md](baselines/common/tests/test_schedules.py_docs.md)
- **Keywords**: [test_schedules.py_kw.md](baselines/common/tests/test_schedules.py_kw.md)

## baselines/common/tests/test_segment_tree.py

- **Path**: `baselines/common/tests/test_segment_tree.py`
- **Size**: 2,691 bytes
- **Documentation**: [test_segment_tree.py_docs.md](baselines/common/tests/test_segment_tree.py_docs.md)
- **Keywords**: [test_segment_tree.py_kw.md](baselines/common/tests/test_segment_tree.py_kw.md)

## baselines/common/tests/test_serialization.py

- **Path**: `baselines/common/tests/test_serialization.py`
- **Size**: 4,273 bytes
- **Documentation**: [test_serialization.py_docs.md](baselines/common/tests/test_serialization.py_docs.md)
- **Keywords**: [test_serialization.py_kw.md](baselines/common/tests/test_serialization.py_kw.md)

## baselines/common/tests/test_tf_util.py

- **Path**: `baselines/common/tests/test_tf_util.py`
- **Size**: 1,072 bytes
- **Documentation**: [test_tf_util.py_docs.md](baselines/common/tests/test_tf_util.py_docs.md)
- **Keywords**: [test_tf_util.py_kw.md](baselines/common/tests/test_tf_util.py_kw.md)

## baselines/common/tests/test_with_mpi.py

- **Path**: `baselines/common/tests/test_with_mpi.py`
- **Size**: 997 bytes
- **Documentation**: [test_with_mpi.py_docs.md](baselines/common/tests/test_with_mpi.py_docs.md)
- **Keywords**: [test_with_mpi.py_kw.md](baselines/common/tests/test_with_mpi.py_kw.md)

## baselines/common/tests/util.py

- **Path**: `baselines/common/tests/util.py`
- **Size**: 3,181 bytes
- **Documentation**: [util.py_docs.md](baselines/common/tests/util.py_docs.md)
- **Keywords**: [util.py_kw.md](baselines/common/tests/util.py_kw.md)

## baselines/common/tf_util.py

- **Path**: `baselines/common/tf_util.py`
- **Size**: 16,969 bytes
- **Documentation**: [tf_util.py_docs.md](baselines/common/tf_util.py_docs.md)
- **Keywords**: [tf_util.py_kw.md](baselines/common/tf_util.py_kw.md)

## baselines/common/tile_images.py

- **Path**: `baselines/common/tile_images.py`
- **Size**: 763 bytes
- **Documentation**: [tile_images.py_docs.md](baselines/common/tile_images.py_docs.md)
- **Keywords**: [tile_images.py_kw.md](baselines/common/tile_images.py_kw.md)

## baselines/common/vec_env/__init__.py

- **Path**: `baselines/common/vec_env/__init__.py`
- **Size**: 668 bytes
- **Documentation**: [__init__.py_docs.md](baselines/common/vec_env/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/common/vec_env/__init__.py_kw.md)

## baselines/common/vec_env/dummy_vec_env.py

- **Path**: `baselines/common/vec_env/dummy_vec_env.py`
- **Size**: 2,923 bytes
- **Documentation**: [dummy_vec_env.py_docs.md](baselines/common/vec_env/dummy_vec_env.py_docs.md)
- **Keywords**: [dummy_vec_env.py_kw.md](baselines/common/vec_env/dummy_vec_env.py_kw.md)

## baselines/common/vec_env/shmem_vec_env.py

- **Path**: `baselines/common/vec_env/shmem_vec_env.py`
- **Size**: 5,178 bytes
- **Documentation**: [shmem_vec_env.py_docs.md](baselines/common/vec_env/shmem_vec_env.py_docs.md)
- **Keywords**: [shmem_vec_env.py_kw.md](baselines/common/vec_env/shmem_vec_env.py_kw.md)

## baselines/common/vec_env/subproc_vec_env.py

- **Path**: `baselines/common/vec_env/subproc_vec_env.py`
- **Size**: 5,069 bytes
- **Documentation**: [subproc_vec_env.py_docs.md](baselines/common/vec_env/subproc_vec_env.py_docs.md)
- **Keywords**: [subproc_vec_env.py_kw.md](baselines/common/vec_env/subproc_vec_env.py_kw.md)

## baselines/common/vec_env/test_vec_env.py

- **Path**: `baselines/common/vec_env/test_vec_env.py`
- **Size**: 5,162 bytes
- **Documentation**: [test_vec_env.py_docs.md](baselines/common/vec_env/test_vec_env.py_docs.md)
- **Keywords**: [test_vec_env.py_kw.md](baselines/common/vec_env/test_vec_env.py_kw.md)

## baselines/common/vec_env/test_video_recorder.py

- **Path**: `baselines/common/vec_env/test_video_recorder.py`
- **Size**: 1,467 bytes
- **Documentation**: [test_video_recorder.py_docs.md](baselines/common/vec_env/test_video_recorder.py_docs.md)
- **Keywords**: [test_video_recorder.py_kw.md](baselines/common/vec_env/test_video_recorder.py_kw.md)

## baselines/common/vec_env/util.py

- **Path**: `baselines/common/vec_env/util.py`
- **Size**: 1,513 bytes
- **Documentation**: [util.py_docs.md](baselines/common/vec_env/util.py_docs.md)
- **Keywords**: [util.py_kw.md](baselines/common/vec_env/util.py_kw.md)

## baselines/common/vec_env/vec_env.py

- **Path**: `baselines/common/vec_env/vec_env.py`
- **Size**: 6,195 bytes
- **Documentation**: [vec_env.py_docs.md](baselines/common/vec_env/vec_env.py_docs.md)
- **Keywords**: [vec_env.py_kw.md](baselines/common/vec_env/vec_env.py_kw.md)

## baselines/common/vec_env/vec_frame_stack.py

- **Path**: `baselines/common/vec_env/vec_frame_stack.py`
- **Size**: 1,150 bytes
- **Documentation**: [vec_frame_stack.py_docs.md](baselines/common/vec_env/vec_frame_stack.py_docs.md)
- **Keywords**: [vec_frame_stack.py_kw.md](baselines/common/vec_env/vec_frame_stack.py_kw.md)

## baselines/common/vec_env/vec_monitor.py

- **Path**: `baselines/common/vec_env/vec_monitor.py`
- **Size**: 1,971 bytes
- **Documentation**: [vec_monitor.py_docs.md](baselines/common/vec_env/vec_monitor.py_docs.md)
- **Keywords**: [vec_monitor.py_kw.md](baselines/common/vec_env/vec_monitor.py_kw.md)

## baselines/common/vec_env/vec_normalize.py

- **Path**: `baselines/common/vec_env/vec_normalize.py`
- **Size**: 1,854 bytes
- **Documentation**: [vec_normalize.py_docs.md](baselines/common/vec_env/vec_normalize.py_docs.md)
- **Keywords**: [vec_normalize.py_kw.md](baselines/common/vec_env/vec_normalize.py_kw.md)

## baselines/common/vec_env/vec_remove_dict_obs.py

- **Path**: `baselines/common/vec_env/vec_remove_dict_obs.py`
- **Size**: 321 bytes
- **Documentation**: [vec_remove_dict_obs.py_docs.md](baselines/common/vec_env/vec_remove_dict_obs.py_docs.md)
- **Keywords**: [vec_remove_dict_obs.py_kw.md](baselines/common/vec_env/vec_remove_dict_obs.py_kw.md)

## baselines/common/vec_env/vec_video_recorder.py

- **Path**: `baselines/common/vec_env/vec_video_recorder.py`
- **Size**: 2,746 bytes
- **Documentation**: [vec_video_recorder.py_docs.md](baselines/common/vec_env/vec_video_recorder.py_docs.md)
- **Keywords**: [vec_video_recorder.py_kw.md](baselines/common/vec_env/vec_video_recorder.py_kw.md)

## baselines/common/wrappers.py

- **Path**: `baselines/common/wrappers.py`
- **Size**: 946 bytes
- **Documentation**: [wrappers.py_docs.md](baselines/common/wrappers.py_docs.md)
- **Keywords**: [wrappers.py_kw.md](baselines/common/wrappers.py_kw.md)

## baselines/ddpg/README.md

- **Path**: `baselines/ddpg/README.md`
- **Size**: 330 bytes
- **Documentation**: [README.md_docs.md](baselines/ddpg/README.md_docs.md)
- **Keywords**: [README.md_kw.md](baselines/ddpg/README.md_kw.md)

## baselines/ddpg/__init__.py

- **Path**: `baselines/ddpg/__init__.py`
- **Size**: 0 bytes
- **Documentation**: [__init__.py_docs.md](baselines/ddpg/__init__.py_docs.md)
- **Keywords**: [__init__.py_kw.md](baselines/ddpg/__init__.py_kw.md)

## baselines/ddpg/ddpg.py

- **Path**: `baselines/ddpg/ddpg.py`
- **Size**: 11,283 bytes
- **Documentation**: [ddpg.py_docs.md](baselines/ddpg/ddpg.py_docs.md)
- **Keywords**: [ddpg.py_kw.md](baselines/ddpg/ddpg.py_kw.md)

## baselines/ddpg/ddpg_learner.py

- **Path**: `baselines/ddpg/ddpg_learner.py`
- **Size**: 17,731 bytes
- **Documentation**: [ddpg_learner.py_docs.md](baselines/ddpg/ddpg_learner.py_docs.md)
- **Keywords**: [ddpg_learner.py_kw.md](baselines/ddpg/ddpg_learner.py_kw.md)

## baselines/ddpg/memory.py

- **Path**: `baselines/ddpg/memory.py`
- **Size**: 2,708 bytes
- **Documentation**: [memory.py_docs.md](baselines/ddpg/memory.py_docs.md)
- **Keywords**: [memory.py_kw.md](baselines/ddpg/memory.py_kw.md)

## baselines/ddpg/models.py

- **Path**: `baselines/ddpg/models.py`
- **Size**: 1,941 bytes
- **Documentation**: [models.py_docs.md](baselines/ddpg/models.py_docs.md)
- **Keywords**: [models.py_kw.md](baselines/ddpg/models.py_kw.md)

## baselines/ddpg/noise.py

- **Path**: `baselines/ddpg/noise.py`
- **Size**: 2,162 bytes
- **Documentation**: [noise.py_docs.md](baselines/ddpg/noise.py_docs.md)
- **Keywords**: [noise.py_kw.md](baselines/ddpg/noise.py_kw.md)

## baselines/ddpg/test_smoke.py

- **Path**: `baselines/ddpg/test_smoke.py`
- **Size**: 413 bytes
- **Documentation**: [test_smoke.py_docs.md](baselines/ddpg/test_smoke.py_docs.md)
- **Keywords**: [test_smoke.py_kw.md](baselines/ddpg/test_smoke.py_kw.md)

## baselines/deepq/README.md

- **Path**: `baselines/deepq/README.md`
- **Size**: 1,604 bytes
- **Documentation**: [README.md_docs.md](baselines/deepq/README.md_docs.md)
- **Keywords**: [README.md_kw.md](baselines/deepq/README.md_kw.md)


*... and 70 more files. See [index.md](index.md) for complete listing.*


---

**End of Book**  
**Generated**: 2025-11-18T22:41:02.032925Z
