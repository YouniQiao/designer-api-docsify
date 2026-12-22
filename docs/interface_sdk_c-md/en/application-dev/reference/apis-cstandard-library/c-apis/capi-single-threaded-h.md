# single_threaded.h

## Overview

Declares the global flag indicating whether the process is single-threaded.

**File to Include**: <sys/single_threaded.h>

**Library**: libc.so

**System capability**: SystemCapability.Base

**Since**: 26.1.0

**Related module**: [MuslSingleThreaded](capi-cstandard-library-muslsinglethreaded.md)

## Summary

### Variables

| Name | Description |
| -- | -- |
| char \_\_libc_single_threaded | Indicates whether the process is currently running in single-threaded mode.<br> This variable is initialized to 1 at process start, meaning the process is single-threaded. When the first thread is created via pthread_create(), the C library sets this variable to 0 to indicate that the process has become multi-threaded. This is a plain char assignment without atomic instructions or memory barriers. Once flipped to 0, the value never reverts to 1 for the remainder of the process lifetime, even if all additional threads later exit.<br> Applications may read this variable at runtime to perform single-threaded optimizations, for example, skipping locking on data structures that are only accessed from a single thread while the process remains single-threaded. Since the transition is one-way (1 to 0), a value of 1 read in the absence of concurrent pthread_create() indicates that no additional threads have been created; however, once the value is observed as 0, the process must be treated as multi-threaded for the rest of its lifetime.<br>**Since**: 26.1.0<br>**System capability**: SystemCapability.Base<br><!--Device-char \_\_libc_single_threaded--><!--Device-char \_\_libc_single_threaded-End--> |

