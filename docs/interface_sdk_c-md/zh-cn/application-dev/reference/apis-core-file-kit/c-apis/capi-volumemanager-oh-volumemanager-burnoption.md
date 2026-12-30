# OH_VolumeManager_BurnOption

```c
typedef struct OH_VolumeManager_BurnOption {...} OH_VolumeManager_BurnOption
```

## 概述

定义刻录选项。

<!--Device-struct OH_VolumeManager_BurnOption {...}--><!--Device-struct OH_VolumeManager_BurnOption {...}-End-->

**系统能力：** SystemCapability.FileManagement.StorageService.Volume

**起始版本：** 26.1.0

**相关模块：** [VolumeManager](capi-core-file-kit-volumemanager.md)

**所在头文件：** [oh_volume_manager.h](capi-oh-volume-manager-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char \*dirUri | 待刻录目录的URI或者待刻录ISO文件的URI。<br>**起始版本：** 26.1.0<br><!--Device-char *dirUri--><!--Device-char *dirUri-End--> |
| char \*fsType | 目标文件系统类型，如"udf"或"ISO9660"。<br>**起始版本：** 26.1.0<br><!--Device-char *fsType--><!--Device-char *fsType-End--> |
| char \*burnSpeed | 刻录速度，如“2.4”或“4”，代表刻录速率倍数。<br>**起始版本：** 26.1.0<br><!--Device-char *burnSpeed--><!--Device-char *burnSpeed-End--> |
| bool isIsoImage | 是否使用ISO镜像进行刻录。true：表示是ISO镜像进行刻录；false：表示不是ISO镜像进行刻录。<br>**起始版本：** 26.1.0<br><!--Device-bool isIsoImage--><!--Device-bool isIsoImage-End--> |
| bool isCloseDisc | 刻录后是否封盘。true：表示刻录后进行封盘；false：表示刻录后不进行封盘。<br>**起始版本：** 26.1.0<br><!--Device-bool isCloseDisc--><!--Device-bool isCloseDisc-End--> |
| bool isVerifyBurn | 刻录后是否校验内容一致性。true：表示刻录后校验内容一致性；false：表示刻录后不校验内容一致性。<br>**起始版本：** 26.1.0<br><!--Device-bool isVerifyBurn--><!--Device-bool isVerifyBurn-End--> |
| char \*description | 卷的描述，最大长度为32字节。<br>**起始版本：** 26.1.0<br><!--Device-char *description--><!--Device-char *description-End--> |


