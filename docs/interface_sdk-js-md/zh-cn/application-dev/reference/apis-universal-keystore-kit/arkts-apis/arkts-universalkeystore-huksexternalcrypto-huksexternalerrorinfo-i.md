# HuksExternalErrorInfo

```TypeScript
export interface HuksExternalErrorInfo
```

表示外部密钥操作时，密钥管理扩展返回的详细错误信息。

**起始版本：** 26.0.0

<!--Device-huksExternalCrypto-export interface HuksExternalErrorInfo--><!--Device-huksExternalCrypto-export interface HuksExternalErrorInfo-End-->

**系统能力：** SystemCapability.Security.Huks.CryptoExtension

## 导入模块

```TypeScript
import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';
```

## errno

```TypeScript
errno: number
```

密钥管理扩展返回的错误码。非0值：密钥管理扩展返回了详细错误信息，errno为具体错误码。0值：密钥管理扩展未返回详细错误信息，errno为默认值0，开发者应通过接口异常的错误码判断错误原因。

**类型：** number

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-HuksExternalErrorInfo-errno: number--><!--Device-HuksExternalErrorInfo-errno: number-End-->

**系统能力：** SystemCapability.Security.Huks.CryptoExtension

## errorDesc

```TypeScript
errorDesc: string
```

密钥管理扩展返回的错误描述，长度为0~256字节。该字段的值与errno关联：errno非0时：密钥管理扩展返回的描述，可能为空字符串（由扩展决定）。errno为0时：空字符串。

**类型：** string

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-HuksExternalErrorInfo-errorDesc: string--><!--Device-HuksExternalErrorInfo-errorDesc: string-End-->

**系统能力：** SystemCapability.Security.Huks.CryptoExtension
