# oh_volume_manager.h

## 概述

定义卷管理模块的API。该模块提供卷设备、磁盘设备查询和管理的相关功能：包括查询卷设备信息、磁盘设备信息及光驱设备的刻录和擦出功能。

**引用文件：** <filemanagement/volumemanager/oh_volume_manager.h>

**库：** libohvolumemanager.so

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

**相关模块：** [VolumeManager](capi-core-file-kit-volumemanager.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_VolumeManager_Disk](capi-volumemanager-oh-volumemanager-disk.md) | OH_VolumeManager_Disk | 定义磁盘信息。 |
| [OH_VolumeManager_Volume](capi-volumemanager-oh-volumemanager-volume.md) | OH_VolumeManager_Volume | 定义卷信息。 |
| [OH_VolumeManager_BurnOption](capi-volumemanager-oh-volumemanager-burnoption.md) | OH_VolumeManager_BurnOption | 定义刻录选项。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_VolumeManager_DiskType](#oh_volumemanager_disktype) | OH_VolumeManager_DiskType | 磁盘类型枚举。 |
| [OH_VolumeManager_State](#oh_volumemanager_state) | OH_VolumeManager_State | 卷挂载状态枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllDisks(OH_VolumeManager_Disk \*\*disk, uint32_t \*count)](#oh_volumemanager_getalldisks) | 获取所有外置磁盘设备信息。 |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllVolumes(OH_VolumeManager_Volume \*\*volume, uint32_t \*count)](#oh_volumemanager_getallvolumes) | 获取所有外置存储的卷信息。 |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_Burn(const char \*volumeId, const OH_VolumeManager_BurnOption option, void (\*callback)(uint32_t burnProcess))](#oh_volumemanager_burn) | 向指定光盘卷设备刻录数据。 |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_Erase(const char \*volumeId)](#oh_volumemanager_erase) | 擦除可重写光盘。 |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_FreeDisks(OH_VolumeManager_Disk \*disk, uint32_t count)](#oh_volumemanager_freedisks) | 释放[OH_VolumeManager_GetAllDisks()](capi-oh-volume-manager-h.md#oh_volumemanager_getalldisks)分配的磁盘数组内存。 |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_FreeVolumes(OH_VolumeManager_Volume \*volume, uint32_t count)](#oh_volumemanager_freevolumes) | 释放[OH_VolumeManager_GetAllVolumes()](capi-oh-volume-manager-h.md#oh_volumemanager_getallvolumes)分配的卷数组内存。 |

## 枚举类型说明

### OH_VolumeManager_DiskType

```c
enum OH_VolumeManager_DiskType
```

**描述：**

磁盘类型枚举。

<!--Device-enum OH_VolumeManager_DiskType--><!--Device-enum OH_VolumeManager_DiskType-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_VOLUME_MANAGER_SD_CARD = 1 | SD卡。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_SD_CARD = 1--><!--Device-OH_VOLUME_MANAGER_SD_CARD = 1-End--> |
| OH_VOLUME_MANAGER_USB_FLASH = 2 | USB闪存盘。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_USB_FLASH = 2--><!--Device-OH_VOLUME_MANAGER_USB_FLASH = 2-End--> |
| OH_VOLUME_MANAGER_CD_DVD_BD = 3 | CD/DVD/BD光驱。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_CD_DVD_BD = 3--><!--Device-OH_VOLUME_MANAGER_CD_DVD_BD = 3-End--> |
| OH_VOLUME_MANAGER_UNKNOWN_DISK_TYPE = 255 | 未知磁盘类型。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_UNKNOWN_DISK_TYPE = 255--><!--Device-OH_VOLUME_MANAGER_UNKNOWN_DISK_TYPE = 255-End--> |

### OH_VolumeManager_State

```c
enum OH_VolumeManager_State
```

**描述：**

卷挂载状态枚举。

<!--Device-enum OH_VolumeManager_State--><!--Device-enum OH_VolumeManager_State-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_VOLUME_MANAGER_UNMOUNTED = 0 | 卷已卸载。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_UNMOUNTED = 0--><!--Device-OH_VOLUME_MANAGER_UNMOUNTED = 0-End--> |
| OH_VOLUME_MANAGER_CHECKING = 1 | 卷正在检查中。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_CHECKING = 1--><!--Device-OH_VOLUME_MANAGER_CHECKING = 1-End--> |
| OH_VOLUME_MANAGER_MOUNTED = 2 | 卷已挂载。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_MOUNTED = 2--><!--Device-OH_VOLUME_MANAGER_MOUNTED = 2-End--> |
| OH_VOLUME_MANAGER_EJECTING = 3 | 卷正在弹出。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_EJECTING = 3--><!--Device-OH_VOLUME_MANAGER_EJECTING = 3-End--> |
| OH_VOLUME_MANAGER_BUSY = 4 | 卷处于繁忙状态。<br>**起始版本：** 26.1.0<br><!--Device-OH_VOLUME_MANAGER_BUSY = 4--><!--Device-OH_VOLUME_MANAGER_BUSY = 4-End--> |


## 函数说明

### OH_VolumeManager_GetAllDisks()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllDisks(OH_VolumeManager_Disk **disk, uint32_t *count)
```

**描述：**

获取所有外置磁盘设备信息。

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllDisks(OH_VolumeManager_Disk **disk, uint32_t *count)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllDisks(OH_VolumeManager_Disk **disk, uint32_t *count)-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**需要权限：** ohos.permission.GET_STORAGE_VOLUME_INFO

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_VolumeManager_Disk](capi-volumemanager-oh-volumemanager-disk.md) \*\*disk | [out] 输出参数。返回磁盘数组。 该内存由API分配，必须调用[OH_VolumeManager_FreeDisks()](capi-oh-volume-manager-h.md#oh_volumemanager_freedisks)释放。 |
| uint32_t \*count | [out] 输出参数。返回磁盘数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 操作成功。</li> <li>[OH_VOLUME_MANAGER_PERMISSION_DENIED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 权限校验失败。</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 输入参数无效。</li> <li>[OH_VOLUME_MANAGER_IPC_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - IPC失败。</li> </ul> |

### OH_VolumeManager_GetAllVolumes()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllVolumes(OH_VolumeManager_Volume **volume, uint32_t *count)
```

**描述：**

获取所有外置存储的卷信息。

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllVolumes(OH_VolumeManager_Volume **volume, uint32_t *count)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllVolumes(OH_VolumeManager_Volume **volume, uint32_t *count)-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**需要权限：** ohos.permission.GET_STORAGE_VOLUME_INFO

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_VolumeManager_Volume](capi-volumemanager-oh-volumemanager-volume.md) \*\*volume | [out] 输出参数。返回卷数组。 该内存由API分配，必须调用[OH_VolumeManager_FreeVolumes()](capi-oh-volume-manager-h.md#oh_volumemanager_freevolumes)释放。 |
| uint32_t \*count | [out] 输出参数。返回卷数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 操作成功。</li> <li>[OH_VOLUME_MANAGER_PERMISSION_DENIED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 权限校验失败。</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 输入参数无效。</li> <li>[OH_VOLUME_MANAGER_IPC_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - IPC失败。</li> </ul> |

### OH_VolumeManager_Burn()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_Burn(const char *volumeId, const OH_VolumeManager_BurnOption option, void (*callback)(uint32_t burnProcess))
```

**描述：**

向指定光盘卷设备刻录数据。

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_Burn(const char *volumeId, const OH_VolumeManager_BurnOption option, void (*callback)(uint32_t burnProcess))--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_Burn(const char *volumeId, const OH_VolumeManager_BurnOption option, void (*callback)(uint32_t burnProcess))-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**需要权限：** ohos.permission.GET_STORAGE_VOLUME_INFO

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*volumeId | [in] 目标光盘的卷ID。 |
| [const OH_VolumeManager_BurnOption](capi-volumemanager-oh-volumemanager-burnoption.md) option | [in] 刻录选项。具体可见[OH_VolumeManager_BurnOption](capi-volumemanager-oh-volumemanager-burnoption.md)。 |
| void (\*callback)(uint32_t burnProcess) | [in] 进度回调函数。在刻录过程中以进度百分比（0-100）调用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 操作成功。</li> <li>[OH_VOLUME_MANAGER_PERMISSION_DENIED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 权限校验失败。</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 输入参数无效。</li> <li>[OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 当前设备不支持该功能。</li> <li>[OH_VOLUME_MANAGER_IPC_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - IPC失败。</li> <li>[OH_VOLUME_MANAGER_NOT_SUPPORTED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 不支持的文件系统。</li> <li>[OH_VOLUME_MANAGER_INVALID_INPUT](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 输入参数非法。</li> <li>[OH_VOLUME_MANAGER_BURN_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 刻录操作失败。</li> <li>[OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 不支持的光盘类型。</li> <li>[OH_VOLUME_MANAGER_DISC_CLOSE_NOT_SUPPORTED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 光盘类型不支持首次刻录封盘或增量刻录封盘。</li> <li>[OH_VOLUME_MANAGER_INCREMENTAL_BURN_NOT_SUPPORTED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 光盘的文件系统不支持增量刻录。</li> <li>[OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 光驱设备繁忙。</li> <li>[OH_VOLUME_MANAGER_FILE_TOO_LARGE](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - ISO9660文件系统的光盘刻录时不支持单文件大小超过4GB。</li> <li>[OH_VOLUME_MANAGER_INSUFFICIENT_SPACE](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 光盘的剩余空间不足。</li> <li>[OH_VOLUME_MANAGER_DATA_CONSISTENCY_VERIFY_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 刻录成功但数据一致性校验失败。</li> </ul> |

### OH_VolumeManager_Erase()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_Erase(const char *volumeId)
```

**描述：**

擦除可重写光盘。

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_Erase(const char *volumeId)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_Erase(const char *volumeId)-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**需要权限：** ohos.permission.GET_STORAGE_VOLUME_INFO

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*volumeId | [in] 目标光盘的卷ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 操作成功。</li> <li>[OH_VOLUME_MANAGER_PERMISSION_DENIED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 权限校验失败。</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 输入参数无效。</li> <li>[OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 当前设备不支持该功能。</li> <li>[OH_VOLUME_MANAGER_IPC_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - IPC失败。</li> <li>[OH_VOLUME_MANAGER_INVALID_INPUT](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 输入参数非法。</li> <li>[OH_VOLUME_MANAGER_ERASE_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 擦除操作失败。</li> <li>[OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 光驱设备繁忙。</li> <li>[OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 不支持的光盘类型。</li> </ul> |

### OH_VolumeManager_FreeDisks()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_FreeDisks(OH_VolumeManager_Disk *disk, uint32_t count)
```

**描述：**

释放[OH_VolumeManager_GetAllDisks()](capi-oh-volume-manager-h.md#oh_volumemanager_getalldisks)分配的磁盘数组内存。

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_FreeDisks(OH_VolumeManager_Disk *disk, uint32_t count)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_FreeDisks(OH_VolumeManager_Disk *disk, uint32_t count)-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_VolumeManager_Disk](capi-volumemanager-oh-volumemanager-disk.md) \*disk | [in] 待释放的磁盘数组指针。 |
| uint32_t count | [in] 数组中的元素个数。必须为[OH_VolumeManager_GetAllDisks()](capi-oh-volume-manager-h.md#oh_volumemanager_getalldisks)返回的数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 操作成功。</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 输入参数无效。</li> </ul> |

### OH_VolumeManager_FreeVolumes()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_FreeVolumes(OH_VolumeManager_Volume *volume, uint32_t count)
```

**描述：**

释放[OH_VolumeManager_GetAllVolumes()](capi-oh-volume-manager-h.md#oh_volumemanager_getallvolumes)分配的卷数组内存。

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_FreeVolumes(OH_VolumeManager_Volume *volume, uint32_t count)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_FreeVolumes(OH_VolumeManager_Volume *volume, uint32_t count)-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_VolumeManager_Volume](capi-volumemanager-oh-volumemanager-volume.md) \*volume | [in] 待释放的卷数组指针。 |
| uint32_t count | [in] 数组中的元素个数。必须为[OH_VolumeManager_GetAllVolumes()](capi-oh-volume-manager-h.md#oh_volumemanager_getallvolumes)返回的数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 操作成功。</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - 输入参数无效。</li> </ul> |


