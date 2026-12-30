# getSearchResult

## Modules to Import

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## getSearchResult

```TypeScript
function getSearchResult(privacySearchResult: PrivacySearchResult, privacyProtocol: PrivacyProtocol):
        Promise<SearchResult>
```

Obtain the final search result based on the private search result. Decrypt the result ciphertext returned by [privacySearch](arkts-dataprotection-privacycomputation-privacysearch-f.md) to obtain the final matching result and optional additional values.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-privacyComputation-function getSearchResult(privacySearchResult: PrivacySearchResult, privacyProtocol: PrivacyProtocol):        Promise<SearchResult>--><!--Device-privacyComputation-function getSearchResult(privacySearchResult: PrivacySearchResult, privacyProtocol: PrivacyProtocol):        Promise<SearchResult>-End-->

**System capability:** SystemCapability.Security.Asset

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| privacySearchResult | [PrivacySearchResult](arkts-dataprotection-privacycomputation-privacysearchresult-i.md) | Yes | The results returned by the privacy search. |
| privacyProtocol | [PrivacyProtocol](arkts-dataprotection-privacycomputation-privacyprotocol-i.md) | Yes | Privacy protocol configuration, including the data set size and protocol type. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[SearchResult](arkts-dataprotection-privacycomputation-searchresult-i.md)&gt; | Promise object, which returns searchResult. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [24000001](../../apis-asset-store-kit/errorcode-asset.md#24000001-asset-store-service-unavailable) | The service is unavailable. |
| [24000006](../../apis-asset-store-kit/errorcode-asset.md#24000006-insufficient-memory) | Insufficient memory. |
| [24000009](../../apis-asset-store-kit/errorcode-asset.md#24000009-cryptographic-operation-failed) | The cryptography operation failed. |
| [24000017](../../apis-asset-store-kit/errorcode-asset.md#24000017-function-not-supported) | The capability is not supported. |
| [24000018](../../apis-asset-store-kit/errorcode-asset.md#24000018-parameter-check-failed) | Parameter verification failed. |
