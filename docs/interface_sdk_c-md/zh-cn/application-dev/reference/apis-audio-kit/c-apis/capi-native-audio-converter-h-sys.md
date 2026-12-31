# native_audio_converter.h（系统接口）

## 概述

声明输入音频格式、输出音频格式底层数据结构和格式转换接口。

**库：** libohaudiosuite.so

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**相关模块：** [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AudioSuite_ConverterFormatEx（系统接口）](capi-ohaudiosuite-oh-audiosuite-converterformatex-sys.md) | OH_AudioSuite_ConverterFormatEx | 定义音频转换器的扩展格式信息结构体。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_ConverterInputInfo（系统接口）](capi-ohaudiosuite-oh-audiosuite-converterinputinfo-sys.md) | OH_AudioSuite_ConverterInputInfo | 定义音频转换器输入数据结构体。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_ConverterOutputInfo（系统接口）](capi-ohaudiosuite-oh-audiosuite-converteroutputinfo-sys.md) | OH_AudioSuite_ConverterOutputInfo | 定义用于接收音频转换结果的输出数据结构体，该结构体用于接收以直接处理模式完成格式转换后的音频数据。 直接处理模式指通过直接传入输入数据（非回调模式）进行转换的处理方式。<br>**系统接口：** 此接口为系统接口。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx \*inputFormat, const OH_AudioSuite_ConverterFormatEx \*outputFormat, OH_AudioConverter \*\*outOwnedConverter)（系统接口）](#oh_audiosuite_convertercreateex) | 创建支持扩展格式的音频转换器。该转换器支持不设置数据读取回调函数，直接传入数据进行处理。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter \*converter, uint32_t \*inputMinSize, uint32_t \*outputMinSize)（系统接口）](#oh_audiosuite_convertergetmininoutsizes) | 计算所需的最小输入字节数以及与之对应的输出字节数，以确保输出为整数个采样点。<br> 最小输入字节数由创建转换器时设置的输入、输出格式共同决定，与两者的采样率之比、通道数和位深均相关。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter \*converter, const OH_AudioSuite_ConverterInputInfo \*inData, OH_AudioSuite_ConverterOutputInfo \*outData)（系统接口）](#oh_audiosuite_converterdirectprocess) | 执行音频格式转换，输入数据由调用者直接传入。<br> 该接口处理由调用者直接传入的输入数据，每次调用最多可输入1000毫秒的音频数据。 同一转换器实例同一时刻只能选用一种数据传入方式： 通过[OH_AudioConverter_SetInputCallback()](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback)设置输入回调，或通过本接口传入数据。 输入与输出采样率不同时，首次调用，以及每次调用[OH_AudioSuite_ConverterFlush()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterflush)之后的首次调用， 输出数据前都会填充一段静音数据；采样率相同时不填充。 所填充静音数据的字节数可通过[OH_AudioSuite_ConverterGetDelaySize()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetdelaysize)获取。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter \*converter, uint32_t \*delaySize)（系统接口）](#oh_audiosuite_convertergetdelaysize) | 获取采样率转换时首次输出数据前面所填充的静音数据字节数。<br> 需在[OH_AudioSuite_ConverterDirectProcess()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterdirectprocess)产生静音填充之后调用，否则返回0。 调用[OH_AudioSuite_ConverterFlush()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterflush)后，静音填充会重新产生。 输入与输出采样率相同时返回0。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter \*converter)（系统接口）](#oh_audiosuite_converterflush) | 清空音频转换器内部的缓冲区与处理状态。<br> 当音频数据不连续（例如快进、快退）时，或在某个音频流尚未处理完成就重新开始新的音频流时， 需调用本接口，使转换器恢复至初始状态。 调用后转换器可直接接收新的音频数据进行转换，无需销毁并重建。<br>**系统接口：** 此接口为系统接口。 |

## 函数说明

### OH_AudioSuite_ConverterCreateEx()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx *inputFormat, const OH_AudioSuite_ConverterFormatEx *outputFormat, OH_AudioConverter **outOwnedConverter)
```

**描述：**

创建支持扩展格式的音频转换器。该转换器支持不设置数据读取回调函数，直接传入数据进行处理。

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx *inputFormat, const OH_AudioSuite_ConverterFormatEx *outputFormat, OH_AudioConverter **outOwnedConverter)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx *inputFormat, const OH_AudioSuite_ConverterFormatEx *outputFormat, OH_AudioConverter **outOwnedConverter)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**资源释放：** [OH_AudioConverter_Destroy()](capi-native-audio-converter-h.md#oh_audioconverter_destroy)

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_AudioSuite_ConverterFormatEx](capi-ohaudiosuite-oh-audiosuite-converterformatex-sys.md) \*inputFormat | [in] 指向输入音频格式的指针。不可为NULL，且调用者须保证其在本次调用返回前始终有效。 |
| [const OH_AudioSuite_ConverterFormatEx](capi-ohaudiosuite-oh-audiosuite-converterformatex-sys.md) \*outputFormat | [in] 指向输出音频格式的指针。不可为NULL，且调用者须保证其在本次调用返回前始终有效。 |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*\*outOwnedConverter | [out] 用于接收所创建的音频转换器实例的指针。该实例的所有权归调用者，须调用 [OH_AudioConverter_Destroy()](capi-native-audio-converter-h.md#oh_audioconverter_destroy)将其释放。该指针参数不可为NULL，且无需预先初始化。调用失败时，不会向该参数写入任何内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) 执行成功。</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) 参数无效，可能原因如下：<br>1. inputFormat为NULL。<br>2. outputFormat为NULL。<br>3. outOwnedConverter为NULL。</li> <li>[AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT](capi-native-audio-converter-h.md#oh_audioconverter_result) inputFormat/outputFormat中的音频格式不支持。</li> <li>[AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED](capi-native-audio-converter-h.md#oh_audioconverter_result) 内存分配失败。</li> </ul> |

### OH_AudioSuite_ConverterGetMinInOutSizes()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter *converter, uint32_t *inputMinSize, uint32_t *outputMinSize)
```

**描述：**

计算所需的最小输入字节数以及与之对应的输出字节数，以确保输出为整数个采样点。<br> 最小输入字节数由创建转换器时设置的输入、输出格式共同决定，与两者的采样率之比、通道数和位深均相关。

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter *converter, uint32_t *inputMinSize, uint32_t *outputMinSize)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter *converter, uint32_t *inputMinSize, uint32_t *outputMinSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*converter | [in] 由[OH_AudioSuite_ConverterCreateEx()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertercreateex)或[OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create)创建的转换器实例。 不可为NULL，调用期间必须保持有效。 |
| uint32_t \*inputMinSize | [out] 返回最小输入字节数，单位为字节（Byte）。 inputMinSize不可为NULL，inputMinSize指向的变量无需初始化；调用失败时不会写入内容。 |
| uint32_t \*outputMinSize | [out] 返回对应最小输出字节数，单位为字节（Byte）。 outputMinSize不可为NULL，outputMinSize指向的变量无需初始化；调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) 执行成功。</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) 参数无效，可能原因如下：<br>1. converter为NULL。<br>2. inputMinSize为NULL。<br>3. outputMinSize为NULL。</li> </ul> |

