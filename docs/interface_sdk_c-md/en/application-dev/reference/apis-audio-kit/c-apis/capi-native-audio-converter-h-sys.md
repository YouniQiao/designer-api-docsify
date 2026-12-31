# native_audio_converter.h(System API)

## Overview

Declare underlying data structure.

**Library**: libohaudiosuite.so

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioSuite_ConverterFormatEx(System API)](capi-ohaudiosuite-oh-audiosuite-converterformatex-sys.md) | OH_AudioSuite_ConverterFormatEx | Defines the extended format information of the audio converter.<br>**System API:** This is a system API. |
| [OH_AudioSuite_ConverterInputInfo(System API)](capi-ohaudiosuite-oh-audiosuite-converterinputinfo-sys.md) | OH_AudioSuite_ConverterInputInfo | Defines the input data struct of the audio converter.<br>**System API:** This is a system API. |
| [OH_AudioSuite_ConverterOutputInfo(System API)](capi-ohaudiosuite-oh-audiosuite-converteroutputinfo-sys.md) | OH_AudioSuite_ConverterOutputInfo | Defines the output data structure for receiving audio conversion results. This structure is used to receive audio data after format conversion in direct processing mode. The direct processing mode refers to the processing mode in which the input data is transferred directly(not in callback mode).<br>**System API:** This is a system API. |

### Functions

