# native_audio_suite_engine.h（系统接口）

## 概述

声明与音频编创相关接口。（包括引擎、管线、节点）。

**库：** libohaudiosuite.so

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 22

**系统接口：** 此接口为系统接口。

**相关模块：** [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

## 汇总

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [int32_t OH_AudioSuiteEngine_MetaRenderFrame(OH_AudioSuitePipeline\* audioSuitePipeline, OH_AudioSuite_MetaFrame\* metaFrame, int32_t\* responseAudioSize, int32_t\* responseMetaSize, bool\* finishedFlag)（系统接口）](#oh_audiosuiteengine_metarenderframe) | - | 应用程序使用此接口进行音频数据和元数据处理。 应用需在metaFrame结构体中指定audioData和metaData指针及其对应的大小（AudioDataSize和metaDataSize）。 <br>处理完成后，实际输出的数据大小将通过responseAudioSize和responseMetaSize返回。<br>**系统接口：** 此接口为系统接口。 |
| [int32_t OH_AudioSuiteNodeBuilderSystem_SetNodeType(OH_AudioNodeBuilder\* builder, OH_AudioSuite_SystemNodeType type)（系统接口）](#oh_audiosuitenodebuildersystem_setnodetype) | - | 设置要由构建器创建的音频节点类型。<br>**系统接口：** 此接口为系统接口。 |
| [int32_t OH_AudioSuiteNodeBuilderSystem_SetFormat(OH_AudioNodeBuilder\* builder, OH_AudioSuite_SystemNodeFormat audioFormat)（系统接口）](#oh_audiosuitenodebuildersystem_setformat) | - | 设置节点支持的音频格式。<br>**系统接口：** 此接口为系统接口。 |
| [typedef int32_t (\*OH_InputNode_RequestMetaDataCallback)(OH_AudioNode\* audioNode, void\* userData, OH_AudioSuite_MetaFrame\* metaFrame, int32_t\* responseMetaDataSize, bool\* finished)（系统接口）](#oh_inputnode_requestmetadatacallback) | OH_InputNode_RequestMetaDataCallback | 请求元数据的回调函数，仅[INPUT_NODE_TYPE_DEFAULT](capi-native-audio-suite-base-h.md#oh_audionode_type)支持此设置。 每当应用程序或用户调用[OH_AudioSuiteEngine_MetaRenderFrame()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuiteengine_metarenderframe)时， 则会触发一次回调。<br>**系统接口：** 此接口为系统接口。 |
| [int32_t OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback(OH_AudioNodeBuilder\* builder, OH_InputNode_RequestMetaDataCallback callback, void\* userData)（系统接口）](#oh_audiosuitenodebuilder_setrequestmetadatacallback) | - | 配置当前输入节点构造器的写入音频数据和元数据回调函数。只有[INPUT_NODE_TYPE_DEFAULT](capi-native-audio-suite-base-h.md#oh_audionode_type)支持该设置。<br>**系统接口：** 此接口为系统接口。 |
| [int32_t OH_AudioSuiteEngineSystem_SetAudioFormat(OH_AudioNode\* audioNode, OH_AudioSuite_SystemNodeFormat\* audioFormat)（系统接口）](#oh_audiosuiteenginesystem_setaudioformat) | - | 设置输入输出节点的音频格式，指定音频源的音频格式输入节点，或为输出节点指定目标音频格式。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool \*isSupported)（系统接口）](#oh_audiosuite_issystemnodetypesupported) | - | 查询系统是否支持创建指定的系统效果节点类型。 可在创建节点前调用本接口，提前处理不支持的节点类型。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode \*audioNode, int32_t \*latencyMs)（系统接口）](#oh_audiosuite_getsystemnodelatency) | - | 获取系统效果节点的处理时延。 节点需要先积累一定时长的输入数据，才开始产出输出数据。输出数据相对输入数据滞后的时长，即为该时延。<br>**系统接口：** 此接口为系统接口。 |
| [int32_t OH_AudioSuiteEngineSystem_SetNodeParam(OH_AudioNode\* audioNode, uint8_t\* param, uint32_t paramSize)（系统接口）](#oh_audiosuiteenginesystem_setnodeparam) | - | 设置系统节点的参数。<br>**系统接口：** 此接口为系统接口。 |
| [int32_t OH_AudioSuiteEngineSystem_GetNodeParam(OH_AudioNode\* audioNode, uint8_t\* param, uint32_t paramSize)（系统接口）](#oh_audiosuiteenginesystem_getnodeparam) | - | 获取系统节点的参数。<br>**系统接口：** 此接口为系统接口。 |
| [int32_t OH_AudioSuiteEngineSystem_GetNodeInOutSize(OH_AudioNode\* audioNode, uint32_t\* inSize, uint32_t\* outSize)（系统接口）](#oh_audiosuiteenginesystem_getnodeinoutsize) | - | 获取系统节点的输入和输出帧大小。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode \*audioNode, OH_AudioSuite_MetronomeStyleNames \*styleNames)（系统接口）](#oh_audiosuite_getsupportedmetronomestyles) | - | 获取节拍器节点支持的所有风格名。 在支持节拍器效果节点的设备上，列表始终包含“none”风格。设置为“none”风格时，节点仅对输入音频做变速， 输出音频数据不包含节拍效果。未通过[OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource)安装资源时，列表仅含“none”。 安装资源后，列表为“none”与已安装风格的并集。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode \*audioNode, const void \*profile, int32_t profileSize)（系统接口）](#oh_audiosuite_setmetronomeprofile) | - | 设置节拍器节点的输入音频分析结果。 profile是输入音频的分析结果，包含节拍（beats）、强拍（downbeats）、歌曲结构（song structure）、 人声活动检测结果（voice activity detection，VAD）。只能在管线状态为 [OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时设置。 未设置profile时调用[OH_AudioSuiteEngine_StartPipeline()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_startpipeline)返回[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result)。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode \*audioNode, const char \*styleName)（系统接口）](#oh_audiosuite_setmetronomestyle) | - | 设置节拍器节点的风格名。 管线运行或停止期间均可设置，新值在下一帧边界生效。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode \*audioNode, char \*styleName, uint32_t styleNameSize)（系统接口）](#oh_audiosuite_getmetronomestyle) | - | 获取节拍器节点的风格名。 节拍器节点未通过[OH_AudioSuite_SetMetronomeStyle()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_setmetronomestyle)设置风格名时，返回“none”。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode \*audioNode, uint32_t bpm)（系统接口）](#oh_audiosuite_setmetronomebpm) | - | 设置节拍器节点的速度。 取值0表示不对输入音频做速度调整。如果节点未通过该接口设置bpm（beats per minute），则默认值为0。 管线运行或停止期间均可设置，新值在下一帧边界生效。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode \*audioNode, uint32_t \*bpm)（系统接口）](#oh_audiosuite_getmetronomebpm) | - | 获取节拍器节点的速度。 节拍器节点未通过[OH_AudioSuite_SetMetronomeBpm()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_setmetronomebpm)设置bpm时，返回0。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode \*audioNode, float inputLoudness)（系统接口）](#oh_audiosuite_setmetronomeinputloudness) | - | 设置节拍器节点的输入音频平均响度。 输入音频的平均响度，生成节拍器的音频响度以此为参考生成。 只能在管线状态为[OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时设置。<br>**系统接口：** 此接口为系统接口。 |
| [typedef void (\*OH_AudioSuite_ResourceInstallCallback)(void \*userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)（系统接口）](#oh_audiosuite_resourceinstallcallback) | OH_AudioSuite_ResourceInstallCallback | 定义资源安装请求完成时的回调方法类型。 [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource)调用成功、框架异步安装完成后，触发回调时调用。 [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource)调用失败时不触发回调。<br>**系统接口：** 此接口为系统接口。 |
| [OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo \*files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void \*userData)（系统接口）](#oh_audiosuite_installresource) | - | 将节点资源安装到音频编创系统服务。 安装的资源供管线运行时对应节点的算法使用。接口仅下发任务，最终安装结果通过callback回调上报。 任一文件失败时，本次已安装的文件会被清理。每个资源类型仅可安装一次，不支持重复安装。<br>**系统接口：** 此接口为系统接口。 |

## 函数说明

### OH_AudioSuiteEngine_MetaRenderFrame()

```c
int32_t OH_AudioSuiteEngine_MetaRenderFrame(OH_AudioSuitePipeline* audioSuitePipeline, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseAudioSize, int32_t* responseMetaSize, bool* finishedFlag)
```

**描述：**

应用程序使用此接口进行音频数据和元数据处理。 应用需在metaFrame结构体中指定audioData和metaData指针及其对应的大小（AudioDataSize和metaDataSize）。 <br>处理完成后，实际输出的数据大小将通过responseAudioSize和responseMetaSize返回。

<!--Device-int32_t OH_AudioSuiteEngine_MetaRenderFrame(OH_AudioSuitePipeline* audioSuitePipeline, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseAudioSize, int32_t* responseMetaSize, bool* finishedFlag)--><!--Device-int32_t OH_AudioSuiteEngine_MetaRenderFrame(OH_AudioSuitePipeline* audioSuitePipeline, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseAudioSize, int32_t* responseMetaSize, bool* finishedFlag)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioSuitePipeline](capi-ohaudiosuite-oh-audiosuitepipelinestruct.md)\* audioSuitePipeline | 音频编创管线句柄。通过[OH_AudioSuiteEngine_CreatePipeline()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createpipeline)获取。 |
| [OH_AudioSuite_MetaFrame](capi-ohaudiosuite-oh-audiosuite-metaframe-sys.md)\* metaFrame | 音频元数据帧结构体指针。 |
| int32_t\* responseAudioSize | 接口实际写入的音频数据的大小，单位是字节(Byte)。 |
| int32_t\* responseMetaSize | 接口实际写入的元数据的大小，单位是字节(Byte)。 |
| bool\* finishedFlag | 该标志用于向用户指示是否已完成所有数据处理。 true表示所有数据处理已完成，应用不应再调用此接口；false表示数据处理尚未完成。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>202 非系统应用调用了此系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数为空指针或其他非法值。</li> <li>[AUDIOSUITE_ERROR_PIPELINE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 管线不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 管线不在运行状态。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)管线渲染已完成（之前调用该接口时finishedFlag已写入为true）。</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 操作处理超时。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuiteNodeBuilderSystem_SetNodeType()

```c
int32_t OH_AudioSuiteNodeBuilderSystem_SetNodeType(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeType type)
```

**描述：**

设置要由构建器创建的音频节点类型。

<!--Device-int32_t OH_AudioSuiteNodeBuilderSystem_SetNodeType(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeType type)--><!--Device-int32_t OH_AudioSuiteNodeBuilderSystem_SetNodeType(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeType type)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNodeBuilder](capi-ohaudiosuite-oh-audionodebuilderstruct.md)\* builder | 音频编创节点构造器句柄。通过[OH_AudioSuiteNodeBuilder_Create()](capi-native-audio-suite-engine-h.md#oh_audiosuitenodebuilder_create)获取。 |
| OH_AudioSuite_SystemNodeType type | [OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h-sys.md#oh_audiosuite_systemnodetype)音频系统节点类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 配置节点类型成功。</li> <li>202 非系统应用调用了此系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，例如，builder为空指针。</li> </ul> |

### OH_AudioSuiteNodeBuilderSystem_SetFormat()

```c
int32_t OH_AudioSuiteNodeBuilderSystem_SetFormat(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeFormat audioFormat)
```

**描述：**

设置节点支持的音频格式。

<!--Device-int32_t OH_AudioSuiteNodeBuilderSystem_SetFormat(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeFormat audioFormat)--><!--Device-int32_t OH_AudioSuiteNodeBuilderSystem_SetFormat(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeFormat audioFormat)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNodeBuilder](capi-ohaudiosuite-oh-audionodebuilderstruct.md)\* builder | 音频编创节点构造器句柄。通过[OH_AudioSuiteNodeBuilder_Create()](capi-native-audio-suite-engine-h.md#oh_audiosuitenodebuilder_create)获取。 |
| [OH_AudioSuite_SystemNodeFormat](capi-ohaudiosuite-oh-audiosuite-systemnodeformat-sys.md) audioFormat | 音频节点格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>202 非系统应用调用了此系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，例如，builder为空指针。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_FORMAT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) audioFormat中的某种音频格式不支持。</li> </ul> |

### OH_InputNode_RequestMetaDataCallback()

```c
typedef int32_t (*OH_InputNode_RequestMetaDataCallback)(OH_AudioNode* audioNode, void* userData, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseMetaDataSize, bool* finished)
```

**描述：**

请求元数据的回调函数，仅[INPUT_NODE_TYPE_DEFAULT](capi-native-audio-suite-base-h.md#oh_audionode_type)支持此设置。 每当应用程序或用户调用[OH_AudioSuiteEngine_MetaRenderFrame()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuiteengine_metarenderframe)时， 则会触发一次回调。

<!--Device-typedef int32_t (*OH_InputNode_RequestMetaDataCallback)(OH_AudioNode* audioNode, void* userData, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseMetaDataSize, bool* finished)--><!--Device-typedef int32_t (*OH_InputNode_RequestMetaDataCallback)(OH_AudioNode* audioNode, void* userData, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseMetaDataSize, bool* finished)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | 音频编创节点句柄。通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| void\* userData | 由用户传递的用户数据指针。 |
| [OH_AudioSuite_MetaFrame](capi-ohaudiosuite-oh-audiosuite-metaframe-sys.md)\* metaFrame | 音频元数据帧结构体指针。 |
| int32_t\* responseMetaDataSize | 应用程序实际写入的元数据的大小，单位是字节(Byte)。 |
| bool\* finished | 此布尔值表示是否已成功写入所有音频数据。 true表示所有音频数据已成功写入；false表示仍有音频数据待写入。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 写入audio data缓冲区的有效音频数据长度，单位为字节(Byte)。<br>返回值范围为[0, metaFrame->AudioDataSize]。 |

### OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback()

```c
int32_t OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback(OH_AudioNodeBuilder* builder, OH_InputNode_RequestMetaDataCallback callback, void* userData)
```

**描述：**

配置当前输入节点构造器的写入音频数据和元数据回调函数。只有[INPUT_NODE_TYPE_DEFAULT](capi-native-audio-suite-base-h.md#oh_audionode_type)支持该设置。

<!--Device-int32_t OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback(OH_AudioNodeBuilder* builder, OH_InputNode_RequestMetaDataCallback callback, void* userData)--><!--Device-int32_t OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback(OH_AudioNodeBuilder* builder, OH_InputNode_RequestMetaDataCallback callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNodeBuilder](capi-ohaudiosuite-oh-audionodebuilderstruct.md)\* builder | 音频编创节点构造器句柄。通过[OH_AudioSuiteNodeBuilder_Create()](capi-native-audio-suite-engine-h.md#oh_audiosuitenodebuilder_create)获取。 |
| [OH_InputNode_RequestMetaDataCallback](capi-native-audio-suite-engine-h-sys.md#oh_inputnode_requestmetadatacallback) callback | 用户自定义数据，会在callback函数中将地址传入给用户，如果不使用，可以传入空指针。 |
| void\* userData | 指向将传递给回调函数的应用程序数据结构的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>202 非系统应用调用了此系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数非法，例如，参数builder为空指针。</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 操作处理超时。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuiteEngineSystem_SetAudioFormat()

```c
int32_t OH_AudioSuiteEngineSystem_SetAudioFormat(OH_AudioNode* audioNode, OH_AudioSuite_SystemNodeFormat* audioFormat)
```

**描述：**

设置输入输出节点的音频格式，指定音频源的音频格式输入节点，或为输出节点指定目标音频格式。

<!--Device-int32_t OH_AudioSuiteEngineSystem_SetAudioFormat(OH_AudioNode* audioNode, OH_AudioSuite_SystemNodeFormat* audioFormat)--><!--Device-int32_t OH_AudioSuiteEngineSystem_SetAudioFormat(OH_AudioNode* audioNode, OH_AudioSuite_SystemNodeFormat* audioFormat)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | 音频编创节点句柄。通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| [OH_AudioSuite_SystemNodeFormat](capi-ohaudiosuite-oh-audiosuite-systemnodeformat-sys.md)\* audioFormat | 音频格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>202 非系统应用调用了此系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数为空指针或其他非法值。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点是效果节点。</li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 管线不在停止状态。</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 操作处理超时。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_IsSystemNodeTypeSupported()

```c
OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool *isSupported)
```

**描述：**

查询系统是否支持创建指定的系统效果节点类型。 可在创建节点前调用本接口，提前处理不支持的节点类型。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool *isSupported)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool *isSupported)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| OH_AudioSuite_SystemNodeType nodeType | [in] 需要查询的系统效果节点类型。 |
| bool \*isSupported | [out] 查询结果，表示是否支持该系统效果节点类型。true表示支持，false表示不支持。 无需初始化，调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. nodeType不在OH_AudioSuite_SystemNodeType枚举内。<br>2. isSupported为空指针。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_GetSystemNodeLatency()

```c
OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode *audioNode, int32_t *latencyMs)
```

**描述：**

获取系统效果节点的处理时延。 节点需要先积累一定时长的输入数据，才开始产出输出数据。输出数据相对输入数据滞后的时长，即为该时延。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode *audioNode, int32_t *latencyMs)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode *audioNode, int32_t *latencyMs)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] 系统效果节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取， 节点类型为[OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h-sys.md#oh_audiosuite_systemnodetype)枚举中的值。 |
| int32_t \*latencyMs | [out] 返回系统效果节点的处理时延，单位为毫秒（ms）。无需初始化，调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. audioNode为空指针。<br>2. latencyMs为空指针。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点类型不在[OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h-sys.md#oh_audiosuite_systemnodetype)枚举内。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuiteEngineSystem_SetNodeParam()

```c
int32_t OH_AudioSuiteEngineSystem_SetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)
```

**描述：**

设置系统节点的参数。

<!--Device-int32_t OH_AudioSuiteEngineSystem_SetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)--><!--Device-int32_t OH_AudioSuiteEngineSystem_SetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | 音频编创节点句柄。通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| uint8_t\* param | 参数缓冲区。 |
| uint32_t paramSize | 参数缓冲区大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>202 非系统应用调用了此系统API。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点为非系统类型节点。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数为空指针或其他非法值。</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 操作处理超时。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuiteEngineSystem_GetNodeParam()

```c
int32_t OH_AudioSuiteEngineSystem_GetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)
```

**描述：**

获取系统节点的参数。

<!--Device-int32_t OH_AudioSuiteEngineSystem_GetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)--><!--Device-int32_t OH_AudioSuiteEngineSystem_GetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | 音频编创节点句柄。通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| uint8_t\* param | 参数缓冲区。 |
| uint32_t paramSize | 参数缓冲区大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>202 非系统应用调用了此系统API。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 音频节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点为非系统类型节点。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数为空指针或其他非法值。</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 操作处理超时。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuiteEngineSystem_GetNodeInOutSize()

```c
int32_t OH_AudioSuiteEngineSystem_GetNodeInOutSize(OH_AudioNode* audioNode, uint32_t* inSize, uint32_t* outSize)
```

**描述：**

获取系统节点的输入和输出帧大小。

<!--Device-int32_t OH_AudioSuiteEngineSystem_GetNodeInOutSize(OH_AudioNode* audioNode, uint32_t* inSize, uint32_t* outSize)--><!--Device-int32_t OH_AudioSuiteEngineSystem_GetNodeInOutSize(OH_AudioNode* audioNode, uint32_t* inSize, uint32_t* outSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.0.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | 音频编创节点句柄。通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| uint32_t\* inSize | 输入帧大小，单位为字节(Byte)。 |
| uint32_t\* outSize | 输出帧大小，单位为字节(Byte)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>202 非系统应用调用了此系统API。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 音频节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点为非系统类型节点。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数为空指针或其他非法值。</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 操作处理超时。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_GetSupportedMetronomeStyles()

```c
OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode *audioNode, OH_AudioSuite_MetronomeStyleNames *styleNames)
```

**描述：**

获取节拍器节点支持的所有风格名。 在支持节拍器效果节点的设备上，列表始终包含“none”风格。设置为“none”风格时，节点仅对输入音频做变速， 输出音频数据不包含节拍效果。未通过[OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource)安装资源时，列表仅含“none”。 安装资源后，列表为“none”与已安装风格的并集。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode *audioNode, OH_AudioSuite_MetronomeStyleNames *styleNames)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode *audioNode, OH_AudioSuite_MetronomeStyleNames *styleNames)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| [OH_AudioSuite_MetronomeStyleNames](capi-ohaudiosuite-oh-audiosuite-metronomestylenames-sys.md) \*styleNames | [out] 接收支持的节拍器风格名列表，参见[OH_AudioSuite_MetronomeStyleNames](capi-ohaudiosuite-oh-audiosuite-metronomestylenames-sys.md)。 无需初始化，调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. audioNode为空指针。<br>2. styleNames为空指针。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不是节拍器节点。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_SetMetronomeProfile()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode *audioNode, const void *profile, int32_t profileSize)
```

**描述：**

设置节拍器节点的输入音频分析结果。 profile是输入音频的分析结果，包含节拍（beats）、强拍（downbeats）、歌曲结构（song structure）、 人声活动检测结果（voice activity detection，VAD）。只能在管线状态为 [OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时设置。 未设置profile时调用[OH_AudioSuiteEngine_StartPipeline()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_startpipeline)返回[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result)。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode *audioNode, const void *profile, int32_t profileSize)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode *audioNode, const void *profile, int32_t profileSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| const void \*profile | [in] 指向输入音频分析结果的指针。 |
| int32_t profileSize | [in] profile内容的大小，单位为字节（Byte），取值范围为(0, 131072]，即最大128KB。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. audioNode为空指针。<br>2. profile为空指针。<br>3. profileSize超出取值范围。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不是节拍器节点，或设备未提供节拍器算法。</li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 管线状态不为[OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时调用本接口。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_SetMetronomeStyle()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode *audioNode, const char *styleName)
```

**描述：**

设置节拍器节点的风格名。 管线运行或停止期间均可设置，新值在下一帧边界生效。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode *audioNode, const char *styleName)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode *audioNode, const char *styleName)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| const char \*styleName | [in] 待设置的节拍器风格名，为[OH_AudioSuite_GetSupportedMetronomeStyles()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_getsupportedmetronomestyles)返回值之一。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. audioNode为空指针。<br>2. styleName为空指针。<br>3. styleName不在支持的风格名列表中。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不是节拍器节点。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_GetMetronomeStyle()

```c
OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode *audioNode, char *styleName, uint32_t styleNameSize)
```

**描述：**

获取节拍器节点的风格名。 节拍器节点未通过[OH_AudioSuite_SetMetronomeStyle()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_setmetronomestyle)设置风格名时，返回“none”。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode *audioNode, char *styleName, uint32_t styleNameSize)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode *audioNode, char *styleName, uint32_t styleNameSize)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| char \*styleName | [out] 返回当前的风格名，包含结束符， 建议按[OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN](capi-native-audio-suite-base-h.md#宏定义)字节分配大小。无需初始化，调用失败时不会写入内容。 |
| uint32_t styleNameSize | [in] styleName缓冲区的大小，单位为字节（Byte），必须大于0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. audioNode为空指针。<br>2. styleName为空指针。<br>3. styleNameSize为0或小于当前风格名含结束符的长度。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不是节拍器节点。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_SetMetronomeBpm()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode *audioNode, uint32_t bpm)
```

**描述：**

设置节拍器节点的速度。 取值0表示不对输入音频做速度调整。如果节点未通过该接口设置bpm（beats per minute），则默认值为0。 管线运行或停止期间均可设置，新值在下一帧边界生效。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode *audioNode, uint32_t bpm)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode *audioNode, uint32_t bpm)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| uint32_t bpm | [in] 节拍器速度，单位为拍/分钟。有效范围为0或者[100, 200]。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. audioNode为空指针。<br>2. bpm不在有效范围内。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不是节拍器节点。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_GetMetronomeBpm()

```c
OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode *audioNode, uint32_t *bpm)
```

**描述：**

获取节拍器节点的速度。 节拍器节点未通过[OH_AudioSuite_SetMetronomeBpm()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_setmetronomebpm)设置bpm时，返回0。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode *audioNode, uint32_t *bpm)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode *audioNode, uint32_t *bpm)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| uint32_t \*bpm | [out] 返回节拍器速度，单位为拍/分钟。无需初始化，调用失败时不会写入内容。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. audioNode为空指针。<br>2. bpm为空指针。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不是节拍器节点。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_SetMetronomeInputLoudness()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode *audioNode, float inputLoudness)
```

**描述：**

设置节拍器节点的输入音频平均响度。 输入音频的平均响度，生成节拍器的音频响度以此为参考生成。 只能在管线状态为[OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时设置。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode *audioNode, float inputLoudness)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode *audioNode, float inputLoudness)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] 节拍器节点句柄，通过[OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode)获取。 |
| float inputLoudness | [in] 输入音频的平均响度，单位为LUFS（Loudness Units relative to Full Scale）， 取值范围为[-80.0, 0.0]。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. audioNode为空指针。<br>2. inputLoudness不在[-80.0, 0.0]范围内。</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不存在或已被销毁。</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 节点不是节拍器节点。</li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 管线状态不为[OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED时调用本接口。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |

### OH_AudioSuite_ResourceInstallCallback()

```c
typedef void (*OH_AudioSuite_ResourceInstallCallback)(void *userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)
```

**描述：**

定义资源安装请求完成时的回调方法类型。 [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource)调用成功、框架异步安装完成后，触发回调时调用。 [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource)调用失败时不触发回调。

<!--Device-typedef void (*OH_AudioSuite_ResourceInstallCallback)(void *userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)--><!--Device-typedef void (*OH_AudioSuite_ResourceInstallCallback)(void *userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void \*userData | [in] 传递给[OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource)的用户数据。 |
| OH_AudioSuite_ResourceType type | [in] 安装的资源类型。 |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) errorCode | [in] 安装的整体结果。 |

### OH_AudioSuite_InstallResource()

```c
OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo *files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void *userData)
```

**描述：**

将节点资源安装到音频编创系统服务。 安装的资源供管线运行时对应节点的算法使用。接口仅下发任务，最终安装结果通过callback回调上报。 任一文件失败时，本次已安装的文件会被清理。每个资源类型仅可安装一次，不支持重复安装。

<!--Device-OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo *files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void *userData)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo *files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void *userData)-End-->