### OH_AudioSuite_ConverterDirectProcess()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter *converter, const OH_AudioSuite_ConverterInputInfo *inData, OH_AudioSuite_ConverterOutputInfo *outData)
```

**描述：**

执行音频格式转换，输入数据由调用者直接传入。<br> 该接口处理由调用者直接传入的输入数据，每次调用最多可输入1000毫秒的音频数据。 同一转换器实例同一时刻只能选用一种数据传入方式： 通过[OH_AudioConverter_SetInputCallback()](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback)设置输入回调，或通过本接口传入数据。 输入与输出采样率不同时，首次调用，以及每次调用[OH_AudioSuite_ConverterFlush()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterflush)之后的首次调用， 输出数据前都会填充一段静音数据；采样率相同时不填充。 所填充静音数据的字节数可通过[OH_AudioSuite_ConverterGetDelaySize()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetdelaysize)获取。

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter *converter, const OH_AudioSuite_ConverterInputInfo *inData, OH_AudioSuite_ConverterOutputInfo *outData)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter *converter, const OH_AudioSuite_ConverterInputInfo *inData, OH_AudioSuite_ConverterOutputInfo *outData)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*converter | [in] 由[OH_AudioSuite_ConverterCreateEx()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertercreateex)或[OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create)创建的转换器实例。 不可为NULL，调用期间必须保持有效。 |
| [const OH_AudioSuite_ConverterInputInfo](capi-ohaudiosuite-oh-audiosuite-converterinputinfo-sys.md) \*inData | [in] 输入音频数据描述符指针。该参数不可为NULL，且在本次调用期间必须保持有效。 inData->size为输入字节数，必须是[OH_AudioSuite_ConverterGetMinInOutSizes()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetmininoutsizes)返回的最小输入字节数的整数倍。 |
| [OH_AudioSuite_ConverterOutputInfo](capi-ohaudiosuite-oh-audiosuite-converteroutputinfo-sys.md) \*outData | [in,out] 输出音频数据描述符的指针。该参数不可为NULL，且在本次调用期间必须保持有效。 <br>调用者须分配输出缓冲区，并设置outData->data与outData->size。 若inData->size为最小输入字节数的k倍，则outData->size不得小于最小输出字节数的k倍， 最小输入字节数与最小输出字节数由[OH_AudioSuite_ConverterGetMinInOutSizes()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetmininoutsizes)获取。 <br>转换结果写入outData->data，实际写入的字节数通过outData->writeSize回传。 <br>调用失败时，不会向outData->data写入任何内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) 执行成功。</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) 参数无效，可能原因如下：<br>1. converter为NULL。<br>2. inData为NULL。<br>3. inData->data为NULL。<br>4. inData->size为0。<br>5. inData->size不是[OH_AudioSuite_ConverterGetMinInOutSizes()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetmininoutsizes)返回的最小输入字节数的整数倍。<br>6. inData->size对应的音频时长超过1000毫秒。<br>7. outData为NULL。<br>8. outData->data为NULL。</li> <li>[AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-converter-h.md#oh_audioconverter_result) 已通过[OH_AudioConverter_SetInputCallback()](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback)设置回调。</li> <li>[AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL](capi-native-audio-converter-h.md#oh_audioconverter_result) 输出缓冲区不足。</li> <li>[AUDIOCONVERTER_ERROR_SYSTEM](capi-native-audio-converter-h.md#oh_audioconverter_result) 系统内部错误。</li> </ul> |

### OH_AudioSuite_ConverterGetDelaySize()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter *converter, uint32_t *delaySize)
```

