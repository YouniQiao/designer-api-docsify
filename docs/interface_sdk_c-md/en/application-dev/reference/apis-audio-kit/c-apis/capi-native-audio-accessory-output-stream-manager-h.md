# native_audio_accessory_output_stream_manager.h

## Overview

Declare audio accessory output stream manager related interfaces.<br> The output stream represents a virtual audio render sink. When an application plays audio routed to a connected virtual output accessory, the framework opens an output stream. The accessory reads playback audio data through the Read interface and manages the stream lifecycle through the callbacks declared in this file. The capability set includes lifecycle control (start/stop/flush), data reading (Read), latency and frame position query.

**Library**: libohaudio.so

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Related module**: [OHAudio](capi-audio-kit-ohaudio.md)

## Summary

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Audio_AccessoryOutputAuthorizationState](#oh_audio_accessoryoutputauthorizationstate) | OH_Audio_AccessoryOutputAuthorizationState | Enumerates the user authorization statuses for connecting a virtual speaker (output accessory). |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef bool (\*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream, OH_AudioStreamInfo \*streamInfo)](#oh_audioaccessory_openoutputstreamcallback) | OH_AudioAccessory_OpenOutputStreamCallback | Callback invoked when an audio accessory opens an output stream.<br> <b>Triggering condition:</b> When an app plays audio routed to the virtual output accessory, the audio framework calls this callback. The framework passes the information about the audio stream that is being opened so that the accessory can prepare the corresponding rendering data channel.<br> <b>Usage requirements:</b> In this callback, you must call OH_AudioAccessoryOutputStreamManager_RegisterStartCallback, OH_AudioAccessoryOutputStreamManager_RegisterStopCallback, OH_AudioAccessoryOutputStreamManager_RegisterReleaseCallback, OH_AudioAccessoryOutputStreamManager_RegisterLatencyCallback, OH_AudioAccessoryOutputStreamManager_RegisterFramePositionCallback, and OH_AudioAccessoryOutputStreamManager_RegisterFlushCallback to register the required stream callbacks. These callbacks can be registered only when this callback is invoked. |
| [typedef void (\*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory \*accessory, void \*userData, OH_Audio_AccessoryOutputAuthorizationState state)](#oh_audioaccessory_onoutputauthorizationcallback) | OH_AudioAccessory_OnOutputAuthorizationCallback | Callback used to return the user authorization result for a virtual speaker (output accessory).<br> <b>Triggering condition:</b> After the caller calls [OH_AudioAccessoryManager_RequestOutputAuthorization()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_requestoutputauthorization), the system asynchronously processes the user authorization. When the user grants or rejects to grant the authorization, or a system error occurs, the framework uses this callback to return the final state. |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream)](#oh_audio_accessoryoutputstream_startcallback) | OH_Audio_AccessoryOutputStream_StartCallback | Callback for the output stream start event.<br> <b>Triggering condition:</b> This callback is triggered when the stream is successfully started and the playback audio data is ready to be read. After a result is returned using this callback, you can call [OH_Audio_AccessoryOutputStreamManager_Read()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_read) to read the playback audio data. |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream)](#oh_audio_accessoryoutputstream_stopcallback) | OH_Audio_AccessoryOutputStream_StopCallback | Callback invoked when the output stream is stopped.<br> <b>Triggering condition:</b> This callback is triggered when the stream is stopped. After a result is returned using this callback, you must stop calling [OH_Audio_AccessoryOutputStreamManager_Read()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_read). The stream handle is still valid and can be started again. |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream)](#oh_audio_accessoryoutputstream_releasecallback) | OH_Audio_AccessoryOutputStream_ReleaseCallback | Callback invoked when the output stream is released.<br> <b>Triggering condition:</b> This callback is triggered when the stream is being released. This is the last callback for the stream. After a result is returned using this callback, the stream handle becomes invalid and cannot be used anymore. |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream, uint32_t \*latency)](#oh_audio_accessoryoutputstream_getlatencycallback) | OH_Audio_AccessoryOutputStream_GetLatencyCallback | Callback used to query the current latency of an output stream.<br> <b>Triggering condition:</b> This callback is triggered when the framework needs to obtain the current latency reported by the accessory stream. |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream, uint64_t \*frames, int64_t \*timestamp)](#oh_audio_accessoryoutputstream_getframepositioncallback) | OH_Audio_AccessoryOutputStream_GetFramePositionCallback | Callback used to query the current frame position of an output stream.<br> <b>Triggering condition:</b> This callback is triggered when the framework needs to obtain the current playback position reported by the accessory stream. |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream)](#oh_audio_accessoryoutputstream_flushcallback) | OH_Audio_AccessoryOutputStream_FlushCallback | Callback used to refresh an output stream. The buffered playback data is discarded. |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_StartCallback callback)](#oh_audio_accessoryoutputstreammanager_registerstartcallback) | - | Registers a callback for the output stream start event.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup. |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_StopCallback callback)](#oh_audio_accessoryoutputstreammanager_registerstopcallback) | - | Registers a callback for the output stream stop event.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup. |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)](#oh_audio_accessoryoutputstreammanager_registerreleasecallback) | - | Registers a callback for the output stream release event.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup. |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)](#oh_audio_accessoryoutputstreammanager_registerlatencycallback) | - | Registers a callback for querying the output stream latency.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup. |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)](#oh_audio_accessoryoutputstreammanager_registerframepositioncallback) | - | Registers a callback for querying the frame position of an output stream.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup. |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)](#oh_audio_accessoryoutputstreammanager_registerflushcallback) | - | Registers a callback for the output stream refresh event.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup. |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream \*stream, uint8_t \*data, uint32_t dataSize)](#oh_audio_accessoryoutputstreammanager_read) | - | Reads audio data from the output stream of an audio accessory.<br> This API is blocking. After this API is called, the function will be blocked until the entire frame of data is successfully read or an error occurs. Upon each call, 20 ms of audio data must be read. The caller must ensure that **dataSize** contains the same number of bytes as the 20 ms audio data in the current stream configuration. If not, this function returns [AUDIOCOMMON_RESULT_ERROR_FRAME_LENGTH_MISMATCH](capi-native-audio-common-h.md#oh_audiocommon_result). The caller must call this function to read 20 ms of audio data on each call. The interval between two consecutive calls must also be 20 ms. If the stream buffer does not contain enough readable data to fill an entire frame, this function is blocked until sufficient data is available or an error occurs. This API does not support partial frame reading. If the last frame contains less than 20 ms of audio data, the caller can pad the data with zeros to 20 ms after reading it.<br> <b>Call context and concurrency:</b><br> This function is non-reentrant for the same stream. It is recommended that the caller use only one thread to read audio data from the same stream in serial mode. If this function is called concurrently with the stop or release callback for the same stream, and the stop or release operation is completed before a lock is acquired for this function, this function returns [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result). |

## Enum type description

### OH_Audio_AccessoryOutputAuthorizationState

```c
enum OH_Audio_AccessoryOutputAuthorizationState
```

**Description**

Enumerates the user authorization statuses for connecting a virtual speaker (output accessory).

<!--Device-enum OH_Audio_AccessoryOutputAuthorizationState--><!--Device-enum OH_Audio_AccessoryOutputAuthorizationState-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED = 0 | The user has authorized the virtual speaker. The caller can call [OH_AudioAccessoryManager_Connected()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_connected) to connect the accessory.<br>**Since**: 26.1.0<br><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED = 0--><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED = 0-End--> |
| OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_DENIED = 1 | The user rejects to grant authorization. The accessory cannot be connected. The caller can request authorization again.<br>**Since**: 26.1.0<br><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_DENIED = 1--><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_DENIED = 1-End--> |
| OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_FAILED = 2 | Authorization fails due to an internal system error(for example, an audio service error). The caller can retry.<br>**Since**: 26.1.0<br><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_FAILED = 2--><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_FAILED = 2-End--> |


## Function description

### OH_AudioAccessory_OpenOutputStreamCallback()

```c
typedef bool (*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, OH_AudioStreamInfo *streamInfo)
```

**Description**

Callback invoked when an audio accessory opens an output stream.<br> <b>Triggering condition:</b> When an app plays audio routed to the virtual output accessory, the audio framework calls this callback. The framework passes the information about the audio stream that is being opened so that the accessory can prepare the corresponding rendering data channel.<br> <b>Usage requirements:</b> In this callback, you must call OH_AudioAccessoryOutputStreamManager_RegisterStartCallback, OH_AudioAccessoryOutputStreamManager_RegisterStopCallback, OH_AudioAccessoryOutputStreamManager_RegisterReleaseCallback, OH_AudioAccessoryOutputStreamManager_RegisterLatencyCallback, OH_AudioAccessoryOutputStreamManager_RegisterFramePositionCallback, and OH_AudioAccessoryOutputStreamManager_RegisterFlushCallback to register the required stream callbacks. These callbacks can be registered only when this callback is invoked.

<!--Device-typedef bool (*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, OH_AudioStreamInfo *streamInfo)--><!--Device-typedef bool (*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, OH_AudioStreamInfo *streamInfo)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] Audio accessory that opens the stream. |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Reference to the newly created output stream. Use this handle to register a callback by calling *Register...Callback*. |
| OH_AudioStreamInfo \*streamInfo | [in] Pointer to the information of the audio stream that is being opened. This parameter describes the requested stream format. The accessory can use this information to configure its rendering data path. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | <ul> <li>**true**: Accept the stream. </li> <li>**false**: Reject the stream. </li> </ul> |

**Reference**:

[OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_registerstartcallback)


### OH_AudioAccessory_OnOutputAuthorizationCallback()

```c
typedef void (*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory *accessory, void *userData, OH_Audio_AccessoryOutputAuthorizationState state)
```

**Description**

Callback used to return the user authorization result for a virtual speaker (output accessory).<br> <b>Triggering condition:</b> After the caller calls [OH_AudioAccessoryManager_RequestOutputAuthorization()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_requestoutputauthorization), the system asynchronously processes the user authorization. When the user grants or rejects to grant the authorization, or a system error occurs, the framework uses this callback to return the final state.

<!--Device-typedef void (*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory *accessory, void *userData, OH_Audio_AccessoryOutputAuthorizationState state)--><!--Device-typedef void (*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory *accessory, void *userData, OH_Audio_AccessoryOutputAuthorizationState state)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] Audio accessory that is being authorized. |
| void \*userData | [in] User data pointer passed through [OH_AudioAccessoryManager_RequestOutputAuthorization()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_requestoutputauthorization) during request of authorization. |
| [OH_Audio_AccessoryOutputAuthorizationState](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputauthorizationstate) state | [in] Final authorization state. Only when the state is AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED, the caller is allowed to call [OH_AudioAccessoryManager_Connected()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_connected). |

