# ProtocolType

```TypeScript
enum ProtocolType
```

Enumeration of the privacy protocol type, which determines the privacy search algorithm.

**Since:** 26.0.1

<!--Device-privacyComputation-enum ProtocolType--><!--Device-privacyComputation-enum ProtocolType-End-->

**System capability:** SystemCapability.Security.Asset

## PIR_PROTOCOL

```TypeScript
PIR_PROTOCOL = 1
```

PIR protocol(privacy information retrieval). Retrieves the additional value that matches the target key in the data set without divulging the key and the retrieved value.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-ProtocolType-PIR_PROTOCOL = 1--><!--Device-ProtocolType-PIR_PROTOCOL = 1-End-->

**System capability:** SystemCapability.Security.Asset

## PSI_PROTOCOL

```TypeScript
PSI_PROTOCOL = 0
```

PSI protocol(privacy set intersection). Determine whether the target element exists in the data set without disclosing the element and data set content.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-ProtocolType-PSI_PROTOCOL = 0--><!--Device-ProtocolType-PSI_PROTOCOL = 0-End-->

**System capability:** SystemCapability.Security.Asset
