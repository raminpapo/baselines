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