### OH_Audio_AccessoryOutputStream_StartCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**Description**

Callback for the output stream start event.<br> <b>Triggering condition:</b> This callback is triggered when the stream is successfully started and the playback audio data is ready to be read. After a result is returned using this callback, you can call [OH_Audio_AccessoryOutputStreamManager_Read()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_read) to read the playback audio data.

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] Audio accessory that owns the stream. |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Reference to the started output stream. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | <ul> <li>**true**: The start event is successfully processed. </li> <li>**false**: The start event fails to be processed. </li> </ul> |

### OH_Audio_AccessoryOutputStream_StopCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**Description**

Callback invoked when the output stream is stopped.<br> <b>Triggering condition:</b> This callback is triggered when the stream is stopped. After a result is returned using this callback, you must stop calling [OH_Audio_AccessoryOutputStreamManager_Read()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_read). The stream handle is still valid and can be started again.

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] Audio accessory that owns the stream. |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Reference to the stopped output stream. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | <ul> <li>**true**: The stop event is successfully processed. </li> <li>**false**: The stop event fails to be processed. </li> </ul> |

### OH_Audio_AccessoryOutputStream_ReleaseCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**Description**

Callback invoked when the output stream is released.<br> <b>Triggering condition:</b> This callback is triggered when the stream is being released. This is the last callback for the stream. After a result is returned using this callback, the stream handle becomes invalid and cannot be used anymore.

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] Audio accessory that owns the stream. |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Reference to the released output stream. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | <ul> <li>**true**: The release event is successfully processed. </li> <li>**false**: The release event fails to be processed. </li> </ul> |

