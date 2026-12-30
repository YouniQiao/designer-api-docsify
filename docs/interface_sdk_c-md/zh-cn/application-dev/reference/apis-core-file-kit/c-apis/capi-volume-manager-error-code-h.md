# volume_manager_error_code.h

## 概述

提供卷管理模块的错误码定义。

**引用文件：** <filemanagement/volumemanager/volume_manager_error_code.h>

**库：** libohvolumemanager.so

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

**相关模块：** [VolumeManager](capi-core-file-kit-volumemanager.md)

## 汇总

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_VolumeManager_ErrorCode](#oh_volumemanager_errorcode) | OH_VolumeManager_ErrorCode | 卷管理模块的错误码。 |

## 枚举类型说明

### OH_VolumeManager_ErrorCode

```c
enum OH_VolumeManager_ErrorCode
```

**描述：**

卷管理模块的错误码。

<!--Device-enum OH_VolumeManager_ErrorCode--><!--Device-enum OH_VolumeManager_ErrorCode-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_VOLUME_MANAGER_OK = 0 | 操作成功。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_OK = 0--><!--Device-OH_VOLUME_MANAGER_OK = 0-End--> |
| OH_VOLUME_MANAGER_PERMISSION_DENIED = 201 | 权限校验失败。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_PERMISSION_DENIED = 201--><!--Device-OH_VOLUME_MANAGER_PERMISSION_DENIED = 201-End--> |
| OH_VOLUME_MANAGER_INVALID_ARG = 401 | 输入参数无效。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_INVALID_ARG = 401--><!--Device-OH_VOLUME_MANAGER_INVALID_ARG = 401-End--> |
| OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT = 801 | 当前设备不支持该功能。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT = 801--><!--Device-OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT = 801-End--> |
| OH_VOLUME_MANAGER_IPC_FAILED = 13600001 | IPC失败。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_IPC_FAILED = 13600001--><!--Device-OH_VOLUME_MANAGER_IPC_FAILED = 13600001-End--> |
| OH_VOLUME_MANAGER_NOT_SUPPORTED = 13600002 | 不支持的文件系统。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_NOT_SUPPORTED = 13600002--><!--Device-OH_VOLUME_MANAGER_NOT_SUPPORTED = 13600002-End--> |
| OH_VOLUME_MANAGER_INVALID_INPUT = 13600010 | 输入参数非法。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_INVALID_INPUT = 13600010--><!--Device-OH_VOLUME_MANAGER_INVALID_INPUT = 13600010-End--> |
| OH_VOLUME_MANAGER_ERASE_FAILED = 13600026 | 擦除操作失败。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_ERASE_FAILED = 13600026--><!--Device-OH_VOLUME_MANAGER_ERASE_FAILED = 13600026-End--> |
| OH_VOLUME_MANAGER_BURN_FAILED = 13600028 | 刻录操作失败。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_BURN_FAILED = 13600028--><!--Device-OH_VOLUME_MANAGER_BURN_FAILED = 13600028-End--> |
| OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE = 13600035 | 不支持的光盘类型。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE = 13600035--><!--Device-OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE = 13600035-End--> |
| OH_VOLUME_MANAGER_DISC_CLOSE_NOT_SUPPORTED = 13600036 | 光盘类型不支持首次刻录封盘或增量刻录封盘。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_DISC_CLOSE_NOT_SUPPORTED = 13600036--><!--Device-OH_VOLUME_MANAGER_DISC_CLOSE_NOT_SUPPORTED = 13600036-End--> |
| OH_VOLUME_MANAGER_INCREMENTAL_BURN_NOT_SUPPORTED = 13600037 | 光盘的文件系统不支持增量刻录。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_INCREMENTAL_BURN_NOT_SUPPORTED = 13600037--><!--Device-OH_VOLUME_MANAGER_INCREMENTAL_BURN_NOT_SUPPORTED = 13600037-End--> |
| OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY = 13600038 | 光驱设备繁忙。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY = 13600038--><!--Device-OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY = 13600038-End--> |
| OH_VOLUME_MANAGER_FILE_TOO_LARGE = 13600039 | ISO9660文件系统的光盘刻录时不支持单文件大小超过4GB。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_FILE_TOO_LARGE = 13600039--><!--Device-OH_VOLUME_MANAGER_FILE_TOO_LARGE = 13600039-End--> |
| OH_VOLUME_MANAGER_INSUFFICIENT_SPACE = 13600040 | 光盘的剩余空间不足。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_INSUFFICIENT_SPACE = 13600040--><!--Device-OH_VOLUME_MANAGER_INSUFFICIENT_SPACE = 13600040-End--> |
| OH_VOLUME_MANAGER_DATA_CONSISTENCY_VERIFY_FAILED = 13600041 | 刻录成功但数据一致性校验失败。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_DATA_CONSISTENCY_VERIFY_FAILED = 13600041--><!--Device-OH_VOLUME_MANAGER_DATA_CONSISTENCY_VERIFY_FAILED = 13600041-End--> |


