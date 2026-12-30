# OH_CertManager_UkeyAuthDialogInfo

```c
typedef struct OH_CertManager_UkeyAuthDialogInfo {...} OH_CertManager_UkeyAuthDialogInfo
```

## Overview

Describes the information about the USB key authentication dialog box to be opened.

<!--Device-typedef struct OH_CertManager_UkeyAuthDialogInfo {...} OH_CertManager_UkeyAuthDialogInfo--><!--Device-typedef struct OH_CertManager_UkeyAuthDialogInfo {...} OH_CertManager_UkeyAuthDialogInfo-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

**Related module**: [CertManager](capi-device-certificate-kit-certmanager.md)

**Header file**: [cm_dialog_type.h](capi-cm-dialog-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) abilityName | Ability name of the USB key authentication dialog box. The value can contain a maximum of 256 bytes and cannot be empty.<br>**Since**: 26.1.0<br><!--Device-OH_CM_Blob abilityName--><!--Device-OH_CM_Blob abilityName-End--> |
| [OH_CertManager_AbilityType](capi-cm-dialog-type-h.md#oh_certmanager_abilitytype) abilityType | Ability type of the USB key authentication dialog box. Currently, this parameter can be set only to **OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY**.<br>**Since**: 26.1.0<br><!--Device-OH_CertManager_AbilityType abilityType--><!--Device-OH_CertManager_AbilityType abilityType-End--> |


