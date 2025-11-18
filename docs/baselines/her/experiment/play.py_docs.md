# Documentation: play.py

## File Metadata

- **File Path**: `baselines/her/experiment/play.py`
- **File Size**: 1,775 bytes
- **Lines of Code**: 62
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.621934

---

## Original Source Code

```python
# DEPRECATED, use --play flag to baselines.run instead
import click
import numpy as np
import pickle

from baselines import logger
from baselines.common import set_global_seeds
import baselines.her.experiment.config as config
from baselines.her.rollout import RolloutWorker


@click.command()
@click.argument('policy_file', type=str)
@click.option('--seed', type=int, default=0)
@click.option('--n_test_rollouts', type=int, default=10)
@click.option('--render', type=int, default=1)
def main(policy_file, seed, n_test_rollouts, render):
    set_global_seeds(seed)

    # Load policy.
    with open(policy_file, 'rb') as f:
        policy = pickle.load(f)
    env_name = policy.info['env_name']

    # Prepare params.
    params = config.DEFAULT_PARAMS
    if env_name in config.DEFAULT_ENV_PARAMS:
        params.update(config.DEFAULT_ENV_PARAMS[env_name])  # merge env-specific parameters in
    params['env_name'] = env_name
    params = config.prepare_params(params)
    config.log_params(params, logger=logger)

    dims = config.configure_dims(params)

    eval_params = {
        'exploit': True,
        'use_target_net': params['test_with_polyak'],
        'compute_Q': True,
        'rollout_batch_size': 1,
        'render': bool(render),
    }

    for name in ['T', 'gamma', 'noise_eps', 'random_eps']:
        eval_params[name] = params[name]

    evaluator = RolloutWorker(params['make_env'], policy, dims, logger, **eval_params)
    evaluator.seed(seed)

    # Run evaluation.
    evaluator.clear_history()
    for _ in range(n_test_rollouts):
        evaluator.generate_rollouts()

    # record logs
    for key, val in evaluator.logs('test'):
        logger.record_tabular(key, np.mean(val))
    logger.dump_tabular()


if __name__ == '__main__':
    main()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/her/experiment/play.py`

 DEPRECATED, use --play flag to baselines.run instead
 Load policy.

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 0
- Functions defined: 1
- Import statements: 10

---

## Dependencies and Imports

- `RolloutWorker`
- `baselines`
- `baselines.common`
- `baselines.her.experiment.config`
- `baselines.her.rollout`
- `click`
- `logger`
- `numpy`
- `pickle`
- `set_global_seeds`

---

## Key Components

**Function `main(policy_file, seed, n_test_rollouts, render)`**

---

## Usage Examples

This file contains executable code (check `__main__` block in source).

---

## Performance and Security Notes

⚠️ **Security**: Uses pickle - be cautious with untrusted data
⚠️ **Security**: Contains password/secret/key references - verify no hardcoded credentials

---

## Related Files

- [config.py](../config.py_docs.md)
- [plot.py](../plot.py_docs.md)
- [__init__.py](../__init__.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.271970Z
**Generator**: World's Best Repo Book Generator v1.0.0
