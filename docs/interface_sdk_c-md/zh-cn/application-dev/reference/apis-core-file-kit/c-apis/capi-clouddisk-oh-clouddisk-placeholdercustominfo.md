# OH_CloudDisk_PlaceholderCustomInfo

```c
typedef struct OH_CloudDisk_PlaceholderCustomInfo {...} OH_CloudDisk_PlaceholderCustomInfo
```

## 概述

与占位符关联的不透明自定义信息。

<!--Device-struct OH_CloudDisk_PlaceholderCustomInfo {...}--><!--Device-struct OH_CloudDisk_PlaceholderCustomInfo {...}-End-->

**系统能力：** SystemCapability.FileManagement.CloudDiskManager

**起始版本：** 26.0.1

**相关模块：** [CloudDisk](capi-core-file-kit-clouddisk.md)

**所在头文件：** [oh_cloud_disk_manager.h](capi-oh-cloud-disk-manager-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| size_t dataLength | 自定义信息的长度，以字节为单位。<br>**起始版本：** 26.0.1<br><!--Device-size_t dataLength--><!--Device-size_t dataLength-End--> |
| const uint8_t \*data | 指向自定义信息的指针。<br>**起始版本：** 26.0.1<br><!--Device-const uint8_t *data--><!--Device-const uint8_t *data-End--> |


