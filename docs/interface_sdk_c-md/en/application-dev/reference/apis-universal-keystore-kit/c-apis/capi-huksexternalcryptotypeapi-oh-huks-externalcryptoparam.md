# OH_Huks_ExternalCryptoParam

```c
typedef struct OH_Huks_ExternalCryptoParam {...} OH_Huks_ExternalCryptoParam
```

## Overview

Defines a single parameter in a parameter set.

<!--Device-struct OH_Huks_ExternalCryptoParam {...}--><!--Device-struct OH_Huks_ExternalCryptoParam {...}-End-->

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Since**: 22

**Related module**: [HuksExternalCryptoTypeApi](capi-universal-keystore-kit-huksexternalcryptotypeapi.md)

**Header file**: [native_huks_external_crypto_type.h](capi-native-huks-external-crypto-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t tag | Tag value.<br>**Since**: 22<br><!--Device-uint32_t tag--><!--Device-uint32_t tag-End--> |
| #pragma clang diagnostic push<br>#pragma clang diagnostic ignored "-Wc11-extensions"<br>#pragma GCC diagnostic push<br>#pragma GCC diagnostic ignored "-Wpedantic"<br>    /\*\*<br>     \* @brief Tag Content.<br>     \*<br>     \* @since 22<br>     \*/<br>    union {<br>        /\*\*<br>         \* @brief Parameter of the Boolean type.<br>         \*<br>         \* @since 22<br>         \*/<br>        bool boolParam;<br>        /\*\*<br>         \* @brief Parameter of the int32_t type.<br>         \*<br>         \* @since 22<br>         \*/<br>        int32_t int32Param;<br>        /\*\*<br>         \* @brief Parameter of the uint32_t type.<br>         \*<br>         \* @since 22<br>         \*/<br>        uint32_t uint32Param;<br>        /\*\*<br>         \* @brief Parameter of the uint64_t type.<br>         \*<br>         \* @since 22<br>         \*/<br>        uint64_t uint64Param;<br>        /\*\*<br>         \* @brief Parameter of the struct OH_Huks_Blob type.<br>         \*<br>         \* @since 22<br>         \*/<br>        struct OH_Huks_Blob blob;<br>    } | <!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** * @brief Tag Content. * * @since 22 */ union { /** * @brief Parameter of the Boolean type. * * @since 22 */ bool boolParam; /** * @brief Parameter of the int32_t type. * * @since 22 */ int32_t int32Param; /** * @brief Parameter of the uint32_t type. * * @since 22 */ uint32_t uint32Param; /** * @brief Parameter of the uint64_t type. * * @since 22 */ uint64_t uint64Param; /** * @brief Parameter of the struct OH_Huks_Blob type. * * @since 22 */ struct OH_Huks_Blob blob; }--><!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** * @brief Tag Content. * * @since 22 */ union { /** * @brief Parameter of the Boolean type. * * @since 22 */ bool boolParam; /** * @brief Parameter of the int32_t type. * * @since 22 */ int32_t int32Param; /** * @brief Parameter of the uint32_t type. * * @since 22 */ uint32_t uint32Param; /** * @brief Parameter of the uint64_t type. * * @since 22 */ uint64_t uint64Param; /** * @brief Parameter of the struct OH_Huks_Blob type. * * @since 22 */ struct OH_Huks_Blob blob; }-End--> |
| #pragma clang diagnostic pop<br>#pragma GCC diagnostic pop | <!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop--><!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop-End--> |


