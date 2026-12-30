# OH_VolumeManager_BurnOption

```c
typedef struct OH_VolumeManager_BurnOption {...} OH_VolumeManager_BurnOption
```

## Overview

Define burn options.

<!--Device-struct OH_VolumeManager_BurnOption {...}--><!--Device-struct OH_VolumeManager_BurnOption {...}-End-->

**System capability**: SystemCapability.FileManagement.StorageService.Volume

**Since**: 26.1.0

**Related module**: [VolumeManager](capi-core-file-kit-volumemanager.md)

**Header file**: [oh_volume_manager.h](capi-oh-volume-manager-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char \*dirUri | URI of the directory to be burned or the URI of the ISO file to be burned.<br>**Since**: 26.1.0<br><!--Device-char *dirUri--><!--Device-char *dirUri-End--> |
| char \*fsType | Type of the target file system, for example, udf or ISO9660.<br>**Since**: 26.1.0<br><!--Device-char *fsType--><!--Device-char *fsType-End--> |
| char \*burnSpeed | Recording speed, such as "2.4" or "4", which represents the multiple of the recording speed.<br>**Since**: 26.1.0<br><!--Device-char *burnSpeed--><!--Device-char *burnSpeed-End--> |
| bool isIsoImage | Indicates whether to use the ISO image for burning. true: The ISO image is used for burning. false: The image is not an ISO image.<br>**Since**: 26.1.0<br><!--Device-bool isIsoImage--><!--Device-bool isIsoImage-End--> |
| bool isCloseDisc | Indicates whether to seal the disk after burning. true: The disk is sealed after being recorded. false: The disk is not sealed after being burned.<br>**Since**: 26.1.0<br><!--Device-bool isCloseDisc--><!--Device-bool isCloseDisc-End--> |
| bool isVerifyBurn | Indicates whether to verify content consistency after burning. true: Verify content consistency after burning. false: The content consistency is not verified after burning.<br>**Since**: 26.1.0<br><!--Device-bool isVerifyBurn--><!--Device-bool isVerifyBurn-End--> |
| char \*description | Description of the volume. The maximum length is 32 bytes.<br>**Since**: 26.1.0<br><!--Device-char *description--><!--Device-char *description-End--> |


