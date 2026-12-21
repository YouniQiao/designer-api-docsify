# HuksCryptoExtensionParams

```TypeScript
export interface HuksCryptoExtensionParams
```

密钥扩展操作参数集合，用于传递操作所需的属性和输入数据。

**起始版本：** 26.0.0

<!--Device-unnamed-export interface HuksCryptoExtensionParams--><!--Device-unnamed-export interface HuksCryptoExtensionParams-End-->

**系统能力：** SystemCapability.Security.Huks.CryptoExtension

## 导入模块

```TypeScript
import { CryptoExtensionAbility, HuksCryptoExtensionCertInfo, HuksCryptoExtensionResult, HuksCryptoExtensionResultCode, HuksCryptoExtensionParam, HuksCryptoExtensionParams } from '@kit.UniversalKeystoreKit';
```

## inData

```TypeScript
inData?: Uint8Array
```

输入数据。默认为undefined。

**类型：** Uint8Array

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-HuksCryptoExtensionParams-inData?: Uint8Array--><!--Device-HuksCryptoExtensionParams-inData?: Uint8Array-End-->

**系统能力：** SystemCapability.Security.Huks.CryptoExtension

## properties

```TypeScript
properties: HuksCryptoExtensionParam[]
```

属性，用于存储HuksCryptoExtensionParam的数组。默认为undefined。

**类型：** [HuksCryptoExtensionParam](arkts-universalkeystore-security-cryptoextensionability-hukscryptoextensionparam-i.md)[]

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-HuksCryptoExtensionParams-properties: HuksCryptoExtensionParam[]--><!--Device-HuksCryptoExtensionParams-properties: HuksCryptoExtensionParam[]-End-->

**系统能力：** SystemCapability.Security.Huks.CryptoExtension
