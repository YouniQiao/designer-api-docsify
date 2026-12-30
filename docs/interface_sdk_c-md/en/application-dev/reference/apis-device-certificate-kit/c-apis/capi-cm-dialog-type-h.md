# cm_dialog_type.h

## Overview

Defines the macros, enums, structs, and error codes used by the certificate management dialog box APIs.

**File to Include**: <device_certificate/certmanager/cm_dialog_type.h>

**Library**: libohcert_manager.z.so

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

**Related module**: [CertManager](capi-device-certificate-kit-certmanager.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CertManager_UkeyAuthDialogInfo](capi-certmanager-oh-certmanager-ukeyauthdialoginfo.md) | OH_CertManager_UkeyAuthDialogInfo | Describes the information about the USB key authentication dialog box to be opened. |
| [OH_CertManager_UkeyAuthRequest](capi-certmanager-oh-certmanager-ukeyauthrequest.md) | OH_CertManager_UkeyAuthRequest | Requests the USB key PIN authentication. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CertManager_Dialog_ErrorCode](#oh_certmanager_dialog_errorcode) | OH_CertManager_Dialog_ErrorCode | Enumerates the error codes of the certificate management dialog box module. |
| [OH_CertManager_AbilityType](#oh_certmanager_abilitytype) | OH_CertManager_AbilityType | Enumerates ability types. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void \*callerContext)](#oh_certmanager_ukeyauthdialogresultcallback) | OH_CertManager_UkeyAuthDialogResultCallback | Callback for the USB key PIN authentication. |

## Enum type description

### OH_CertManager_Dialog_ErrorCode

```c
enum OH_CertManager_Dialog_ErrorCode
```

**Description**

Enumerates the error codes of the certificate management dialog box module.

<!--Device-enum OH_CertManager_Dialog_ErrorCode--><!--Device-enum OH_CertManager_Dialog_ErrorCode-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CERTMANAGER_DIALOG_SUCCESS = 0 | The operation is successful.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_SUCCESS = 0--><!--Device-OH_CERTMANAGER_DIALOG_SUCCESS = 0-End--> |
| OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION = 201 | Permission verification failed.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION = 201--><!--Device-OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION = 201-End--> |
| OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED = 801 | The system capability is not supported on the device.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED = 801--><!--Device-OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED = 801-End--> |
| OH_CERTMANAGER_DIALOG_INNER_FAILURE = 29700001 | Internal error. Possible causes: 1. IPC failed. 2. An error occurs during memory manipulation. 3. The file operation is incorrect.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_INNER_FAILURE = 29700001--><!--Device-OH_CERTMANAGER_DIALOG_INNER_FAILURE = 29700001-End--> |
| OH_CERTMANAGER_DIALOG_OPERATION_CANCELED = 29700002 | The user cancels the operation in the certificate management dialog box.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_CANCELED = 29700002--><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_CANCELED = 29700002-End--> |
| OH_CERTMANAGER_DIALOG_OPERATION_FAILED = 29700003 | The user operation in the certificate management dialog box fails. For example, the certificate fails to be installed.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_FAILED = 29700003--><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_FAILED = 29700003-End--> |
| OH_CERTMANAGER_DIALOG_DEVICE_NOT_SUPPORTED = 29700004 | The device does not support the current API. For example, installation of the user CA certificate dialog box is not allowed to be started on the device.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_DEVICE_NOT_SUPPORTED = 29700004--><!--Device-OH_CERTMANAGER_DIALOG_DEVICE_NOT_SUPPORTED = 29700004-End--> |
| OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY = 29700005 | The operation does not comply with the device security policy. For example, the CA certificate of **GLOBAL_USER** is not allowed on the device.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY = 29700005--><!--Device-OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY = 29700005-End--> |
| OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED = 29700006 | Parameter verification fails. For example, the parameter format or range is invalid.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED = 29700006--><!--Device-OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED = 29700006-End--> |
| OH_CERTMANAGER_DIALOG_NO_AVAILABLE_CERTIFICATE = 29700007 | No certificate is available.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_NO_AVAILABLE_CERTIFICATE = 29700007--><!--Device-OH_CERTMANAGER_DIALOG_NO_AVAILABLE_CERTIFICATE = 29700007-End--> |
| OH_CERTMANAGER_DIALOG_PASSWORD_IS_INCORRECT = 29700008 | The password is incorrect.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_PASSWORD_IS_INCORRECT = 29700008--><!--Device-OH_CERTMANAGER_DIALOG_PASSWORD_IS_INCORRECT = 29700008-End--> |
| OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT = 29700009 | The operation in the certificate management dialog box times out.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT = 29700009--><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT = 29700009-End--> |
| OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT = 29700010 | The APIs cannot be called concurrently.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT = 29700010--><!--Device-OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT = 29700010-End--> |

### OH_CertManager_AbilityType

```c
enum OH_CertManager_AbilityType
```

**Description**

Enumerates ability types.

<!--Device-enum OH_CertManager_AbilityType--><!--Device-enum OH_CertManager_AbilityType-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY = 1 | UkeyAuthExtensionAbility.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY = 1--><!--Device-OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY = 1-End--> |


## Function description

### OH_CertManager_UkeyAuthDialogResultCallback()

```c
typedef void (*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void *callerContext)
```

**Description**

Callback for the USB key PIN authentication.

<!--Device-typedef void (*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void *callerContext)--><!--Device-typedef void (*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void *callerContext)-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t resultCode | [in] Certificate management error code. For details about the the error codes, see [OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider). |
| void \*callerContext | [in] Caller context, which is specified by [OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider). |


