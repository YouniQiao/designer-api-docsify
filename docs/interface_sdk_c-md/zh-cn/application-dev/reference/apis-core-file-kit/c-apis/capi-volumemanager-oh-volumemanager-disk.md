# OH_VolumeManager_Disk

```c
typedef struct OH_VolumeManager_Disk {...} OH_VolumeManager_Disk
```

## 概述

定义磁盘信息。

<!--Device-struct OH_VolumeManager_Disk {...}--><!--Device-struct OH_VolumeManager_Disk {...}-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

**相关模块：** [VolumeManager](capi-core-file-kit-volumemanager.md)

**所在头文件：** [oh_volume_manager.h](capi-oh-volume-manager-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char \*diskId | 磁盘ID，格式为disk-{主设备ID}-{从设备ID}，如**disk-11-0**。<br>**起始版本：** 26.1.0<br><!--Device-char *diskId--><!--Device-char *diskId-End--> |
| [OH_VolumeManager_DiskType](capi-oh-volume-manager-h.md#oh_volumemanager_disktype) type | 磁盘类型。具体可见[OH_VolumeManager_DiskType](capi-oh-volume-manager-h.md#oh_volumemanager_disktype)。<br>**起始版本：** 26.1.0<br><!--Device-OH_VolumeManager_DiskType type--><!--Device-OH_VolumeManager_DiskType type-End--> |
| const char \*\*volumeIds | 该磁盘下的卷ID列表。格式为vol-{主设备ID}-{从设备ID}，如**vol-11-0**。<br>**起始版本：** 26.1.0<br><!--Device-const char **volumeIds--><!--Device-const char **volumeIds-End--> |
| uint32_t volumeIdsCount | 卷ID列表中的元素个数。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t volumeIdsCount--><!--Device-uint32_t volumeIdsCount-End--> |
| uint32_t busNum | USB总线编号。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t busNum--><!--Device-uint32_t busNum-End--> |
| uint32_t devAddress | 设备地址。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t devAddress--><!--Device-uint32_t devAddress-End--> |
| char \*opticalDriveInfo | JSON格式的光驱信息。 示例：{"MaxBurnSpeed":"64X", "DriveType":"external"}<br>**起始版本：** 26.1.0<br><!--Device-char *opticalDriveInfo--><!--Device-char *opticalDriveInfo-End--> |


