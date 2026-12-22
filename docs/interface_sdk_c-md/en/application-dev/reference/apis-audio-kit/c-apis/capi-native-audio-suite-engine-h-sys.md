# native_audio_suite_engine.h(System API)

## Overview

Declare audio suite engine related interfaces.<br> This file provides interfaces for creating audioSuiteEngine, audioSuitePipeline, and audioSuiteNode.

**Library**: libohaudiosuite.so

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 22

**System API:** This is a system API.

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

## Summary

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [int32_t OH_AudioSuiteEngine_MetaRenderFrame(OH_AudioSuitePipeline\* audioSuitePipeline, OH_AudioSuite_MetaFrame\* metaFrame, int32_t\* responseAudioSize, int32_t\* responseMetaSize, bool\* finishedFlag)(System API)](#oh_audiosuiteengine_metarenderframe) | - | The application uses this interface for audio data and meta data processing.<br> The application needs to set the audioData and metaData pointers in the metaFrame structure, as well as the data sizes (audioDataSize and metaDataSize). The actual sizes of the processed data will be returned through responseAudioSize and responseMetaSize.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuiteNodeBuilderSystem_SetNodeType(OH_AudioNodeBuilder\* builder, OH_AudioSuite_SystemNodeType type)(System API)](#oh_audiosuitenodebuildersystem_setnodetype) | - | Set the audio node type to be created by the builder.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuiteNodeBuilderSystem_SetFormat(OH_AudioNodeBuilder\* builder, OH_AudioSuite_SystemNodeFormat audioFormat)(System API)](#oh_audiosuitenodebuildersystem_setformat) | - | Set the audio format supported by the node.<br>**System API:** This is a system API. |
| [typedef int32_t (\*OH_InputNode_RequestMetaDataCallback)(OH_AudioNode\* audioNode, void\* userData, OH_AudioSuite_MetaFrame\* metaFrame, int32_t\* responseMetaDataSize, bool\* finished)(System API)](#oh_inputnode_requestmetadatacallback) | OH_InputNode_RequestMetaDataCallback | Callback function of request meta data, Only [INPUT_NODE_TYPE_DEFAULT](capi-native-audio-suite-base-h.md#oh_audionode_type) support this setting.<br> Each time the application or user invokes [OH_AudioSuiteEngine_MetaRenderFrame()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuiteengine_metarenderframe), the callback is triggered once.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback(OH_AudioNodeBuilder\* builder, OH_InputNode_RequestMetaDataCallback callback, void\* userData)(System API)](#oh_audiosuitenodebuilder_setrequestmetadatacallback) | - | Set input node request meta data callback with frame structure, Only [INPUT_NODE_TYPE_DEFAULT](capi-native-audio-suite-base-h.md#oh_audionode_type) support this setting.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuiteEngineSystem_SetAudioFormat(OH_AudioNode\* audioNode, OH_AudioSuite_SystemNodeFormat\* audioFormat)(System API)](#oh_audiosuiteenginesystem_setaudioformat) | - | Set the audio format for input and output nodes, specify the audio format of the audio source for the input node, or specify the target audio format for the output node.<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool \*isSupported)(System API)](#oh_audiosuite_issystemnodetypesupported) | - | Queries whether the system supports the creation of a specified system effect node type. You can call this API before creating a node to process unsupported node types in advance.<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode \*audioNode, int32_t \*latencyMs)(System API)](#oh_audiosuite_getsystemnodelatency) | - | Obtains the processing delay of the system effect node. A node needs to accumulate input data for a certain period of time before generating output data. The delay is the delay between the output data and the input data.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuiteEngineSystem_SetNodeParam(OH_AudioNode\* audioNode, uint8_t\* param, uint32_t paramSize)(System API)](#oh_audiosuiteenginesystem_setnodeparam) | - | Set param of system node.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuiteEngineSystem_GetNodeParam(OH_AudioNode\* audioNode, uint8_t\* param, uint32_t paramSize)(System API)](#oh_audiosuiteenginesystem_getnodeparam) | - | Get param of system node.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuiteEngineSystem_GetNodeInOutSize(OH_AudioNode\* audioNode, uint32_t\* inSize, uint32_t\* outSize)(System API)](#oh_audiosuiteenginesystem_getnodeinoutsize) | - | Get input and output frame size of system node.<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode \*audioNode, OH_AudioSuite_MetronomeStyleNames \*styleNames)(System API)](#oh_audiosuite_getsupportedmetronomestyles) | - | Gets all style names supported by the metronome node. On devices that support metronome effect nodes, the list always contains the "none" style. When this parameter is set to none, the node only adjusts the input audio speed, and the output audio data does not contain the beat effect. When resources are not installed through [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource), the list contains only "none". After the resource is installed, the list is a union of none and the installed style.<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode \*audioNode, const void \*profile, int32_t profileSize)(System API)](#oh_audiosuite_setmetronomeprofile) | - | Sets the input audio analysis result for the metronome node. The profile is an analysis result of the input audio, including beats(beats), downbeats(downbeats), song structure(song structure), and voice activity detection( voice activity detection, VAD). This can only be set when the pipeline status is [OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate). AUDIOSUITE_PIPELINE_STOPPED. When the profile is not set, [OH_AudioSuiteEngine_StartPipeline()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_startpipeline) is called to return [AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result).<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode \*audioNode, const char \*styleName)(System API)](#oh_audiosuite_setmetronomestyle) | - | Sets the style name of the metronome node. It can be set during pipeline operation or stop, and the new value takes effect at the next frame boundary.<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode \*audioNode, char \*styleName, uint32_t styleNameSize)(System API)](#oh_audiosuite_getmetronomestyle) | - | Gets the style name of the metronome node. Returns "none" when the metronome node does not set the style name through [OH_AudioSuite_SetMetronomeStyle()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_setmetronomestyle).<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode \*audioNode, uint32_t bpm)(System API)](#oh_audiosuite_setmetronomebpm) | - | Sets the speed of the metronome node. The value 0 indicates that the input audio speed is not adjusted. If bpm(beats per minute) is not set for a node through this interface, the default value is 0. It can be set during pipeline operation or stop, and the new value takes effect at the next frame boundary.<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode \*audioNode, uint32_t \*bpm)(System API)](#oh_audiosuite_getmetronomebpm) | - | Gets the speed of the metronome node. Returns 0 when the metronome node does not set bpm via [OH_AudioSuite_SetMetronomeBpm()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_setmetronomebpm).<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode \*audioNode, float inputLoudness)(System API)](#oh_audiosuite_setmetronomeinputloudness) | - | Sets the average loudness of the input audio for the metronome node. Input the average loudness of the audio, and generate the audio loudness of the metronome based on the reference. This can only be set when the pipeline status is [OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED.<br>**System API:** This is a system API. |
| [typedef void (\*OH_AudioSuite_ResourceInstallCallback)(void \*userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)(System API)](#oh_audiosuite_resourceinstallcallback) | OH_AudioSuite_ResourceInstallCallback | Defines the callback method type when a resource installation request is completed. This interface is invoked when callback is triggered after [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource) is successfully invoked and the framework is installed asynchronously. [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource) does not trigger a callback when the call fails.<br>**System API:** This is a system API. |
| [OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo \*files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void \*userData)(System API)](#oh_audiosuite_installresource) | - | Install node resources to the audio editing system service. Installed resources are used by the algorithm of the corresponding node when the pipeline is running. The interface delivers only tasks, and the final installation result is reported through callback. If any file fails, the files that have been installed will be deleted. Each resource type can be installed only once.<br>**System API:** This is a system API. |

## Function description

### OH_AudioSuiteEngine_MetaRenderFrame()

```c
int32_t OH_AudioSuiteEngine_MetaRenderFrame(OH_AudioSuitePipeline* audioSuitePipeline, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseAudioSize, int32_t* responseMetaSize, bool* finishedFlag)
```

**Description**

The application uses this interface for audio data and meta data processing.<br> The application needs to set the audioData and metaData pointers in the metaFrame structure, as well as the data sizes (audioDataSize and metaDataSize). The actual sizes of the processed data will be returned through responseAudioSize and responseMetaSize.

<!--Device-int32_t OH_AudioSuiteEngine_MetaRenderFrame(OH_AudioSuitePipeline* audioSuitePipeline, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseAudioSize, int32_t* responseMetaSize, bool* finishedFlag)--><!--Device-int32_t OH_AudioSuiteEngine_MetaRenderFrame(OH_AudioSuitePipeline* audioSuitePipeline, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseAudioSize, int32_t* responseMetaSize, bool* finishedFlag)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuitePipeline](capi-ohaudiosuite-oh-audiosuitepipelinestruct.md)\* audioSuitePipeline | Reference created by [OH_AudioSuiteEngine_CreatePipeline()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createpipeline). |
| [OH_AudioSuite_MetaFrame](capi-ohaudiosuite-oh-audiosuite-metaframe-sys.md)\* metaFrame | Pointer to audio meta data frame structure. |
| int32_t\* responseAudioSize | Size of audio data the interface really write, unit is byte. |
| int32_t\* responseMetaSize | Size of meta data the interface really write, unit is byte. |
| bool\* finishedFlag | This flag is used to indicate to the user whether all data processing has been completed. True means all data processing has been completed and the application should no longer call this interface. False means data processing is not yet completed. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if execution succeeds.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if parameter is nullptr or not valid value.</li> <li>[AUDIOSUITE_ERROR_PIPELINE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if pipeline does not exist or has already been destroyed.</li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if the pipeline is in the Stop state.</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if in the last call, finishedFlag was set to true.</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if an operation times out before completion.</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if the system has other abnormalities.</li> </ul> |

### OH_AudioSuiteNodeBuilderSystem_SetNodeType()

```c
int32_t OH_AudioSuiteNodeBuilderSystem_SetNodeType(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeType type)
```

**Description**

Set the audio node type to be created by the builder.

<!--Device-int32_t OH_AudioSuiteNodeBuilderSystem_SetNodeType(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeType type)--><!--Device-int32_t OH_AudioSuiteNodeBuilderSystem_SetNodeType(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeType type)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNodeBuilder](capi-ohaudiosuite-oh-audionodebuilderstruct.md)\* builder | Reference created by [OH_AudioSuiteNodeBuilder_Create()](capi-native-audio-suite-engine-h.md#oh_audiosuitenodebuilder_create). |
| OH_AudioSuite_SystemNodeType type | Audio system node type. [OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h-sys.md#oh_audiosuite_systemnodetype) |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if execution succeeds.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if parameter is invalid, e.g. builder is nullptr, e.t.c.</li> </ul> |

### OH_AudioSuiteNodeBuilderSystem_SetFormat()

```c
int32_t OH_AudioSuiteNodeBuilderSystem_SetFormat(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeFormat audioFormat)
```

**Description**

Set the audio format supported by the node.

<!--Device-int32_t OH_AudioSuiteNodeBuilderSystem_SetFormat(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeFormat audioFormat)--><!--Device-int32_t OH_AudioSuiteNodeBuilderSystem_SetFormat(OH_AudioNodeBuilder* builder, OH_AudioSuite_SystemNodeFormat audioFormat)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNodeBuilder](capi-ohaudiosuite-oh-audionodebuilderstruct.md)\* builder | Reference created by [OH_AudioSuiteNodeBuilder_Create()](capi-native-audio-suite-engine-h.md#oh_audiosuitenodebuilder_create). |
| [OH_AudioSuite_SystemNodeFormat](capi-ohaudiosuite-oh-audiosuite-systemnodeformat-sys.md) audioFormat | audio node format. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if execution succeeds.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if parameter is invalid, e.g. builder is nullptr, e.t.c.</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_FORMAT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if an unsupported format is set in audioFormat.</li> </ul> |

### OH_InputNode_RequestMetaDataCallback()

```c
typedef int32_t (*OH_InputNode_RequestMetaDataCallback)(OH_AudioNode* audioNode, void* userData, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseMetaDataSize, bool* finished)
```

**Description**

Callback function of request meta data, Only [INPUT_NODE_TYPE_DEFAULT](capi-native-audio-suite-base-h.md#oh_audionode_type) support this setting.<br> Each time the application or user invokes [OH_AudioSuiteEngine_MetaRenderFrame()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuiteengine_metarenderframe), the callback is triggered once.

<!--Device-typedef int32_t (*OH_InputNode_RequestMetaDataCallback)(OH_AudioNode* audioNode, void* userData, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseMetaDataSize, bool* finished)--><!--Device-typedef int32_t (*OH_InputNode_RequestMetaDataCallback)(OH_AudioNode* audioNode, void* userData, OH_AudioSuite_MetaFrame* metaFrame, int32_t* responseMetaDataSize, bool* finished)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | AudioNode where this callback occurs. |
| void\* userData | User data which is passed by user. |
| [OH_AudioSuite_MetaFrame](capi-ohaudiosuite-oh-audiosuite-metaframe-sys.md)\* metaFrame | Pointer to audio meta data frame structure. |
| int32_t\* responseMetaDataSize | Size of meta data the application really write, unit is byte. |
| bool\* finished | This Boolean value indicates whether all audio data was successfully written. True means all audio data has been successfully written. False means there is still audio data to be written. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>Length of the valid audio data that has written into audioData buffer. The return value must be in range of [0, metaFrame->audioDataSize].</li> </ul> |

### OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback()

```c
int32_t OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback(OH_AudioNodeBuilder* builder, OH_InputNode_RequestMetaDataCallback callback, void* userData)
```

**Description**

Set input node request meta data callback with frame structure, Only [INPUT_NODE_TYPE_DEFAULT](capi-native-audio-suite-base-h.md#oh_audionode_type) support this setting.

<!--Device-int32_t OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback(OH_AudioNodeBuilder* builder, OH_InputNode_RequestMetaDataCallback callback, void* userData)--><!--Device-int32_t OH_AudioSuiteNodeBuilder_SetRequestMetaDataCallback(OH_AudioNodeBuilder* builder, OH_InputNode_RequestMetaDataCallback callback, void* userData)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNodeBuilder](capi-ohaudiosuite-oh-audionodebuilderstruct.md)\* builder | Reference created by [OH_AudioSuiteNodeBuilder_Create()](capi-native-audio-suite-engine-h.md#oh_audiosuitenodebuilder_create). |
| [OH_InputNode_RequestMetaDataCallback](capi-native-audio-suite-engine-h-sys.md#oh_inputnode_requestmetadatacallback) callback | Callback to functions that will write audio data and meta data. |
| void\* userData | Pointer to an application data structure that will be passed to the callback functions. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if execution succeeds.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if parameter is invalid, e.g. builder is nullptr, e.t.c.</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if an operation times out before completion.</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if the system has other abnormalities.</li> </ul> |

### OH_AudioSuiteEngineSystem_SetAudioFormat()

```c
int32_t OH_AudioSuiteEngineSystem_SetAudioFormat(OH_AudioNode* audioNode, OH_AudioSuite_SystemNodeFormat* audioFormat)
```

**Description**

Set the audio format for input and output nodes, specify the audio format of the audio source for the input node, or specify the target audio format for the output node.

<!--Device-int32_t OH_AudioSuiteEngineSystem_SetAudioFormat(OH_AudioNode* audioNode, OH_AudioSuite_SystemNodeFormat* audioFormat)--><!--Device-int32_t OH_AudioSuiteEngineSystem_SetAudioFormat(OH_AudioNode* audioNode, OH_AudioSuite_SystemNodeFormat* audioFormat)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | Reference created by [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| [OH_AudioSuite_SystemNodeFormat](capi-ohaudiosuite-oh-audiosuite-systemnodeformat-sys.md)\* audioFormat | Audio Format. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if execution succeeds.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if parameter is nullptr.</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if audioNode does not exist or has been destroyed.</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if the audioNode is an effect node.</li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if the pipeline where the node resides is not in the stop state.</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if an operation times out before completion.</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if the system has other abnormalities.</li> </ul> |

### OH_AudioSuite_IsSystemNodeTypeSupported()

```c
OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool *isSupported)
```

**Description**

Queries whether the system supports the creation of a specified system effect node type. You can call this API before creating a node to process unsupported node types in advance.

<!--Device-OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool *isSupported)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_IsSystemNodeTypeSupported(OH_AudioSuite_SystemNodeType nodeType, bool *isSupported)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_AudioSuite_SystemNodeType nodeType | [in] Type of the system effect node to be queried. |
| bool \*isSupported | [out] Query result, indicating whether the system effect node type is supported. true: supported; false: not supported. No initialization is required, and no content is written when the call fails. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The nodeType value is not in the OH_AudioSuite_SystemNodeType enumeration. <br>2. isSupported is a null pointer. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Other exceptions occur in the system. </li> </ul> |

### OH_AudioSuite_GetSystemNodeLatency()

```c
OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode *audioNode, int32_t *latencyMs)
```

**Description**

Obtains the processing delay of the system effect node. A node needs to accumulate input data for a certain period of time before generating output data. The delay is the delay between the output data and the input data.

<!--Device-OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode *audioNode, int32_t *latencyMs)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_GetSystemNodeLatency(OH_AudioNode *audioNode, int32_t *latencyMs)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] Handle of the system effect node, which is obtained through [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). The node type is a value in the [OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h-sys.md#oh_audiosuite_systemnodetype) enumeration. |
| int32_t \*latencyMs | [out] Returns the processing delay of the system effect node, in milliseconds. No initialization is required, and no content is written when the call fails. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The audioNode is a null pointer. <br>2. The latencyMs is a null pointer. </li> The <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node does not exist or has been destroyed. </li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Node type is not in [OH_AudioSuite_SystemNodeType](capi-native-audio-suite-base-h-sys.md#oh_audiosuite_systemnodetype) Enumeration. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Other exceptions occur in the system. </li> </ul> |

### OH_AudioSuiteEngineSystem_SetNodeParam()

```c
int32_t OH_AudioSuiteEngineSystem_SetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)
```

**Description**

Set param of system node.

<!--Device-int32_t OH_AudioSuiteEngineSystem_SetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)--><!--Device-int32_t OH_AudioSuiteEngineSystem_SetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | Reference created by [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| uint8_t\* param | Parameter buffer. |
| uint32_t paramSize | Parameter buffer size. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if execution succeeds.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if audioNode does not exist or has been destroyed.</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if audioNode is not a system node.</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if parameter is invalid, e.g. audioNode is nullptr, e.t.c.</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if an operation times out before completion.</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if the system has other abnormalities.</li> </ul> |

### OH_AudioSuiteEngineSystem_GetNodeParam()

```c
int32_t OH_AudioSuiteEngineSystem_GetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)
```

**Description**

Get param of system node.

<!--Device-int32_t OH_AudioSuiteEngineSystem_GetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)--><!--Device-int32_t OH_AudioSuiteEngineSystem_GetNodeParam(OH_AudioNode* audioNode, uint8_t* param, uint32_t paramSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | Reference created by [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| uint8_t\* param | Parameter buffer. |
| uint32_t paramSize | Parameter buffer size. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if execution succeeds.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if audioNode does not exist or has been destroyed.</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if audioNode is not a system node.</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if parameter is invalid, e.g. audioNode is nullptr, e.t.c.</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if an operation times out before completion.</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if the system has other abnormalities.</li> </ul> |

### OH_AudioSuiteEngineSystem_GetNodeInOutSize()

```c
int32_t OH_AudioSuiteEngineSystem_GetNodeInOutSize(OH_AudioNode* audioNode, uint32_t* inSize, uint32_t* outSize)
```

**Description**

Get input and output frame size of system node.

<!--Device-int32_t OH_AudioSuiteEngineSystem_GetNodeInOutSize(OH_AudioNode* audioNode, uint32_t* inSize, uint32_t* outSize)--><!--Device-int32_t OH_AudioSuiteEngineSystem_GetNodeInOutSize(OH_AudioNode* audioNode, uint32_t* inSize, uint32_t* outSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md)\* audioNode | Reference created by [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| uint32_t\* inSize | Input frame size, unit is byte. |
| uint32_t\* outSize | Output frame size, unit is byte. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if execution succeeds.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if audioNode does not exist or has been destroyed.</li> <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if audioNode is not a system node.</li> <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if parameter is invalid, e.g. audioNode is nullptr, e.t.c.</li> <li>[AUDIOSUITE_ERROR_TIMEOUT](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if an operation times out before completion.</li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) if the system has other abnormalities.</li> </ul> |

### OH_AudioSuite_GetSupportedMetronomeStyles()

```c
OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode *audioNode, OH_AudioSuite_MetronomeStyleNames *styleNames)
```

**Description**

Gets all style names supported by the metronome node. On devices that support metronome effect nodes, the list always contains the "none" style. When this parameter is set to none, the node only adjusts the input audio speed, and the output audio data does not contain the beat effect. When resources are not installed through [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource), the list contains only "none". After the resource is installed, the list is a union of none and the installed style.

<!--Device-OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode *audioNode, OH_AudioSuite_MetronomeStyleNames *styleNames)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_GetSupportedMetronomeStyles(OH_AudioNode *audioNode, OH_AudioSuite_MetronomeStyleNames *styleNames)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] Handle of the metronome node, which is obtained through [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| [OH_AudioSuite_MetronomeStyleNames](capi-ohaudiosuite-oh-audiosuite-metronomestylenames-sys.md) \*styleNames | [out] Receive a list of supported metronome style names. For details, see [OH_AudioSuite_MetronomeStyleNames](capi-ohaudiosuite-oh-audiosuite-metronomestylenames-sys.md). No initialization is required, and no content is written when the call fails. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The audioNode is a null pointer. <br>2. styleNames is a null pointer. </li> The <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node does not exist or has been destroyed. </li> The <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node is not a metronome node. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Another exception occurs in the system. </li> </ul> |

### OH_AudioSuite_SetMetronomeProfile()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode *audioNode, const void *profile, int32_t profileSize)
```

**Description**

Sets the input audio analysis result for the metronome node. The profile is an analysis result of the input audio, including beats(beats), downbeats(downbeats), song structure(song structure), and voice activity detection( voice activity detection, VAD). This can only be set when the pipeline status is [OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate). AUDIOSUITE_PIPELINE_STOPPED. When the profile is not set, [OH_AudioSuiteEngine_StartPipeline()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_startpipeline) is called to return [AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result).

<!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode *audioNode, const void *profile, int32_t profileSize)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeProfile(OH_AudioNode *audioNode, const void *profile, int32_t profileSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] Handle of the metronome node, which is obtained through [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| const void \*profile | [in] Pointer to the input audio analysis result. |
| int32_t profileSize | [in] Profile content size, in bytes. The value ranges from 0 to 131072. That is, the maximum size is 128 KB. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The audioNode is a null pointer. <br>2. The profile is a null pointer. <br>3. The value of profileSize is out of range. </li> The <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node does not exist or has been destroyed. </li> The <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node is not a metronome node, or the device does not provide a metronome algorithm. </li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result)The pipeline status is not [OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPING: This API is invoked. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Other exceptions occur in the system. </li> </ul> |

### OH_AudioSuite_SetMetronomeStyle()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode *audioNode, const char *styleName)
```

**Description**

Sets the style name of the metronome node. It can be set during pipeline operation or stop, and the new value takes effect at the next frame boundary.

<!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode *audioNode, const char *styleName)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeStyle(OH_AudioNode *audioNode, const char *styleName)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] Handle of the metronome node, which is obtained through [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| const char \*styleName | [in] name of the metronome style to be set. It is one of the return values of [OH_AudioSuite_GetSupportedMetronomeStyles()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_getsupportedmetronomestyles). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The audioNode is a null pointer. <br>2. StyleName is a null pointer. <br>3. styleName is not in the list of supported style names. </li> The <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node does not exist or has been destroyed. </li> The <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node is not a metronome node. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Another exception occurred in the system. </li> </ul> |

### OH_AudioSuite_GetMetronomeStyle()

```c
OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode *audioNode, char *styleName, uint32_t styleNameSize)
```

**Description**

Gets the style name of the metronome node. Returns "none" when the metronome node does not set the style name through [OH_AudioSuite_SetMetronomeStyle()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_setmetronomestyle).

<!--Device-OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode *audioNode, char *styleName, uint32_t styleNameSize)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_GetMetronomeStyle(OH_AudioNode *audioNode, char *styleName, uint32_t styleNameSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] Handle of the metronome node, which is obtained through [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| char \*styleName | [out] Returns the current style name, including the terminator. It is recommended that the size be allocated by [OH_AUDIO_SUITE_METRONOME_STYLE_NAME_MAX_LEN](capi-native-audio-suite-base-h.md#macros)byte. No initialization is required, and no content is written when the call fails. |
| uint32_t styleNameSize | [in] Size of the styleName buffer, in bytes. The value must be greater than 0. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The audioNode is a null pointer. <br>2. The styleName is a null pointer. <br>3. The value of styleNameSize is 0 or less than the length of the current style name containing the terminator. </li> The <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node does not exist or has been destroyed. </li> The <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node is not a metronome node. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Other exceptions occur in the system. </li> </ul> |

### OH_AudioSuite_SetMetronomeBpm()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode *audioNode, uint32_t bpm)
```

**Description**

Sets the speed of the metronome node. The value 0 indicates that the input audio speed is not adjusted. If bpm(beats per minute) is not set for a node through this interface, the default value is 0. It can be set during pipeline operation or stop, and the new value takes effect at the next frame boundary.

<!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode *audioNode, uint32_t bpm)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeBpm(OH_AudioNode *audioNode, uint32_t bpm)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] Handle of the metronome node, which is obtained through [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| uint32_t bpm | [in] Speed of the metronome, in beats/minute. The value range is 0 or [100, 200]. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The audioNode is a null pointer. <br>2. The bpm is not in the valid range. </li> The <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node does not exist or has been destroyed. </li> The <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node is not a metronome node. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Another exception occurs in the system. </li> </ul> |

### OH_AudioSuite_GetMetronomeBpm()

```c
OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode *audioNode, uint32_t *bpm)
```

**Description**

Gets the speed of the metronome node. Returns 0 when the metronome node does not set bpm via [OH_AudioSuite_SetMetronomeBpm()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_setmetronomebpm).

<!--Device-OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode *audioNode, uint32_t *bpm)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_GetMetronomeBpm(OH_AudioNode *audioNode, uint32_t *bpm)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] Handle of the metronome node, which is obtained through [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| uint32_t \*bpm | [out] Returns the metronome speed in beats per minute. No initialization is required, and no content is written when the call fails. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The audioNode is a null pointer. <br>2. bpm is a null pointer. </li> The <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node does not exist or has been destroyed. </li> The <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node is not a metronome node. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Another exception occurs in the system. </li> </ul> |

### OH_AudioSuite_SetMetronomeInputLoudness()

```c
OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode *audioNode, float inputLoudness)
```

**Description**

Sets the average loudness of the input audio for the metronome node. Input the average loudness of the audio, and generate the audio loudness of the metronome based on the reference. This can only be set when the pipeline status is [OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPED.

<!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode *audioNode, float inputLoudness)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_SetMetronomeInputLoudness(OH_AudioNode *audioNode, float inputLoudness)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioNode](capi-ohaudiosuite-oh-audionodestruct.md) \*audioNode | [in] Handle of the metronome node, which is obtained through [OH_AudioSuiteEngine_CreateNode()](capi-native-audio-suite-engine-h.md#oh_audiosuiteengine_createnode). |
| float inputLoudness | [in] Average loudness of the input audio. The unit is LUFS. The value range is [–80.0, 0.0]. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The audioNode is a null pointer. <br>2. The inputLoudness is not in the range [-80.0, 0.0]. </li> The <li>[AUDIOSUITE_ERROR_NODE_NOT_EXIST](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node does not exist or has been destroyed. </li> The <li>[AUDIOSUITE_ERROR_UNSUPPORTED_OPERATION](capi-native-audio-suite-base-h.md#oh_audiosuite_result) node is not a metronome node. </li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result)The pipeline status is not [OH_AudioSuite_PipelineState](capi-native-audio-suite-base-h.md#oh_audiosuite_pipelinestate).AUDIOSUITE_PIPELINE_STOPPING: This API is invoked. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Other exceptions occur in the system. </li> </ul> |

### OH_AudioSuite_ResourceInstallCallback()

```c
typedef void (*OH_AudioSuite_ResourceInstallCallback)(void *userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)
```

**Description**

Defines the callback method type when a resource installation request is completed. This interface is invoked when callback is triggered after [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource) is successfully invoked and the framework is installed asynchronously. [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource) does not trigger a callback when the call fails.

<!--Device-typedef void (*OH_AudioSuite_ResourceInstallCallback)(void *userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)--><!--Device-typedef void (*OH_AudioSuite_ResourceInstallCallback)(void *userData, OH_AudioSuite_ResourceType type, OH_AudioSuite_Result errorCode)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*userData | [in] User data transferred to [OH_AudioSuite_InstallResource()](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_installresource). |
| OH_AudioSuite_ResourceType type | [in] Type of the resource to be installed. |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) errorCode | [in] Overall installation result. |

### OH_AudioSuite_InstallResource()

```c
OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo *files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void *userData)
```

**Description**

Install node resources to the audio editing system service. Installed resources are used by the algorithm of the corresponding node when the pipeline is running. The interface delivers only tasks, and the final installation result is reported through callback. If any file fails, the files that have been installed will be deleted. Each resource type can be installed only once.

<!--Device-OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo *files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void *userData)--><!--Device-OH_AudioSuite_Result OH_AudioSuite_InstallResource(OH_AudioSuite_ResourceType type, const OH_AudioSuite_ResourceFileInfo *files, uint32_t size, OH_AudioSuite_ResourceInstallCallback callback, void *userData)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_AudioSuite_ResourceType type | [in] Type of the resource to be installed. |
| [const OH_AudioSuite_ResourceFileInfo](capi-ohaudiosuite-oh-audiosuite-resourcefileinfo-sys.md) \*files | [in] Array of resource files to be installed. |
| uint32_t size | [in] Number of elements in the files array. The value ranges from 0 to 128. |
| [OH_AudioSuite_ResourceInstallCallback](capi-native-audio-suite-engine-h-sys.md#oh_audiosuite_resourceinstallcallback) callback | [in] Callback for receiving the overall installation result. |
| void \*userData | [in] User data transferred to the callback. The value can be empty. Ensure that this parameter is valid when callback is invoked. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioSuite_Result](capi-native-audio-suite-base-h.md#oh_audiosuite_result) | <ul> <li>[AUDIOSUITE_SUCCESS](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Function executed successfully. </li> <li>[AUDIOSUITE_ERROR_NOT_SYSTEM_APP](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Permission verification failed because a non-system application uses the system API. </li> The <li>[AUDIOSUITE_ERROR_INVALID_PARAM](capi-native-audio-suite-base-h.md#oh_audiosuite_result) parameter is invalid. The possible causes are as follows: <br>1. The type is invalid. <br>2. Files is a null pointer. <br>3. The callback is a null pointer. <br>4. The size is out of the valid range. <br>5. The fileName field is empty, contains path separators, or exceeds [OH_AUDIO_SUITE_RESOURCE_FILE_NAME_MAX_LEN](capi-native-audio-suite-base-h.md#macros). <br>6. The value of fileSize cannot be greater than 0. 7. The total size of all files exceeds 52428800 bytes (50 MB). </li> <li>[AUDIOSUITE_ERROR_INVALID_STATE](capi-native-audio-suite-base-h.md#oh_audiosuite_result) Resources have been installed for this type. </li> <li>[AUDIOSUITE_ERROR_SYSTEM](capi-native-audio-suite-base-h.md#oh_audiosuite_result)Another exception occurs in the system. </li> </ul> |