| Name | Description |
| -- | -- |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx \*inputFormat, const OH_AudioSuite_ConverterFormatEx \*outputFormat, OH_AudioConverter \*\*outOwnedConverter)(System API)](#oh_audiosuite_convertercreateex) | Create an audio converter that supports extended formats. The converter can directly transfer data for processing without setting the data read callback function.<br>**System API:** This is a system API. |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter \*converter, uint32_t \*inputMinSize, uint32_t \*outputMinSize)(System API)](#oh_audiosuite_convertergetmininoutsizes) | Calculate the minimum number of input bytes and the corresponding number of output bytes required to ensure that the output is an integer number of samples. The minimum number of input bytes is determined by the input and output formats set when the converter is created, and is related to the ratio of the sampling rate, number of channels, and bit depth.<br>**System API:** This is a system API. |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter \*converter, const OH_AudioSuite_ConverterInputInfo \*inData, OH_AudioSuite_ConverterOutputInfo \*outData)(System API)](#oh_audiosuite_converterdirectprocess) | Converts the audio format. The input data is directly transferred by the caller. This interface processes the input data directly transferred by the caller. A maximum of 1000 ms audio data can be input each time the interface is invoked. Only one data transfer mode can be selected for the same converter instance at a time: setting the input callback through [OH_AudioConverter_SetInputCallback()](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback) or transferring data through this interface. When the input sampling rate is different from the output sampling rate, the first call and the first call after each call [OH_AudioSuite_ConverterFlush()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterflush) are filled with silence data before the output data. If the sampling rates are the same, no padding is required. The number of bytes filled with silence data can be obtained through [OH_AudioSuite_ConverterGetDelaySize()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetdelaysize).<br>**System API:** This is a system API. |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter \*converter, uint32_t \*delaySize)(System API)](#oh_audiosuite_convertergetdelaysize) | Gets the number of bytes of mute data padded before the first output data during sampling rate conversion. This function must be called after [OH_AudioSuite_ConverterDirectProcess()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterdirectprocess) generates mute padding. Otherwise, 0 is returned. When [OH_AudioSuite_ConverterFlush()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterflush) is called, the mute fill is re-created. Returns 0 when the input and output sampling rates are the same.<br>**System API:** This is a system API. |
| [OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter \*converter)(System API)](#oh_audiosuite_converterflush) | Clears the internal buffer and processing status of the audio converter. When the audio data is discontinuous( for example, fast-forward or rewind) or a new audio stream is restarted before an audio stream is processed, you need to call this API to restore the converter to the initial state. The post-call converter can directly receive new audio data for conversion without destroying and rebuilding.<br>**System API:** This is a system API. |

## Function description

### OH_AudioSuite_ConverterCreateEx()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx *inputFormat, const OH_AudioSuite_ConverterFormatEx *outputFormat, OH_AudioConverter **outOwnedConverter)
```

**Description**

Create an audio converter that supports extended formats. The converter can directly transfer data for processing without setting the data read callback function.

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx *inputFormat, const OH_AudioSuite_ConverterFormatEx *outputFormat, OH_AudioConverter **outOwnedConverter)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterCreateEx(const OH_AudioSuite_ConverterFormatEx *inputFormat, const OH_AudioSuite_ConverterFormatEx *outputFormat, OH_AudioConverter **outOwnedConverter)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**Resource release**: [OH_AudioConverter_Destroy()](capi-native-audio-converter-h.md#oh_audioconverter_destroy)

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_AudioSuite_ConverterFormatEx](capi-ohaudiosuite-oh-audiosuite-converterformatex-sys.md) \*inputFormat | [in] Pointer to the input audio format. The value cannot be NULL, and the caller must ensure that the value is valid until the current call returns. |
| [const OH_AudioSuite_ConverterFormatEx](capi-ohaudiosuite-oh-audiosuite-converterformatex-sys.md) \*outputFormat | [in] Pointer to the output audio format. The value cannot be NULL, and the caller must ensure that the value is valid until the current call returns. |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*\*outOwnedConverter | [out] Pointer to the created audio converter instance. The instance is owned by the caller and must be released by calling [OH_AudioConverter_Destroy()](capi-native-audio-converter-h.md#oh_audioconverter_destroy). This pointer parameter cannot be NULL and does not need to be initialized in advance. When the call fails, nothing is written to the parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) Execution succeeded. </li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) Permission verification failed because a non-system application uses the system API. </li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) The parameter is invalid. The possible causes are as follows: <br>1. The value of inputFormat is NULL. <br>2. The value of outputFormat is NULL. <br>3. outOwnedConverter is NULL. </li> <li>[AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT](capi-native-audio-converter-h.md#oh_audioconverter_result) The audio format in inputFormat/outputFormat is not supported. </li> <li>[AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED](capi-native-audio-converter-h.md#oh_audioconverter_result) Memory allocation failed. </li> </ul> |

### OH_AudioSuite_ConverterGetMinInOutSizes()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter *converter, uint32_t *inputMinSize, uint32_t *outputMinSize)
```

**Description**

Calculate the minimum number of input bytes and the corresponding number of output bytes required to ensure that the output is an integer number of samples. The minimum number of input bytes is determined by the input and output formats set when the converter is created, and is related to the ratio of the sampling rate, number of channels, and bit depth.

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter *converter, uint32_t *inputMinSize, uint32_t *outputMinSize)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterGetMinInOutSizes(OH_AudioConverter *converter, uint32_t *inputMinSize, uint32_t *outputMinSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*converter | [in] Converter instance created by [OH_AudioSuite_ConverterCreateEx()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertercreateex) or [OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create). Cannot be NULL and must remain valid for the duration of the call. |
| uint32_t \*inputMinSize | [out] Returns the minimum number of input bytes, in bytes. The value of inputMinSize cannot be NULL. The variable pointed to by inputMinSize does not need to be initialized. No content is written when the call fails. |
| uint32_t \*outputMinSize | [out] Returns the minimum number of output bytes. The unit is byte. The value of outputMinSize cannot be NULL. The variable pointed to by outputMinSize does not need to be initialized. No content is written when the call fails. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) Execution succeeded. </li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) Permission verification failed because a non-system application uses the system API. </li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) The parameter is invalid. The possible causes are as follows: <br>1. The converter is NULL. <br>2. The value of inputMinSize is NULL. <br>3. The value of outputMinSize is NULL. </li> </ul> |

