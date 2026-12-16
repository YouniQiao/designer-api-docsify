# native_audio_accessory_output_stream_manager.h

## 概述

Declare audio accessory output stream manager related interfaces.<br> The output stream represents a virtual audio render sink. When an application plays audio routed to a connected virtual output accessory, the framework opens an output stream. The accessory reads playback audio data through the Read interface and manages the stream lifecycle through the callbacks declared in this file. The capability set includes lifecycle control (start/stop/flush), data reading (Read), latency and frame position query.

**库：** libohaudio.so

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**相关模块：** [OHAudio](capi-audio-kit-ohaudio.md)

## 汇总

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Audio_AccessoryOutputAuthorizationState](#oh_audio_accessoryoutputauthorizationstate) | OH_Audio_AccessoryOutputAuthorizationState | 枚举虚拟扬声器（输出配件）上线的用户授权状态。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef bool (\*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream, OH_AudioStreamInfo \*streamInfo)](#oh_audioaccessory_openoutputstreamcallback) | OH_AudioAccessory_OpenOutputStreamCallback | 音频配件打开输出流的回调函数。<br> <b>触发时机：</b>当应用播放路由到该虚拟输出配件的音频时，音频框架调用此回调。 框架传递正在打开的音频流信息，以便配件准备相应的渲染数据通路。<br> <b>使用要求：</b>在此回调中，必须调用 OH_AudioAccessoryOutputStreamManager_RegisterStartCallback、 OH_AudioAccessoryOutputStreamManager_RegisterStopCallback、 OH_AudioAccessoryOutputStreamManager_RegisterReleaseCallback、 OH_AudioAccessoryOutputStreamManager_RegisterLatencyCallback、 OH_AudioAccessoryOutputStreamManager_RegisterFramePositionCallback 和OH_AudioAccessoryOutputStreamManager_RegisterFlushCallback 注册必需的流回调。此回调是唯一允许注册回调的时机。 |
| [typedef void (\*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory \*accessory, void \*userData, OH_Audio_AccessoryOutputAuthorizationState state)](#oh_audioaccessory_onoutputauthorizationcallback) | OH_AudioAccessory_OnOutputAuthorizationCallback | 接收虚拟扬声器（输出配件）用户授权结果的回调函数。<br> <b>触发时机：</b>调用方调用[OH_AudioAccessoryManager_RequestOutputAuthorization()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_requestoutputauthorization)后， 系统异步处理用户授权。当用户授权或拒绝，或发生系统错误时，框架通过此回调返回最终状态。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream)](#oh_audio_accessoryoutputstream_startcallback) | OH_Audio_AccessoryOutputStream_StartCallback | 输出流启动事件回调函数。<br> <b>触发时机：</b>流成功启动并准备好读取播放音频数据后触发。 此回调返回后，可以调用[OH_Audio_AccessoryOutputStreamManager_Read()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_read)读取播放音频数据。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream)](#oh_audio_accessoryoutputstream_stopcallback) | OH_Audio_AccessoryOutputStream_StopCallback | 输出流停止事件回调函数。<br> 触发时机：</b>流停止后触发。 此回调返回后，必须停止调用[OH_Audio_AccessoryOutputStreamManager_Read()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_read)。流句柄仍然有效，可以再次启动。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream)](#oh_audio_accessoryoutputstream_releasecallback) | OH_Audio_AccessoryOutputStream_ReleaseCallback | 输出流释放事件回调函数。<br> <b>触发时机：</b>流正在被释放时触发。这是流的最后一个回调。 此回调返回后，流句柄不再有效，不得继续使用。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream, uint32_t \*latency)](#oh_audio_accessoryoutputstream_getlatencycallback) | OH_Audio_AccessoryOutputStream_GetLatencyCallback | 查询输出流当前时延的回调函数。<br> <b>触发时机：</b>当框架需要获取配件流上报的当前时延值时触发。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream, uint64_t \*frames, int64_t \*timestamp)](#oh_audio_accessoryoutputstream_getframepositioncallback) | OH_Audio_AccessoryOutputStream_GetFramePositionCallback | 查询输出流当前帧位置的回调函数。<br> <b>触发时机：</b>当框架需要获取配件流上报的当前呈现位置时触发。 |
| [typedef bool (\*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory \*accessory, OH_Audio_AccessoryOutputStream \*stream)](#oh_audio_accessoryoutputstream_flushcallback) | OH_Audio_AccessoryOutputStream_FlushCallback | 刷新输出流的回调函数。丢弃已缓冲的播放数据。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_StartCallback callback)](#oh_audio_accessoryoutputstreammanager_registerstartcallback) | - | 注册输出流启动事件回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_StopCallback callback)](#oh_audio_accessoryoutputstreammanager_registerstopcallback) | - | 注册输出流停止事件回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)](#oh_audio_accessoryoutputstreammanager_registerreleasecallback) | - | 注册输出流释放事件回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)](#oh_audio_accessoryoutputstreammanager_registerlatencycallback) | - | 注册输出流时延查询回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)](#oh_audio_accessoryoutputstreammanager_registerframepositioncallback) | - | 注册输出流帧位置查询回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream \*stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)](#oh_audio_accessoryoutputstreammanager_registerflushcallback) | - | 注册输出流刷新事件回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。 |
| [OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream \*stream, uint8_t \*data, uint32_t dataSize)](#oh_audio_accessoryoutputstreammanager_read) | - | 从音频配件输出流读取播放音频数据。<br> 此接口为阻塞接口。调用后，函数将阻塞直到整帧数据读取成功或发生错误。 每次调用必须读取完整20ms的音频数据。调用方必须确保dataSize与当前流配置下 20ms对应的字节数一致。如果dataSize不匹配20ms的音频数据， 本函数返回[AUDIOCOMMON_RESULT_ERROR_FRAME_LENGTH_MISMATCH](capi-native-audio-common-h.md#oh_audiocommon_result)。 调用方必须以20ms的节奏调用此函数，即每次调用读取20ms音频数据， 连续两次调用之间的间隔也必须为20ms。 如果流缓冲区当前没有足够的可读数据容纳整帧数据，本函数将阻塞直到有足够数据或发生错误。 此接口不支持部分帧读取。如果最后一帧不足20ms的音频数据， 调用方可以在读取后用零填充至20ms。<br> <b>调用上下文与并发：</b><br> 本函数对同一流不可重入。建议调用方仅使用一个线程串行地从同一流读取音频数据。 如果本函数与同一流的停止或释放回调并发调用，当停止或释放操作先于本函数获取锁完成时， 本函数返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。 |

## 枚举类型说明

### OH_Audio_AccessoryOutputAuthorizationState

```c
enum OH_Audio_AccessoryOutputAuthorizationState
```

**描述：**

枚举虚拟扬声器（输出配件）上线的用户授权状态。

<!--Device-enum OH_Audio_AccessoryOutputAuthorizationState--><!--Device-enum OH_Audio_AccessoryOutputAuthorizationState-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED = 0 | 用户已授权虚拟扬声器。调用方可调用[OH_AudioAccessoryManager_Connected()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_connected)使配件上线。<br>**起始版本：** 26.1.0<br><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED = 0--><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED = 0-End--> |
| OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_DENIED = 1 | 用户拒绝授权。配件不得上线。调用方可再次请求授权。<br>**起始版本：** 26.1.0<br><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_DENIED = 1--><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_DENIED = 1-End--> |
| OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_FAILED = 2 | 因系统内部错误（如音频服务错误）导致授权失败。调用方可重试。<br>**起始版本：** 26.1.0<br><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_FAILED = 2--><!--Device-OH_AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_FAILED = 2-End--> |


## 函数说明

### OH_AudioAccessory_OpenOutputStreamCallback()

```c
typedef bool (*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, OH_AudioStreamInfo *streamInfo)
```

**描述：**

音频配件打开输出流的回调函数。<br> <b>触发时机：</b>当应用播放路由到该虚拟输出配件的音频时，音频框架调用此回调。 框架传递正在打开的音频流信息，以便配件准备相应的渲染数据通路。<br> <b>使用要求：</b>在此回调中，必须调用 OH_AudioAccessoryOutputStreamManager_RegisterStartCallback、 OH_AudioAccessoryOutputStreamManager_RegisterStopCallback、 OH_AudioAccessoryOutputStreamManager_RegisterReleaseCallback、 OH_AudioAccessoryOutputStreamManager_RegisterLatencyCallback、 OH_AudioAccessoryOutputStreamManager_RegisterFramePositionCallback 和OH_AudioAccessoryOutputStreamManager_RegisterFlushCallback 注册必需的流回调。此回调是唯一允许注册回调的时机。

<!--Device-typedef bool (*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, OH_AudioStreamInfo *streamInfo)--><!--Device-typedef bool (*OH_AudioAccessory_OpenOutputStreamCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, OH_AudioStreamInfo *streamInfo)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] 打开流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 新创建的输出流引用。使用此句柄通过Register...Callback注册回调。 |
| OH_AudioStreamInfo \*streamInfo | [in] 正在打开的流的音频流信息指针。此参数描述请求的流格式， 配件可使用此信息配置其渲染数据通路。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>true：接受该流。</li> <li>false：不接受。</li> </ul> |

**参考：**

[OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_registerstartcallback)


### OH_AudioAccessory_OnOutputAuthorizationCallback()

```c
typedef void (*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory *accessory, void *userData, OH_Audio_AccessoryOutputAuthorizationState state)
```

**描述：**

接收虚拟扬声器（输出配件）用户授权结果的回调函数。<br> <b>触发时机：</b>调用方调用[OH_AudioAccessoryManager_RequestOutputAuthorization()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_requestoutputauthorization)后， 系统异步处理用户授权。当用户授权或拒绝，或发生系统错误时，框架通过此回调返回最终状态。

<!--Device-typedef void (*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory *accessory, void *userData, OH_Audio_AccessoryOutputAuthorizationState state)--><!--Device-typedef void (*OH_AudioAccessory_OnOutputAuthorizationCallback)(OH_AudioAccessory *accessory, void *userData, OH_Audio_AccessoryOutputAuthorizationState state)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] 正在授权的音频配件。 |
| void \*userData | [in] 请求授权时通过[OH_AudioAccessoryManager_RequestOutputAuthorization()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_requestoutputauthorization)传入的用户数据指针。 |
| [OH_Audio_AccessoryOutputAuthorizationState](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputauthorizationstate) state | [in] 最终授权状态。仅当状态为AUDIO_ACCESSORY_OUTPUT_AUTHORIZATION_STATE_AUTHORIZED时， 调用方才被允许调用[OH_AudioAccessoryManager_Connected()](capi-native-audio-accessory-manager-h.md#oh_audioaccessorymanager_connected)。 |

### OH_Audio_AccessoryOutputStream_StartCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**描述：**

输出流启动事件回调函数。<br> <b>触发时机：</b>流成功启动并准备好读取播放音频数据后触发。 此回调返回后，可以调用[OH_Audio_AccessoryOutputStreamManager_Read()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_read)读取播放音频数据。

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_StartCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 已启动的输出流引用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>true：启动事件处理成功。</li> <li>false：启动事件处理失败。</li> </ul> |

### OH_Audio_AccessoryOutputStream_StopCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**描述：**

输出流停止事件回调函数。<br> 触发时机：</b>流停止后触发。 此回调返回后，必须停止调用[OH_Audio_AccessoryOutputStreamManager_Read()](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstreammanager_read)。流句柄仍然有效，可以再次启动。

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_StopCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 已停止的输出流引用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>true：停止事件处理成功。</li> <li>false：停止事件处理失败。</li> </ul> |

### OH_Audio_AccessoryOutputStream_ReleaseCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**描述：**

输出流释放事件回调函数。<br> <b>触发时机：</b>流正在被释放时触发。这是流的最后一个回调。 此回调返回后，流句柄不再有效，不得继续使用。

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 已释放的输出流引用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>true：释放事件处理成功。</li> <li>false：释放事件处理失败。</li> </ul> |

### OH_Audio_AccessoryOutputStream_GetLatencyCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint32_t *latency)
```

**描述：**

查询输出流当前时延的回调函数。<br> <b>触发时机：</b>当框架需要获取配件流上报的当前时延值时触发。

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint32_t *latency)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint32_t *latency)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流引用。 |
| uint32_t \*latency | [out] 输出参数，返回时延值，单位为毫秒。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>true：获取时延成功。</li> <li>false：获取时延失败。</li> </ul> |

### OH_Audio_AccessoryOutputStream_GetFramePositionCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint64_t *frames, int64_t *timestamp)
```

**描述：**

查询输出流当前帧位置的回调函数。<br> <b>触发时机：</b>当框架需要获取配件流上报的当前呈现位置时触发。

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint64_t *frames, int64_t *timestamp)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream, uint64_t *frames, int64_t *timestamp)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流引用。 |
| uint64_t \*frames | [out] 输出参数，返回自该输出流最近一次成功启动以来累计呈现（播完）的音频帧数。 |
| int64_t \*timestamp | [out] 输出参数，返回与{@p frames}对应的时间戳。 时间戳必须使用CLOCK_MONOTONIC时间基准，以纳秒为单位， 表示{@p frames}所标识帧被呈现时的单调时钟时间。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>true：获取位置成功。</li> <li>false：获取位置失败。</li> </ul> |

