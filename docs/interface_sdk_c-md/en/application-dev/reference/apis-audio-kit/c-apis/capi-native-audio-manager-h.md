# native_audio_manager.h

## Overview

The file declares the APIs for basic audio management. These APIs can be used to query audio scene information and listen for audio scene changes.

**Library**: libohaudio.so

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Related module**: [OHAudio](capi-audio-kit-ohaudio.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioManager](capi-ohaudio-oh-audiomanager.md) | OH_AudioManager | Declare the audio manager. The handle of audio manager is used for audio management related functions. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_AudioManager_OnAudioSceneChangeCallback)(void \*userData, OH_AudioScene scene)](#oh_audiomanager_onaudioscenechangecallback) | OH_AudioManager_OnAudioSceneChangeCallback | Defines the prototype of the callback for audio scene changes, which is passed in [OH_AudioManager_RegisterAudioSceneChangeCallback()](capi-native-audio-manager-h.md#oh_audiomanager_registeraudioscenechangecallback). |
| [OH_AudioCommon_Result OH_GetAudioManager(OH_AudioManager \*\*audioManager)](#oh_getaudiomanager) | - | Obtains an audio manager instance, which is a singleton and is used to call audio manager APIs. |
| [OH_AudioCommon_Result OH_GetAudioScene(OH_AudioManager\* manager, OH_AudioScene \*scene)](#oh_getaudioscene) | - | Obtains the audio scene. The audio scene indicates the system status related to audio calls. The caller can check whether the system is in a voice call or the call ringing state based on the audio scene. |
| [OH_AudioCommon_Result OH_AudioManager_RegisterAudioSceneChangeCallback(OH_AudioManager \*manager, OH_AudioManager_OnAudioSceneChangeCallback callback, void \*userData)](#oh_audiomanager_registeraudioscenechangecallback) | - | Registers a callback for audio scene changes. The audio scene indicates the system status related to audio calls. The caller can use this API to check whether the system enters or exits the call state. If you no longer need to listen for audio scene changes, you can call [OH_AudioManager_UnregisterAudioSceneChangeCallback()](capi-native-audio-manager-h.md#oh_audiomanager_unregisteraudioscenechangecallback) to unregister the callback. |
| [OH_AudioCommon_Result OH_AudioManager_UnregisterAudioSceneChangeCallback(OH_AudioManager \*manager, OH_AudioManager_OnAudioSceneChangeCallback callback)](#oh_audiomanager_unregisteraudioscenechangecallback) | - | Unregisters the callback for audio scene changes. |

## Function description

### OH_AudioManager_OnAudioSceneChangeCallback()

```c
typedef void (*OH_AudioManager_OnAudioSceneChangeCallback)(void *userData, OH_AudioScene scene)
```

**Description**

Defines the prototype of the callback for audio scene changes, which is passed in [OH_AudioManager_RegisterAudioSceneChangeCallback()](capi-native-audio-manager-h.md#oh_audiomanager_registeraudioscenechangecallback).

<!--Device-typedef void (*OH_AudioManager_OnAudioSceneChangeCallback)(void *userData, OH_AudioScene scene)--><!--Device-typedef void (*OH_AudioManager_OnAudioSceneChangeCallback)(void *userData, OH_AudioScene scene)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*userData | [in] Pointer to the user data passed in [OH_AudioManager_RegisterAudioSceneChangeCallback()](capi-native-audio-manager-h.md#oh_audiomanager_registeraudioscenechangecallback). |
| [OH_AudioScene](capi-native-audio-common-h.md#oh_audioscene) scene | [in] Audio scene after the change. |

### OH_GetAudioManager()

```c
OH_AudioCommon_Result OH_GetAudioManager(OH_AudioManager **audioManager)
```

**Description**

Obtains an audio manager instance, which is a singleton and is used to call audio manager APIs.

<!--Device-OH_AudioCommon_Result OH_GetAudioManager(OH_AudioManager **audioManager)--><!--Device-OH_AudioCommon_Result OH_GetAudioManager(OH_AudioManager **audioManager)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioManager](capi-ohaudio-oh-audiomanager.md) \*\*audioManager | [out] Pointer to the **OH_AudioManager** instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) if the function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) if **audioManager** is a null pointer. </li> </ul> |

### OH_GetAudioScene()

```c
OH_AudioCommon_Result OH_GetAudioScene(OH_AudioManager* manager, OH_AudioScene *scene)
```

**Description**

Obtains the audio scene. The audio scene indicates the system status related to audio calls. The caller can check whether the system is in a voice call or the call ringing state based on the audio scene.

<!--Device-OH_AudioCommon_Result OH_GetAudioScene(OH_AudioManager* manager, OH_AudioScene *scene)--><!--Device-OH_AudioCommon_Result OH_GetAudioScene(OH_AudioManager* manager, OH_AudioScene *scene)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioManager](capi-ohaudio-oh-audiomanager.md)\* manager | [in] Pointer to the audio manager instance obtained by calling [OH_GetAudioManager()](capi-native-audio-manager-h.md#oh_getaudiomanager). |
| [OH_AudioScene](capi-native-audio-common-h.md#oh_audioscene) \*scene | [out] Pointer to the obtained audio scene. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) if the function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) 1. If **manager** is a null pointer; 2. If **scene** is a null pointer. </li> </ul> |

### OH_AudioManager_RegisterAudioSceneChangeCallback()

```c
OH_AudioCommon_Result OH_AudioManager_RegisterAudioSceneChangeCallback(OH_AudioManager *manager, OH_AudioManager_OnAudioSceneChangeCallback callback, void *userData)
```

**Description**

Registers a callback for audio scene changes. The audio scene indicates the system status related to audio calls. The caller can use this API to check whether the system enters or exits the call state. If you no longer need to listen for audio scene changes, you can call [OH_AudioManager_UnregisterAudioSceneChangeCallback()](capi-native-audio-manager-h.md#oh_audiomanager_unregisteraudioscenechangecallback) to unregister the callback.

<!--Device-OH_AudioCommon_Result OH_AudioManager_RegisterAudioSceneChangeCallback(OH_AudioManager *manager, OH_AudioManager_OnAudioSceneChangeCallback callback, void *userData)--><!--Device-OH_AudioCommon_Result OH_AudioManager_RegisterAudioSceneChangeCallback(OH_AudioManager *manager, OH_AudioManager_OnAudioSceneChangeCallback callback, void *userData)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioManager](capi-ohaudio-oh-audiomanager.md) \*manager | [in] Pointer to the audio manager instance obtained by calling [OH_GetAudioManager()](capi-native-audio-manager-h.md#oh_getaudiomanager). |
| [OH_AudioManager_OnAudioSceneChangeCallback](capi-native-audio-manager-h.md#oh_audiomanager_onaudioscenechangecallback) callback | [in] Callback invoked when the audio scene changes. |
| void \*userData | [in] Pointer to user data, which is carried when the callback is invoked. If no data needs to be passed, you can pass a null pointer. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) if the function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) 1. If **manager** is a null pointer; 2. If **callback** is a null pointer. </li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) if a system error, such as a system service exception, occurred. </li> </ul> |

### OH_AudioManager_UnregisterAudioSceneChangeCallback()

```c
OH_AudioCommon_Result OH_AudioManager_UnregisterAudioSceneChangeCallback(OH_AudioManager *manager, OH_AudioManager_OnAudioSceneChangeCallback callback)
```

**Description**

Unregisters the callback for audio scene changes.

<!--Device-OH_AudioCommon_Result OH_AudioManager_UnregisterAudioSceneChangeCallback(OH_AudioManager *manager, OH_AudioManager_OnAudioSceneChangeCallback callback)--><!--Device-OH_AudioCommon_Result OH_AudioManager_UnregisterAudioSceneChangeCallback(OH_AudioManager *manager, OH_AudioManager_OnAudioSceneChangeCallback callback)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioManager](capi-ohaudio-oh-audiomanager.md) \*manager | [in] Pointer to the audio manager instance obtained by calling [OH_GetAudioManager()](capi-native-audio-manager-h.md#oh_getaudiomanager). |
| [OH_AudioManager_OnAudioSceneChangeCallback](capi-native-audio-manager-h.md#oh_audiomanager_onaudioscenechangecallback) callback | [in] Pointer to the callback passed by [OH_AudioManager_RegisterAudioSceneChangeCallback()](capi-native-audio-manager-h.md#oh_audiomanager_registeraudioscenechangecallback), which is used to unregister the callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioCommon_Result](capi-native-audio-common-h.md#oh_audiocommon_result) | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) if the function is executed successfully. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) 1. If **manager** is a null pointer; 2. If **callback** is a null pointer. </li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) if a system error, such as a system service exception, occurred. </li> </ul> |


