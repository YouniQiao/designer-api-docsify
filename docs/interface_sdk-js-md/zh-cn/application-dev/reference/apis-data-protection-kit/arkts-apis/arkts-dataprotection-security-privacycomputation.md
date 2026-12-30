# @ohos.security.privacyComputation(Declares the APIs for privacy-preserving computation, including privacy target generation,)

privateComputation的命名空间，提供隐私保护的计算能力。如隐私目标生成、隐私搜索、搜索结果检索等。

**起始版本：** 26.0.1

<!--Device-unnamed-declare namespace privacyComputation--><!--Device-unnamed-declare namespace privacyComputation-End-->

**系统能力：** SystemCapability.Security.Asset

## 导入模块

```TypeScript
import { privacyComputation } from '@kit.DataProtectionKit';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| [genPrivacyTarget](arkts-dataprotection-privacycomputation-genprivacytarget-f.md#genprivacytarget-1) | 为给定元素生成隐私目标。隐私目标是加密的表示，可用于隐私搜索而不泄露原始数据。 |
| [getSearchResult](arkts-dataprotection-privacycomputation-getsearchresult-f.md#getsearchresult-1) | 根据隐私搜索结果获取最终搜索结果。解密[privacySearch](arkts-dataprotection-privacycomputation-privacysearch-f.md)返回的结果密文，获取最终匹配结果与可选的附加值。 |
| [privacySearch](arkts-dataprotection-privacycomputation-privacysearch-f.md#privacysearch-1) | 执行隐私搜索。根据加密的隐私目标搜索给定的数据集元素，不向对方透露目标或数据集内容。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [Element](arkts-dataprotection-privacycomputation-element-i.md) | 定义隐私搜索使用的数据集元素。每个元素包含一个用于匹配的键、可选的哈希算法，以及用于PIR协议检索的可选附加值。 |
| [PrivacyProtocol](arkts-dataprotection-privacycomputation-privacyprotocol-i.md) | 定义隐私协议配置，包括数据集大小与协议类型。 |
| [PrivacySearchResult](arkts-dataprotection-privacycomputation-privacysearchresult-i.md) | 定义隐私搜索操作的结果，包含结果密文与可选的附加值密文。 |
| [SearchResult](arkts-dataprotection-privacycomputation-searchresult-i.md) | 定义解密后的最终搜索结果，指示是否找到匹配元素，以及该匹配元素关联的可选附加值。 |
| [TargetElement](arkts-dataprotection-privacycomputation-targetelement-i.md) | 定义隐私计算的目标元素，包括原始元素数据与可选的哈希算法。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [DataSetSize](arkts-dataprotection-privacycomputation-datasetsize-e.md) | 枚举隐私协议支持的数据集大小。数据集大小定义单个结果密文可以包含的比较次数，生成的结果密文总数由⌈elements.size/dataSetSize⌉决定。 |
| [HashAlg](arkts-dataprotection-privacycomputation-hashalg-e.md) | 定义用于隐私计算的哈希算法枚举。用于对目标元素或数据集元素计算哈希值。发起端目标元素与响应端数据集元素需使用相同的哈希算法，否则无法匹配。 |
| [ProtocolType](arkts-dataprotection-privacycomputation-protocoltype-e.md) | 隐私协议类型的枚举，决定了隐私搜索的算法。 |
