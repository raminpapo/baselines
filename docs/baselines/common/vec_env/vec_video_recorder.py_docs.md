# Documentation: vec_video_recorder.py

## File Metadata

- **File Path**: `baselines/common/vec_env/vec_video_recorder.py`
- **File Size**: 2,746 bytes
- **Lines of Code**: 90
- **File Type**: .py
- **Last Modified**: 2025-11-18T22:36:37.578934

---

## Original Source Code

```python
import os
from baselines import logger
from baselines.common.vec_env import VecEnvWrapper
from gym.wrappers.monitoring import video_recorder


class VecVideoRecorder(VecEnvWrapper):
    """
    Wrap VecEnv to record rendered image as mp4 video.
    """

    def __init__(self, venv, directory, record_video_trigger, video_length=200):
        """
        # Arguments
            venv: VecEnv to wrap
            directory: Where to save videos
            record_video_trigger:
                Function that defines when to start recording.
                The function takes the current number of step,
                and returns whether we should start recording or not.
            video_length: Length of recorded video
        """

        VecEnvWrapper.__init__(self, venv)
        self.record_video_trigger = record_video_trigger
        self.video_recorder = None

        self.directory = os.path.abspath(directory)
        if not os.path.exists(self.directory): os.mkdir(self.directory)

        self.file_prefix = "vecenv"
        self.file_infix = '{}'.format(os.getpid())
        self.step_id = 0
        self.video_length = video_length

        self.recording = False
        self.recorded_frames = 0

    def reset(self):
        obs = self.venv.reset()

        self.start_video_recorder()

        return obs

    def start_video_recorder(self):
        self.close_video_recorder()

        base_path = os.path.join(self.directory, '{}.video.{}.video{:06}'.format(self.file_prefix, self.file_infix, self.step_id))
        self.video_recorder = video_recorder.VideoRecorder(
                env=self.venv,
                base_path=base_path,
                metadata={'step_id': self.step_id}
                )

        self.video_recorder.capture_frame()
        self.recorded_frames = 1
        self.recording = True

    def _video_enabled(self):
        return self.record_video_trigger(self.step_id)

    def step_wait(self):
        obs, rews, dones, infos = self.venv.step_wait()

        self.step_id += 1
        if self.recording:
            self.video_recorder.capture_frame()
            self.recorded_frames += 1
            if self.recorded_frames > self.video_length:
                logger.info("Saving video to ", self.video_recorder.path)
                self.close_video_recorder()
        elif self._video_enabled():
                self.start_video_recorder()

        return obs, rews, dones, infos

    def close_video_recorder(self):
        if self.recording:
            self.video_recorder.close()
        self.recording = False
        self.recorded_frames = 0

    def close(self):
        VecEnvWrapper.close(self)
        self.close_video_recorder()

    def __del__(self):
        self.close()

```

---

## High-Level Overview

This file is part of the `baselines` repository.

**Location**: `baselines/common/vec_env/vec_video_recorder.py`




 Arguments

---

## Detailed Analysis

**Python Module Analysis:**
- Classes defined: 1
- Functions defined: 8
- Import statements: 7

---

## Dependencies and Imports

- `VecEnvWrapper`
- `baselines`
- `baselines.common.vec_env`
- `gym.wrappers.monitoring`
- `logger`
- `os`
- `video_recorder`

---

## Key Components

**Class `VecVideoRecorder`**: Wrap VecEnv to record rendered image as mp4 video.

**Function `__init__(self, venv, directory, record_video_trigger, video_length=200)`**

**Function `reset(self)`**

**Function `start_video_recorder(self)`**

**Function `_video_enabled(self)`**

**Function `step_wait(self)`**

**Function `close_video_recorder(self)`**

**Function `close(self)`**

**Function `__del__(self)`**

---

## Usage Examples

Usage examples not automatically generated. See source code above.

---

## Performance and Security Notes

No significant performance or security issues detected by automated analysis.

---

## Related Files

- [vec_remove_dict_obs.py](../vec_remove_dict_obs.py_docs.md)
- [test_video_recorder.py](../test_video_recorder.py_docs.md)
- [vec_normalize.py](../vec_normalize.py_docs.md)
- [test_vec_env.py](../test_vec_env.py_docs.md)
- [vec_env.py](../vec_env.py_docs.md)

---

## Testing

No dedicated test file detected.

---

**Generated**: 2025-11-18T22:41:01.145763Z
**Generator**: World's Best Repo Book Generator v1.0.0
