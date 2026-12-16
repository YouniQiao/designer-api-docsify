# cm_dialog_type.h

## Overview

Defines the macros, enumeration values, data structures, and error codes used by the certificate management dialog API.

**File to Include**: <device_certificate/certmanager/cm_dialog_type.h>

**Library**: libohcert_manager.z.so

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

**Related module**: [CertManager](capi-device-certificate-kit-certmanager.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CertManager_UkeyAuthDialogInfo](capi-certmanager-oh-certmanager-ukeyauthdialoginfo.md) | OH_CertManager_UkeyAuthDialogInfo | Information about the USB key authentication dialog box to be opened. |
| [OH_CertManager_UkeyAuthRequest](capi-certmanager-oh-certmanager-ukeyauthrequest.md) | OH_CertManager_UkeyAuthRequest | USB key PIN authentication request. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CertManager_Dialog_ErrorCode](#oh_certmanager_dialog_errorcode) | OH_CertManager_Dialog_ErrorCode | Error code of the certificate management dialog box module. |
| [OH_CertManager_AbilityType](#oh_certmanager_abilitytype) | OH_CertManager_AbilityType | Ability type. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void \*callerContext)](#oh_certmanager_ukeyauthdialogresultcallback) | OH_CertManager_UkeyAuthDialogResultCallback | Defines the callback function for USB key PIN authentication. The resultCode parameter indicates the error code of certificate management. For details, see the error code definition of the [OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider) function. The callerContext parameter is the context information of the caller, which is specified by the [OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider) function. |

## Enum type description

### OH_CertManager_Dialog_ErrorCode

```c
enum OH_CertManager_Dialog_ErrorCode
```

**Description**

Error code of the certificate management dialog box module.

<!--Device-enum OH_CertManager_Dialog_ErrorCode--><!--Device-enum OH_CertManager_Dialog_ErrorCode-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CERTMANAGER_DIALOG_SUCCESS = 0 | The operation is successful.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_SUCCESS = 0--><!--Device-OH_CERTMANAGER_DIALOG_SUCCESS = 0-End--> |
| OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION = 201 | Permission verification failed.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION = 201--><!--Device-OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION = 201-End--> |
| OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED = 801 | The system capability does not support the current device.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED = 801--><!--Device-OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED = 801-End--> |
| OH_CERTMANAGER_DIALOG_INNER_FAILURE = 29700001 | Internal error. Possible causes: 1. The IPC communication fails. 2. Memory operation error; 3. File operation error.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_INNER_FAILURE = 29700001--><!--Device-OH_CERTMANAGER_DIALOG_INNER_FAILURE = 29700001-End--> |
| OH_CERTMANAGER_DIALOG_OPERATION_CANCELED = 29700002 | The user cancels the operation in the Certificate Management dialog box.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_CANCELED = 29700002--><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_CANCELED = 29700002-End--> |
| OH_CERTMANAGER_DIALOG_OPERATION_FAILED = 29700003 | A user fails to perform an operation in the certificate management dialog box. For example, the certificate fails to be installed.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_FAILED = 29700003--><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_FAILED = 29700003-End--> |
| OH_CERTMANAGER_DIALOG_DEVICE_NOT_SUPPORTED = 29700004 | The device does not support the current interface. For example, the device does not allow you to open the Install User CA Certificate dialog box.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_DEVICE_NOT_SUPPORTED = 29700004--><!--Device-OH_CERTMANAGER_DIALOG_DEVICE_NOT_SUPPORTED = 29700004-End--> |
| OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY = 29700005 | The operation does not comply with the security policy of the device. For example, the device does not allow users to manage the CA certificate of GLOBAL_USER.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY = 29700005--><!--Device-OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY = 29700005-End--> |
| OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED = 29700006 | Failed to verify the parameter. For example, the parameter format or range is invalid.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED = 29700006--><!--Device-OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED = 29700006-End--> |
| OH_CERTMANAGER_DIALOG_NO_AVAILABLE_CERTIFICATE = 29700007 | No certificate is available.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_NO_AVAILABLE_CERTIFICATE = 29700007--><!--Device-OH_CERTMANAGER_DIALOG_NO_AVAILABLE_CERTIFICATE = 29700007-End--> |
| OH_CERTMANAGER_DIALOG_PASSWORD_IS_INCORRECT = 29700008 | The password is incorrect.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_PASSWORD_IS_INCORRECT = 29700008--><!--Device-OH_CERTMANAGER_DIALOG_PASSWORD_IS_INCORRECT = 29700008-End--> |
| OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT = 29700009 | The certificate management dialog box operation timed out.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT = 29700009--><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT = 29700009-End--> |
| OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT = 29700010 | APIs cannot be invoked concurrently.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT = 29700010--><!--Device-OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT = 29700010-End--> |

### OH_CertManager_AbilityType

```c
enum OH_CertManager_AbilityType
```

**Description**

Ability type.

<!--Device-enum OH_CertManager_AbilityType--><!--Device-enum OH_CertManager_AbilityType-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY = 1 | The ability of the UkeyAuthExtensionAbility type.<br>**Since**: 26.1.0<br><!--Device-OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY = 1--><!--Device-OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY = 1-End--> |


## Function description

### OH_CertManager_UkeyAuthDialogResultCallback()

```c
typedef void (*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void *callerContext)
```

**Description**

Defines the callback function for USB key PIN authentication. The resultCode parameter indicates the error code of certificate management. For details, see the error code definition of the [OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider) function. The callerContext parameter is the context information of the caller, which is specified by the [OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider) function.

<!--Device-typedef void (*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void *callerContext)--><!--Device-typedef void (*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void *callerContext)-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0


