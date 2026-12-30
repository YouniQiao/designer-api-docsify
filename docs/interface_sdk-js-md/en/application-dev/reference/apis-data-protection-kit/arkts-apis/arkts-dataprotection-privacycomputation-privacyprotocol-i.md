# PrivacyProtocol

```TypeScript
interface PrivacyProtocol
```

Defines the privacy protocol configuration, including the data set size and protocol type.

**Since:** 26.0.1

<!--Device-privacyComputation-interface PrivacyProtocol--><!--Device-privacyComputation-interface PrivacyProtocol-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## dataSetSize

```TypeScript
dataSetSize: DataSetSize
```

Data set size of the privacy protocol.

**Type:** [DataSetSize](arkts-dataprotection-privacycomputation-datasetsize-e.md)

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-PrivacyProtocol-dataSetSize: DataSetSize--><!--Device-PrivacyProtocol-dataSetSize: DataSetSize-End-->

**System capability:** SystemCapability.Security.Asset

## protocolType

```TypeScript
protocolType: ProtocolType
```

Protocol type of privacy computing.

**Type:** [ProtocolType](arkts-dataprotection-privacycomputation-protocoltype-e.md)

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-PrivacyProtocol-protocolType: ProtocolType--><!--Device-PrivacyProtocol-protocolType: ProtocolType-End-->

**System capability:** SystemCapability.Security.Asset
