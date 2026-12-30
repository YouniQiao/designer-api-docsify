# TargetElement

```TypeScript
interface TargetElement
```

Defines the target elements of the privacy calculation, including the original element data and the optional hash algorithm.

**Since:** 26.0.1

<!--Device-privacyComputation-interface TargetElement--><!--Device-privacyComputation-interface TargetElement-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## elemData

```TypeScript
elemData: Uint8Array
```

The raw data of the target element to search for. The length must be less than or equal to 1 KB.

**Type:** Uint8Array

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-TargetElement-elemData: Uint8Array--><!--Device-TargetElement-elemData: Uint8Array-End-->

**System capability:** SystemCapability.Security.Asset

## hashAlg

```TypeScript
hashAlg?: HashAlg
```

The hash algorithm used to compute the hash value on the target element. If no hash algorithm is explicitly specified, the default value is NONE. The value must be the same as the hash algorithm of the responder data set element. Otherwise, the data set element cannot be matched.

**Type:** [HashAlg](arkts-dataprotection-privacycomputation-hashalg-e.md)

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-TargetElement-hashAlg?: HashAlg--><!--Device-TargetElement-hashAlg?: HashAlg-End-->

**System capability:** SystemCapability.Security.Asset
