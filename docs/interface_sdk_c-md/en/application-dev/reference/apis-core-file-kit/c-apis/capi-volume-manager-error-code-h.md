# volume_manager_error_code.h

## Overview

Defines the error codes for the volume manager module.

**File to Include**: <filemanagement/volumemanager/volume_manager_error_code.h>

**Library**: libohvolumemanager.so

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

**Related module**: [VolumeManager](capi-core-file-kit-volumemanager.md)

## Summary

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_VolumeManager_ErrorCode](#oh_volumemanager_errorcode) | OH_VolumeManager_ErrorCode | Error code of the volume management module. |

## Enum type description

### OH_VolumeManager_ErrorCode

```c
enum OH_VolumeManager_ErrorCode
```

**Description**

Error code of the volume management module.

<!--Device-enum OH_VolumeManager_ErrorCode--><!--Device-enum OH_VolumeManager_ErrorCode-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_VOLUME_MANAGER_OK = 0 | The operation is successful.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_OK = 0--><!--Device-OH_VOLUME_MANAGER_OK = 0-End--> |
| OH_VOLUME_MANAGER_PERMISSION_DENIED = 201 | Failed to verify the permission.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_PERMISSION_DENIED = 201--><!--Device-OH_VOLUME_MANAGER_PERMISSION_DENIED = 201-End--> |
| OH_VOLUME_MANAGER_INVALID_ARG = 401 | The input parameter is invalid.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_INVALID_ARG = 401--><!--Device-OH_VOLUME_MANAGER_INVALID_ARG = 401-End--> |
| OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT = 801 | The current device does not support this function.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT = 801--><!--Device-OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT = 801-End--> |
| OH_VOLUME_MANAGER_IPC_FAILED = 13600001 | The IPC fails.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_IPC_FAILED = 13600001--><!--Device-OH_VOLUME_MANAGER_IPC_FAILED = 13600001-End--> |
| OH_VOLUME_MANAGER_NOT_SUPPORTED = 13600002 | Unsupported file system.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_NOT_SUPPORTED = 13600002--><!--Device-OH_VOLUME_MANAGER_NOT_SUPPORTED = 13600002-End--> |
| OH_VOLUME_MANAGER_INVALID_INPUT = 13600010 | The input parameter is invalid.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_INVALID_INPUT = 13600010--><!--Device-OH_VOLUME_MANAGER_INVALID_INPUT = 13600010-End--> |
| OH_VOLUME_MANAGER_ERASE_FAILED = 13600026 | Erase operation failed.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_ERASE_FAILED = 13600026--><!--Device-OH_VOLUME_MANAGER_ERASE_FAILED = 13600026-End--> |
| OH_VOLUME_MANAGER_BURN_FAILED = 13600028 | Burn operation failed.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_BURN_FAILED = 13600028--><!--Device-OH_VOLUME_MANAGER_BURN_FAILED = 13600028-End--> |
| OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE = 13600035 | Unsupported disc type.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE = 13600035--><!--Device-OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE = 13600035-End--> |
| OH_VOLUME_MANAGER_DISC_CLOSE_NOT_SUPPORTED = 13600036 | The disc type does not support first-time or incremental burn seals.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_DISC_CLOSE_NOT_SUPPORTED = 13600036--><!--Device-OH_VOLUME_MANAGER_DISC_CLOSE_NOT_SUPPORTED = 13600036-End--> |
| OH_VOLUME_MANAGER_INCREMENTAL_BURN_NOT_SUPPORTED = 13600037 | The CD's file system does not support incremental burning.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_INCREMENTAL_BURN_NOT_SUPPORTED = 13600037--><!--Device-OH_VOLUME_MANAGER_INCREMENTAL_BURN_NOT_SUPPORTED = 13600037-End--> |
| OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY = 13600038 | The CD-ROM drive is busy.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY = 13600038--><!--Device-OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY = 13600038-End--> |
| OH_VOLUME_MANAGER_FILE_TOO_LARGE = 13600039 | The ISO9660 file system does not support the size of a single file larger than 4 GB.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_FILE_TOO_LARGE = 13600039--><!--Device-OH_VOLUME_MANAGER_FILE_TOO_LARGE = 13600039-End--> |
| OH_VOLUME_MANAGER_INSUFFICIENT_SPACE = 13600040 | There is not enough free space on the CD.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_INSUFFICIENT_SPACE = 13600040--><!--Device-OH_VOLUME_MANAGER_INSUFFICIENT_SPACE = 13600040-End--> |
| OH_VOLUME_MANAGER_DATA_CONSISTENCY_VERIFY_FAILED = 13600041 | Burn succeeded but data consistency check failed.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_DATA_CONSISTENCY_VERIFY_FAILED = 13600041--><!--Device-OH_VOLUME_MANAGER_DATA_CONSISTENCY_VERIFY_FAILED = 13600041-End--> |


