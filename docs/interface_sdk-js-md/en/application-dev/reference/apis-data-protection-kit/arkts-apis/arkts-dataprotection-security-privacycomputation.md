# @ohos.security.privacyComputation(Declares the APIs for privacy-preserving computation, including privacy target generation,)

Namespace of privateComputation, which provides computing capabilities for privacy protection. such as privacy target generation, privacy search, and search result retrieval.

**Since:** 26.0.1

<!--Device-unnamed-declare namespace privacyComputation--><!--Device-unnamed-declare namespace privacyComputation-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [genPrivacyTarget](arkts-dataprotection-privacycomputation-genprivacytarget-f.md#genprivacytarget-1) | Generates a privacy target for the given element. Privacy targets are encrypted representations that can be used for private searches without divulging raw data. |
| [getSearchResult](arkts-dataprotection-privacycomputation-getsearchresult-f.md#getsearchresult-1) | Obtain the final search result based on the private search result. Decrypt the result ciphertext returned by [privacySearch](arkts-dataprotection-privacycomputation-privacysearch-f.md) to obtain the final matching result and optional additional values. |
| [privacySearch](arkts-dataprotection-privacycomputation-privacysearch-f.md#privacysearch-1) | Perform a privacy search. Searches for a given dataset element based on an encrypted privacy target, without revealing the target or dataset content to the other party. |

### Interfaces

| Name | Description |
| --- | --- |
| [Element](arkts-dataprotection-privacycomputation-element-i.md) | Defines the dataset elements used by the privacy search. Each element contains a key for matching, an optional hash algorithm, and an optional additional value for PIR protocol retrieval. |
| [PrivacyProtocol](arkts-dataprotection-privacycomputation-privacyprotocol-i.md) | Defines the privacy protocol configuration, including the data set size and protocol type. |
| [PrivacySearchResult](arkts-dataprotection-privacycomputation-privacysearchresult-i.md) | Defines the result of the privacy search operation, including the result ciphertext and optional additional value ciphertext. |
| [SearchResult](arkts-dataprotection-privacycomputation-searchresult-i.md) | Defines the final search result after decryption, indicating whether a matching element was found, and the optional additional value associated with the matching element. |
| [TargetElement](arkts-dataprotection-privacycomputation-targetelement-i.md) | Defines the target elements of the privacy calculation, including the original element data and the optional hash algorithm. |

### Enums

| Name | Description |
| --- | --- |
| [DataSetSize](arkts-dataprotection-privacycomputation-datasetsize-e.md) | Enumerates the data set sizes supported by the privacy protocol. The dataset size defines the number of comparisons that can be contained in a single result ciphertext. The total number of generated result ciphertexts is determined by elements.size/dataSetSize. Select an appropriate value based on the number of elements in the privacy search and the acceptable size of each result ciphertext. |
| [HashAlg](arkts-dataprotection-privacycomputation-hashalg-e.md) | Defines the hash algorithm enumeration used for privacy calculation. Used to calculate a hash value for a target element or dataset element. The initiator target element and responder dataset element must use the same hash algorithm. Otherwise, they cannot be matched. |
| [ProtocolType](arkts-dataprotection-privacycomputation-protocoltype-e.md) | Enumeration of the privacy protocol type, which determines the privacy search algorithm. |
