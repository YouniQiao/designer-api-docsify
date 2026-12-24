# boardinfo.h

## Overview

Declares APIs for querying hardware device information.

**File to Include**: <boardinfo.h>

**Library**: libboardinfo.so

**System capability**: SystemCapability.Startup.BoardInfo

**Since**: 26.1.0

**Related module**: [BoardInfo](capi-basic-services-kit-boardinfo.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [const char \*OH_BoardInfo_GetCpuId(void)](#oh_boardinfo_getcpuid) | Obtains the CPU ID of the device. |
| [int32_t OH_BoardInfo_GetBoardSn(char \*boardSn)](#oh_boardinfo_getboardsn) | Obtains the device serial number. The value length is 16. The buffer capacity cannot be less than 17 bytes (including the terminator). ** Required permissions **:ohos.permission.ACCESS_BOARD_INFO |

## Function description

### OH_BoardInfo_GetCpuId()

```c
const char *OH_BoardInfo_GetCpuId(void)
```

**Description**

Obtains the CPU ID of the device.

<!--Device-const char *OH_BoardInfo_GetCpuId(void)--><!--Device-const char *OH_BoardInfo_GetCpuId(void)-End-->

**System capability**: SystemCapability.Startup.BoardInfo

**Since**: 26.1.0

**Returns**:

| Type | Description |
| -- | -- |
| const char \* | Pointer to the CPU ID of the device. The value is of the string type. |

### OH_BoardInfo_GetBoardSn()

```c
int32_t OH_BoardInfo_GetBoardSn(char *boardSn)
```

**Description**

Obtains the device serial number. The value length is 16. The buffer capacity cannot be less than 17 bytes (including the terminator). ** Required permissions **:ohos.permission.ACCESS_BOARD_INFO

<!--Device-int32_t OH_BoardInfo_GetBoardSn(char *boardSn)--><!--Device-int32_t OH_BoardInfo_GetBoardSn(char *boardSn)-End-->

**System capability**: SystemCapability.Startup.BoardInfo

**Required permission**: ohos.permission.ACCESS_BOARD_INFO

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| char \*boardSn | [out] Board serial number The buffer capacity cannot be less than 17 bytes (including the terminator). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>**0**if the operation is successful. </li> <li>**201** If the caller does not have the **ohos.permission.ACCESS_BOARD_INFO** permission. </li> <li>**401** If the input parameter passed by the caller is null or invalid. </li> </ul> |


