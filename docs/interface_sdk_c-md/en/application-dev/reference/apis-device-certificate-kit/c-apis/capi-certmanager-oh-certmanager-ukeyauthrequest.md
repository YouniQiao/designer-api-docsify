# OH_CertManager_UkeyAuthRequest

```c
typedef struct OH_CertManager_UkeyAuthRequest {...} OH_CertManager_UkeyAuthRequest
```

## Overview

USB key PIN authentication request.

<!--Device-typedef struct OH_CertManager_UkeyAuthRequest {...} OH_CertManager_UkeyAuthRequest--><!--Device-typedef struct OH_CertManager_UkeyAuthRequest {...} OH_CertManager_UkeyAuthRequest-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

**Related module**: [CertManager](capi-device-certificate-kit-certmanager.md)

**Header file**: [cm_dialog_type.h](capi-cm-dialog-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) keyUri | Indicates the unique identifier of the USB Key certificate credential. The length is greater than 0 and less than 256.<br>**Since**: 26.1.0<br><!--Device-OH_CM_Blob keyUri--><!--Device-OH_CM_Blob keyUri-End--> |
| uint32_t timeoutDuration | Timeout interval of the USB key authentication dialog box. Unit: s. The value must be an integer ranging from 180 to 600. If the value is not within the range, the default value 300 is used.<br>**Since**: 26.1.0<br><!--Device-uint32_t timeoutDuration--><!--Device-uint32_t timeoutDuration-End--> |
| [OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) customData | User-defined data in the USB Key Authentication dialog box. The value contains a maximum of 2048 bytes.<br>**Since**: 26.1.0<br><!--Device-OH_CM_Blob customData--><!--Device-OH_CM_Blob customData-End--> |


