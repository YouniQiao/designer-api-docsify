# Element

```TypeScript
interface Element
```

Defines the dataset elements used by the privacy search. Each element contains a key for matching, an optional hash algorithm, and an optional additional value for PIR protocol retrieval.

**Since:** 26.0.1

<!--Device-privacyComputation-interface Element--><!--Device-privacyComputation-interface Element-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## elemKey

```TypeScript
elemKey: Uint8Array
```

The key of the dataset element, which is used to match the privacy target. The length must be less than or equal to 1 KB.

**Type:** Uint8Array

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-Element-elemKey: Uint8Array--><!--Device-Element-elemKey: Uint8Array-End-->

**System capability:** SystemCapability.Security.Asset

## elemValue

```TypeScript
elemValue?: Uint8Array
```

Additional value associated with the element key. <br>**Note:** <br>Used only in the PIR protocol, this additional value is retrieved when a matching element is found. <br>If this parameter is not specified, only key matching is supported. Value retrieval is not supported.

**Type:** Uint8Array

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-Element-elemValue?: Uint8Array--><!--Device-Element-elemValue?: Uint8Array-End-->

**System capability:** SystemCapability.Security.Asset

## hashAlg

```TypeScript
hashAlg?: HashAlg
```

The hash algorithm used to compute the hash value on the element key. If no hash algorithm is explicitly specified, the default value is NONE. The hash algorithm must be the same as that of the target element on the initiator. Otherwise, the hash algorithm cannot be matched.

**Type:** [HashAlg](arkts-dataprotection-privacycomputation-hashalg-e.md)

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-Element-hashAlg?: HashAlg--><!--Device-Element-hashAlg?: HashAlg-End-->

**System capability:** SystemCapability.Security.Asset
