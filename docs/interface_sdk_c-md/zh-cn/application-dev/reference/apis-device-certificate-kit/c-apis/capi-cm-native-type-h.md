# cm_native_type.h

## 概述

Provides the enums, structs, macros, and error codes used by **CertManager** APIs.

**库：** libohcert_manager.z.so

**系统能力：** SystemCapability.Security.CertificateManager

**起始版本：** 22

**相关模块：** [CertManagerType](capi-device-certificate-kit-certmanagertype.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) | OH_CM_Blob | Defines a struct for a binary large object (BLOB). |
| [OH_CM_Credential](capi-certmanagertype-oh-cm-credential.md) | OH_CM_Credential | Defines a struct for the certificate credential details. |
| [OH_CM_CredentialDetailList](capi-certmanagertype-oh-cm-credentialdetaillist.md) | OH_CM_CredentialDetailList | Defines a struct for the certificate credential detail list. |
| [OH_CM_UkeyInfo](capi-certmanagertype-oh-cm-ukeyinfo.md) | OH_CM_UkeyInfo | Defines a struct for the USB certificate credential information. |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_CM_ErrorCode](#oh_cm_errorcode) | OH_CM_ErrorCode | 错误码。 |
| [OH_CM_CertificatePurpose](#oh_cm_certificatepurpose) | OH_CM_CertificatePurpose | 证书凭据用途类型。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| OH_CM_MAX_LEN_CERTIFICATE_CHAIN   24588 | 证书链最大长度，单位：字节。<br>**起始版本：** 22 |
| OH_CM_MAX_LEN_URI              256 | URI最大长度，单位：字节。<br>**起始版本：** 22 |
| OH_CM_MAX_LEN_CERT_ALIAS       129 | 证书别名的最大长度，单位：字节。<br>**起始版本：** 22 |
| OH_CM_MAX_LEN_TYPE_NAME       1025 | 证书类型最大长度，单位：字节。<br>**起始版本：** 22 |

## 枚举类型说明

### OH_CM_ErrorCode

```c
enum OH_CM_ErrorCode
```

**描述：**

错误码。

<!--Device-enum OH_CM_ErrorCode--><!--Device-enum OH_CM_ErrorCode-End-->

**系统能力：** SystemCapability.Security.CertificateManager

**起始版本：** 22

| 枚举项 | 描述 |
| -- | -- |
| OH_CM_SUCCESS = 0 | 成功。<br><!--Device-OH_CM_SUCCESS = 0--><!--Device-OH_CM_SUCCESS = 0-End--> |
| OH_CM_HAS_NO_PERMISSION = 201 | 权限校验失败。<br><!--Device-OH_CM_HAS_NO_PERMISSION = 201--><!--Device-OH_CM_HAS_NO_PERMISSION = 201-End--> |
| OH_CM_CAPABILITY_NOT_SUPPORTED = 801 | 设备不支持。<br><!--Device-OH_CM_CAPABILITY_NOT_SUPPORTED = 801--><!--Device-OH_CM_CAPABILITY_NOT_SUPPORTED = 801-End--> |
| OH_CM_INNER_FAILURE = 17500001 | 内部错误。可能原因：1. IPC通讯失败；2. 内存操作错误；3. 文件操作错误。<br><!--Device-OH_CM_INNER_FAILURE = 17500001--><!--Device-OH_CM_INNER_FAILURE = 17500001-End--> |
| OH_CM_NOT_FOUND = 17500002 | 证书不存在。<br><!--Device-OH_CM_NOT_FOUND = 17500002--><!--Device-OH_CM_NOT_FOUND = 17500002-End--> |
| OH_CM_INVALID_CERT_FORMAT = 17500003 | 密钥库格式无效或密钥库密码不正确。<br><!--Device-OH_CM_INVALID_CERT_FORMAT = 17500003--><!--Device-OH_CM_INVALID_CERT_FORMAT = 17500003-End--> |
| OH_CM_MAX_CERT_COUNT_REACHED = 17500004 | 证书或凭据数量达到上限。<br><!--Device-OH_CM_MAX_CERT_COUNT_REACHED = 17500004--><!--Device-OH_CM_MAX_CERT_COUNT_REACHED = 17500004-End--> |
| OH_CM_NO_AUTHORIZATION = 17500005 | 应用未经用户授权。<br><!--Device-OH_CM_NO_AUTHORIZATION = 17500005--><!--Device-OH_CM_NO_AUTHORIZATION = 17500005-End--> |
| OH_CM_DEVICE_ENTER_ADVSECMODE = 17500007 | 设备进入坚盾守护模式。该模式下CA证书安装操作受限。<br><!--Device-OH_CM_DEVICE_ENTER_ADVSECMODE = 17500007--><!--Device-OH_CM_DEVICE_ENTER_ADVSECMODE = 17500007-End--> |
| OH_CM_STORE_PATH_NOT_SUPPORTED = 17500009 | 不支持指定的证书存储路径。<br><!--Device-OH_CM_STORE_PATH_NOT_SUPPORTED = 17500009--><!--Device-OH_CM_STORE_PATH_NOT_SUPPORTED = 17500009-End--> |
| OH_CM_ACCESS_UKEY_SERVICE_FAILED = 17500010 | USB证书凭据访问失败。<br><!--Device-OH_CM_ACCESS_UKEY_SERVICE_FAILED = 17500010--><!--Device-OH_CM_ACCESS_UKEY_SERVICE_FAILED = 17500010-End--> |
| OH_CM_PARAMETER_VALIDATION_FAILED = 17500011 | 参数校验失败，例如参数格式或参数范围无效。<br><!--Device-OH_CM_PARAMETER_VALIDATION_FAILED = 17500011--><!--Device-OH_CM_PARAMETER_VALIDATION_FAILED = 17500011-End--> |

### OH_CM_CertificatePurpose

```c
enum OH_CM_CertificatePurpose
```

**描述：**

证书凭据用途类型。

<!--Device-enum OH_CM_CertificatePurpose--><!--Device-enum OH_CM_CertificatePurpose-End-->

**系统能力：** SystemCapability.Security.CertificateManager

**起始版本：** 22

| 枚举项 | 描述 |
| -- | -- |
| OH_CM_CERT_PURPOSE_DEFAULT = 0 | 默认用途，用于凭据签名用途。<br><!--Device-OH_CM_CERT_PURPOSE_DEFAULT = 0--><!--Device-OH_CM_CERT_PURPOSE_DEFAULT = 0-End--> |
| OH_CM_CERT_PURPOSE_ALL = 1 | 所有用途，用于查询凭据功能。<br><!--Device-OH_CM_CERT_PURPOSE_ALL = 1--><!--Device-OH_CM_CERT_PURPOSE_ALL = 1-End--> |
| OH_CM_CERT_PURPOSE_SIGN = 2 | 签名用途。<br><!--Device-OH_CM_CERT_PURPOSE_SIGN = 2--><!--Device-OH_CM_CERT_PURPOSE_SIGN = 2-End--> |
| OH_CM_CERT_PURPOSE_ENCRYPT = 3 | 加密用途。<br><!--Device-OH_CM_CERT_PURPOSE_ENCRYPT = 3--><!--Device-OH_CM_CERT_PURPOSE_ENCRYPT = 3-End--> |


