# PrivacyProtocol

```TypeScript
interface PrivacyProtocol
```

定义隐私协议配置，包括数据集大小与协议类型。

**起始版本：** 26.0.1

<!--Device-privacyComputation-interface PrivacyProtocol--><!--Device-privacyComputation-interface PrivacyProtocol-End-->

**系统能力：** SystemCapability.Security.Asset

## 导入模块

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## dataSetSize

```TypeScript
dataSetSize: DataSetSize
```

隐私协议的数据集大小。

**类型：** [DataSetSize](arkts-dataprotection-privacycomputation-datasetsize-e.md)

**起始版本：** 26.0.1

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-PrivacyProtocol-dataSetSize: DataSetSize--><!--Device-PrivacyProtocol-dataSetSize: DataSetSize-End-->

**系统能力：** SystemCapability.Security.Asset

## protocolType

```TypeScript
protocolType: ProtocolType
```

隐私计算的协议类型。

**类型：** [ProtocolType](arkts-dataprotection-privacycomputation-protocoltype-e.md)

**起始版本：** 26.0.1

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-PrivacyProtocol-protocolType: ProtocolType--><!--Device-PrivacyProtocol-protocolType: ProtocolType-End-->

**系统能力：** SystemCapability.Security.Asset
