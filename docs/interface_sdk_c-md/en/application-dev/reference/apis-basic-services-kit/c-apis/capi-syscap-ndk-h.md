# syscap_ndk.h

## Overview

Provides the API for querying whether a single system capability (SystemCapability) is supported. You can query at runtime whether a device supports a specific system capability to implement differentiated feature adaptation. Typical use cases include adapting features to different device models, controlling feature degradation switches, and branching conditional features. This API is lightweight and efficient, helping you avoid crashes caused by calling APIs that the device does not support, and improving app compatibility and stability across different devices.

**File to Include**: <syscap_ndk.h>

**Library**: NA

**System capability**: SystemCapability.Startup.SystemInfo

**Since**: 8

**Related module**: [SyscapNdk](capi-basic-services-kit-syscapndk.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [bool canIUse(const char \*cap)](#caniuse) | Returns whether the specified system capability is supported. The value **true** indicates that it is supported, and **false** indicates that it is not. The **cap** parameter specifies the system capability name in the format of "SystemCapability.xxx.xxx". <br>A system capability (SystemCapability, or SysCap for short) refers to each relatively independent feature in the operating system. Different devices have different system capability sets, and each system capability corresponds to one or more APIs. You can determine whether an API can be used based on the system capability. |

## Function description

### canIUse()

```c
bool canIUse(const char *cap)
```

**Description**

Returns whether the specified system capability is supported. The value **true** indicates that it is supported, and **false** indicates that it is not. The **cap** parameter specifies the system capability name in the format of "SystemCapability.xxx.xxx". <br>A system capability (SystemCapability, or SysCap for short) refers to each relatively independent feature in the operating system. Different devices have different system capability sets, and each system capability corresponds to one or more APIs. You can determine whether an API can be used based on the system capability.

<!--Device-bool canIUse(const char *cap)--><!--Device-bool canIUse(const char *cap)-End-->

**System capability**: SystemCapability.Startup.SystemInfo

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*cap | Pointer to the SysCap to check. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Checks whether a SysCap is supported. <br>A system capability (SystemCapability, or SysCap for short) refers to each relatively independent feature in the operating system. Different devices have different system capability sets, and each system capability corresponds to one or more APIs. You can determine whether an API can be used by checking SysCap support. |


