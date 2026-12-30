# OH_CertManager_UkeyAuthRequest

```c
typedef struct OH_CertManager_UkeyAuthRequest {...} OH_CertManager_UkeyAuthRequest
```

## Overview

Requests the USB key PIN authentication.

<!--Device-typedef struct OH_CertManager_UkeyAuthRequest {...} OH_CertManager_UkeyAuthRequest--><!--Device-typedef struct OH_CertManager_UkeyAuthRequest {...} OH_CertManager_UkeyAuthRequest-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

**Related module**: [CertManager](capi-device-certificate-kit-certmanager.md)

**Header file**: [cm_dialog_type.h](capi-cm-dialog-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) keyUri | Unique identifier of the USB key certificate credential. The value contains 1 to 256 bytes.<br>**Since**: 26.1.0<br><!--Device-OH_CM_Blob keyUri--><!--Device-OH_CM_Blob keyUri-End--> |
| uint32_t timeoutDuration | Timeout duration for operations in the USB key PIN authentication dialog box, in seconds. The value must be an integer within the range of [180, 600]. If the value is not within this range, the default value **300** is used.<br>**Since**: 26.1.0<br><!--Device-uint32_t timeoutDuration--><!--Device-uint32_t timeoutDuration-End--> |
| [OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) customData | Custom data passed to the USB key PIN authentication dialog box. The value contains a maximum of 2048 bytes.<br>**Since**: 26.1.0<br><!--Device-OH_CM_Blob customData--><!--Device-OH_CM_Blob customData-End--> |