### OH_Audio_AccessoryOutputStream_FlushCallback()

```c
typedef bool (*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)
```

**描述：**

刷新输出流的回调函数。丢弃已缓冲的播放数据。

<!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)--><!--Device-typedef bool (*OH_Audio_AccessoryOutputStream_FlushCallback)(OH_AudioAccessory *accessory, OH_Audio_AccessoryOutputStream *stream)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] 拥有该流的音频配件。 |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流引用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | true：处理成功；false：处理失败。 |

### OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StartCallback callback)
```

**描述：**

注册输出流启动事件回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StartCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStartCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StartCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流句柄指针。 |
| [OH_Audio_AccessoryOutputStream_StartCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_startcallback) callback | [in] 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result)：函数执行成功。</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result)：参数为空。</li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)：在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)外部调用或流已释放。</li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StopCallback callback)
```

**描述：**

注册输出流停止事件回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StopCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterStopCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_StopCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流句柄指针。 |
| [OH_Audio_AccessoryOutputStream_StopCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_stopcallback) callback | [in] 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result)：函数执行成功。</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result)：参数为空。</li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)：在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)外部调用或流已释放。</li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)
```

**描述：**

注册输出流释放事件回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterReleaseCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_ReleaseCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流句柄指针。 |
| [OH_Audio_AccessoryOutputStream_ReleaseCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_releasecallback) callback | [in] 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result)：函数执行成功。</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result)：参数为空。</li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)：在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)外部调用或流已释放。</li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)
```

