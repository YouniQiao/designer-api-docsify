# SearchResult

```TypeScript
interface SearchResult
```

Defines the final search result after decryption, indicating whether a matching element was found, and the optional additional value associated with the matching element.

**Since:** 26.0.1

<!--Device-privacyComputation-interface SearchResult--><!--Device-privacyComputation-interface SearchResult-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## attachedValues

```TypeScript
attachedValues?: Uint8Array[]
```

The additional value associated with the matching element. This parameter is returned only when the PIR protocol is used and the matching is successful. Otherwise, the value is undefined.

**Type:** Uint8Array[]

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-SearchResult-attachedValues?: Uint8Array[]--><!--Device-SearchResult-attachedValues?: Uint8Array[]-End-->

**System capability:** SystemCapability.Security.Asset

## matchedResult

```TypeScript
matchedResult: boolean
```

Indicates whether the privacy target is found in the dataset. true indicates that a matching element is found. false: no match.

**Type:** boolean

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-SearchResult-matchedResult: boolean--><!--Device-SearchResult-matchedResult: boolean-End-->

**System capability:** SystemCapability.Security.Asset
