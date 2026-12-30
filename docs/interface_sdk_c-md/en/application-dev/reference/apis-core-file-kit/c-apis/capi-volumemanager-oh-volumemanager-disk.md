# OH_VolumeManager_Disk

```c
typedef struct OH_VolumeManager_Disk {...} OH_VolumeManager_Disk
```

## Overview

Defines disk information.

<!--Device-struct OH_VolumeManager_Disk {...}--><!--Device-struct OH_VolumeManager_Disk {...}-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

**Related module**: [VolumeManager](capi-core-file-kit-volumemanager.md)

**Header file**: [oh_volume_manager.h](capi-oh-volume-manager-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char \*diskId | Specifies the disk ID. The format is disk-{master device ID}-{slave device ID}, for example, **disk-11-0**.<br>**Since**: 26.1.0<br><!--Device-char *diskId--><!--Device-char *diskId-End--> |
| [OH_VolumeManager_DiskType](capi-oh-volume-manager-h.md#oh_volumemanager_disktype) type | Specifies the disk type. For details, see [OH_VolumeManager_DiskType](capi-oh-volume-manager-h.md#oh_volumemanager_disktype).<br>**Since**: 26.1.0<br><!--Device-OH_VolumeManager_DiskType type--><!--Device-OH_VolumeManager_DiskType type-End--> |
| const char \*\*volumeIds | Indicates the list of volume IDs of the disk. The format is vol-{master device ID}-{slave device ID}, for example, **vol-11-0**.<br>**Since**: 26.1.0<br><!--Device-const char **volumeIds--><!--Device-const char **volumeIds-End--> |
| uint32_t volumeIdsCount | Number of elements in the volume ID list.<br>**Since**: 26.1.0<br><!--Device-uint32_t volumeIdsCount--><!--Device-uint32_t volumeIdsCount-End--> |
| uint32_t busNum | USB bus number.<br>**Since**: 26.1.0<br><!--Device-uint32_t busNum--><!--Device-uint32_t busNum-End--> |
| uint32_t devAddress | Device address.<br>**Since**: 26.1.0<br><!--Device-uint32_t devAddress--><!--Device-uint32_t devAddress-End--> |
| char \*opticalDriveInfo | CD-ROM drive information in JSON format, for example, {"MaxBurnSpeed":"64X", "DriveType":"external"}.<br>**Since**: 26.1.0<br><!--Device-char *opticalDriveInfo--><!--Device-char *opticalDriveInfo-End--> |


