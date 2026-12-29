# graphic_error_code.h

## Overview

Define error codes.

**Library**: libnative_window.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Related module**: [NativeWindow](capi-arkgraphics2d-nativewindow.md)

## Summary

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OHNativeErrorCode](#ohnativeerrorcode) | OHNativeErrorCode | Interface error code description (for query only). |

## Enum type description

### OHNativeErrorCode

```c
enum OHNativeErrorCode
```

**Description**

Interface error code description (for query only).

<!--Device-enum OHNativeErrorCode--><!--Device-enum OHNativeErrorCode-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

| Enum item | Description |
| -- | -- |
| NATIVE_ERROR_OK = 0 | Succeeded.<br><!--Device-NATIVE_ERROR_OK = 0--><!--Device-NATIVE_ERROR_OK = 0-End--> |
| NATIVE_ERROR_MEM_OPERATION_ERROR = 30001000 | Memory operation error.<br>**Since**: 15<br><!--Device-NATIVE_ERROR_MEM_OPERATION_ERROR = 30001000--><!--Device-NATIVE_ERROR_MEM_OPERATION_ERROR = 30001000-End--> |
| NATIVE_ERROR_INVALID_ARGUMENTS = 40001000 | The input parameter is invalid.<br><!--Device-NATIVE_ERROR_INVALID_ARGUMENTS = 40001000--><!--Device-NATIVE_ERROR_INVALID_ARGUMENTS = 40001000-End--> |
| NATIVE_ERROR_NO_PERMISSION = 40301000 | You are not authorized to perform this operation.<br><!--Device-NATIVE_ERROR_NO_PERMISSION = 40301000--><!--Device-NATIVE_ERROR_NO_PERMISSION = 40301000-End--> |
| NATIVE_ERROR_NO_BUFFER = 40601000 | No available buffer is available.<br><!--Device-NATIVE_ERROR_NO_BUFFER = 40601000--><!--Device-NATIVE_ERROR_NO_BUFFER = 40601000-End--> |
| NATIVE_ERROR_INVALID_OPERATION = 41201000 | Invalid operation.<br>**Since**: 26.0.0<br><!--Device-NATIVE_ERROR_INVALID_OPERATION = 41201000--><!--Device-NATIVE_ERROR_INVALID_OPERATION = 41201000-End--> |
| NATIVE_ERROR_NO_CONSUMER = 41202000 | The consumer does not exist.<br><!--Device-NATIVE_ERROR_NO_CONSUMER = 41202000--><!--Device-NATIVE_ERROR_NO_CONSUMER = 41202000-End--> |
| NATIVE_ERROR_NOT_INIT = 41203000 | Not initialized.<br><!--Device-NATIVE_ERROR_NOT_INIT = 41203000--><!--Device-NATIVE_ERROR_NOT_INIT = 41203000-End--> |
| NATIVE_ERROR_CONSUMER_CONNECTED = 41206000 | The consumer has been connected.<br><!--Device-NATIVE_ERROR_CONSUMER_CONNECTED = 41206000--><!--Device-NATIVE_ERROR_CONSUMER_CONNECTED = 41206000-End--> |
| NATIVE_ERROR_BUFFER_STATE_INVALID = 41207000 | The buffer status does not meet the expectation.<br><!--Device-NATIVE_ERROR_BUFFER_STATE_INVALID = 41207000--><!--Device-NATIVE_ERROR_BUFFER_STATE_INVALID = 41207000-End--> |
| NATIVE_ERROR_BUFFER_IN_CACHE = 41208000 | The buffer is already in the cache queue.<br><!--Device-NATIVE_ERROR_BUFFER_IN_CACHE = 41208000--><!--Device-NATIVE_ERROR_BUFFER_IN_CACHE = 41208000-End--> |
| NATIVE_ERROR_BUFFER_QUEUE_FULL = 41209000 | The queue is full.<br><!--Device-NATIVE_ERROR_BUFFER_QUEUE_FULL = 41209000--><!--Device-NATIVE_ERROR_BUFFER_QUEUE_FULL = 41209000-End--> |
| NATIVE_ERROR_BUFFER_NOT_IN_CACHE = 41210000 | The buffer is not in the cache queue.<br><!--Device-NATIVE_ERROR_BUFFER_NOT_IN_CACHE = 41210000--><!--Device-NATIVE_ERROR_BUFFER_NOT_IN_CACHE = 41210000-End--> |
| NATIVE_ERROR_CONSUMER_DISCONNECTED = 41211000 | The consumer has been disconnected.<br><!--Device-NATIVE_ERROR_CONSUMER_DISCONNECTED = 41211000--><!--Device-NATIVE_ERROR_CONSUMER_DISCONNECTED = 41211000-End--> |
| NATIVE_ERROR_CONSUMER_NO_LISTENER_REGISTERED = 41212000 | The listener callback function is not registered on the consumer.<br><!--Device-NATIVE_ERROR_CONSUMER_NO_LISTENER_REGISTERED = 41212000--><!--Device-NATIVE_ERROR_CONSUMER_NO_LISTENER_REGISTERED = 41212000-End--> |
| NATIVE_ERROR_UNSUPPORTED = 50102000 | The current device or platform does not support this function.<br><!--Device-NATIVE_ERROR_UNSUPPORTED = 50102000--><!--Device-NATIVE_ERROR_UNSUPPORTED = 50102000-End--> |
| NATIVE_ERROR_API_FAILED = 50001000 | The underlying API fails to be invoked.<br>**Since**: 26.1.0<br><!--Device-NATIVE_ERROR_API_FAILED = 50001000--><!--Device-NATIVE_ERROR_API_FAILED = 50001000-End--> |
| NATIVE_ERROR_UNKNOWN = 50002000 | Unknown error. Please check the log.<br><!--Device-NATIVE_ERROR_UNKNOWN = 50002000--><!--Device-NATIVE_ERROR_UNKNOWN = 50002000-End--> |
| NATIVE_ERROR_HDI_ERROR = 50007000 | Failed to invoke the HDI interface.<br><!--Device-NATIVE_ERROR_HDI_ERROR = 50007000--><!--Device-NATIVE_ERROR_HDI_ERROR = 50007000-End--> |
| NATIVE_ERROR_BINDER_ERROR = 50401000 | Cross-process communication failed.<br><!--Device-NATIVE_ERROR_BINDER_ERROR = 50401000--><!--Device-NATIVE_ERROR_BINDER_ERROR = 50401000-End--> |
| NATIVE_ERROR_EGL_STATE_UNKNOWN = 60001000 | The EGL environment is abnormal.<br><!--Device-NATIVE_ERROR_EGL_STATE_UNKNOWN = 60001000--><!--Device-NATIVE_ERROR_EGL_STATE_UNKNOWN = 60001000-End--> |
| NATIVE_ERROR_EGL_API_FAILED = 60002000 | Failed to invoke the EGL interface.<br><!--Device-NATIVE_ERROR_EGL_API_FAILED = 60002000--><!--Device-NATIVE_ERROR_EGL_API_FAILED = 60002000-End--> |