**描述：**

获取采样率转换时首次输出数据前面所填充的静音数据字节数。<br> 需在[OH_AudioSuite_ConverterDirectProcess()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterdirectprocess)产生静音填充之后调用，否则返回0。 调用[OH_AudioSuite_ConverterFlush()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterflush)后，静音填充会重新产生。 输入与输出采样率相同时返回0。

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter *converter, uint32_t *delaySize)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter *converter, uint32_t *delaySize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*converter | [in] 由[OH_AudioSuite_ConverterCreateEx()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertercreateex)或[OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create)创建的转换器实例。 不可为NULL，调用期间必须保持有效。 |
| uint32_t \*delaySize | [out] 返回首次输出数据前面填充的静音数据字节数，单位为字节（Byte）。 不可为NULL，无需初始化；调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) 执行成功。</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) 参数无效，可能原因如下：<br>1. converter为NULL。<br>2. delaySize为NULL。</li> </ul> |

### OH_AudioSuite_ConverterFlush()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter *converter)
```

**描述：**

清空音频转换器内部的缓冲区与处理状态。<br> 当音频数据不连续（例如快进、快退）时，或在某个音频流尚未处理完成就重新开始新的音频流时， 需调用本接口，使转换器恢复至初始状态。 调用后转换器可直接接收新的音频数据进行转换，无需销毁并重建。

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter *converter)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter *converter)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*converter | [in] 由[OH_AudioSuite_ConverterCreateEx()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertercreateex)或[OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create)创建的转换器实例。 不可为NULL，调用期间必须保持有效。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) 执行成功。</li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) 参数无效，converter为NULL。</li> </ul> |


