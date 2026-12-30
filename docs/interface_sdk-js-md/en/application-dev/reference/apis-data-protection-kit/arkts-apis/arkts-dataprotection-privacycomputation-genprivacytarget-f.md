# genPrivacyTarget

## Modules to Import

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## genPrivacyTarget

```TypeScript
function genPrivacyTarget(targetElement: TargetElement, privacyProtocol: PrivacyProtocol): Promise<Uint8Array>
```

Generates a privacy target for the given element. Privacy targets are encrypted representations that can be used for private searches without divulging raw data.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-privacyComputation-function genPrivacyTarget(targetElement: TargetElement, privacyProtocol: PrivacyProtocol): Promise<Uint8Array>--><!--Device-privacyComputation-function genPrivacyTarget(targetElement: TargetElement, privacyProtocol: PrivacyProtocol): Promise<Uint8Array>-End-->

**System capability:** SystemCapability.Security.Asset

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| targetElement | [TargetElement](arkts-dataprotection-privacycomputation-targetelement-i.md) | Yes | The element to search for, including its raw data and an optional hashing algorithm. |
| privacyProtocol | [PrivacyProtocol](arkts-dataprotection-privacycomputation-privacyprotocol-i.md) | Yes | Privacy protocol configuration, including the data set size and protocol type. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;Uint8Array&gt; | Promise object, which returns the encryption result. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [24000001](../../apis-asset-store-kit/errorcode-asset.md#24000001-asset-store-service-unavailable) | The service is unavailable. |
| [24000006](../../apis-asset-store-kit/errorcode-asset.md#24000006-insufficient-memory) | Insufficient memory. |
| [24000009](../../apis-asset-store-kit/errorcode-asset.md#24000009-cryptographic-operation-failed) | The cryptography operation failed. |
| [24000017](../../apis-asset-store-kit/errorcode-asset.md#24000017-function-not-supported) | The capability is not supported. |
| [24000018](../../apis-asset-store-kit/errorcode-asset.md#24000018-parameter-check-failed) | Parameter verification failed. |
