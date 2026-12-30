# PrivacySearchResult

```TypeScript
interface PrivacySearchResult
```

Defines the result of the privacy search operation, including the result ciphertext and optional additional value ciphertext.

**Since:** 26.0.1

<!--Device-privacyComputation-interface PrivacySearchResult--><!--Device-privacyComputation-interface PrivacySearchResult-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## resultCipherText

```TypeScript
resultCipherText: Uint8Array[]
```

Ciphertext array of privacy search results. [getSearchResult](arkts-dataprotection-privacycomputation-getsearchresult-f.md) can be used for decryption.

**Type:** Uint8Array[]

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-PrivacySearchResult-resultCipherText: Uint8Array[]--><!--Device-PrivacySearchResult-resultCipherText: Uint8Array[]-End-->

**System capability:** SystemCapability.Security.Asset

## valueCipherText

```TypeScript
valueCipherText?: Uint8Array[]
```

ciphertext array of additional values generated when the PIR protocol is used for privacy search. These ciphertexts contain encrypted values associated with the matching elements. <br>**Note:** This parameter is available only for the PIR protocol. The PSI protocol does not read this parameter.

**Type:** Uint8Array[]

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-PrivacySearchResult-valueCipherText?: Uint8Array[]--><!--Device-PrivacySearchResult-valueCipherText?: Uint8Array[]-End-->

**System capability:** SystemCapability.Security.Asset
