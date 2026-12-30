# oh_volume_manager.h

## Overview

Defines the APIs of the volume manager module. This module provides functions for querying and managing volume devices and disk devices, including querying volume device information, disk device information, and optical drive burning and erasing functions.

**File to Include**: <filemanagement/volumemanager/oh_volume_manager.h>

**Library**: libohvolumemanager.so

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

**Related module**: [VolumeManager](capi-core-file-kit-volumemanager.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_VolumeManager_Disk](capi-volumemanager-oh-volumemanager-disk.md) | OH_VolumeManager_Disk | Defines disk information. |
| [OH_VolumeManager_Volume](capi-volumemanager-oh-volumemanager-volume.md) | OH_VolumeManager_Volume | Defines volume information. |
| [OH_VolumeManager_BurnOption](capi-volumemanager-oh-volumemanager-burnoption.md) | OH_VolumeManager_BurnOption | Define burn options. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_VolumeManager_DiskType](#oh_volumemanager_disktype) | OH_VolumeManager_DiskType | Enumerated disk type. |
| [OH_VolumeManager_State](#oh_volumemanager_state) | OH_VolumeManager_State | Specifies the volume mounting status. |

### Functions

| Name | Description |
| -- | -- |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllDisks(OH_VolumeManager_Disk \*\*disk, uint32_t \*count)](#oh_volumemanager_getalldisks) | Obtain information about all external disks. |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllVolumes(OH_VolumeManager_Volume \*\*volume, uint32_t \*count)](#oh_volumemanager_getallvolumes) | Obtain the volume information of all external storage devices. |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_Burn(const char \*volumeId, const OH_VolumeManager_BurnOption option, void (\*callback)(uint32_t burnProcess))](#oh_volumemanager_burn) | Burns data to the specified optical volume device. |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_Erase(const char \*volumeId)](#oh_volumemanager_erase) | Erase the rewritable disc. |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_FreeDisks(OH_VolumeManager_Disk \*disk, uint32_t count)](#oh_volumemanager_freedisks) | Frees the disk array memory allocated by [OH_VolumeManager_GetAllDisks()](capi-oh-volume-manager-h.md#oh_volumemanager_getalldisks). |
| [OH_VolumeManager_ErrorCode OH_VolumeManager_FreeVolumes(OH_VolumeManager_Volume \*volume, uint32_t count)](#oh_volumemanager_freevolumes) | Release the volume array memory allocated by [OH_VolumeManager_GetAllVolumes()](capi-oh-volume-manager-h.md#oh_volumemanager_getallvolumes). |

## Enum type description

### OH_VolumeManager_DiskType

```c
enum OH_VolumeManager_DiskType
```

**Description**

Enumerated disk type.

<!--Device-enum OH_VolumeManager_DiskType--><!--Device-enum OH_VolumeManager_DiskType-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_VOLUME_MANAGER_SD_CARD = 1 | SD card.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_SD_CARD = 1--><!--Device-OH_VOLUME_MANAGER_SD_CARD = 1-End--> |
| OH_VOLUME_MANAGER_USB_FLASH = 2 | USB flash drive.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_USB_FLASH = 2--><!--Device-OH_VOLUME_MANAGER_USB_FLASH = 2-End--> |
| OH_VOLUME_MANAGER_CD_DVD_BD = 3 | CD/DVD/BD drive.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_CD_DVD_BD = 3--><!--Device-OH_VOLUME_MANAGER_CD_DVD_BD = 3-End--> |
| OH_VOLUME_MANAGER_UNKNOWN_DISK_TYPE = 255 | Unknown disk type.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_UNKNOWN_DISK_TYPE = 255--><!--Device-OH_VOLUME_MANAGER_UNKNOWN_DISK_TYPE = 255-End--> |

### OH_VolumeManager_State

```c
enum OH_VolumeManager_State
```

**Description**

Specifies the volume mounting status.

<!--Device-enum OH_VolumeManager_State--><!--Device-enum OH_VolumeManager_State-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_VOLUME_MANAGER_UNMOUNTED = 0 | The volume has been unmounted.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_UNMOUNTED = 0--><!--Device-OH_VOLUME_MANAGER_UNMOUNTED = 0-End--> |
| OH_VOLUME_MANAGER_CHECKING = 1 | The volume is being checked.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_CHECKING = 1--><!--Device-OH_VOLUME_MANAGER_CHECKING = 1-End--> |
| OH_VOLUME_MANAGER_MOUNTED = 2 | The volume has been mounted.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_MOUNTED = 2--><!--Device-OH_VOLUME_MANAGER_MOUNTED = 2-End--> |
| OH_VOLUME_MANAGER_EJECTING = 3 | The volume is ejecting.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_EJECTING = 3--><!--Device-OH_VOLUME_MANAGER_EJECTING = 3-End--> |
| OH_VOLUME_MANAGER_BUSY = 4 | The volume is busy.<br>**Since**: 26.1.0<br><!--Device-OH_VOLUME_MANAGER_BUSY = 4--><!--Device-OH_VOLUME_MANAGER_BUSY = 4-End--> |


## Function description

### OH_VolumeManager_GetAllDisks()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllDisks(OH_VolumeManager_Disk **disk, uint32_t *count)
```

**Description**

Obtain information about all external disks.

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllDisks(OH_VolumeManager_Disk **disk, uint32_t *count)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllDisks(OH_VolumeManager_Disk **disk, uint32_t *count)-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Required permission**: ohos.permission.GET_STORAGE_VOLUME_INFO

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VolumeManager_Disk](capi-volumemanager-oh-volumemanager-disk.md) \*\*disk | [out] Output parameter. Returns a disk array. The memory is allocated by the API and must be released by calling [OH_VolumeManager_FreeDisks()](capi-oh-volume-manager-h.md#oh_volumemanager_freedisks). |
| uint32_t \*count | [out] Output parameter. Returns the number of disks. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Operation succeeded.</li> <li>[OH_VOLUME_MANAGER_PERMISSION_DENIED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Permission verification failed.</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Invalid input parameter.</li> <li>[OH_VOLUME_MANAGER_IPC_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - IPC failed.</li> </ul> |

### OH_VolumeManager_GetAllVolumes()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllVolumes(OH_VolumeManager_Volume **volume, uint32_t *count)
```

**Description**

Obtain the volume information of all external storage devices.

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllVolumes(OH_VolumeManager_Volume **volume, uint32_t *count)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_GetAllVolumes(OH_VolumeManager_Volume **volume, uint32_t *count)-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Required permission**: ohos.permission.GET_STORAGE_VOLUME_INFO

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VolumeManager_Volume](capi-volumemanager-oh-volumemanager-volume.md) \*\*volume | [out] Output parameter. Returns an array of volumes. The memory is allocated by the API and must be released by calling [OH_VolumeManager_FreeVolumes()](capi-oh-volume-manager-h.md#oh_volumemanager_freevolumes). |
| uint32_t \*count | [out] Output parameter. Returns the number of volumes. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Operation succeeded.</li> <li>[OH_VOLUME_MANAGER_PERMISSION_DENIED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Permission verification failed.</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Invalid input parameter.</li> <li>[OH_VOLUME_MANAGER_IPC_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - IPC failed.</li> </ul> |

### OH_VolumeManager_Burn()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_Burn(const char *volumeId, const OH_VolumeManager_BurnOption option, void (*callback)(uint32_t burnProcess))
```

**Description**

Burns data to the specified optical volume device.

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_Burn(const char *volumeId, const OH_VolumeManager_BurnOption option, void (*callback)(uint32_t burnProcess))--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_Burn(const char *volumeId, const OH_VolumeManager_BurnOption option, void (*callback)(uint32_t burnProcess))-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Required permission**: ohos.permission.GET_STORAGE_VOLUME_INFO

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*volumeId | [in] Volume ID of the target CD-ROM. |
| [const OH_VolumeManager_BurnOption](capi-volumemanager-oh-volumemanager-burnoption.md) option | [in] Burn options. For details, see [OH_VolumeManager_BurnOption](capi-volumemanager-oh-volumemanager-burnoption.md). |
| void (\*callback)(uint32_t burnProcess) | [in] Progress callback function. Called as a percentage of progress (0 - 100) during burning. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Operation succeeded. </li> <li>[OH_VOLUME_MANAGER_PERMISSION_DENIED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Permission verification failed. </li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Invalid input parameter. </li> <li>[OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - The current device does not support this function. </li> <li>[OH_VOLUME_MANAGER_IPC_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - IPC failed. </li> <li>[OH_VOLUME_MANAGER_NOT_SUPPORTED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Unsupported file system. </li> <li>[OH_VOLUME_MANAGER_INVALID_INPUT](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Invalid input parameter. </li> <li>[OH_VOLUME_MANAGER_BURN_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Burn operation failed. </li> <li>[OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Unsupported disc type. </li> <li>[OH_VOLUME_MANAGER_DISC_CLOSE_NOT_SUPPORTED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - The disc type does not support first-time or incremental burn seals. </li> <li>[OH_VOLUME_MANAGER_INCREMENTAL_BURN_NOT_SUPPORTED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - The disc's file system does not support incremental burning. </li> <li>[OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - The CD-ROM drive is busy. </li> <li>[OH_VOLUME_MANAGER_FILE_TOO_LARGE](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - The ISO9660 file system does not support a single file size larger than 4 GB. </li> <li>[OH_VOLUME_MANAGER_INSUFFICIENT_SPACE](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - There is not enough free space on the disc. </li> <li>[OH_VOLUME_MANAGER_DATA_CONSISTENCY_VERIFY_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Burn succeeded but data consistency check failed. </li> </ul> |

### OH_VolumeManager_Erase()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_Erase(const char *volumeId)
```

**Description**

Erase the rewritable disc.

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_Erase(const char *volumeId)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_Erase(const char *volumeId)-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Required permission**: ohos.permission.GET_STORAGE_VOLUME_INFO

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*volumeId | [in] Volume ID of the target CD-ROM. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Operation succeeded.</li> <li>[OH_VOLUME_MANAGER_PERMISSION_DENIED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Permission verification failed.</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Invalid input parameter.</li> <li>[OH_VOLUME_MANAGER_DEVICE_NOT_SUPPORT](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - The current device does not support this function.</li> <li>[OH_VOLUME_MANAGER_IPC_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - IPC failed.</li> <li>[OH_VOLUME_MANAGER_INVALID_INPUT](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - The input parameter is invalid.</li> <li>[OH_VOLUME_MANAGER_ERASE_FAILED](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Erase operation failed.</li> <li>[OH_VOLUME_MANAGER_OPTICAL_DRIVE_BUSY](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - The CD-ROM drive is busy.</li> <li>[OH_VOLUME_MANAGER_UNSUPPORTED_DISC_TYPE](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Unsupported disc type.</li> </ul> |

### OH_VolumeManager_FreeDisks()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_FreeDisks(OH_VolumeManager_Disk *disk, uint32_t count)
```

**Description**

Frees the disk array memory allocated by [OH_VolumeManager_GetAllDisks()](capi-oh-volume-manager-h.md#oh_volumemanager_getalldisks).

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_FreeDisks(OH_VolumeManager_Disk *disk, uint32_t count)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_FreeDisks(OH_VolumeManager_Disk *disk, uint32_t count)-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VolumeManager_Disk](capi-volumemanager-oh-volumemanager-disk.md) \*disk | [in] Pointer to the disk array to be released. |
| uint32_t count | [in] Number of elements in the array. Must be the quantity returned by [OH_VolumeManager_GetAllDisks()](capi-oh-volume-manager-h.md#oh_volumemanager_getalldisks). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Operation succeeded.</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Invalid input parameter.</li> </ul> |

### OH_VolumeManager_FreeVolumes()

```c
OH_VolumeManager_ErrorCode OH_VolumeManager_FreeVolumes(OH_VolumeManager_Volume *volume, uint32_t count)
```

**Description**

Release the volume array memory allocated by [OH_VolumeManager_GetAllVolumes()](capi-oh-volume-manager-h.md#oh_volumemanager_getallvolumes).

<!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_FreeVolumes(OH_VolumeManager_Volume *volume, uint32_t count)--><!--Device-OH_VolumeManager_ErrorCode OH_VolumeManager_FreeVolumes(OH_VolumeManager_Volume *volume, uint32_t count)-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VolumeManager_Volume](capi-volumemanager-oh-volumemanager-volume.md) \*volume | [in] Pointer to the volume array to be released. |
| uint32_t count | [in] Number of elements in the array. Must be the quantity returned by [OH_VolumeManager_GetAllVolumes()](capi-oh-volume-manager-h.md#oh_volumemanager_getallvolumes). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_VolumeManager_ErrorCode](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) | <ul><li>[OH_VOLUME_MANAGER_OK](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Operation succeeded.</li> <li>[OH_VOLUME_MANAGER_INVALID_ARG](capi-volume-manager-error-code-h.md#oh_volumemanager_errorcode) - Invalid input parameter.</li> </ul> |


