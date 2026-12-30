# TargetElement

```TypeScript
interface TargetElement
```

定义隐私计算的目标元素，包括原始元素数据与可选的哈希算法。

**起始版本：** 26.0.1

<!--Device-privacyComputation-interface TargetElement--><!--Device-privacyComputation-interface TargetElement-End-->

**系统能力：** SystemCapability.Security.Asset

## 导入模块

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## elemData

```TypeScript
elemData: Uint8Array
```

要搜索的目标元素的原始数据。长度必须不大于1KB。

**类型：** Uint8Array

**起始版本：** 26.0.1

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TargetElement-elemData: Uint8Array--><!--Device-TargetElement-elemData: Uint8Array-End-->

**系统能力：** SystemCapability.Security.Asset

## hashAlg

```TypeScript
hashAlg?: HashAlg
```

用于对目标元素计算哈希值的哈希算法。未显式指定哈希算法时，默认为NONE。需与响应端数据集元素的哈希算法保持一致，否则无法匹配。

**类型：** [HashAlg](arkts-dataprotection-privacycomputation-hashalg-e.md)

**起始版本：** 26.0.1

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TargetElement-hashAlg?: HashAlg--><!--Device-TargetElement-hashAlg?: HashAlg-End-->

**系统能力：** SystemCapability.Security.Asset
