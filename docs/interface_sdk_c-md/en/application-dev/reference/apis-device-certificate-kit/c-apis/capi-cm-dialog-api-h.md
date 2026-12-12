# cm_dialog_api.h

## Overview

Defines the APIs for opening the certificate management dialog box.

**File to Include**: <device_certificate/certmanager/cm_dialog_api.h>

**Library**: libohcert_manager.z.so

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

**Related module**: [CertManager](capi-device-certificate-kit-certmanager.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo \*dialogInfo, const OH_CertManager_UkeyAuthRequest \*ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void \*callerContext)](#oh_certmanager_openauthdialogforukeyprovider) | Opens the PIN authentication dialog box for the USB key. This MPI can be invoked only by applications driven by the USB key. Customize dialog boxes in scenarios such as payment and certificate update. The USB key authentication dialog box needs to be implemented by the USB key driver application. This interface is invoked asynchronously and uses OH_CertManager_UkeyAuthDialogResultCallback to return the result. |

## Function description

### OH_CertManager_OpenAuthDialogForUkeyProvider()

```c
int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo *dialogInfo, const OH_CertManager_UkeyAuthRequest *ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void *callerContext)
```

**Description**

Opens the PIN authentication dialog box for the USB key. This MPI can be invoked only by applications driven by the USB key. Customize dialog boxes in scenarios such as payment and certificate update. The USB key authentication dialog box needs to be implemented by the USB key driver application. This interface is invoked asynchronously and uses OH_CertManager_UkeyAuthDialogResultCallback to return the result.

<!--Device-int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo *dialogInfo, const OH_CertManager_UkeyAuthRequest *ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void *callerContext)--><!--Device-int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo *dialogInfo, const OH_CertManager_UkeyAuthRequest *ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void *callerContext)-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Required permission**: ohos.permission.CRYPTO_EXTENSION_REGISTER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_CertManager_UkeyAuthDialogInfo](capi-certmanager-oh-certmanager-ukeyauthdialoginfo.md) \*dialogInfo | [in] USB key PIN authentication dialog box to be opened. |
| [const OH_CertManager_UkeyAuthRequest](capi-certmanager-oh-certmanager-ukeyauthrequest.md) \*ukeyAuthRequest | [in] USB key authentication request. |
| [OH_CertManager_UkeyAuthDialogResultCallback](capi-cm-dialog-type-h.md#oh_certmanager_ukeyauthdialogresultcallback) callback | [in] Callback function, which returns the asynchronous invoking result. |
| const void \*callerContext | [in] Context information of the caller, which is returned to the caller in the callback function. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Indicates the error code of certificate management, including the return value of a function and the definition of the result code of callback.<ul> <li>[OH_CERTMANAGER_DIALOG_SUCCESS](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): Operation succeeded. </li> <li>[OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): Failed to verify the permission. </li> <li>[OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): The device does not support this function. </li> <li>[OH_CERTMANAGER_DIALOG_INNER_FAILURE](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): Internal error. Please try again. Possible causes: <br>1. The IPC communication fails. <br>2. Memory operation error. <br>3. File operation error. </li> <li>[OH_CERTMANAGER_DIALOG_OPERATION_CANCELED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): The user cancels the operation in the USB Key Authentication dialog box. </li> <li>[OH_CERTMANAGER_DIALOG_OPERATION_FAILED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): USB key PIN authentication failed. Possible causes: <br>1. The specified keyUri does not exist. <br>2. If the USB key status is abnormal, ask the user to check the USB key status. </li> <li>[OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): The operation does not comply with the security policy of the device. Only PC/2in1 devices can start the UkeyAuthExtensionAbility dialog box. </li> <li>[OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): Input parameter validation failed. Possible causes: <br>1. The parameter format is incorrect. <br>2. The parameter range is invalid. </li> <li>[OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): The user's operation in the USB key authentication dialog box times out. </li> <li>[OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): The API does not support concurrent invoking. </li> </ul> |


