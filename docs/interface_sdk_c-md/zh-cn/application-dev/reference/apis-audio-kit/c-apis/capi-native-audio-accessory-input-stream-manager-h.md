# native_audio_accessory_input_stream_manager.h

## 概述

声明音频配件输入流管理器相关接口。 <br>本文件提供的接口用于管理音频配件的输入音频流，包括回调注册、音频数据写入和缓冲区查询等功能。

**库：** libohaudio.so

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**相关模块：** [OHAudio](capi-audio-kit-ohaudio.md)

## 汇总

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef bool (\*OH_AudioAccessory_OpenInputStreamCallback)(OH_AudioAccessory \*accessory, OH_AudioAccessoryInputStream \*stream, OH_AudioStreamInfo \*streamInfo)](#oh_audioaccessory_openinputstreamcallback) | OH_AudioAccessory_OpenInputStreamCallback | 在音频附件上打开输入流的回调。<br> <b>When Called:</b>音频框架在 应用程序从该音频附件请求音频捕获。 框架将流的音频流信息传递给 打开，这样附件就可以准备相应的数据路径了。<br> <b>Usage Requirements:</b>在此回调中，您必须调用 {@链接OH_AudioAccessoryInputStreamManager_RegisterStartCallback}， {@链接OH_AudioAccessoryInputStreamManager_RegisterStopCallback}， {@链接OH_AudioAccessoryInputStreamManager_RegisterReleaseCallback}， {@链接OH_AudioAccessoryInputStreamManager_RegisterLatencyCallback}，以及 {@链接OH_AudioAccessoryInputStreamManager_RegisterFramePositionCallback}注册必需的流回调。此回调是唯一允许注册回调的时机。在此回调中还可调用[OH_AudioAccessoryInputStreamManager_RegisterSetMuteCallback()](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstreammanager_registersetmutecallback)注册可选的静音通知回调； 如果未注册，配件侧将无法收到静音状态通知，可能导致静音状态不同步 （例如界面显示的静音状态与实际不一致）。 |
| [typedef bool (\*OH_AudioAccessoryInputStream_StartCallback)(OH_AudioAccessory \*accessory, OH_AudioAccessoryInputStream \*stream)](#oh_audioaccessoryinputstream_startcallback) | OH_AudioAccessoryInputStream_StartCallback | 流开始事件的回调。<br> <b>When Called:</b>流成功启动并就绪后 来接收音频数据。在此回调返回后，您可以调用Write() 来发送音频数据。 |
| [typedef bool (\*OH_AudioAccessoryInputStream_StopCallback)(OH_AudioAccessory \*accessory, OH_AudioAccessoryInputStream \*stream)](#oh_audioaccessoryinputstream_stopcallback) | OH_AudioAccessoryInputStream_StopCallback | 流停止事件的回调。<br> <b>When Called:</b>停止流后。在此回调之后 返回，则必须停止调用Write()。流句柄仍然存在 有效，可以再次启动。 |
| [typedef bool (\*OH_AudioAccessoryInputStream_ReleaseCallback)(OH_AudioAccessory \*accessory, OH_AudioAccessoryInputStream \*stream)](#oh_audioaccessoryinputstream_releasecallback) | OH_AudioAccessoryInputStream_ReleaseCallback | 流释放事件回调。<br> <b>When Called:</b>流释放时。这一直都是 流的最后一个回调。此回调返回后，流 句柄不再有效，不得使用。 |
| [typedef bool (\*OH_AudioAccessoryInputStream_GetLatencyCallback)(OH_AudioAccessory \*accessory, OH_AudioAccessoryInputStream \*stream, int32_t \*latency)](#oh_audioaccessoryinputstream_getlatencycallback) | OH_AudioAccessoryInputStream_GetLatencyCallback | 查询流的当前时延回调。<br> <b>When Called:</b>框架何时需要当前延迟值 由辅助流报告。 |
| [typedef bool (\*OH_AudioAccessoryInputStream_GetFramePositionCallback)(OH_AudioAccessory \*accessory, OH_AudioAccessoryInputStream \*stream, int64_t \*framePosition, int64_t \*timestamp)](#oh_audioaccessoryinputstream_getframepositioncallback) | OH_AudioAccessoryInputStream_GetFramePositionCallback | 查询码流当前帧位置回调。<br> <b>When Called:</b>框架何时需要当前捕获位置 由辅助流报告。 |
| [typedef bool (\*OH_AudioAccessoryInputStream_SetMuteCallback)(OH_AudioAccessory \*accessory, OH_AudioAccessoryInputStream \*stream, bool mute)](#oh_audioaccessoryinputstream_setmutecallback) | OH_AudioAccessoryInputStream_SetMuteCallback | 设置音频配件输入流静音状态的回调函数，用于通知配件侧。<br> <b>触发时机：</b>当系统请求对输入流静音或取消静音时触发此回调。 配件收到此回调后应应用该静音状态。配件仍应该继续以正常20ms节奏调用 [OH_AudioAccessoryInputStreamManager_Write()](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstreammanager_write)写入静音（零填充）音频数据， 而非停止写入数据。这样可以维持流的时序节奏，避免潜在的时序问题。 |
| [OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterStartCallback(OH_AudioAccessoryInputStream \*stream, OH_AudioAccessoryInputStream_StartCallback callback)](#oh_audioaccessoryinputstreammanager_registerstartcallback) | - | 注册输入流启动事件回调函数。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。 |
| [OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterStopCallback(OH_AudioAccessoryInputStream \*stream, OH_AudioAccessoryInputStream_StopCallback callback)](#oh_audioaccessoryinputstreammanager_registerstopcallback) | - | 注册输入流停止事件回调函数。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。 |
| [OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterReleaseCallback(OH_AudioAccessoryInputStream \*stream, OH_AudioAccessoryInputStream_ReleaseCallback callback)](#oh_audioaccessoryinputstreammanager_registerreleasecallback) | - | 注册输入流释放事件回调函数。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。 |
| [OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterLatencyCallback(OH_AudioAccessoryInputStream \*stream, OH_AudioAccessoryInputStream_GetLatencyCallback callback)](#oh_audioaccessoryinputstreammanager_registerlatencycallback) | - | 注册输入流时延查询回调函数。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。 |
| [OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterFramePositionCallback(OH_AudioAccessoryInputStream \*stream, OH_AudioAccessoryInputStream_GetFramePositionCallback callback)](#oh_audioaccessoryinputstreammanager_registerframepositioncallback) | - | 注册输入流帧位置查询回调函数，用于查询输入流当前采集位置。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。 |
| [OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterSetMuteCallback(OH_AudioAccessoryInputStream \*stream, OH_AudioAccessoryInputStream_SetMuteCallback callback)](#oh_audioaccessoryinputstreammanager_registersetmutecallback) | - | 注册输入流静音状态通知回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenInputStreamCallback](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessory_openinputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调为可选。如果未注册，配件侧将无法收到静音状态通知，可能导致静音状态不同步。 |
| [OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_Write(OH_AudioAccessoryInputStream \*stream, const uint8_t \*data, uint32_t dataSize)](#oh_audioaccessoryinputstreammanager_write) | - | 向音频配件输入流写入音频数据。 <br>并发限制： <br>同一输入流不支持并发调用本函数。建议调用方仅使用一个线程串行地向同一输入流写入音频数据。如果本函数与同一输入流的停止或释放回调并发调用，当停止或释放操作先完成时， 本函数返回AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE。 |
| [OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_GetWritableSize(OH_AudioAccessoryInputStream \*stream, uint32_t \*writableSize)](#oh_audioaccessoryinputstreammanager_getwritablesize) | - | 获取音频配件输入流缓冲区的可写大小。 |

## 函数说明

### OH_AudioAccessory_OpenInputStreamCallback()

```c
typedef bool (*OH_AudioAccessory_OpenInputStreamCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, OH_AudioStreamInfo *streamInfo)
```

**描述：**

在音频附件上打开输入流的回调。<br> <b>When Called:</b>音频框架在 应用程序从该音频附件请求音频捕获。 框架将流的音频流信息传递给 打开，这样附件就可以准备相应的数据路径了。<br> <b>Usage Requirements:</b>在此回调中，您必须调用 {@链接OH_AudioAccessoryInputStreamManager_RegisterStartCallback}， {@链接OH_AudioAccessoryInputStreamManager_RegisterStopCallback}， {@链接OH_AudioAccessoryInputStreamManager_RegisterReleaseCallback}， {@链接OH_AudioAccessoryInputStreamManager_RegisterLatencyCallback}，以及 {@链接OH_AudioAccessoryInputStreamManager_RegisterFramePositionCallback}注册必需的流回调。此回调是唯一允许注册回调的时机。在此回调中还可调用[OH_AudioAccessoryInputStreamManager_RegisterSetMuteCallback()](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstreammanager_registersetmutecallback)注册可选的静音通知回调； 如果未注册，配件侧将无法收到静音状态通知，可能导致静音状态不同步 （例如界面显示的静音状态与实际不一致）。

<!--Device-typedef bool (*OH_AudioAccessory_OpenInputStreamCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, OH_AudioStreamInfo *streamInfo)--><!--Device-typedef bool (*OH_AudioAccessory_OpenInputStreamCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, OH_AudioStreamInfo *streamInfo)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | 打开流的音频附件。 |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 对新创建的输入流的引用。 使用此句柄通过Register...Callback注册回调。 |
| OH_AudioStreamInfo \*streamInfo | 码流的音频码流信息指针。 正在打开。该参数用于描述请求的码流格式。 可以由附件用于配置其数据路径。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>`true`如果接受流。</li> <li>`false`否则。</li> </ul> |

**参考：**

[OH_AudioAccessoryInputStreamManager_RegisterStartCallback()](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstreammanager_registerstartcallback)


### OH_AudioAccessoryInputStream_StartCallback()

```c
typedef bool (*OH_AudioAccessoryInputStream_StartCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream)
```

**描述：**

流开始事件的回调。<br> <b>When Called:</b>流成功启动并就绪后 来接收音频数据。在此回调返回后，您可以调用Write() 来发送音频数据。

<!--Device-typedef bool (*OH_AudioAccessoryInputStream_StartCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream)--><!--Device-typedef bool (*OH_AudioAccessoryInputStream_StartCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | 拥有此流的音频配件。 |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 对启动的输入流的引用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>`true`如果成功处理开始事件</li> <li>`false`否则。</li> </ul> |

### OH_AudioAccessoryInputStream_StopCallback()

```c
typedef bool (*OH_AudioAccessoryInputStream_StopCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream)
```

**描述：**

流停止事件的回调。<br> <b>When Called:</b>停止流后。在此回调之后 返回，则必须停止调用Write()。流句柄仍然存在 有效，可以再次启动。

<!--Device-typedef bool (*OH_AudioAccessoryInputStream_StopCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream)--><!--Device-typedef bool (*OH_AudioAccessoryInputStream_StopCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | 拥有此流的音频配件。 |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 对已停止的输入流的引用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>`true`如果停止事件处理成功</li> <li>`false`否则。</li> </ul> |

### OH_AudioAccessoryInputStream_ReleaseCallback()

```c
typedef bool (*OH_AudioAccessoryInputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream)
```

**描述：**

流释放事件回调。<br> <b>When Called:</b>流释放时。这一直都是 流的最后一个回调。此回调返回后，流 句柄不再有效，不得使用。

<!--Device-typedef bool (*OH_AudioAccessoryInputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream)--><!--Device-typedef bool (*OH_AudioAccessoryInputStream_ReleaseCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | 拥有此流的音频配件。 |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 对被释放的输入流的引用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>`true`如果释放事件处理成功</li> <li>`false`否则。</li> </ul> |

### OH_AudioAccessoryInputStream_GetLatencyCallback()

```c
typedef bool (*OH_AudioAccessoryInputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, int32_t *latency)
```

**描述：**

查询流的当前时延回调。<br> <b>When Called:</b>框架何时需要当前延迟值 由辅助流报告。

<!--Device-typedef bool (*OH_AudioAccessoryInputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, int32_t *latency)--><!--Device-typedef bool (*OH_AudioAccessoryInputStream_GetLatencyCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, int32_t *latency)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | 拥有此流的音频配件。 |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 对输入流的引用。 |
| int32_t \*latency | 输出参数。返回延迟（以毫秒为单位）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>`true`如果成功获取延迟</li> <li>`false`否则。</li> </ul> |

### OH_AudioAccessoryInputStream_GetFramePositionCallback()

```c
typedef bool (*OH_AudioAccessoryInputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, int64_t *framePosition, int64_t *timestamp)
```

**描述：**

查询码流当前帧位置回调。<br> <b>When Called:</b>框架何时需要当前捕获位置 由辅助流报告。

<!--Device-typedef bool (*OH_AudioAccessoryInputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, int64_t *framePosition, int64_t *timestamp)--><!--Device-typedef bool (*OH_AudioAccessoryInputStream_GetFramePositionCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, int64_t *framePosition, int64_t *timestamp)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | 拥有此流的音频配件。 |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 对输入流的引用。 |
| int64_t \*framePosition | 输出参数。返回音频的累计数量 自该输入最近一次成功启动以来捕获的帧 流。 |
| int64_t \*timestamp | 输出参数。返回捕获时间戳 对应{@p framePosition}上报的帧位置。 时间戳必须使用CLOCK_MONOTONIC时基，并且是 以纳秒表示。它表示单调时钟时间在 捕获了{@p framePosition}所标识的帧。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>`true`如果成功获取帧位置</li> <li>`false`否则。</li> </ul> |

### OH_AudioAccessoryInputStream_SetMuteCallback()

```c
typedef bool (*OH_AudioAccessoryInputStream_SetMuteCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, bool mute)
```

**描述：**

设置音频配件输入流静音状态的回调函数，用于通知配件侧。<br> <b>触发时机：</b>当系统请求对输入流静音或取消静音时触发此回调。 配件收到此回调后应应用该静音状态。配件仍应该继续以正常20ms节奏调用 [OH_AudioAccessoryInputStreamManager_Write()](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstreammanager_write)写入静音（零填充）音频数据， 而非停止写入数据。这样可以维持流的时序节奏，避免潜在的时序问题。

<!--Device-typedef bool (*OH_AudioAccessoryInputStream_SetMuteCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, bool mute)--><!--Device-typedef bool (*OH_AudioAccessoryInputStream_SetMuteCallback)(OH_AudioAccessory *accessory, OH_AudioAccessoryInputStream *stream, bool mute)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessory](capi-ohaudio-oh-audioaccessory.md) \*accessory | [in] 拥有该流的音频配件。 |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | [in] 输入流引用。 |
| bool mute | [in] true表示将输入流静音；false表示取消静音。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | <ul> <li>true：静音状态处理成功。</li> <li>false：处理失败。</li> </ul> |

### OH_AudioAccessoryInputStreamManager_RegisterStartCallback()

```c
OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterStartCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_StartCallback callback)
```

**描述：**

注册输入流启动事件回调函数。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。

<!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterStartCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_StartCallback callback)--><!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterStartCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_StartCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 输入流句柄指针。 |
| [OH_AudioAccessoryInputStream_StartCallback](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstream_startcallback) callback | 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：未在OH_AudioAccessory_OpenInputStreamCallback执行期间调用，或输入流已经释放。 |

### OH_AudioAccessoryInputStreamManager_RegisterStopCallback()

```c
OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterStopCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_StopCallback callback)
```

**描述：**

注册输入流停止事件回调函数。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。

<!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterStopCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_StopCallback callback)--><!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterStopCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_StopCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 输入流句柄指针。 |
| [OH_AudioAccessoryInputStream_StopCallback](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstream_stopcallback) callback | 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：未在OH_AudioAccessory_OpenInputStreamCallback执行期间调用，或输入流已经释放。 |

### OH_AudioAccessoryInputStreamManager_RegisterReleaseCallback()

```c
OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterReleaseCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_ReleaseCallback callback)
```

**描述：**

注册输入流释放事件回调函数。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。

<!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterReleaseCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_ReleaseCallback callback)--><!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterReleaseCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_ReleaseCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 输入流句柄指针。 |
| [OH_AudioAccessoryInputStream_ReleaseCallback](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstream_releasecallback) callback | 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：未在OH_AudioAccessory_OpenInputStreamCallback执行期间调用，或输入流已经释放。 |

### OH_AudioAccessoryInputStreamManager_RegisterLatencyCallback()

```c
OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterLatencyCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_GetLatencyCallback callback)
```

**描述：**

注册输入流时延查询回调函数。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。

<!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterLatencyCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_GetLatencyCallback callback)--><!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterLatencyCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_GetLatencyCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 输入流句柄指针。 |
| [OH_AudioAccessoryInputStream_GetLatencyCallback](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstream_getlatencycallback) callback | 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：未在OH_AudioAccessory_OpenInputStreamCallback执行期间调用，或输入流已经释放。 |

### OH_AudioAccessoryInputStreamManager_RegisterFramePositionCallback()

```c
OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterFramePositionCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_GetFramePositionCallback callback)
```

**描述：**

注册输入流帧位置查询回调函数，用于查询输入流当前采集位置。应用需要通过音频配件输入流采集音频时，需注册此回调。如果未注册，音频系统将拒绝创建输入流并清理相关资源。

<!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterFramePositionCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_GetFramePositionCallback callback)--><!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterFramePositionCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_GetFramePositionCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 输入流句柄指针。 |
| [OH_AudioAccessoryInputStream_GetFramePositionCallback](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstream_getframepositioncallback) callback | 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：未在OH_AudioAccessory_OpenInputStreamCallback执行期间调用，或输入流已经释放。 |

### OH_AudioAccessoryInputStreamManager_RegisterSetMuteCallback()

```c
OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterSetMuteCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_SetMuteCallback callback)
```

**描述：**

注册输入流静音状态通知回调函数。<br> <b>关键约束：注册时机限制</b><br> 此函数必须在[OH_AudioAccessory_OpenInputStreamCallback](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessory_openinputstreamcallback)执行期间调用。 在其他任何时间调用此函数将返回[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)。<br> <b>要求：</b>此回调为可选。如果未注册，配件侧将无法收到静音状态通知，可能导致静音状态不同步。

<!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterSetMuteCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_SetMuteCallback callback)--><!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_RegisterSetMuteCallback(OH_AudioAccessoryInputStream *stream, OH_AudioAccessoryInputStream_SetMuteCallback callback)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | [in] 输入流句柄指针。 |
| [OH_AudioAccessoryInputStream_SetMuteCallback](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessoryinputstream_setmutecallback) callback | [in] 回调函数指针，不可为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result)：函数执行成功。</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result)：参数为空。</li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result)：在[OH_AudioAccessory_OpenInputStreamCallback](capi-native-audio-accessory-input-stream-manager-h.md#oh_audioaccessory_openinputstreamcallback)外部调用或流已释放。</li> </ul> |

### OH_AudioAccessoryInputStreamManager_Write()

```c
OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_Write(OH_AudioAccessoryInputStream *stream, const uint8_t *data, uint32_t dataSize)
```

**描述：**

向音频配件输入流写入音频数据。 <br>并发限制： <br>同一输入流不支持并发调用本函数。建议调用方仅使用一个线程串行地向同一输入流写入音频数据。如果本函数与同一输入流的停止或释放回调并发调用，当停止或释放操作先完成时， 本函数返回AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE。

<!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_Write(OH_AudioAccessoryInputStream *stream, const uint8_t *data, uint32_t dataSize)--><!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_Write(OH_AudioAccessoryInputStream *stream, const uint8_t *data, uint32_t dataSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 输入流句柄指针。 |
| const uint8_t \*data | 音频数据缓冲区指针，不可为空。 |
| uint32_t dataSize | 音频数据大小，单位为字节（Byte），需大于0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_FRAME_LENGTH_MISMATCH：音频数据帧长度与当前输入流配置不匹配。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：输入流未启动或需注册的流回调未全部注册。<br>AUDIOCOMMON_RESULT_ERROR_SYSTEM：音频服务进程死亡。 |

### OH_AudioAccessoryInputStreamManager_GetWritableSize()

```c
OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_GetWritableSize(OH_AudioAccessoryInputStream *stream, uint32_t *writableSize)
```

**描述：**

获取音频配件输入流缓冲区的可写大小。

<!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_GetWritableSize(OH_AudioAccessoryInputStream *stream, uint32_t *writableSize)--><!--Device-OH_AudioCommon_Result OH_AudioAccessoryInputStreamManager_GetWritableSize(OH_AudioAccessoryInputStream *stream, uint32_t *writableSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioAccessoryInputStream](capi-ohaudio-oh-audioaccessoryinputstream.md) \*stream | 输入流句柄指针。 |
| uint32_t \*writableSize | 输出参数，返回可写入大小，单位为字节（Byte）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AudioCommon_Result | AUDIOCOMMON_RESULT_SUCCESS：函数执行成功。<br>AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM：参数为空。<br>AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE：输入流已经释放。 |


