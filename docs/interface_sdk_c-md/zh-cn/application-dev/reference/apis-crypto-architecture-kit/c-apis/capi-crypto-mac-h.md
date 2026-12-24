# crypto_mac.h

## 概述

定义消息认证码接口。

**引用文件：** <CryptoArchitectureKit/crypto_mac.h>

**库：** libohcrypto.so

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**相关模块：** [CryptoMacApi](capi-crypto-architecture-kit-cryptomacapi.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) | OH_CryptoMac | MAC结构体，表示MAC上下文。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [CryptoMac_ParamType](#cryptomac_paramtype) | CryptoMac_ParamType | 定义MAC算法参数类型。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_Crypto_ErrCode OH_CryptoMac_Create(const char \*algoName, OH_CryptoMac \*\*ctx)](#oh_cryptomac_create) | 根据给定的算法名称创建MAC上下文。 |
| [OH_Crypto_ErrCode OH_CryptoMac_SetParam(OH_CryptoMac \*ctx, CryptoMac_ParamType type, const Crypto_DataBlob \*value)](#oh_cryptomac_setparam) | 设置MAC上下文的指定参数。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 该接口为必选配置接口，必须在OH_CryptoMac_Create之后、首次OH_CryptoMac_Init之前调用至少 1 次， 且可在首次OH_CryptoMac_Init之前调用多次，不得在首次OH_CryptoMac_Init之后调用。 不同OH_CryptoMac上下文可以并发使用。 |
| [OH_Crypto_ErrCode OH_CryptoMac_Init(OH_CryptoMac \*ctx, const OH_CryptoSymKey \*key)](#oh_cryptomac_init) | 使用对称密钥初始化MAC上下文。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 调用顺序：先调用OH_CryptoMac_Create创建MAC上下文，再调用OH_CryptoMac_SetParam设置MAC参数（至少 1 次）。 之后执行以下操作：先调用OH_CryptoMac_Init初始化MAC上下文（1 次），再调用OH_CryptoMac_Update更新MAC数据（0 次或多次）， 最后调用OH_CryptoMac_Final结束MAC操作（1 次）；该组操作可在OH_CryptoMac_Final后重复，以开始新的MAC操作。 全部完成后调用OH_CryptoMac_Destroy销毁MAC上下文（1 次）。 不同OH_CryptoMac上下文可以并发使用，但不得共享密钥对象。 |
| [OH_Crypto_ErrCode OH_CryptoMac_Update(OH_CryptoMac \*ctx, const Crypto_DataBlob \*in)](#oh_cryptomac_update) | 更新MAC数据。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 调用顺序：先调用OH_CryptoMac_Create创建MAC上下文，再调用OH_CryptoMac_SetParam设置MAC参数（至少 1 次）。 之后执行以下操作：先调用OH_CryptoMac_Init初始化MAC上下文（1 次），再调用OH_CryptoMac_Update更新MAC数据（0 次或多次）， 最后调用OH_CryptoMac_Final结束MAC操作（1 次）；该组操作可在OH_CryptoMac_Final后重复，以开始新的MAC操作。 全部完成后调用OH_CryptoMac_Destroy销毁MAC上下文（1 次）。 不同OH_CryptoMac上下文可以并发使用，但不得共享密钥对象。 |
| [OH_Crypto_ErrCode OH_CryptoMac_Final(OH_CryptoMac \*ctx, Crypto_DataBlob \*out)](#oh_cryptomac_final) | 结束MAC操作。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 调用顺序：先调用OH_CryptoMac_Create创建MAC上下文，再调用OH_CryptoMac_SetParam设置MAC参数（至少 1 次）。 之后执行以下操作：先调用OH_CryptoMac_Init初始化MAC上下文（1 次），再调用OH_CryptoMac_Update更新MAC数据（0 次或多次）， 最后调用OH_CryptoMac_Final结束MAC操作（1 次）；该组操作可在OH_CryptoMac_Final后重复，以开始新的MAC操作。 全部完成后调用OH_CryptoMac_Destroy销毁MAC上下文（1 次）。 不同OH_CryptoMac上下文可以并发使用，但不得共享密钥对象。 |
| [OH_Crypto_ErrCode OH_CryptoMac_GetLength(OH_CryptoMac \*ctx, uint32_t \*length)](#oh_cryptomac_getlength) | 获取MAC结果的长度。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 该接口只能在OH_CryptoMac_SetParam之后、OH_CryptoMac_Destroy之前调用。 该接口可在上下文有效期内调用 0 次或多次。 不同OH_CryptoMac上下文可以并发使用。 |
| [void OH_CryptoMac_Destroy(OH_CryptoMac \*ctx)](#oh_cryptomac_destroy) | 销毁MAC上下文。 该接口在同一上下文中不具备并发安全性。当不再需要使用该上下文时，应调用该接口释放资源，该接口仅能调用1次。调用该接口后，上下文将被销毁，不能再使用。 |

## 枚举类型说明

### CryptoMac_ParamType

```c
enum CryptoMac_ParamType
```

**描述：**

定义MAC算法参数类型。

<!--Device-enum CryptoMac_ParamType--><!--Device-enum CryptoMac_ParamType-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

| 枚举项 | 描述 |
| -- | -- |
| CRYPTO_MAC_DIGEST_NAME_STR = 0 | HMAC的消息摘要算法名称，通过[OH_CryptoMac_SetParam()](capi-crypto-mac-h.md#oh_cryptomac_setparam)设置。 取值："SHA1"、"SHA224"、"SHA256"、"SHA384"、"SHA512"、"SM3"、"MD5"。 从API版本26.0.0开始支持"SHA3-256"、"SHA3-384"、"SHA3-512"。<br>**起始版本：** 20<br><!--Device-CRYPTO_MAC_DIGEST_NAME_STR = 0--><!--Device-CRYPTO_MAC_DIGEST_NAME_STR = 0-End--> |
| CRYPTO_MAC_CIPHER_NAME_STR = 1 | CMAC的对称加密算法名称，通过[OH_CryptoMac_SetParam()](capi-crypto-mac-h.md#oh_cryptomac_setparam)设置。 取值："AES128"、"AES256"。<br>**起始版本：** 20<br><!--Device-CRYPTO_MAC_CIPHER_NAME_STR = 1--><!--Device-CRYPTO_MAC_CIPHER_NAME_STR = 1-End--> |


## 函数说明

### OH_CryptoMac_Create()

```c
OH_Crypto_ErrCode OH_CryptoMac_Create(const char *algoName, OH_CryptoMac **ctx)
```

**描述：**

根据给定的算法名称创建MAC上下文。

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_Create(const char *algoName, OH_CryptoMac **ctx)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_Create(const char *algoName, OH_CryptoMac **ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**资源释放：** [OH_CryptoMac_Destroy()](#oh_cryptomac_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*algoName | [in] MAC算法名称，不能为NULL。支持"HMAC"和"CMAC"。 |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*\*ctx | [out] 指向MAC上下文指针的指针。ctx不能为NULL，*ctx必须为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) algoName或ctx为NULL，或algoName不是"HMAC"或"CMAC"。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

**参考：**

[OH_CryptoMac_SetParam()](capi-crypto-mac-h.md#oh_cryptomac_setparam)


### OH_CryptoMac_SetParam()

```c
OH_Crypto_ErrCode OH_CryptoMac_SetParam(OH_CryptoMac *ctx, CryptoMac_ParamType type, const Crypto_DataBlob *value)
```

**描述：**

设置MAC上下文的指定参数。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 该接口为必选配置接口，必须在OH_CryptoMac_Create之后、首次OH_CryptoMac_Init之前调用至少 1 次， 且可在首次OH_CryptoMac_Init之前调用多次，不得在首次OH_CryptoMac_Init之后调用。 不同OH_CryptoMac上下文可以并发使用。

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_SetParam(OH_CryptoMac *ctx, CryptoMac_ParamType type, const Crypto_DataBlob *value)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_SetParam(OH_CryptoMac *ctx, CryptoMac_ParamType type, const Crypto_DataBlob *value)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC上下文。不能为NULL。 |
| [CryptoMac_ParamType](capi-crypto-mac-h.md#cryptomac_paramtype) type | [in] MAC参数类型。 |
| [const Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*value | [in] 参数值。本接口会对value中的数据进行深拷贝，调用者在接口返回后可立即释放value。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx、value或value->data为NULL，type对当前MAC算法无效，或摘要/加密算法名称不支持。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 参数拷贝内存分配失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

**参考：**

[OH_CryptoMac_Init()](capi-crypto-mac-h.md#oh_cryptomac_init)


### OH_CryptoMac_Init()

```c
OH_Crypto_ErrCode OH_CryptoMac_Init(OH_CryptoMac *ctx, const OH_CryptoSymKey *key)
```

**描述：**

使用对称密钥初始化MAC上下文。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 调用顺序：先调用OH_CryptoMac_Create创建MAC上下文，再调用OH_CryptoMac_SetParam设置MAC参数（至少 1 次）。 之后执行以下操作：先调用OH_CryptoMac_Init初始化MAC上下文（1 次），再调用OH_CryptoMac_Update更新MAC数据（0 次或多次）， 最后调用OH_CryptoMac_Final结束MAC操作（1 次）；该组操作可在OH_CryptoMac_Final后重复，以开始新的MAC操作。 全部完成后调用OH_CryptoMac_Destroy销毁MAC上下文（1 次）。 不同OH_CryptoMac上下文可以并发使用，但不得共享密钥对象。

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_Init(OH_CryptoMac *ctx, const OH_CryptoSymKey *key)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_Init(OH_CryptoMac *ctx, const OH_CryptoSymKey *key)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC上下文。不能为NULL。 |
| [const OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md) \*key | [in] 对称密钥。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx或key为NULL。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) MAC初始化失败。可能的原因：密钥长度与算法不匹配（例如CMAC使用AES-128需要16字节密钥）。</li> </ul> |

**参考：**

[OH_CryptoMac_Update()](capi-crypto-mac-h.md#oh_cryptomac_update)


### OH_CryptoMac_Update()

```c
OH_Crypto_ErrCode OH_CryptoMac_Update(OH_CryptoMac *ctx, const Crypto_DataBlob *in)
```

**描述：**

更新MAC数据。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 调用顺序：先调用OH_CryptoMac_Create创建MAC上下文，再调用OH_CryptoMac_SetParam设置MAC参数（至少 1 次）。 之后执行以下操作：先调用OH_CryptoMac_Init初始化MAC上下文（1 次），再调用OH_CryptoMac_Update更新MAC数据（0 次或多次）， 最后调用OH_CryptoMac_Final结束MAC操作（1 次）；该组操作可在OH_CryptoMac_Final后重复，以开始新的MAC操作。 全部完成后调用OH_CryptoMac_Destroy销毁MAC上下文（1 次）。 不同OH_CryptoMac上下文可以并发使用，但不得共享密钥对象。

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_Update(OH_CryptoMac *ctx, const Crypto_DataBlob *in)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_Update(OH_CryptoMac *ctx, const Crypto_DataBlob *in)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC上下文。不能为NULL。 |
| [const Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | [in] 待更新的数据。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx或in为NULL。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) MAC更新失败。</li> </ul> |

**参考：**

[OH_CryptoMac_Final()](capi-crypto-mac-h.md#oh_cryptomac_final)


### OH_CryptoMac_Final()

```c
OH_Crypto_ErrCode OH_CryptoMac_Final(OH_CryptoMac *ctx, Crypto_DataBlob *out)
```

**描述：**

结束MAC操作。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 调用顺序：先调用OH_CryptoMac_Create创建MAC上下文，再调用OH_CryptoMac_SetParam设置MAC参数（至少 1 次）。 之后执行以下操作：先调用OH_CryptoMac_Init初始化MAC上下文（1 次），再调用OH_CryptoMac_Update更新MAC数据（0 次或多次）， 最后调用OH_CryptoMac_Final结束MAC操作（1 次）；该组操作可在OH_CryptoMac_Final后重复，以开始新的MAC操作。 全部完成后调用OH_CryptoMac_Destroy销毁MAC上下文（1 次）。 不同OH_CryptoMac上下文可以并发使用，但不得共享密钥对象。

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_Final(OH_CryptoMac *ctx, Crypto_DataBlob *out)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_Final(OH_CryptoMac *ctx, Crypto_DataBlob *out)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**资源释放：** [OH_Crypto_FreeDataBlob()](capi-crypto-common-h.md#oh_crypto_freedatablob)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC上下文。不能为NULL。 |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | [out] 指向用于存储MAC结果的Crypto_DataBlob结构体的指针。不能为NULL。调用前需将out初始化为{0}，不要预分配out->data内存。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx或out为NULL。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) MAC完成操作失败。</li> </ul> |

### OH_CryptoMac_GetLength()

```c
OH_Crypto_ErrCode OH_CryptoMac_GetLength(OH_CryptoMac *ctx, uint32_t *length)
```

**描述：**

获取MAC结果的长度。 该接口在同一上下文中不具备并发安全性。调用方必须将同一OH_CryptoMac上下文上的调用串行化。 该接口只能在OH_CryptoMac_SetParam之后、OH_CryptoMac_Destroy之前调用。 该接口可在上下文有效期内调用 0 次或多次。 不同OH_CryptoMac上下文可以并发使用。

<!--Device-OH_Crypto_ErrCode OH_CryptoMac_GetLength(OH_CryptoMac *ctx, uint32_t *length)--><!--Device-OH_Crypto_ErrCode OH_CryptoMac_GetLength(OH_CryptoMac *ctx, uint32_t *length)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC上下文。不能为NULL。 |
| uint32_t \*length | [out] 指向uint32_t变量的指针，用于接收MAC结果的字节长度。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | <ul> <li>[CRYPTO_SUCCESS](capi-crypto-common-h.md#oh_crypto_errcode) 操作成功。</li> <li>[CRYPTO_PARAMETER_CHECK_FAILED](capi-crypto-common-h.md#oh_crypto_errcode) ctx或length为NULL。</li> <li>[CRYPTO_NOT_SUPPORTED](capi-crypto-common-h.md#oh_crypto_errcode) 不支持的操作或算法。</li> <li>[CRYPTO_MEMORY_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 内存操作失败。</li> <li>[CRYPTO_OPERTION_ERROR](capi-crypto-common-h.md#oh_crypto_errcode) 密码操作失败。</li> </ul> |

### OH_CryptoMac_Destroy()

```c
void OH_CryptoMac_Destroy(OH_CryptoMac *ctx)
```

**描述：**

销毁MAC上下文。 该接口在同一上下文中不具备并发安全性。当不再需要使用该上下文时，应调用该接口释放资源，该接口仅能调用1次。调用该接口后，上下文将被销毁，不能再使用。

<!--Device-void OH_CryptoMac_Destroy(OH_CryptoMac *ctx)--><!--Device-void OH_CryptoMac_Destroy(OH_CryptoMac *ctx)-End-->

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md) \*ctx | [in] MAC上下文。 |


