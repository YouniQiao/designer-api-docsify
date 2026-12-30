# HashAlg

```TypeScript
enum HashAlg
```

Defines the hash algorithm enumeration used for privacy calculation. Used to calculate a hash value for a target element or dataset element. The initiator target element and responder dataset element must use the same hash algorithm. Otherwise, they cannot be matched.

**Since:** 26.0.1

<!--Device-privacyComputation-enum HashAlg--><!--Device-privacyComputation-enum HashAlg-End-->

**System capability:** SystemCapability.Security.Asset

## NONE

```TypeScript
NONE = 0
```

There is no hash algorithm. If no hash algorithm is explicitly specified, the default value is NONE.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-HashAlg-NONE = 0--><!--Device-HashAlg-NONE = 0-End-->

**System capability:** SystemCapability.Security.Asset

## SHA256

```TypeScript
SHA256 = 1
```

SHA256 hash algorithm.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-HashAlg-SHA256 = 1--><!--Device-HashAlg-SHA256 = 1-End-->

**System capability:** SystemCapability.Security.Asset

## SHA384

```TypeScript
SHA384 = 2
```

SHA384 hash algorithm.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-HashAlg-SHA384 = 2--><!--Device-HashAlg-SHA384 = 2-End-->

**System capability:** SystemCapability.Security.Asset

## SHA512

```TypeScript
SHA512 = 3
```

SHA512 hash algorithm.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-HashAlg-SHA512 = 3--><!--Device-HashAlg-SHA512 = 3-End-->

**System capability:** SystemCapability.Security.Asset