### OH_AudioSuite_ConverterDirectProcess()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter *converter, const OH_AudioSuite_ConverterInputInfo *inData, OH_AudioSuite_ConverterOutputInfo *outData)
```

**Description**

Converts the audio format. The input data is directly transferred by the caller. This interface processes the input data directly transferred by the caller. A maximum of 1000 ms audio data can be input each time the interface is invoked. Only one data transfer mode can be selected for the same converter instance at a time: setting the input callback through [OH_AudioConverter_SetInputCallback()](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback) or transferring data through this interface. When the input sampling rate is different from the output sampling rate, the first call and the first call after each call [OH_AudioSuite_ConverterFlush()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterflush) are filled with silence data before the output data. If the sampling rates are the same, no padding is required. The number of bytes filled with silence data can be obtained through [OH_AudioSuite_ConverterGetDelaySize()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetdelaysize).

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter *converter, const OH_AudioSuite_ConverterInputInfo *inData, OH_AudioSuite_ConverterOutputInfo *outData)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterDirectProcess(OH_AudioConverter *converter, const OH_AudioSuite_ConverterInputInfo *inData, OH_AudioSuite_ConverterOutputInfo *outData)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*converter | [in] Converter instance created by [OH_AudioSuite_ConverterCreateEx()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertercreateex) or [OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create). Cannot be NULL and must remain valid for the duration of the call. |
| [const OH_AudioSuite_ConverterInputInfo](capi-ohaudiosuite-oh-audiosuite-converterinputinfo-sys.md) \*inData | [in] Pointer to the input audio data descriptor. The parameter cannot be null and must remain valid for the duration of this call. inData->size indicates the number of input bytes, which must be an integer multiple of the minimum number of input bytes returned by [OH_AudioSuite_ConverterGetMinInOutSizes()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetmininoutsizes). |
| [OH_AudioSuite_ConverterOutputInfo](capi-ohaudiosuite-oh-audiosuite-converteroutputinfo-sys.md) \*outData | [in,out] Pointer to the output audio data descriptor. The parameter cannot be null and must remain valid for the duration of this call. <br>The caller must allocate the output buffer and set outData->data and outData->size. If inData->size is k times the minimum number of input bytes, outData->size cannot be less than k times the minimum number of output bytes, the minimum number of input bytes and the minimum number of output bytes are obtained from [OH_AudioSuite_ConverterGetMinInOutSizes()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetmininoutsizes). <br>The conversion result is written to outData->data. The number of written bytes is returned through outData->writeSize. <br>When the call fails, nothing is written to outData->data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) Execution succeeded. </li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) Permission verification failed because a non-system application uses the system API. </li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) The parameter is invalid. The possible causes are as follows: <br>1. The converter is NULL. <br>2. The value of inData is NULL. <br>3. inData->data is NULL. <br>4. The value of inData->size is 0. <br>5. inData->size is not an integer multiple of the minimum number of input bytes returned by [OH_AudioSuite_ConverterGetMinInOutSizes()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertergetmininoutsizes). <br>6. The audio duration corresponding to inData->size exceeds 1000 ms. <br>7. The value of outData is NULL. <br>8. outData->data is NULL. </li> <li>[AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-converter-h.md#oh_audioconverter_result) The callback has been set through [OH_AudioConverter_SetInputCallback()](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback). </li> <li>[AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL](capi-native-audio-converter-h.md#oh_audioconverter_result) Output buffer is insufficient. </li> <li>[AUDIOCONVERTER_ERROR_SYSTEM](capi-native-audio-converter-h.md#oh_audioconverter_result) An internal system error occurs. </li> </ul> |

### OH_AudioSuite_ConverterGetDelaySize()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter *converter, uint32_t *delaySize)
```

**Description**

Gets the number of bytes of mute data padded before the first output data during sampling rate conversion. This function must be called after [OH_AudioSuite_ConverterDirectProcess()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterdirectprocess) generates mute padding. Otherwise, 0 is returned. When [OH_AudioSuite_ConverterFlush()](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterflush) is called, the mute fill is re-created. Returns 0 when the input and output sampling rates are the same.

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter *converter, uint32_t *delaySize)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterGetDelaySize(OH_AudioConverter *converter, uint32_t *delaySize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*converter | [in] Converter instance created by [OH_AudioSuite_ConverterCreateEx()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertercreateex) or [OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create). Cannot be NULL and must remain valid for the duration of the call. |
| uint32_t \*delaySize | [out] Returns the number of bytes of mute data that is padded before the first output data, in bytes. The value cannot be NULL and does not need to be initialized. No content is written when the call fails. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) Execution succeeded. </li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) Permission verification failed because a non-system application uses the system API. </li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) The parameter is invalid. The possible causes are as follows: <br>1. The converter is NULL. <br>2. The value of delaySize is NULL. </li> </ul> |

### OH_AudioSuite_ConverterFlush()

```c
OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter *converter)
```

**Description**

Clears the internal buffer and processing status of the audio converter. When the audio data is discontinuous( for example, fast-forward or rewind) or a new audio stream is restarted before an audio stream is processed, you need to call this API to restore the converter to the initial state. The post-call converter can directly receive new audio data for conversion without destroying and rebuilding.

<!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter *converter)--><!--Device-OH_AudioConverter_Result OH_AudioSuite_ConverterFlush(OH_AudioConverter *converter)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md) \*converter | [in] Converter instance created by [OH_AudioSuite_ConverterCreateEx()](capi-native-audio-converter-h-sys.md#oh_audiosuite_convertercreateex) or [OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create). Cannot be NULL and must remain valid for the duration of the call. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) Execution succeeded. </li> <li>[AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP](capi-native-audio-converter-h.md#oh_audioconverter_result) Permission verification failed because a non-system application uses the system API. </li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) The parameter is invalid. The converter is NULL. </li> </ul> |


