# OH_VolumeManager_Volume

```c
typedef struct OH_VolumeManager_Volume {...} OH_VolumeManager_Volume
```

## 概述

定义卷信息。

<!--Device-struct OH_VolumeManager_Volume {...}--><!--Device-struct OH_VolumeManager_Volume {...}-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

**相关模块：** [VolumeManager](capi-core-file-kit-volumemanager.md)

**所在头文件：** [oh_volume_manager.h](capi-oh-volume-manager-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char \*volumeId | 卷ID，格式为vol-{主设备ID}-{从设备ID}，如**vol-11-0**。<br>**起始版本：** 26.1.0<br><!--Device-char *volumeId--><!--Device-char *volumeId-End--> |
| char \*diskId | 卷所属的磁盘ID。一个磁盘可以有一个或多个卷。格式为disk-{主设备ID}-{从设备ID}格式，如**disk-11-0**。<br>**起始版本：** 26.1.0<br><!--Device-char *diskId--><!--Device-char *diskId-End--> |
| char \*description | 卷的描述信息。格式化卷会重置其描述，例如**"MyUSB"**。<br>**起始版本：** 26.1.0<br><!--Device-char *description--><!--Device-char *description-End--> |
| [OH_VolumeManager_State](capi-oh-volume-manager-h.md#oh_volumemanager_state) state | 卷挂载状态。具体可见[OH_VolumeManager_State](capi-oh-volume-manager-h.md#oh_volumemanager_state)。<br>**起始版本：** 26.1.0<br><!--Device-OH_VolumeManager_State state--><!--Device-OH_VolumeManager_State state-End--> |
| char \*fsType | 文件系统类型，如"udf"或"ISO9660"。<br>**起始版本：** 26.1.0<br><!--Device-char *fsType--><!--Device-char *fsType-End--> |
| char \*path | 卷的挂载路径。一般路径为**\/mnt/data/external/{uuid}**。格式化卷会更改其挂载路径。<br>**起始版本：** 26.1.0<br><!--Device-char *path--><!--Device-char *path-End--> |
| uint64_t totalSize | 卷的总容量，单位：Byte。<br>**起始版本：** 26.1.0<br><!--Device-uint64_t totalSize--><!--Device-uint64_t totalSize-End--> |
| uint64_t freeSize | 卷的可用容量，单位：Byte。<br>**起始版本：** 26.1.0<br><!--Device-uint64_t freeSize--><!--Device-uint64_t freeSize-End--> |
| char \*opticalDiscInfo | JSON格式的光盘信息。 示例：{"DiscType":"CD-R", "SupportSpeed":["8","16","24"],<br>&nbsp;"IsEmptyDisc":true, "DiscCloseStatus":1, "FsVersion":"udf1.02"}<br>**起始版本：** 26.1.0<br><!--Device-char *opticalDiscInfo--><!--Device-char *opticalDiscInfo-End--> |


