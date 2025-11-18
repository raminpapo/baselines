# Keywords: retro_wrappers.py

**File**: `baselines/common/retro_wrappers.py`
**Total Keywords**: 43

---

## Keyword Index

- [.atari_wrappers](#.atari-wrappers)
- [.wrappers](#.wrappers)
- [ActionWrapper](#actionwrapper)
- [AllowBacktracking](#allowbacktracking)
- [AppendTimeout](#appendtimeout)
- [ClipRewardEnv](#cliprewardenv)
- [DeepMind](#deepmind)
- [Downsample](#downsample)
- [FrameStack](#framestack)
- [MovieRecord](#movierecord)
- [ObservationWrapper](#observationwrapper)
- [PartialFrameStack](#partialframestack)
- [RandomState](#randomstate)
- [RewardScaler](#rewardscaler)
- [RewardWrapper](#rewardwrapper)
- [Rgb2gray](#rgb2gray)
- [ScaledFloatFrame](#scaledfloatframe)
- [SonicDiscretizer](#sonicdiscretizer)
- [StartDoingRandomActionsWrapper](#startdoingrandomactionswrapper)
- [StochasticFrameSkip](#stochasticframeskip)
- [TimeLimit](#timelimit)
- [WarpFrame](#warpframe)
- [__init__](#--init--)
- [_get_ob](#-get-ob)
- [_process](#-process)
- [action](#action)
- [collections](#collections)
- [copy](#copy)
- [cv2](#cv2)
- [deque](#deque)
- [exploring](#exploring)
- [gym](#gym)
- [make_retro](#make-retro)
- [numpy](#numpy)
- [observation](#observation)
- [previous](#previous)
- [reset](#reset)
- [retro](#retro)
- [reward](#reward)
- [seed](#seed)
- [some_random_steps](#some-random-steps)
- [step](#step)
- [wrap_deepmind_retro](#wrap-deepmind-retro)

---

## Keyword Definitions

### .atari_wrappers

**Type**: import  
**Line**: 4  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### .wrappers

**Type**: import  
**Line**: 5  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### ActionWrapper

**Type**: identifier  
**Line**: 224  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### AllowBacktracking

**Type**: class  
**Line**: 258  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### AppendTimeout

**Type**: class  
**Line**: 128  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### ClipRewardEnv

**Type**: identifier  
**Line**: 4  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### DeepMind

**Type**: identifier  
**Line**: 214  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### Downsample

**Type**: class  
**Line**: 80  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### FrameStack

**Type**: identifier  
**Line**: 4  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### MovieRecord

**Type**: class  
**Line**: 113  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### ObservationWrapper

**Type**: identifier  
**Line**: 80  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### PartialFrameStack

**Type**: class  
**Line**: 48  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### RandomState

**Type**: identifier  
**Line**: 16  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### RewardScaler

**Type**: class  
**Line**: 245  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### RewardWrapper

**Type**: identifier  
**Line**: 245  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### Rgb2gray

**Type**: class  
**Line**: 98  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### ScaledFloatFrame

**Type**: identifier  
**Line**: 4  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### SonicDiscretizer

**Type**: class  
**Line**: 224  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### StartDoingRandomActionsWrapper

**Type**: class  
**Line**: 170  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### StochasticFrameSkip

**Type**: class  
**Line**: 10  
**Description**: Class defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### TimeLimit

**Type**: identifier  
**Line**: 5  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### WarpFrame

**Type**: identifier  
**Line**: 4  
**Description**: Identifier found in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### __init__

**Type**: function  
**Line**: 265  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### _get_ob

**Type**: function  
**Line**: 75  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### _process

**Type**: function  
**Line**: 163  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### action

**Type**: function  
**Line**: 242  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### collections

**Type**: import  
**Line**: 1  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### copy

**Type**: import  
**Line**: 135  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### cv2

**Type**: import  
**Line**: 2  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### deque

**Type**: import  
**Line**: 1  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### exploring

**Type**: import  
**Line**: 262  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### gym

**Type**: import  
**Line**: 7  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### make_retro

**Type**: function  
**Line**: 202  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### numpy

**Type**: import  
**Line**: 6  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### observation

**Type**: function  
**Line**: 108  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### previous

**Type**: import  
**Line**: 51  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### reset

**Type**: function  
**Line**: 270  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### retro

**Type**: import  
**Line**: 203  
**Description**: Module imported in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### reward

**Type**: function  
**Line**: 255  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### seed

**Type**: function  
**Line**: 45  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### some_random_steps

**Type**: function  
**Line**: 183  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### step

**Type**: function  
**Line**: 275  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)

### wrap_deepmind_retro

**Type**: function  
**Line**: 212  
**Description**: Function defined in retro_wrappers.py  
**File**: [retro_wrappers.py_docs.md](retro_wrappers.py_docs.md)


---

**Generated**: 2025-11-18T22:41:01.009165Z