**系统能力：** SystemCapability.Multimedia.Audio.SuiteEngine

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**参数：**

| 参数项 | 描述 |
| -- | -- |
| OH_AudioSuite_ResourceType type | [in] 待安装的资源类型。 |
| [const OH_AudioSuite_ResourceFileInfo](capi-ohaudiosuite-oh-audiosuite-resourcefileinfo-sys.md) \*files | [in] 待安装的资源文件数组。 |
| uint32_t size | [in] files数组的元素个数，支持范围(0, 128]。 |
| [OH_AudioSuite_ResourceInstallCallback](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_resourceinstallcallback) callback | [in] 接收整体安装结果的回调。 |
| void \*userData | [in] 传递给callback的用户数据，可以为空。需要确保在callback调用时有效。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 函数执行成功。</li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 权限校验失败，非系统应用使用了系统API。</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 参数无效，可能原因如下：<br>1. type无效。<br>2. files为空指针。<br>3. callback为空指针。<br>4. size不在有效范围。<br>5. fileName为空、含路径分隔符或长度超过[OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN](capi-native-audio-suite-base-h.md#宏定义)。<br>6. fileSize不大于0。<br>7. 所有文件总大小超过52428800字节（50MB）。</li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 该类型已安装过资源。</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) 系统发生其他异常。</li> </ul> |


