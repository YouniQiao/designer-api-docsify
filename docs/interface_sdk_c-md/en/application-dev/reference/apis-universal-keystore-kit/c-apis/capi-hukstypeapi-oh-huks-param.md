# OH_Huks_Param

```c
typedef struct OH_Huks_Param {...} OH_Huks_Param
```

## Overview

Defines the types of the parameters in a parameter set.

<!--Device-struct OH_Huks_Param {...}--><!--Device-struct OH_Huks_Param {...}-End-->

**System capability**: SystemCapability.Security.Huks.Core

**Since**: 9

**Related module**: [HuksTypeApi](capi-universal-keystore-kit-hukstypeapi.md)

**Header file**: [native_huks_type.h](capi-native-huks-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t tag | Tag value.<br>**Since**: 9<br><!--Device-uint32_t tag--><!--Device-uint32_t tag-End--> |
| #pragma clang diagnostic push<br>#pragma clang diagnostic ignored "-Wc11-extensions"<br>#pragma GCC diagnostic push<br>#pragma GCC diagnostic ignored "-Wpedantic"<br>    /\*\*<br>     \* @brief Tag content.<br>     \*<br>     \* @since 9<br>     \*/<br>    union {<br>        /\*\*<br>         \* @brief Parameter of the Boolean type.<br>         \*<br>         \* @since 9<br>         \*/<br>        bool boolParam;<br>        /\*\*<br>         \* @brief Parameter of the int32_t type.<br>         \*<br>         \* @since 9<br>         \*/<br>        int32_t int32Param;<br>        /\*\*<br>         \* @brief Parameter of the uint32_t type.<br>         \*<br>         \* @since 9<br>         \*/<br>        uint32_t uint32Param;<br>        /\*\*<br>         \* @brief Parameter of the uint64_t type.<br>         \*<br>         \* @since 9<br>         \*/<br>        uint64_t uint64Param;<br>        /\*\*<br>         \* @brief Parameter of the OH_Huks_Blob type.<br>         \*<br>         \* @since 9<br>         \*/<br>        struct OH_Huks_Blob blob;<br>    } | <!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** * @brief Tag content. * * @since 9 */ union { /** * @brief Parameter of the Boolean type. * * @since 9 */ bool boolParam; /** * @brief Parameter of the int32_t type. * * @since 9 */ int32_t int32Param; /** * @brief Parameter of the uint32_t type. * * @since 9 */ uint32_t uint32Param; /** * @brief Parameter of the uint64_t type. * * @since 9 */ uint64_t uint64Param; /** * @brief Parameter of the OH_Huks_Blob type. * * @since 9 */ struct OH_Huks_Blob blob; }--><!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** * @brief Tag content. * * @since 9 */ union { /** * @brief Parameter of the Boolean type. * * @since 9 */ bool boolParam; /** * @brief Parameter of the int32_t type. * * @since 9 */ int32_t int32Param; /** * @brief Parameter of the uint32_t type. * * @since 9 */ uint32_t uint32Param; /** * @brief Parameter of the uint64_t type. * * @since 9 */ uint64_t uint64Param; /** * @brief Parameter of the OH_Huks_Blob type. * * @since 9 */ struct OH_Huks_Blob blob; }-End--> |
| #pragma clang diagnostic pop<br>#pragma GCC diagnostic pop | <!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop--><!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop-End--> |


