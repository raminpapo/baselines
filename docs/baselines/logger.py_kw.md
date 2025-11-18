# Keywords: logger.py

**File**: `baselines/logger.py`
**Total Keywords**: 75

---

## Keyword Index

- [CSVOutputFormat](#csvoutputformat)
- [DataFrame](#dataframe)
- [EventsWriter](#eventswriter)
- [HumanOutputFormat](#humanoutputformat)
- [JSONOutputFormat](#jsonoutputformat)
- [KVWriter](#kvwriter)
- [Logger](#logger)
- [NotImplementedError](#notimplementederror)
- [SeqWriter](#seqwriter)
- [TensorBoard](#tensorboard)
- [TensorBoardOutputFormat](#tensorboardoutputformat)
- [ValueError](#valueerror)
- [WriteEvent](#writeevent)
- [__init__](#--init--)
- [_configure_default_logger](#-configure-default-logger)
- [_demo](#-demo)
- [_do_log](#-do-log)
- [_truncate](#-truncate)
- [baselines.common](#baselines.common)
- [close](#close)
- [collections](#collections)
- [compat](#compat)
- [configure](#configure)
- [contextlib](#contextlib)
- [contextmanager](#contextmanager)
- [datetime](#datetime)
- [debug](#debug)
- [decorator_with_name](#decorator-with-name)
- [defaultdict](#defaultdict)
- [definition](#definition)
- [dumpkvs](#dumpkvs)
- [error](#error)
- [event_pb2](#event-pb2)
- [func_wrapper](#func-wrapper)
- [get_current](#get-current)
- [get_dir](#get-dir)
- [get_rank_without_mpi_import](#get-rank-without-mpi-import)
- [getkvs](#getkvs)
- [glob](#glob)
- [info](#info)
- [json](#json)
- [log](#log)
- [logkv](#logkv)
- [logkv_mean](#logkv-mean)
- [logkvs](#logkvs)
- [make_output_format](#make-output-format)
- [mpi_util](#mpi-util)
- [my_func](#my-func)
- [numpy](#numpy)
- [os](#os)
- [os.path](#os.path)
- [pandas](#pandas)
- [profile](#profile)
- [profile_kv](#profile-kv)
- [pywrap_tensorflow](#pywrap-tensorflow)
- [read_csv](#read-csv)
- [read_json](#read-json)
- [read_tb](#read-tb)
- [reset](#reset)
- [scoped_configure](#scoped-configure)
- [set_comm](#set-comm)
- [set_level](#set-level)
- [shutil](#shutil)
- [summary_val](#summary-val)
- [sys](#sys)
- [tempfile](#tempfile)
- [tensorflow](#tensorflow)
- [tensorflow.core.util](#tensorflow.core.util)
- [tensorflow.python](#tensorflow.python)
- [tensorflow.python.util](#tensorflow.python.util)
- [the](#the)
- [time](#time)
- [warn](#warn)
- [writekvs](#writekvs)
- [writeseq](#writeseq)

---

## Keyword Definitions

### CSVOutputFormat

**Type**: class  
**Line**: 102  
**Description**: Class defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### DataFrame

**Type**: identifier  
**Line**: 462  
**Description**: Identifier found in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### EventsWriter

**Type**: identifier  
**Line**: 156  
**Description**: Identifier found in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### HumanOutputFormat

**Type**: class  
**Line**: 27  
**Description**: Class defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### JSONOutputFormat

**Type**: class  
**Line**: 88  
**Description**: Class defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### KVWriter

**Type**: class  
**Line**: 19  
**Description**: Class defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### Logger

**Type**: class  
**Line**: 296  
**Description**: Class defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### NotImplementedError

**Type**: identifier  
**Line**: 21  
**Description**: Identifier found in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### SeqWriter

**Type**: class  
**Line**: 23  
**Description**: Class defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### TensorBoard

**Type**: identifier  
**Line**: 141  
**Description**: Identifier found in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### TensorBoardOutputFormat

**Type**: class  
**Line**: 139  
**Description**: Class defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### ValueError

**Type**: identifier  
**Line**: 187  
**Description**: Identifier found in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### WriteEvent

**Type**: identifier  
**Line**: 165  
**Description**: Identifier found in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### __init__

**Type**: function  
**Line**: 301  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### _configure_default_logger

**Type**: function  
**Line**: 401  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### _demo

**Type**: function  
**Line**: 423  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### _do_log

**Type**: function  
**Line**: 358  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### _truncate

**Type**: function  
**Line**: 71  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### baselines.common

**Type**: import  
**Line**: 323  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### close

**Type**: function  
**Line**: 352  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### collections

**Type**: import  
**Line**: 9  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### compat

**Type**: import  
**Line**: 152  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### configure

**Type**: function  
**Line**: 372  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### contextlib

**Type**: import  
**Line**: 10  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### contextmanager

**Type**: import  
**Line**: 10  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### datetime

**Type**: import  
**Line**: 7  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### debug

**Type**: function  
**Line**: 230  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### decorator_with_name

**Type**: function  
**Line**: 277  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### defaultdict

**Type**: import  
**Line**: 9  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### definition

**Type**: class  
**Line**: 297  
**Description**: Class defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### dumpkvs

**Type**: function  
**Line**: 319  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### error

**Type**: function  
**Line**: 239  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### event_pb2

**Type**: import  
**Line**: 151  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### func_wrapper

**Type**: function  
**Line**: 278  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### get_current

**Type**: function  
**Line**: 289  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### get_dir

**Type**: function  
**Line**: 349  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### get_rank_without_mpi_import

**Type**: function  
**Line**: 363  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### getkvs

**Type**: function  
**Line**: 220  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### glob

**Type**: import  
**Line**: 475  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### info

**Type**: function  
**Line**: 233  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### json

**Type**: import  
**Line**: 5  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### log

**Type**: function  
**Line**: 337  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### logkv

**Type**: function  
**Line**: 311  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### logkv_mean

**Type**: function  
**Line**: 314  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### logkvs

**Type**: function  
**Line**: 207  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### make_output_format

**Type**: function  
**Line**: 174  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### mpi_util

**Type**: import  
**Line**: 323  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### my_func

**Type**: function  
**Line**: 275  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### numpy

**Type**: import  
**Line**: 474  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### os

**Type**: import  
**Line**: 1  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### os.path

**Type**: import  
**Line**: 4  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### pandas

**Type**: import  
**Line**: 457  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### profile

**Type**: function  
**Line**: 271  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### profile_kv

**Type**: function  
**Line**: 263  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### pywrap_tensorflow

**Type**: import  
**Line**: 150  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### read_csv

**Type**: function  
**Line**: 464  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### read_json

**Type**: function  
**Line**: 456  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### read_tb

**Type**: function  
**Line**: 468  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### reset

**Type**: function  
**Line**: 405  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### scoped_configure

**Type**: function  
**Line**: 412  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### set_comm

**Type**: function  
**Line**: 346  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### set_level

**Type**: function  
**Line**: 343  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### shutil

**Type**: import  
**Line**: 3  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### summary_val

**Type**: function  
**Line**: 159  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### sys

**Type**: import  
**Line**: 2  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### tempfile

**Type**: import  
**Line**: 8  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### tensorflow

**Type**: import  
**Line**: 149  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### tensorflow.core.util

**Type**: import  
**Line**: 151  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### tensorflow.python

**Type**: import  
**Line**: 150  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### tensorflow.python.util

**Type**: import  
**Line**: 152  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### the

**Type**: import  
**Line**: 216  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### time

**Type**: import  
**Line**: 6  
**Description**: Module imported in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### warn

**Type**: function  
**Line**: 236  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### writekvs

**Type**: function  
**Line**: 158  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)

### writeseq

**Type**: function  
**Line**: 75  
**Description**: Function defined in logger.py  
**File**: [logger.py_docs.md](logger.py_docs.md)


---

**Generated**: 2025-11-18T22:41:00.909898Z
