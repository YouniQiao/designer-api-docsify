# DataSetSize

```TypeScript
enum DataSetSize
```

Enumerates the data set sizes supported by the privacy protocol. The dataset size defines the number of comparisons that can be contained in a single result ciphertext. The total number of generated result ciphertexts is determined by elements.size/dataSetSize. Select an appropriate value based on the number of elements in the privacy search and the acceptable size of each result ciphertext.

**Since:** 26.0.1

<!--Device-privacyComputation-enum DataSetSize--><!--Device-privacyComputation-enum DataSetSize-End-->

**System capability:** SystemCapability.Security.Asset

## SIZE_128

```TypeScript
SIZE_128 = 0
```

A single result ciphertext can contain 128 comparisons.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-DataSetSize-SIZE_128 = 0--><!--Device-DataSetSize-SIZE_128 = 0-End-->

**System capability:** SystemCapability.Security.Asset

## SIZE_256

```TypeScript
SIZE_256 = 1
```

A single result ciphertext can contain 256 comparisons.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-DataSetSize-SIZE_256 = 1--><!--Device-DataSetSize-SIZE_256 = 1-End-->

**System capability:** SystemCapability.Security.Asset

## SIZE_512

```TypeScript
SIZE_512 = 2
```

A single result ciphertext can contain 512 comparisons.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-DataSetSize-SIZE_512 = 2--><!--Device-DataSetSize-SIZE_512 = 2-End-->

**System capability:** SystemCapability.Security.Asset
