# OHExtDataHandle

```c
typedef struct OHExtDataHandle {...} OHExtDataHandle
```

## Overview

Defines the extended data handle structure.

<!--Device-struct OHExtDataHandle {...}--><!--Device-struct OHExtDataHandle {...}-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 9

**Deprecated**: 10

**Related module**: [NativeWindow](capi-arkgraphics2d-nativewindow.md)

**Header file**: [external_window.h](capi-external-window-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| int32_t fd | Handle Fd. - 1 indicates not supported.<br><!--Device-int32_t fd--><!--Device-int32_t fd-End--> |
| uint32_t reserveInts | Number of Reserve arrays.<br><!--Device-uint32_t reserveInts--><!--Device-uint32_t reserveInts-End--> |
| int32_t reserve[0] | Reserve array.<br><!--Device-int32_t reserve[0]--><!--Device-int32_t reserve[0]-End--> |


