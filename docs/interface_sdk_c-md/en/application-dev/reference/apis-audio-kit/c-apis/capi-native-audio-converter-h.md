# native_audio_converter.h

## Overview

Declare underlying data structure.

**Library**: libohaudiosuite.so

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioConverter_Format](capi-ohaudiosuite-oh-audioconverter-format.md) | OH_AudioConverter_Format | Define the audio converter format info structure, used to describe basic audio format. |
| [OH_AudioConverterStruct](capi-ohaudiosuite-oh-audioconverterstruct.md) | OH_AudioConverter | Declare the audio converter. The handle of audio converter is used for audio converter related functions. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioConverter_Result](#oh_audioconverter_result) | OH_AudioConverter_Result | Define the result of the function execution. |
| [OH_AudioConverter_InputStatus](#oh_audioconverter_inputstatus) | OH_AudioConverter_InputStatus | Defines the status of the input audio data provided by the callback function [OH_AudioConverter_RequestDataCallback](capi-native-audio-converter-h.md#oh_audioconverter_requestdatacallback). The converter uses this state to determine how to handle subsequent conversion logic. For example, continue fetching data, pause or clear cached data. <br>**Note: ** Even if the callback returns AUDIOCONVERTER_INPUT_DATA_FINISHED, OH_AudioConverter_Process must be invoked repeatedly, until [OH_AudioConverter_Process()](capi-native-audio-converter-h.md#oh_audioconverter_process) returns AUDIOCONVERTER_SUCCESS and outputSize=0(indicating that all cached data has been processed). |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format\* inputFormat, const OH_AudioConverter_Format\* outputFormat, OH_AudioConverter\*\* converter)](#oh_audioconverter_create) | - | Request to create the audio converter.<br> The converter instance created by this function must be explicitly destroyed via [OH_AudioConverter_Destroy()](capi-native-audio-converter-h.md#oh_audioconverter_destroy). Supported audio format specifications (valid for Input/Output) The converter only supports PCM (Pulse Code Modulation) audio formats. Sample rate supports 8000 Hz, 11025 Hz, 12000 Hz, 16000 Hz, 22050 Hz, 24000 Hz, 32000 Hz, 44100 Hz, 48000 Hz, 64000 Hz, 88200 Hz, 96000 Hz, 176400 Hz and 192000 Hz. Channel layout supports [CH_LAYOUT_MONO](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_STEREO](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_STEREO_DOWNMIX](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_2POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_3POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_SURROUND](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_3POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_4POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_QUAD_SIDE](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_QUAD](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_2POINT0POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_4POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT0_BACK](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_2POINT1POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_3POINT0POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT1_BACK](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_3POINT1POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT0_FRONT](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_HEXAGONAL](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT1_BACK](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT1_FRONT](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_7POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_7POINT0_FRONT](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_7POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_OCTAGONAL](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT1POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_7POINT1_WIDE](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout) and [CH_LAYOUT_7POINT1_WIDE_BACK](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout). Sample format (bit depth) supports SAMPLE_U8 (8-bit unsigned PCM), SAMPLE_S16LE (16-bit short little-endian PCM), SAMPLE_S24LE (24-bit short little-endian PCM), SAMPLE_S32LE (32-bit short little-endian PCM), and SAMPLE_F32LE (32-bit float little-endian PCM). |
| [typedef int32_t (\*OH_AudioConverter_RequestDataCallback)(void\* userData, const void\*\* outInputData, OH_AudioConverter_InputStatus\* outStatus)](#oh_audioconverter_requestdatacallback) | OH_AudioConverter_RequestDataCallback | Callback function of request data.<br> The converter invokes this callback to actively request input audio data during [OH_AudioConverter_Process()](capi-native-audio-converter-h.md#oh_audioconverter_process). The caller must populate the output parameters (outInputData, outStatus) and return the valid size of input data. The maximum data size returned by a single callback is 400KB. The memory pointed to by outInputData must remain valid until [OH_AudioConverter_Process()](capi-native-audio-converter-h.md#oh_audioconverter_process) returns. |
| [OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter\* converter, OH_AudioConverter_RequestDataCallback callback, void\* userData)](#oh_audioconverter_setinputcallback) | - | Sets a callback function for the converter request data. This function binds the callback function for the input data of the audio converter. The callback function is called by [OH_AudioConverter_Process()](capi-native-audio-converter-h.md#oh_audioconverter_process) to obtain the input audio data for processing. |
| [OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter\* converter, void\* outputData, int32_t outputCapacity, int32_t\* outputSize)](#oh_audioconverter_process) | - | Executes the audio format conversion processing function. This function performs the audio conversion process to convert the input audio to the target format. <br>**Note: ** This function must be invoked after [OH_AudioConverter_SetInputCallback()](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback), and the output buffer to which the final conversion result is written must be allocated and managed by the caller. This function must be called repeatedly even if the callback returns AUDIOCONVERTER_INPUT_DATA_FINISHED, until AUDIOCONVERTER_SUCCESS is returned and outputSize is 0 (indicating that all cached data has been processed). |
| [void OH_AudioConverter_Destroy(OH_AudioConverter\* converter)](#oh_audioconverter_destroy) | - | Request to release the converter. |

## Enum type description

### OH_AudioConverter_Result

```c
enum OH_AudioConverter_Result
```

**Description**

Define the result of the function execution.

<!--Device-enum OH_AudioConverter_Result--><!--Device-enum OH_AudioConverter_Result-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| AUDIOCONVERTER_SUCCESS = 0 | &nbsp;The call was successful.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_SUCCESS = 0--><!--Device-AUDIOCONVERTER_SUCCESS = 0-End--> |
| AUDIOCONVERTER_ERROR_INVALID_PARAM = 1 | &nbsp;This means that the function was executed with an invalid input parameter.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_INVALID_PARAM = 1--><!--Device-AUDIOCONVERTER_ERROR_INVALID_PARAM = 1-End--> |
| AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT = 2 | &nbsp;Unsupported audio format, such as unsupported encoding type, sample format etc.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT = 2--><!--Device-AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT = 2-End--> |
| AUDIOCONVERTER_ERROR_SYSTEM = 3 | &nbsp;A system error has occurred.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_SYSTEM = 3--><!--Device-AUDIOCONVERTER_ERROR_SYSTEM = 3-End--> |
| AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED = 4 | &nbsp;Memory allocation failed.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED = 4--><!--Device-AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED = 4-End--> |
| AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL = 5 | &nbsp;Buffer capacity is insufficient.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL = 5--><!--Device-AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL = 5-End--> |
| AUDIOCONVERTER_ERROR_NOT_INITIALIZED = 6 | &nbsp;Audio converter instance is not initialized.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_NOT_INITIALIZED = 6--><!--Device-AUDIOCONVERTER_ERROR_NOT_INITIALIZED = 6-End--> |
| AUDIOCONVERTER_ERROR_CALLBACK_INVALID = 7 | &nbsp;Callback is invalid.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_CALLBACK_INVALID = 7--><!--Device-AUDIOCONVERTER_ERROR_CALLBACK_INVALID = 7-End--> |
| AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET = 8 | &nbsp;Callback is not set.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET = 8--><!--Device-AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET = 8-End--> |
| AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP = 202 | Permission verification failed. A non-system application invokes the system API.<br>**Since**: 26.1.0<br><!--Device-AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP = 202--><!--Device-AUDIOCONVERTER_ERROR_NOT_SYSTEM_APP = 202-End--> |
| AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION = 6800104 | The operation is not supported. For example, if the input callback is set, the audio is processed by directly passing in data.<br>**Since**: 26.1.0<br><!--Device-AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION = 6800104--><!--Device-AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION = 6800104-End--> |

### OH_AudioConverter_InputStatus

```c
enum OH_AudioConverter_InputStatus
```

**Description**

Defines the status of the input audio data provided by the callback function [OH_AudioConverter_RequestDataCallback](capi-native-audio-converter-h.md#oh_audioconverter_requestdatacallback). The converter uses this state to determine how to handle subsequent conversion logic. For example, continue fetching data, pause or clear cached data. <br>**Note: ** Even if the callback returns AUDIOCONVERTER_INPUT_DATA_FINISHED, OH_AudioConverter_Process must be invoked repeatedly, until [OH_AudioConverter_Process()](capi-native-audio-converter-h.md#oh_audioconverter_process) returns AUDIOCONVERTER_SUCCESS and outputSize=0(indicating that all cached data has been processed).

<!--Device-enum OH_AudioConverter_InputStatus--><!--Device-enum OH_AudioConverter_InputStatus-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| AUDIOCONVERTER_INPUT_HAVE_DATA = 1 | Valid input data is available and provided.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_INPUT_HAVE_DATA = 1--><!--Device-AUDIOCONVERTER_INPUT_HAVE_DATA = 1-End--> |
| AUDIOCONVERTER_INPUT_NO_AVAILABLE_DATA = 2 | No input data is available temporarily.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_INPUT_NO_AVAILABLE_DATA = 2--><!--Device-AUDIOCONVERTER_INPUT_NO_AVAILABLE_DATA = 2-End--> |
| AUDIOCONVERTER_INPUT_DATA_FINISHED = 3 | The input data stream is complete.<br>**Since**: 26.0.0<br><!--Device-AUDIOCONVERTER_INPUT_DATA_FINISHED = 3--><!--Device-AUDIOCONVERTER_INPUT_DATA_FINISHED = 3-End--> |


## Function description

### OH_AudioConverter_Create()

```c
OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format* inputFormat, const OH_AudioConverter_Format* outputFormat, OH_AudioConverter** converter)
```

**Description**

Request to create the audio converter.<br> The converter instance created by this function must be explicitly destroyed via [OH_AudioConverter_Destroy()](capi-native-audio-converter-h.md#oh_audioconverter_destroy). Supported audio format specifications (valid for Input/Output) The converter only supports PCM (Pulse Code Modulation) audio formats. Sample rate supports 8000 Hz, 11025 Hz, 12000 Hz, 16000 Hz, 22050 Hz, 24000 Hz, 32000 Hz, 44100 Hz, 48000 Hz, 64000 Hz, 88200 Hz, 96000 Hz, 176400 Hz and 192000 Hz. Channel layout supports [CH_LAYOUT_MONO](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_STEREO](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_STEREO_DOWNMIX](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_2POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_3POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_SURROUND](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_3POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_4POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_QUAD_SIDE](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_QUAD](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_2POINT0POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_4POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT0_BACK](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_2POINT1POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_3POINT0POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT1_BACK](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_3POINT1POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT0_FRONT](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_HEXAGONAL](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT1_BACK](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_6POINT1_FRONT](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_7POINT0](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_7POINT0_FRONT](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_7POINT1](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_OCTAGONAL](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_5POINT1POINT2](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout), [CH_LAYOUT_7POINT1_WIDE](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout) and [CH_LAYOUT_7POINT1_WIDE_BACK](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout). Sample format (bit depth) supports SAMPLE_U8 (8-bit unsigned PCM), SAMPLE_S16LE (16-bit short little-endian PCM), SAMPLE_S24LE (24-bit short little-endian PCM), SAMPLE_S32LE (32-bit short little-endian PCM), and SAMPLE_F32LE (32-bit float little-endian PCM).

<!--Device-OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format* inputFormat, const OH_AudioConverter_Format* outputFormat, OH_AudioConverter** converter)--><!--Device-OH_AudioConverter_Result OH_AudioConverter_Create(const OH_AudioConverter_Format* inputFormat, const OH_AudioConverter_Format* outputFormat, OH_AudioConverter** converter)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**Resource release**: [OH_AudioConverter_Destroy()](#oh_audioconverter_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_AudioConverter_Format](capi-ohaudiosuite-oh-audioconverter-format.md)\* inputFormat | Pointer to the input audio format configuration. |
| [const OH_AudioConverter_Format](capi-ohaudiosuite-oh-audioconverter-format.md)\* outputFormat | Pointer to the output audio format configuration. |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md)\*\* converter | Pointer to a variable that receives the created audio converter instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) The audio format converter is successfully created and the subsequent process can be executed normally. </li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) The input parameter of the function is invalid. Check whether the input audio format converter pointer is a null pointer. </li> <li>[AUDIOCONVERTER_ERROR_UNSUPPORTED_FORMAT](capi-native-audio-converter-h.md#oh_audioconverter_result) The audio input/output format combination is not supported. The input or output format is out of the allowed range, Check the configured audio format. </li> <li>[AUDIOCONVERTER_ERROR_MEMORY_ALLOC_FAILED](capi-native-audio-converter-h.md#oh_audioconverter_result) Failed to create memory allocation for the audio format converter. </li> <li>[AUDIOCONVERTER_ERROR_SYSTEM](capi-native-audio-converter-h.md#oh_audioconverter_result) System error. Check whether the format conversion is performed using the destroyed audio format converter. </li> </ul> |

### OH_AudioConverter_RequestDataCallback()

```c
typedef int32_t (*OH_AudioConverter_RequestDataCallback)(void* userData, const void** outInputData, OH_AudioConverter_InputStatus* outStatus)
```

**Description**

Callback function of request data.<br> The converter invokes this callback to actively request input audio data during [OH_AudioConverter_Process()](capi-native-audio-converter-h.md#oh_audioconverter_process). The caller must populate the output parameters (outInputData, outStatus) and return the valid size of input data. The maximum data size returned by a single callback is 400KB. The memory pointed to by outInputData must remain valid until [OH_AudioConverter_Process()](capi-native-audio-converter-h.md#oh_audioconverter_process) returns.

<!--Device-typedef int32_t (*OH_AudioConverter_RequestDataCallback)(void* userData, const void** outInputData, OH_AudioConverter_InputStatus* outStatus)--><!--Device-typedef int32_t (*OH_AudioConverter_RequestDataCallback)(void* userData, const void** outInputData, OH_AudioConverter_InputStatus* outStatus)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| void\* userData | User-defined data passed to the callback. |
| const void\*\* outInputData | Pointer to a pointer that the callback sets to point to the input audio data buffer. |
| [OH_AudioConverter_InputStatus](capi-native-audio-converter-h.md#oh_audioconverter_inputstatus)\* outStatus | Set by the callback to inform the converter about the current state of input data availability. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Size of valid input data pointed to by outInputData. |

### OH_AudioConverter_SetInputCallback()

```c
OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter* converter, OH_AudioConverter_RequestDataCallback callback, void* userData)
```

**Description**

Sets a callback function for the converter request data. This function binds the callback function for the input data of the audio converter. The callback function is called by [OH_AudioConverter_Process()](capi-native-audio-converter-h.md#oh_audioconverter_process) to obtain the input audio data for processing.

<!--Device-OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter* converter, OH_AudioConverter_RequestDataCallback callback, void* userData)--><!--Device-OH_AudioConverter_Result OH_AudioConverter_SetInputCallback(OH_AudioConverter* converter, OH_AudioConverter_RequestDataCallback callback, void* userData)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md)\* converter | Audio converter created bycalling [OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create). |
| [OH_AudioConverter_RequestDataCallback](capi-native-audio-converter-h.md#oh_audioconverter_requestdatacallback) callback | Callback function used to write audio data. |
| void\* userData | Pointer to the app data structure to be passed to the callback function. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) The input callback function is set successfully, and the subsequent process can be performed normally. </li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) The input parameter is invalid. Check whether the passed pointer to the audio converter is a null pointer. </li> <li>[AUDIOCONVERTER_ERROR_NOT_INITIALIZED](capi-native-audio-converter-h.md#oh_audioconverter_result) The audio converter is not initialized. Check whether the current audio converter is valid. </li> <li>[AUDIOCONVERTER_ERROR_CALLBACK_INVALID](capi-native-audio-converter-h.md#oh_audioconverter_result) The callback function is invalid. Check whether the amount of data returned by the input callback function is within the allowed range. </li> <li>[AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET](capi-native-audio-converter-h.md#oh_audioconverter_result) The callback function is not set. Check whether the pointer to the callback function is null. </li> <li>[AUDIOCONVERTER_ERROR_SYSTEM](capi-native-audio-converter-h.md#oh_audioconverter_result) A system error occurred. Check whether you are performing format conversion using a destroyed converter. </li> <li>[AUDIOCONVERTER_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-converter-h.md#oh_audioconverter_result) Callback setting is not supported in the current process. [since 26.1.0]</li> </ul> |

### OH_AudioConverter_Process()

```c
OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter* converter, void* outputData, int32_t outputCapacity, int32_t* outputSize)
```

**Description**

Executes the audio format conversion processing function. This function performs the audio conversion process to convert the input audio to the target format. <br>**Note: ** This function must be invoked after [OH_AudioConverter_SetInputCallback()](capi-native-audio-converter-h.md#oh_audioconverter_setinputcallback), and the output buffer to which the final conversion result is written must be allocated and managed by the caller. This function must be called repeatedly even if the callback returns AUDIOCONVERTER_INPUT_DATA_FINISHED, until AUDIOCONVERTER_SUCCESS is returned and outputSize is 0 (indicating that all cached data has been processed).

<!--Device-OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter* converter, void* outputData, int32_t outputCapacity, int32_t* outputSize)--><!--Device-OH_AudioConverter_Result OH_AudioConverter_Process(OH_AudioConverter* converter, void* outputData, int32_t outputCapacity, int32_t* outputSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md)\* converter | Reference created by [OH_AudioConverter_Create()](capi-native-audio-converter-h.md#oh_audioconverter_create). |
| void\* outputData | Pointer to the output buffer allocated by the caller to receive converted audio data. |
| int32_t outputCapacity | Size of the output buffer in bytes specified by the user. |
| int32_t\* outputSize | Size of output buffer the system really writes. Returns the number of bytes actually written on success. When [AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) is returned but outputSize is 0, it indicates that all buffered data has been fully flushed. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioConverter_Result](capi-native-audio-converter-h.md#oh_audioconverter_result) | <ul> <li>[AUDIOCONVERTER_SUCCESS](capi-native-audio-converter-h.md#oh_audioconverter_result) PCM audio data format conversion succeeded, and subsequent processes can be performed normally. </li> <li>[AUDIOCONVERTER_ERROR_INVALID_PARAM](capi-native-audio-converter-h.md#oh_audioconverter_result) The input parameter of the function is invalid. Check whether the input audio format converter pointer is a null pointer. </li> <li>[AUDIOCONVERTER_ERROR_NOT_INITIALIZED](capi-native-audio-converter-h.md#oh_audioconverter_result) The audio format converter is not initialized. Check whether the current audio format converter is valid. </li> <li>[AUDIOCONVERTER_ERROR_CALLBACK_INVALID](capi-native-audio-converter-h.md#oh_audioconverter_result) The input callback function is invalid, check whether the amount of data returned by the input callback function is within the allowed range. </li> <li>[AUDIOCONVERTER_ERROR_CALLBACK_NOT_SET](capi-native-audio-converter-h.md#oh_audioconverter_result) The callback function is not set, check whether the callback function is successfully set and whether the function pointer is not empty. </li> <li>[AUDIOCONVERTER_ERROR_BUFFER_TOO_SMALL](capi-native-audio-converter-h.md#oh_audioconverter_result) Insufficient output buffer capacity, check whether the capacity of the buffer for storing output data is sufficient for storing one frame of output data. </li> <li>[AUDIOCONVERTER_ERROR_SYSTEM](capi-native-audio-converter-h.md#oh_audioconverter_result) System error. Check whether the format conversion is performed using the destroyed audio format converter. </li> </ul> |

### OH_AudioConverter_Destroy()

```c
void OH_AudioConverter_Destroy(OH_AudioConverter* converter)
```

**Description**

Request to release the converter.

<!--Device-void OH_AudioConverter_Destroy(OH_AudioConverter* converter)--><!--Device-void OH_AudioConverter_Destroy(OH_AudioConverter* converter)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioConverter](capi-ohaudiosuite-oh-audioconverterstruct.md)\* converter | Reference created by OH_AudioConverter_Create. |