### OH_Audio_AccessoryOutputStream_GetLatencyCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint32_t *latency)
```

**Description**

Callback used to query the current latency of an output stream.<br> <b>Triggering condition:</b> This callback is triggered when the framework needs to obtain the current latency reported by the accessory stream.

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint32_t *latency)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint32_t *latency)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] Audio accessory that owns the stream. |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Reference to the output stream. |
| uint32_t \*latency | [out] Latency, in milliseconds. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | <ul> <li>**true**: The latency is successfully obtained. </li> <li>**false**: The latency fails to be obtained. </li> </ul> |

### OH_Audio_AccessoryOutputStream_GetFramePositionCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint64_t *frames, int64_t *timestamp)
```

**Description**

Callback used to query the current frame position of an output stream.<br> <b>Triggering condition:</b> This callback is triggered when the framework needs to obtain the current playback position reported by the accessory stream.

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint64_t *frames, int64_t *timestamp)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint64_t *frames, int64_t *timestamp)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] Audio accessory that owns the stream. |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Reference to the output stream. |
| uint64_t \*frames | [out] Number of audio frames that have been played since the output stream was successfully started last time. |
| int64_t \*timestamp | [out] Timestamp corresponding to {@p frames}. The timestamp must be based on the [CLOCK_MONOTONIC](../../apis-third_party/c-apis/capi-time-h.md#macros) time base, in nanoseconds. It indicates the time when the frame identified by {@p frames} was played. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | <ul> <li>**true**: The position is successfully obtained. </li> <li>**false**: The position fails to be obtained. </li> </ul> |

### OH_Audio_AccessoryOutputStream_FlushCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**Description**

Callback used to refresh an output stream. The buffered playback data is discarded.

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] Audio accessory that owns the stream. |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Reference to the output stream. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | **true**: the operation is successful; **false**: the operation fails. |

### OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StartCallback callback)
```

**Description**

Registers a callback for the output stream start event.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup.

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StartCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StartCallback callback)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Handle to the output stream. |
| [OH_Audio_AccessoryOutputStream_StartCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_startcallback) callback | [in] Pointer to the callback function. This parameter cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result): The function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result): The parameter is null. </li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result): It is called outside of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback) or the stream has been released. </li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StopCallback callback)
```

**Description**

Registers a callback for the output stream stop event.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup.

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StopCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StopCallback callback)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Handle to the output stream. |
| [OH_Audio_AccessoryOutputStream_StopCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_stopcallback) callback | [in] Pointer to the callback function. This parameter cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result): The function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result): The parameter is null. </li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result): It is called outside of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback) or the stream has been released. </li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)
```

**Description**

Registers a callback for the output stream release event.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup.

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Handle to the output stream. |
| [OH_Audio_AccessoryOutputStream_ReleaseCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_releasecallback) callback | [in] Pointer to the callback function. This parameter cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result): The function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result): The parameter is null. </li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result): It is called outside of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback) or the stream has been released. </li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)
```

**Description**

Registers a callback for querying the output stream latency.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup.

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Handle to the output stream. |
| [OH_Audio_AccessoryOutputStream_GetLatencyCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_getlatencycallback) callback | [in] Pointer to the callback function. This parameter cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result): The function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result): The parameter is null. </li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result): It is called outside of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback) or the stream has been released. </li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)
```

**Description**

Registers a callback for querying the frame position of an output stream.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup.

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Handle to the output stream. |
| [OH_Audio_AccessoryOutputStream_GetFramePositionCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_getframepositioncallback) callback | [in] Pointer to the callback function. This parameter cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result): The function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result): The parameter is null. </li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result): It is called outside of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback) or the stream has been released. </li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)
```

**Description**

Registers a callback for the output stream refresh event.<br> <b>Key constraints: registration timing</b><br> This function must be called during the execution of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback). If this function is called at any other time, [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) will be returned.<br> <b>Requirement:</b> This callback must be registered. If this callback is not registered, the audio framework will refuse to create the stream and trigger cleanup.

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Handle to the output stream. |
| [OH_Audio_AccessoryOutputStream_FlushCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_flushcallback) callback | [in] Pointer to the callback function. This parameter cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result): The function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result): The parameter is null. </li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result): It is called outside of [OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback) or the stream has been released. </li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_Read()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream *stream, uint8_t *data, uint32_t dataSize)
```

**Description**

Reads audio data from the output stream of an audio accessory.<br> This API is blocking. After this API is called, the function will be blocked until the entire frame of data is successfully read or an error occurs. Upon each call, 20 ms of audio data must be read. The caller must ensure that **dataSize** contains the same number of bytes as the 20 ms audio data in the current stream configuration. If not, this function returns [AUDIOCOMMON_RESULT_ERROR_FRAME_LENGTH_MISMATCH](capi-native-audio-common-h.md#oh_audiocommon_result). The caller must call this function to read 20 ms of audio data on each call. The interval between two consecutive calls must also be 20 ms. If the stream buffer does not contain enough readable data to fill an entire frame, this function is blocked until sufficient data is available or an error occurs. This API does not support partial frame reading. If the last frame contains less than 20 ms of audio data, the caller can pad the data with zeros to 20 ms after reading it.<br> <b>Call context and concurrency:</b><br> This function is non-reentrant for the same stream. It is recommended that the caller use only one thread to read audio data from the same stream in serial mode. If this function is called concurrently with the stop or release callback for the same stream, and the stop or release operation is completed before a lock is acquired for this function, this function returns [AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result).

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream *stream, uint8_t *data, uint32_t dataSize)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream *stream, uint8_t *data, uint32_t dataSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] Handle to the output stream. |
| uint8_t \*data | [out] Pointer to the audio data buffer. This parameter cannot be null. |
| uint32_t dataSize | [in] Size of the audio data buffer, in bytes. The value must be greater than 0. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result): The function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result): The parameter is null. </li> <li>[AUDIOCOMMON_RESULT_ERROR_FRAME_LENGTH_MISMATCH](capi-native-audio-common-h.md#oh_audiocommon_result): **dataSize** does not contain the same number of bytes as the 20 ms audio data in the current stream configuration. </li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result): The stream is not started or not all required stream callbacks are registered. </li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result): The audio service process is dead. </li> </ul> |


