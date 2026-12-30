# cm_native_api.h

## Overview

Declares the APIs for querying the list and details of different types of certificates and credentials, and importing USB key certificates.

**File to Include**: <device_certificate/certmanager/cm_native_api.h>

**Library**: libohcert_manager.z.so

**System capability**: SystemCapability.Security.CertificateManager

**Since**: 22

**Related module**: [CertManager](capi-device-certificate-kit-certmanager.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_CertManager_GetUkeyCertificate(const OH_CM_Blob \*keyUri, const OH_CM_UkeyInfo \*ukeyInfo, OH_CM_CredentialDetailList \*certificateList)](#oh_certmanager_getukeycertificate) | Obtains details about a USB Key certificate credential based on the key URI. |
| [int32_t OH_CertManager_GetPrivateCertificate(const OH_CM_Blob \*keyUri, OH_CM_Credential \*certificate)](#oh_certmanager_getprivatecertificate) | Obtains the details of a private certificate credential of a specific application. |
| [int32_t OH_CertManager_GetPublicCertificate(const OH_CM_Blob \*keyUri, OH_CM_Credential \*certificate)](#oh_certmanager_getpubliccertificate) | Obtains the details of a public certificate credential of a specific user. |
| [void OH_CertManager_FreeUkeyCertificate(OH_CM_CredentialDetailList \*certificateList)](#oh_certmanager_freeukeycertificate) | Destroys the certificate credential detail list. |
| [void OH_CertManager_FreeCredential(OH_CM_Credential \*certificate)](#oh_certmanager_freecredential) | Describes details about destroying a certificate credential. |
| [int32_t OH_CertManager_GetUkeyCertificateList(const OH_CM_Blob \*ukeyProvider, const OH_CM_UkeyInfo \*ukeyInfo, OH_CM_CredentialDetailList \*certificateList)](#oh_certmanager_getukeycertificatelist) | Obtains the USB key certificate credential list based on the USB key provider. |
| [int32_t OH_CertManager_ImportUkeyCert(const OH_CM_Blob \*keyUri, const OH_CM_Blob \*cert, const OH_CM_UkeyInfo \*ukeyInfo)](#oh_certmanager_importukeycert) | Imports a certificate to the USB key. |

## Function description

### OH_CertManager_GetUkeyCertificate()

```c
int32_t OH_CertManager_GetUkeyCertificate(const OH_CM_Blob *keyUri, const OH_CM_UkeyInfo *ukeyInfo, OH_CM_CredentialDetailList *certificateList)
```

**Description**

Obtains details about a USB Key certificate credential based on the key URI.

<!--Device-int32_t OH_CertManager_GetUkeyCertificate(const OH_CM_Blob *keyUri, const OH_CM_UkeyInfo *ukeyInfo, OH_CM_CredentialDetailList *certificateList)--><!--Device-int32_t OH_CertManager_GetUkeyCertificate(const OH_CM_Blob *keyUri, const OH_CM_UkeyInfo *ukeyInfo, OH_CM_CredentialDetailList *certificateList)-End-->

**System capability**: SystemCapability.Security.CertificateManager

**Required permission**: ohos.permission.ACCESS_CERT_MANAGER

**Since**: 22

**Resource release**: [OH_CertManager_FreeUkeyCertificate()](#oh_certmanager_freeukeycertificate)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) \*keyUri | Pointer to the URI that stores the USB key certificate credentials, in string format. |
| [const OH_CM_UkeyInfo](capi-certmanagertype-oh-cm-ukeyinfo.md) \*ukeyInfo | Pointer to the property information of the USB key certificate credential. |
| [OH_CM_CredentialDetailList](capi-certmanagertype-oh-cm-credentialdetaillist.md) \*certificateList | Pointer to the USB key certificate credential detail list obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[OH_CM_ErrorCode](capi-cm-native-type-h.md#oh_cm_errorcode) : </li> <li>**OH_CM_SUCCESS = 0** if the operation is successful. </li> <li>**OH_CM_HAS_NO_PERMISSION = 201** if permission verification failed. </li> <li>**OH_CM_CAPABILITY_NOT_SUPPORTED = 801** if the device is not supported. </li> <li>**OH_CM_PARAMETER_VALIDATION_FAILED = 17500011** if input parameter verification failed. Possible causes: 1. The parameter format is incorrect. 2. The parameter value range is invalid. </li> <li>**OH_CM_INNER_FAILURE = 17500001** if an internal error occurred. Possible causes: 1. IPC failed. 2. An error occurs during memory manipulation. 3. The file operation is incorrect. </li> <li>**OH_CM_NOT_FOUND = 17500002** if the certificate does not exist. </li> <li>**OH_CM_ACCESS_UKEY_SERVICE_FAILED = 17500010** if the USB certificate credential fails to be accessed. </li> </ul> |

### OH_CertManager_GetPrivateCertificate()

```c
int32_t OH_CertManager_GetPrivateCertificate(const OH_CM_Blob *keyUri, OH_CM_Credential *certificate)
```

**Description**

Obtains the details of a private certificate credential of a specific application.

<!--Device-int32_t OH_CertManager_GetPrivateCertificate(const OH_CM_Blob *keyUri, OH_CM_Credential *certificate)--><!--Device-int32_t OH_CertManager_GetPrivateCertificate(const OH_CM_Blob *keyUri, OH_CM_Credential *certificate)-End-->

**System capability**: SystemCapability.Security.CertificateManager

**Required permission**: ohos.permission.ACCESS_CERT_MANAGER

**Since**: 22

**Resource release**: [OH_CertManager_FreeCredential()](#oh_certmanager_freecredential)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) \*keyUri | Pointer to the URI that stores the application's private certificate credentials, in string format. |
| [OH_CM_Credential](capi-certmanagertype-oh-cm-credential.md) \*certificate | Pointer to the details of the application's private credentials obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[OH_CM_ErrorCode](capi-cm-native-type-h.md#oh_cm_errorcode) : </li> <li>**OH_CM_SUCCESS = 0** if the operation is successful. </li> <li>**OH_CM_HAS_NO_PERMISSION = 201** if permission verification failed. </li> <li>**OH_CM_PARAMETER_VALIDATION_FAILED = 17500011** if input parameter verification failed. Possible causes: 1. The parameter format is incorrect. 2. The parameter value range is invalid. </li> <li>**OH_CM_INNER_FAILURE = 17500001** if an internal error occurred. Possible causes: 1. IPC failed. 2. An error occurs during memory manipulation. 3. The file operation is incorrect. </li> <li>**OH_CM_NOT_FOUND = 17500002** if the certificate does not exist. </li> </ul> |

### OH_CertManager_GetPublicCertificate()

```c
int32_t OH_CertManager_GetPublicCertificate(const OH_CM_Blob *keyUri, OH_CM_Credential *certificate)
```

**Description**

Obtains the details of a public certificate credential of a specific user.

<!--Device-int32_t OH_CertManager_GetPublicCertificate(const OH_CM_Blob *keyUri, OH_CM_Credential *certificate)--><!--Device-int32_t OH_CertManager_GetPublicCertificate(const OH_CM_Blob *keyUri, OH_CM_Credential *certificate)-End-->

**System capability**: SystemCapability.Security.CertificateManager

**Required permission**: ohos.permission.ACCESS_CERT_MANAGER

**Since**: 22

**Resource release**: [OH_CertManager_FreeCredential()](#oh_certmanager_freecredential)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) \*keyUri | Pointer to the URI that stores the user's public certificate credentials, in string format. |
| [OH_CM_Credential](capi-certmanagertype-oh-cm-credential.md) \*certificate | Pointer to the details of the user's public certificate credential obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[OH_CM_ErrorCode](capi-cm-native-type-h.md#oh_cm_errorcode) : </li> <li>**OH_CM_SUCCESS = 0** if the operation is successful. </li> <li>**OH_CM_HAS_NO_PERMISSION = 201** if permission verification failed. </li> <li>**OH_CM_PARAMETER_VALIDATION_FAILED = 17500011** if input parameter verification failed. Possible causes: 1. The parameter format is incorrect. 2. The parameter value range is invalid. </li> <li>**OH_CM_INNER_FAILURE = 17500001** if an internal error occurred. Possible causes: 1. IPC failed. 2. An error occurs during memory manipulation. 3. The file operation is incorrect. </li> <li>**OH_CM_NOT_FOUND = 17500002** if the certificate does not exist. </li> <li>**OH_CM_NO_AUTHORIZATION = 17500005** if the application is not authorized. </li> </ul> |

### OH_CertManager_FreeUkeyCertificate()

```c
void OH_CertManager_FreeUkeyCertificate(OH_CM_CredentialDetailList *certificateList)
```

**Description**

Destroys the certificate credential detail list.

<!--Device-void OH_CertManager_FreeUkeyCertificate(OH_CM_CredentialDetailList *certificateList)--><!--Device-void OH_CertManager_FreeUkeyCertificate(OH_CM_CredentialDetailList *certificateList)-End-->

**System capability**: SystemCapability.Security.CertificateManager

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CM_CredentialDetailList](capi-certmanagertype-oh-cm-credentialdetaillist.md) \*certificateList | Pointer to the certificate credential detail list to be destroyed. |

### OH_CertManager_FreeCredential()

```c
void OH_CertManager_FreeCredential(OH_CM_Credential *certificate)
```

**Description**

Describes details about destroying a certificate credential.

<!--Device-void OH_CertManager_FreeCredential(OH_CM_Credential *certificate)--><!--Device-void OH_CertManager_FreeCredential(OH_CM_Credential *certificate)-End-->

**System capability**: SystemCapability.Security.CertificateManager

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CM_Credential](capi-certmanagertype-oh-cm-credential.md) \*certificate | Pointer to the certificate credential details to be destroyed. |

### OH_CertManager_GetUkeyCertificateList()

```c
int32_t OH_CertManager_GetUkeyCertificateList(const OH_CM_Blob *ukeyProvider, const OH_CM_UkeyInfo *ukeyInfo, OH_CM_CredentialDetailList *certificateList)
```

**Description**

Obtains the USB key certificate credential list based on the USB key provider.

<!--Device-int32_t OH_CertManager_GetUkeyCertificateList(const OH_CM_Blob *ukeyProvider, const OH_CM_UkeyInfo *ukeyInfo, OH_CM_CredentialDetailList *certificateList)--><!--Device-int32_t OH_CertManager_GetUkeyCertificateList(const OH_CM_Blob *ukeyProvider, const OH_CM_UkeyInfo *ukeyInfo, OH_CM_CredentialDetailList *certificateList)-End-->

**System capability**: SystemCapability.Security.CertificateManager

**Required permission**: ohos.permission.ACCESS_CERT_MANAGER

**Since**: 26.1.0

**Resource release**: [OH_CertManager_FreeUkeyCertificate()](#oh_certmanager_freeukeycertificate)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) \*ukeyProvider | [in] USB key provider name. |
| [const OH_CM_UkeyInfo](capi-certmanagertype-oh-cm-ukeyinfo.md) \*ukeyInfo | [in] Pointer to the property information of the USB key certificate credential. |
| [OH_CM_CredentialDetailList](capi-certmanagertype-oh-cm-credentialdetaillist.md) \*certificateList | [out] Pointer to the USB key certificate credential detail list obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Certificate management error codes. For details about the error codes, see [OH_CM_ErrorCode](capi-cm-native-type-h.md#oh_cm_errorcode). <ul> <li>[OH_CM_SUCCESS](capi-cm-native-type-h.md#oh_cm_errorcode) if the operation is successful. </li> <li>[OH_CM_HAS_NO_PERMISSION](capi-cm-native-type-h.md#oh_cm_errorcode) if permission verification failed. </li> <li>[OH_CM_CAPABILITY_NOT_SUPPORTED](capi-cm-native-type-h.md#oh_cm_errorcode) if the device is not supported. </li> <li>[OH_CM_INNER_FAILURE](capi-cm-native-type-h.md#oh_cm_errorcode) if an internal error occurred. Possible causes: <br>1. IPC failed. <br>2. An error occurs during memory manipulation. <br>3. The file operation is incorrect. </li> <li>[OH_CM_ACCESS_UKEY_SERVICE_FAILED](capi-cm-native-type-h.md#oh_cm_errorcode) if the USB certificate credential fails to be accessed. </li> <li>[OH_CM_PARAMETER_VALIDATION_FAILED](capi-cm-native-type-h.md#oh_cm_errorcode) if input parameter verification failed. Possible causes: <br>1. The parameter format is incorrect. <br>2. The parameter value range is invalid. </li> </ul> |

### OH_CertManager_ImportUkeyCert()

```c
int32_t OH_CertManager_ImportUkeyCert(const OH_CM_Blob *keyUri, const OH_CM_Blob *cert, const OH_CM_UkeyInfo *ukeyInfo)
```

**Description**

Imports a certificate to the USB key.

<!--Device-int32_t OH_CertManager_ImportUkeyCert(const OH_CM_Blob *keyUri, const OH_CM_Blob *cert, const OH_CM_UkeyInfo *ukeyInfo)--><!--Device-int32_t OH_CertManager_ImportUkeyCert(const OH_CM_Blob *keyUri, const OH_CM_Blob *cert, const OH_CM_UkeyInfo *ukeyInfo)-End-->

**System capability**: SystemCapability.Security.CertificateManager

**Required permission**: ohos.permission.ACCESS_CERT_MANAGER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) \*keyUri | [in] Pointer to the URI that stores the USB key certificate credentials, in string format. |
| [const OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) \*cert | [in] Pointer to the certificate file to be imported. |
| [const OH_CM_UkeyInfo](capi-certmanagertype-oh-cm-ukeyinfo.md) \*ukeyInfo | [in] Pointer to the property information of the USB key certificate credential. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Certificate management error codes. For details about the error codes, see [OH_CM_ErrorCode](capi-cm-native-type-h.md#oh_cm_errorcode). <ul> <li>[OH_CM_SUCCESS](capi-cm-native-type-h.md#oh_cm_errorcode) if the operation is successful. </li> <li>[OH_CM_HAS_NO_PERMISSION](capi-cm-native-type-h.md#oh_cm_errorcode) if permission verification failed. </li> <li>[OH_CM_CAPABILITY_NOT_SUPPORTED](capi-cm-native-type-h.md#oh_cm_errorcode) if the device is not supported. </li> <li>[OH_CM_INNER_FAILURE](capi-cm-native-type-h.md#oh_cm_errorcode) if an internal error occurred. Possible causes: <br>1. IPC failed. <br>2. An error occurs during memory manipulation. <br>3. The file operation is incorrect. </li> <li>[OH_CM_NOT_FOUND](capi-cm-native-type-h.md#oh_cm_errorcode) if the certificate credential specified by **keyUri** does not exist. </li> <li>[OH_CM_ACCESS_UKEY_SERVICE_FAILED](capi-cm-native-type-h.md#oh_cm_errorcode) if the USB certificate credential fails to be accessed. </li> <li>[OH_CM_PARAMETER_VALIDATION_FAILED](capi-cm-native-type-h.md#oh_cm_errorcode) if input parameter verification failed. Possible causes: <br>1. The parameter format is incorrect. <br>2. The parameter value range is invalid. </li> </ul> |