**描述：**

注册输出流时延查询回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterLatencyCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetLatencyCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流句柄指针。 |
| [OH_Audio_AccessoryOutputStream_GetLatencyCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_getlatencycallback) callback | [in] 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result)：函数执行成功。</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result)：参数为空。</li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)：在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)外部调用或流已释放。</li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)
```

**描述：**

注册输出流帧位置查询回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFramePositionCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_GetFramePositionCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流句柄指针。 |
| [OH_Audio_AccessoryOutputStream_GetFramePositionCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_getframepositioncallback) callback | [in] 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result)：函数执行成功。</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result)：参数为空。</li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)：在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)外部调用或流已释放。</li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)
```

**描述：**

注册输出流刷新事件回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调必须注册。如果未注册，音频框架将拒绝流创建并触发清理。

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_RegisterFlushCallback(OH_Audio_AccessoryOutputStream *stream, OH_Audio_AccessoryOutputStream_FlushCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流句柄指针。 |
| [OH_Audio_AccessoryOutputStream_FlushCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audio_accessoryoutputstream_flushcallback) callback | [in] 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result)：函数执行成功。</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result)：参数为空。</li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)：在[OH_AudioAccessory_OpenOutputStreamCallback](capi-native-audio-accessory-output-stream-manager-h.md#oh_audioaccessory_openoutputstreamcallback)外部调用或流已释放。</li> </ul> |

### OH_Audio_AccessoryOutputStreamManager_Read()

```c
OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream *stream, uint8_t *data, uint32_t dataSize)
```

**描述：**

从音频配件输出流读取播放音频数据。<br> 此接口为阻塞接口。调用后，函数将阻塞直到整帧数据读取成功或发生错误。 每次调用必须读取完整20ms的音频数据。调用方必须确保dataSize与当前流配置下 20ms对应的字节数一致。如果dataSize不匹配20ms的音频数据， 本函数返回[AUDIOCOMMON_RESULT_ERROR_FRAME_LENGTH_MISMATCH](capi-native-audio-common-h.md#oh_audiocommon_result)。 调用方必须以20ms的节奏调用此函数，即每次调用读取20ms音频数据， 连续两次调用之间的间隔也必须为20ms。 如果流缓冲区当前没有足够的可读数据容纳整帧数据，本函数将阻塞直到有足够数据或发生错误。 此接口不支持部分帧读取。如果最后一帧不足20ms的音频数据， 调用方可以在读取后用零填充至20ms。<br> <b>调用上下文与并发：</b><br> 本函数对同一流不可重入。建议调用方仅使用一个线程串行地从同一流读取音频数据。 如果本函数与同一流的停止或释放回调并发调用，当停止或释放操作先于本函数获取锁完成时， 本函数返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。

<!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream *stream, uint8_t *data, uint32_t dataSize)--><!--Device-OH_AudioCommon_Result OH_Audio_AccessoryOutputStreamManager_Read(OH_Audio_AccessoryOutputStream *stream, uint8_t *data, uint32_t dataSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Audio_AccessoryOutputStream](capi-ohaudio-oh-audio-accessoryoutputstream.md) \*stream | [in] 输出流句柄指针。 |
| uint8_t \*data | [out] 音频数据缓冲区指针，不可为空。 |
| uint32_t dataSize | [in] 音频数据缓冲区大小，单位为字节，必须大于0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result)：函数执行成功。</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result)：参数为空。</li> <li>[AUDIOCOMMON_RESULT_ERROR_FRAME_LENGTH_MISMATCH](capi-native-audio-common-h.md#oh_audiocommon_result)：dataSize与当前流配置下20ms音频数据不对应。</li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)：流未启动或必须注册的流回调未全部注册。</li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result)：音频服务进程死亡。</li> </ul> |


