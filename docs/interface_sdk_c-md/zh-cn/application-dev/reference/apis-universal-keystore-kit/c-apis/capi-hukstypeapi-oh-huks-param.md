# OH_Huks_Param

```c
typedef struct OH_Huks_Param {...} OH_Huks_Param
```

## 概述

定义参数集中的参数结构体类型。

<!--Device-struct OH_Huks_Param {...}--><!--Device-struct OH_Huks_Param {...}-End-->

**系统能力：** SystemCapability.Security.Huks.Core

**起始版本：** 9

**相关模块：** [HuksTypeApi](capi-universal-keystore-kit-hukstypeapi.md)

**所在头文件：** [native_huks_type.h](capi-native-huks-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t tag | 标签值。<br>**起始版本：** 9<br><!--Device-uint32_t tag--><!--Device-uint32_t tag-End--> |
| #pragma clang diagnostic push<br>#pragma clang diagnostic ignored "-Wc11-extensions"<br>#pragma GCC diagnostic push<br>#pragma GCC diagnostic ignored "-Wpedantic"<br>    /\*\*<br>     \* @brief 标签内容。<br>     \*<br>     \* @since 9<br>     \*/<br>    union {<br>        /\*\*<br>         \* @brief bool型参数。<br>         \*<br>         \* @since 9<br>         \*/<br>        bool boolParam;<br>        /\*\*<br>         \* @brief int32_t型参数。<br>         \*<br>         \* @since 9<br>         \*/<br>        int32_t int32Param;<br>        /\*\*<br>         \* @brief uint32_t型参数。<br>         \*<br>         \* @since 9<br>         \*/<br>        uint32_t uint32Param;<br>        /\*\*<br>         \* @brief uint64_t型参数。<br>         \*<br>         \* @since 9<br>         \*/<br>        uint64_t uint64Param;<br>        /\*\*<br>         \* @brief OH_Huks_Blob型参数。<br>         \*<br>         \* @since 9<br>         \*/<br>        struct OH_Huks_Blob blob;<br>    } | <!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** * @brief 标签内容。 * * @since 9 */ union { /** * @brief bool型参数。 * * @since 9 */ bool boolParam; /** * @brief int32_t型参数。 * * @since 9 */ int32_t int32Param; /** * @brief uint32_t型参数。 * * @since 9 */ uint32_t uint32Param; /** * @brief uint64_t型参数。 * * @since 9 */ uint64_t uint64Param; /** * @brief OH_Huks_Blob型参数。 * * @since 9 */ struct OH_Huks_Blob blob; }--><!--Device-#pragma clang diagnostic push #pragma clang diagnostic ignored "-Wc11-extensions" #pragma GCC diagnostic push #pragma GCC diagnostic ignored "-Wpedantic" /** * @brief 标签内容。 * * @since 9 */ union { /** * @brief bool型参数。 * * @since 9 */ bool boolParam; /** * @brief int32_t型参数。 * * @since 9 */ int32_t int32Param; /** * @brief uint32_t型参数。 * * @since 9 */ uint32_t uint32Param; /** * @brief uint64_t型参数。 * * @since 9 */ uint64_t uint64Param; /** * @brief OH_Huks_Blob型参数。 * * @since 9 */ struct OH_Huks_Blob blob; }-End--> |
| #pragma clang diagnostic pop<br>#pragma GCC diagnostic pop | <!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop--><!--Device-#pragma clang diagnostic pop #pragma GCC diagnostic pop-End--> |


