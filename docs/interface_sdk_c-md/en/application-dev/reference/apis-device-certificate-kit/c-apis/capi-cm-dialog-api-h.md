# cm_dialog_api.h

## Overview

Declares the APIs for opening the certificate management dialog box.

**File to Include**: <device_certificate/certmanager/cm_dialog_api.h>

**Library**: libohcert_manager.z.so

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Since**: 26.1.0

**Related module**: [CertManager](capi-device-certificate-kit-certmanager.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo \*dialogInfo, const OH_CertManager_UkeyAuthRequest \*ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void \*callerContext)](#oh_certmanager_openauthdialogforukeyprovider) | Opens the USB key PIN authentication dialog box. This API can be called only by the USB key driver application. It can implement a custom dialog box in scenarios such as payment and certificate update. The USB key authentication dialog box needs to be implemented by the USB key driver application. This API uses the asynchronous callback **OH_CertManager_UkeyAuthDialogResultCallback()**<br>to return the result. |

## Function description

### OH_CertManager_OpenAuthDialogForUkeyProvider()

```c
int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo *dialogInfo, const OH_CertManager_UkeyAuthRequest *ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void *callerContext)
```

**Description**

Opens the USB key PIN authentication dialog box. This API can be called only by the USB key driver application. It can implement a custom dialog box in scenarios such as payment and certificate update. The USB key authentication dialog box needs to be implemented by the USB key driver application. This API uses the asynchronous callback **OH_CertManager_UkeyAuthDialogResultCallback()**<br>to return the result.

<!--Device-int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo *dialogInfo, const OH_CertManager_UkeyAuthRequest *ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void *callerContext)--><!--Device-int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo *dialogInfo, const OH_CertManager_UkeyAuthRequest *ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void *callerContext)-End-->

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Required permission**: ohos.permission.CRYPTO_EXTENSION_REGISTER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_CertManager_UkeyAuthDialogInfo](capi-certmanager-oh-certmanager-ukeyauthdialoginfo.md) \*dialogInfo | [in] Information about the USB key PIN authentication dialog box to be opened. |
| [const OH_CertManager_UkeyAuthRequest](capi-certmanager-oh-certmanager-ukeyauthrequest.md) \*ukeyAuthRequest | [in] USB key PIN authentication request. |
| [OH_CertManager_UkeyAuthDialogResultCallback](capi-cm-dialog-type-h.md#oh_certmanager_ukeyauthdialogresultcallback) callback | [in] Callback used to return the result. |
| const void \*callerContext | [in] Caller context, which will be returned to the caller through the callback function. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Certificate management error codes, including the return value of the function and the result code in the callback. <ul> <li>[OH_CERTMANAGER_DIALOG_SUCCESS](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if the operation is successful. </li> <li>[OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if permission verification failed. </li> <li>[OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if the system capability is not supported on the device. </li> <li>[OH_CERTMANAGER_DIALOG_INNER_FAILURE](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if an internal error occurred. Try again. Possible causes: <br>1. IPC failed. <br>2. An error occurs during memory manipulation. <br>3. The file operation is incorrect. </li> <li>[OH_CERTMANAGER_DIALOG_OPERATION_CANCELED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if the user cancels the operation in the USB key authentication dialog box. </li> <li>[OH_CERTMANAGER_DIALOG_OPERATION_FAILED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if the USB key PIN authentication fails. The possible causes are as follows: <br>1. The specified key URI does not exist. <br>2. The USB key status is abnormal. Prompt the user to check the USB key status. </li> <li>[OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if the operation does not comply with the device security policy. Only PCs and 2-in-1 devices can start dialog boxes of the **UkeyAuthExtensionAbility** type. </li> <li>[OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if input parameter verification failed. Possible causes: <br>1. The parameter format is incorrect. <br>2. The parameter value range is invalid. </li> <li>[OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if the user operation in the USB key authentication dialog box times out. </li> <li>[OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode) if the APIs cannot be called concurrently. </li> </ul> |


