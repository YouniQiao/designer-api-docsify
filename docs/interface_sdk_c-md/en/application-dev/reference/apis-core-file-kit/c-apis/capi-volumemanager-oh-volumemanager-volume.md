# OH_VolumeManager_Volume

```c
typedef struct OH_VolumeManager_Volume {...} OH_VolumeManager_Volume
```

## Overview

Defines volume information.

<!--Device-struct OH_VolumeManager_Volume {...}--><!--Device-struct OH_VolumeManager_Volume {...}-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

**Related module**: [VolumeManager](capi-core-file-kit-volumemanager.md)

**Header file**: [oh_volume_manager.h](capi-oh-volume-manager-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char \*volumeId | Specifies the volume ID. The format is vol-{master device ID}-{slave device ID}, for example, **vol-11-0**.<br>**Since**: 26.1.0<br><!--Device-char *volumeId--><!--Device-char *volumeId-End--> |
| char \*diskId | ID of the disk to which the volume belongs. A disk can have one or more volumes. The format is disk-{master device ID}-{slave device ID}, for example, **disk-11-0**.<br>**Since**: 26.1.0<br><!--Device-char *diskId--><!--Device-char *diskId-End--> |
| char \*description | Description of the volume. Formatting the volume resets its description, for example**"MyUSB"**.<br>**Since**: 26.1.0<br><!--Device-char *description--><!--Device-char *description-End--> |
| [OH_VolumeManager_State](capi-oh-volume-manager-h.md#oh_volumemanager_state) state | Specifies the volume mounting status. For details, see [OH_VolumeManager_State](capi-oh-volume-manager-h.md#oh_volumemanager_state).<br>**Since**: 26.1.0<br><!--Device-OH_VolumeManager_State state--><!--Device-OH_VolumeManager_State state-End--> |
| char \*fsType | File system type, for example, udf or ISO9660.<br>**Since**: 26.1.0<br><!--Device-char *fsType--><!--Device-char *fsType-End--> |
| char \*path | Mount path of the volume. Generally, the path is **\/mnt/data/external/{uuid}**. Formatting a volume changes its mount path.<br>**Since**: 26.1.0<br><!--Device-char *path--><!--Device-char *path-End--> |
| uint64_t totalSize | Total capacity of the volume, in bytes.<br>**Since**: 26.1.0<br><!--Device-uint64_t totalSize--><!--Device-uint64_t totalSize-End--> |
| uint64_t freeSize | Available capacity of the volume, in bytes.<br>**Since**: 26.1.0<br><!--Device-uint64_t freeSize--><!--Device-uint64_t freeSize-End--> |
| char \*opticalDiscInfo | CD-ROM information in JSON format, for example, {"DiscType":"CD-R", "SupportSpeed":["8","16","24"],<br>&nbsp;"IsEmptyDisc":true, "DiscCloseStatus":1, "FsVersion":"udf1.02"}.<br>**Since**: 26.1.0<br><!--Device-char *opticalDiscInfo--><!--Device-char *opticalDiscInfo-End--> |


