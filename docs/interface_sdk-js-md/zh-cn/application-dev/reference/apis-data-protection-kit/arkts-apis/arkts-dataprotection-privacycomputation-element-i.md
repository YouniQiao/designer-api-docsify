# Element

```TypeScript
interface Element
```

定义隐私搜索使用的数据集元素。每个元素包含一个用于匹配的键、可选的哈希算法，以及用于PIR协议检索的可选附加值。

**起始版本：** 26.0.1

<!--Device-privacyComputation-interface Element--><!--Device-privacyComputation-interface Element-End-->

**系统能力：** SystemCapability.Security.Asset

## 导入模块

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## elemKey

```TypeScript
elemKey: Uint8Array
```

数据集元素的键，用于与隐私目标进行匹配。长度必须不大于1KB。

**类型：** Uint8Array

**起始版本：** 26.0.1

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-Element-elemKey: Uint8Array--><!--Device-Element-elemKey: Uint8Array-End-->

**系统能力：** SystemCapability.Security.Asset

## elemValue

```TypeScript
elemValue?: Uint8Array
```

与元素键关联的附加值。<br>**说明：** <br>仅在PIR协议中使用，当找到匹配元素时检索该附加值。<br>未指定时元素只支持键匹配，不支持值检索。

**类型：** Uint8Array

**起始版本：** 26.0.1

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-Element-elemValue?: Uint8Array--><!--Device-Element-elemValue?: Uint8Array-End-->

**系统能力：** SystemCapability.Security.Asset

## hashAlg

```TypeScript
hashAlg?: HashAlg
```

用于对元素键计算哈希值的哈希算法。未显式指定哈希算法时，默认为NONE。需与发起端目标元素的哈希算法保持一致，否则无法匹配。

**类型：** [HashAlg](arkts-dataprotection-privacycomputation-hashalg-e.md)

**起始版本：** 26.0.1

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-Element-hashAlg?: HashAlg--><!--Device-Element-hashAlg?: HashAlg-End-->

**系统能力：** SystemCapability.Security.Asset
