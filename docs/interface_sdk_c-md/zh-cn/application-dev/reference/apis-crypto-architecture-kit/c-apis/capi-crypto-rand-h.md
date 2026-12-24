# crypto_rand.h

## 概述

定义随机数生成器接口。

**引用文件：** <CryptoArchitectureKit/crypto_rand.h>

**库：** libohcrypto.so

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**相关模块：** [CryptoRandApi](capi-crypto-architecture-kit-cryptorandapi.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) | OH_CryptoRand | 随机数生成器结构体，表示随机数生成器上下文。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand \*\*ctx)](#oh_cryptorand_create) | 创建随机数生成器上下文。 |
| [OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand \*ctx, int len, Crypto_DataBlob \*out)](#oh_cryptorand_generaterandom) | 生成随机数。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoRand上下文上的调用串行化。 调用顺序：先调用OH_CryptoRand_Create创建随机数生成器上下文。之后可按任意顺序调用OH_CryptoRand_SetSeed设置种子、 OH_CryptoRand_EnableHardwareEntropy启用硬件熵源和OH_CryptoRand_GenerateRandom生成随机数，各调用 0 次或多次。 最后调用OH_CryptoRand_Destroy销毁随机数生成器上下文（1 次）。 不同OH_CryptoRand上下文可以并发使用。 |
| [const char \*OH_CryptoRand_GetAlgoName(OH_CryptoRand \*ctx)](#oh_cryptorand_getalgoname) | 获取随机数生成器的算法名称。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoRand上下文上的调用串行化。 该接口只能在OH_CryptoRand_Create之后、OH_CryptoRand_Destroy之前调用。 该接口可在上下文有效期内调用 0 次或多次。 不同OH_CryptoRand上下文可以并发使用。 |
| [OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand \*ctx, Crypto_DataBlob \*seed)](#oh_cryptorand_setseed) | 设置随机数生成器的种子。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoRand上下文上的调用串行化。 该接口只能在OH_CryptoRand_Create之后、OH_CryptoRand_Destroy之前调用。 该接口可调用 0 次或多次。OH_CryptoRand_SetSeed会修改软件熵上下文共享的进程级默认随机数生成器， 因此其他OH_CryptoRand上下文的随机数生成可能受到影响。对于已启用硬件熵的上下文，后续 OH_CryptoRand_GenerateRandom调用使用硬件熵源，不受该种子影响。 不同OH_CryptoRand上下文可以并发使用。 |
| [OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand \*ctx)](#oh_cryptorand_enablehardwareentropy) | 启用硬件熵源。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoRand上下文上的调用串行化。 该接口只能在OH_CryptoRand_Create之后、OH_CryptoRand_Destroy之前调用。 该设置会影响后续OH_CryptoRand_GenerateRandom调用。 该接口可调用 0 次或多次。 不同OH_CryptoRand上下文可以并发使用。 |
| [void OH_CryptoRand_Destroy(OH_CryptoRand \*ctx)](#oh_cryptorand_destroy) | 销毁随机数生成器上下文。 该接口在同一上下文中不具备并发安全性。当不再需要使用该上下文时，应调用该接口释放资源，该接口仅能调用1次。调用该接口后，上下文将被销毁，不能再使用。 |

## 函数说明

### OH_CryptoRand_Create()

```c
OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand **ctx)
```

**描述：**

创建随机数生成器上下文。

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_Create(OH_CryptoRand **ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**资源释放：** [OH_CryptoRand_Destroy()](#oh_cryptorand_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*\*ctx | [out] 指向随机数生成器上下文指针的指针。ctx不能为NULL，*ctx必须为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx为NULL。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

### OH_CryptoRand_GenerateRandom()

```c
OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand *ctx, int len, Crypto_DataBlob *out)
```

**描述：**

生成随机数。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoRand上下文上的调用串行化。 调用顺序：先调用OH_CryptoRand_Create创建随机数生成器上下文。之后可按任意顺序调用OH_CryptoRand_SetSeed设置种子、 OH_CryptoRand_EnableHardwareEntropy启用硬件熵源和OH_CryptoRand_GenerateRandom生成随机数，各调用 0 次或多次。 最后调用OH_CryptoRand_Destroy销毁随机数生成器上下文（1 次）。 不同OH_CryptoRand上下文可以并发使用。

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand *ctx, int len, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_GenerateRandom(OH_CryptoRand *ctx, int len, Crypto_DataBlob *out)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**资源释放：** [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。不能为NULL。 |
| int len | [in] 随机数的字节长度。 |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] 指向用于存储随机数的Crypto_DataBlob结构体的指针。不能为NULL。调用前需将out初始化为{0}，不要预分配out->data内存。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx或out为NULL，或len小于等于0。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

### OH_CryptoRand_GetAlgoName()

```c
const char *OH_CryptoRand_GetAlgoName(OH_CryptoRand *ctx)
```

**描述：**

获取随机数生成器的算法名称。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoRand上下文上的调用串行化。 该接口只能在OH_CryptoRand_Create之后、OH_CryptoRand_Destroy之前调用。 该接口可在上下文有效期内调用 0 次或多次。 不同OH_CryptoRand上下文可以并发使用。

<!--Device-const char *OH_CryptoRand_GetAlgoName(OH_CryptoRand *ctx)--><!--Device-const char *OH_CryptoRand_GetAlgoName(OH_CryptoRand *ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char \* | 返回随机数生成器的算法名称，不需要调用者释放，上下文销毁后不可使用。 |

### OH_CryptoRand_SetSeed()

```c
OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand *ctx, Crypto_DataBlob *seed)
```

**描述：**

设置随机数生成器的种子。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoRand上下文上的调用串行化。 该接口只能在OH_CryptoRand_Create之后、OH_CryptoRand_Destroy之前调用。 该接口可调用 0 次或多次。OH_CryptoRand_SetSeed会修改软件熵上下文共享的进程级默认随机数生成器， 因此其他OH_CryptoRand上下文的随机数生成可能受到影响。对于已启用硬件熵的上下文，后续 OH_CryptoRand_GenerateRandom调用使用硬件熵源，不受该种子影响。 不同OH_CryptoRand上下文可以并发使用。

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand *ctx, Crypto_DataBlob *seed)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_SetSeed(OH_CryptoRand *ctx, Crypto_DataBlob *seed)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。不能为NULL。 |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*seed | [in] 种子数据。本接口不会保存seed指针，调用者在接口返回后可立即释放seed。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx为NULL，或seed无效（seed为NULL、seed->data为NULL、seed->len为0、或seed->len超过INT_MAX）。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

### OH_CryptoRand_EnableHardwareEntropy()

```c
OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand *ctx)
```

**描述：**

启用硬件熵源。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoRand上下文上的调用串行化。 该接口只能在OH_CryptoRand_Create之后、OH_CryptoRand_Destroy之前调用。 该设置会影响后续OH_CryptoRand_GenerateRandom调用。 该接口可调用 0 次或多次。 不同OH_CryptoRand上下文可以并发使用。

<!--Device-OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand *ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoRand_EnableHardwareEntropy(OH_CryptoRand *ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx为NULL。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

### OH_CryptoRand_Destroy()

```c
void OH_CryptoRand_Destroy(OH_CryptoRand *ctx)
```

**描述：**

销毁随机数生成器上下文。 该接口在同一上下文中不具备并发安全性。当不再需要使用该上下文时，应调用该接口释放资源，该接口仅能调用1次。调用该接口后，上下文将被销毁，不能再使用。

<!--Device-void OH_CryptoRand_Destroy(OH_CryptoRand *ctx)--><!--Device-void OH_CryptoRand_Destroy(OH_CryptoRand *ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md) \*ctx | [in] 随机数生成器上下文。 |


