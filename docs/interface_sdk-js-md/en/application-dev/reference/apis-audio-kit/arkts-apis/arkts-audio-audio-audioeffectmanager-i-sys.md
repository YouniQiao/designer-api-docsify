# AudioEffectManager (System API)

```TypeScript
interface AudioEffectManager
```

Implements audio effect management. @typedef AudioEffectManager

**Since:** 18

<!--Device-audio-interface AudioEffectManager--><!--Device-audio-interface AudioEffectManager-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { audio } from '@kit.AudioKit';
```

## getAudioEffectProperty

```TypeScript
getAudioEffectProperty(): Array<AudioEffectProperty>
```

Gets current audio effect properties.

**Since:** 18

**Required permissions:** [ohos.permission.MANAGE_SYSTEM_AUDIO_EFFECTS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_system_audio_effects)

<!--Device-AudioEffectManager-getAudioEffectProperty(): Array<AudioEffectProperty>--><!--Device-AudioEffectManager-getAudioEffectProperty(): Array<AudioEffectProperty>-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;[AudioEffectProperty](arkts-audio-audio-audioeffectproperty-i-sys.md)&gt; | Array of current audio effect properties. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800301](../errorcode-audio.md#6800301-system-error) | System error. |

<!--Del-->
**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let propertyArray: Array<audio.AudioEffectProperty> = audioStreamManager.getAudioEffectProperty();
  console.info(`The effect modes are: ${propertyArray}`);
} catch (err) {
  let error = err as BusinessError;
  console.error(`getAudioEffectProperty ERROR: ${error}`);
}
```

<!--DelEnd-->

## getAudioSeparationEffectAvailableStatus

```TypeScript
getAudioSeparationEffectAvailableStatus(): AudioSeparationEffectAvailableStatus
```

Obtains the availability status of the audio separation effect. The playback control application can determine whether to display the audio separation switch button based on the status.

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-getAudioSeparationEffectAvailableStatus(): AudioSeparationEffectAvailableStatus--><!--Device-AudioEffectManager-getAudioSeparationEffectAvailableStatus(): AudioSeparationEffectAvailableStatus-End-->

**System capability:** SystemCapability.Multimedia.Audio.Renderer

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| [AudioSeparationEffectAvailableStatus](arkts-audio-audio-audioseparationeffectavailablestatus-i-sys.md) | Returns the available status of audio separation effect. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |

## getAudioSeparationEffectEnabled

```TypeScript
getAudioSeparationEffectEnabled(): boolean
```

Gets the audio separation effect enabled status.

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-getAudioSeparationEffectEnabled(): boolean--><!--Device-AudioEffectManager-getAudioSeparationEffectEnabled(): boolean-End-->

**System capability:** SystemCapability.Multimedia.Audio.Renderer

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Returns whether the audio separation effect is enabled. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |

## getNoiseReductionMode

```TypeScript
getNoiseReductionMode(clientUid: number, device: AudioDeviceDescriptor): NoiseReductionMode
```

Gets noise reduction mode setting information on current device.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.MANAGE_SYSTEM_AUDIO_EFFECTS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_system_audio_effects)

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-getNoiseReductionMode(clientUid: int, device: AudioDeviceDescriptor): NoiseReductionMode--><!--Device-AudioEffectManager-getNoiseReductionMode(clientUid: int, device: AudioDeviceDescriptor): NoiseReductionMode-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| clientUid | number | Yes | Uid of client app that use live recording type currently. |
| device | [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md) | Yes | Device descriptor selected by recording. |

**Return value:**

| Type | Description |
| --- | --- |
| [NoiseReductionMode](arkts-audio-audio-noisereductionmode-e.md) | Noise reduction mode of the current device. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. |

## getSupportedAudioEffectProperty

```TypeScript
getSupportedAudioEffectProperty(): Array<AudioEffectProperty>
```

Gets supported audio effect properties based on current devices.

**Since:** 18

**Required permissions:** [ohos.permission.MANAGE_SYSTEM_AUDIO_EFFECTS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_system_audio_effects)

<!--Device-AudioEffectManager-getSupportedAudioEffectProperty(): Array<AudioEffectProperty>--><!--Device-AudioEffectManager-getSupportedAudioEffectProperty(): Array<AudioEffectProperty>-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;[AudioEffectProperty](arkts-audio-audio-audioeffectproperty-i-sys.md)&gt; | Array of supported audio effect properties. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800301](../errorcode-audio.md#6800301-system-error) | System error. |

<!--Del-->
**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let propertyArray: Array<audio.AudioEffectProperty> = audioStreamManager.getSupportedAudioEffectProperty();
  console.info(`The effect modes are: ${propertyArray}`);
} catch (err) {
  let error = err as BusinessError;
  console.error(`getSupportedAudioEffectProperty ERROR: ${error}`);
}
```

<!--DelEnd-->

## getSupportedNoiseReductionModes

```TypeScript
getSupportedNoiseReductionModes(device: AudioDeviceDescriptor): Array<NoiseReductionMode>
```

Gets all supported noise reduction mode on current device.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.MANAGE_SYSTEM_AUDIO_EFFECTS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_system_audio_effects)

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-getSupportedNoiseReductionModes(device: AudioDeviceDescriptor): Array<NoiseReductionMode>--><!--Device-AudioEffectManager-getSupportedNoiseReductionModes(device: AudioDeviceDescriptor): Array<NoiseReductionMode>-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| device | [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md) | Yes | Device descriptor of connected input device. |

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;[NoiseReductionMode](arkts-audio-audio-noisereductionmode-e.md)&gt; | Supported Noise reduction mode list of the input device. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. |

## isAudioSeparationEffectSupported

```TypeScript
isAudioSeparationEffectSupported(): boolean
```

Checks whether the current device supports audio separation effect in system.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-isAudioSeparationEffectSupported(): boolean--><!--Device-AudioEffectManager-isAudioSeparationEffectSupported(): boolean-End-->

**System capability:** SystemCapability.Multimedia.Audio.Renderer

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Whether the current device supports audio separation effect. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |

<!--Del-->
**Examples**

```TypeScript
import { audio } from '@kit.AudioKit';

let isSupported: boolean = audioEffectManager.isAudioSeparationEffectSupported();
console.info(`Audio separation effect is supported: ${isSupported}`);
```

<!--DelEnd-->

## offAudioSeparationEffectAvailableStatusChange

```TypeScript
offAudioSeparationEffectAvailableStatusChange(callback?: Callback<AudioSeparationEffectAvailableStatus>): void
```

This API is used to unsubscribe from audio separation effect status change events. After you cancel the callback, the system does not trigger the callback.

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-offAudioSeparationEffectAvailableStatusChange(callback?: Callback<AudioSeparationEffectAvailableStatus>): void--><!--Device-AudioEffectManager-offAudioSeparationEffectAvailableStatusChange(callback?: Callback<AudioSeparationEffectAvailableStatus>): void-End-->

**System capability:** SystemCapability.Multimedia.Audio.Renderer

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[AudioSeparationEffectAvailableStatus](arkts-audio-audio-audioseparationeffectavailablestatus-i-sys.md)&gt; | No | Callback to be canceled. <br>If the callback parameter is not transferred, all subscriptions are canceled. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |

## offAudioSeparationEffectEnabledChange

```TypeScript
offAudioSeparationEffectEnabledChange(callback?: Callback<boolean>): void
```

Unsubscribes from the system audio separation effect enabled state change event.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-offAudioSeparationEffectEnabledChange(callback?: Callback<boolean>): void--><!--Device-AudioEffectManager-offAudioSeparationEffectEnabledChange(callback?: Callback<boolean>): void-End-->

**System capability:** SystemCapability.Multimedia.Audio.Renderer

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;boolean&gt; | No | The callback used in subscription function for unsubscribing. If not using this parameter, all callbacks subscribed in current process before will be unsubscribed. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. |

<!--Del-->
**Examples**

```TypeScript
import { audio } from '@kit.AudioKit';

audioEffectManager.offAudioSeparationEffectEnabledChange();
```

<!--DelEnd-->

## offNoiseReductionSettingChange

```TypeScript
offNoiseReductionSettingChange(device: AudioDeviceDescriptor, callback?: Callback<NoiseReductionConfigAction>): void
```

Unsubscribes from noise reduction mode setting event callback.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-offNoiseReductionSettingChange(device: AudioDeviceDescriptor, callback?: Callback<NoiseReductionConfigAction>): void--><!--Device-AudioEffectManager-offNoiseReductionSettingChange(device: AudioDeviceDescriptor, callback?: Callback<NoiseReductionConfigAction>): void-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| device | [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md) | Yes | Descriptor of external connected device. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[NoiseReductionConfigAction](arkts-audio-audio-noisereductionconfigaction-i-sys.md)&gt; | No | Callback for noise reduction mode the device need setting. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. |

## onAudioSeparationEffectAvailableStatusChange

```TypeScript
onAudioSeparationEffectAvailableStatusChange(callback: Callback<AudioSeparationEffectAvailableStatus>): void
```

Subscribes to the status change event of the audio separation effect. When the system detects that the current scenario is not the target scenario for audio separation, this callback function is used to notify the playback control application.

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-onAudioSeparationEffectAvailableStatusChange(callback: Callback<AudioSeparationEffectAvailableStatus>): void--><!--Device-AudioEffectManager-onAudioSeparationEffectAvailableStatusChange(callback: Callback<AudioSeparationEffectAvailableStatus>): void-End-->

**System capability:** SystemCapability.Multimedia.Audio.Renderer

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[AudioSeparationEffectAvailableStatus](arkts-audio-audio-audioseparationeffectavailablestatus-i-sys.md)&gt; | Yes | Callback function, which is used to return the changed availablity status. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |

## onAudioSeparationEffectEnabledChange

```TypeScript
onAudioSeparationEffectEnabledChange(callback: Callback<boolean>): void
```

Subscribes to system audio separation effect enabled state change event. The audio separation effect state in system can be set by system playback controller application, other applications can use this function to listen the change event.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-onAudioSeparationEffectEnabledChange(callback: Callback<boolean>): void--><!--Device-AudioEffectManager-onAudioSeparationEffectEnabledChange(callback: Callback<boolean>): void-End-->

**System capability:** SystemCapability.Multimedia.Audio.Renderer

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;boolean&gt; | Yes | Callback used to listen the system audio separation effect enabled state change event. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |

<!--Del-->
**Examples**

```TypeScript
import { audio } from '@kit.AudioKit';

audioEffectManager.onAudioSeparationEffectEnabledChange((isEnabled: boolean) => {
  console.info(`Audio separation effect enabled state changed: ${isEnabled}`);
});
```

<!--DelEnd-->

## onNoiseReductionSettingChange

```TypeScript
onNoiseReductionSettingChange(device: AudioDeviceDescriptor, callback: Callback<NoiseReductionConfigAction>): void
```

Subscribes to noise reduction mode setting event callback.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-onNoiseReductionSettingChange(device: AudioDeviceDescriptor, callback: Callback<NoiseReductionConfigAction>): void--><!--Device-AudioEffectManager-onNoiseReductionSettingChange(device: AudioDeviceDescriptor, callback: Callback<NoiseReductionConfigAction>): void-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| device | [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md) | Yes | Descriptor of external connected device to set noise reduction mode. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[NoiseReductionConfigAction](arkts-audio-audio-noisereductionconfigaction-i-sys.md)&gt; | Yes | Noise reduction mode the device need setting. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. |

## setAudioEffectProperty

```TypeScript
setAudioEffectProperty(propertyArray: Array<AudioEffectProperty>): void
```

Sets current audio effect properties.

**Since:** 18

**Required permissions:** [ohos.permission.MANAGE_SYSTEM_AUDIO_EFFECTS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_system_audio_effects)

<!--Device-AudioEffectManager-setAudioEffectProperty(propertyArray: Array<AudioEffectProperty>): void--><!--Device-AudioEffectManager-setAudioEffectProperty(propertyArray: Array<AudioEffectProperty>): void-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| propertyArray | Array&lt;[AudioEffectProperty](arkts-audio-audio-audioeffectproperty-i-sys.md)&gt; | Yes | array of audio effect property to be set. Notice that only one effect property name in each effect property category should be set. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. Possible causes:  1. More than one effect property name of the same effect property category are in the input array.  2. The input audioEffectProperties are not supported by the current device.  3. The name or category of the input audioEffectProperties is incorrect. |
| [6800301](../errorcode-audio.md#6800301-system-error) | System error. |

<!--Del-->
**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let propertyArray: Array<audio.AudioEffectProperty> = audioEffectManager.getAudioEffectProperty();
  console.info(`The effect modes are: ${propertyArray}`);
  audioEffectManager.setAudioEffectProperty(propertyArray);
} catch (err) {
  let error = err as BusinessError;
  console.error(`setAudioEffectProperty ERROR: ${error}`);
}
```

<!--DelEnd-->

## setAudioSeparationEffectEnabled

```TypeScript
setAudioSeparationEffectEnabled(enabled: boolean, uid: number, streamId?: number): Promise<void>
```

Sets audio separation effect enable or disable for specific application process, or for specific audio playback stream. This API uses a promise to return the result.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.MANAGE_SYSTEM_AUDIO_EFFECTS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_system_audio_effects)

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-setAudioSeparationEffectEnabled(enabled: boolean, uid: int, streamId?: long): Promise<void>--><!--Device-AudioEffectManager-setAudioSeparationEffectEnabled(enabled: boolean, uid: int, streamId?: long): Promise<void>-End-->

**System capability:** SystemCapability.Multimedia.Audio.Renderer

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| enabled | boolean | Yes | The required effect state, true for enabled, false for disabled. |
| uid | number | Yes | The uid of target application process to add effect. <br>The value should be an integer. |
| streamId | number | No | The id of target audio playback stream to add effect, the playback application can use [getAudioStreamId](arkts-audio-audio-audiorenderer-i.md#getaudiostreamid) to obtain it. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. |
| [6800104](../errorcode-audio.md#6800104-unsupported-parameter-value) | Effect is not supported in this device. |
| [6800301](../errorcode-audio.md#6800301-system-error) | Audio service error occurs like service died. |

<!--Del-->
**Examples**

```TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';

audioEffectManager.setAudioSeparationEffectEnabled(true, 10001).then(() => {
  console.info('Succeeded in setting audio separation effect enabled.');
}).catch((err: BusinessError) => {
  console.error(`Failed to set audio separation effect enabled. Code: ${err.code}, message: ${err.message}`);
});
```

<!--DelEnd-->

## setAudioSeparationEffectVolume

```TypeScript
setAudioSeparationEffectVolume(type: AudioSeparationVolumeType, volume: number): Promise<void>
```

Sets audio separation effect volume for specific volume type. This API uses a promise to return the result.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.MANAGE_SYSTEM_AUDIO_EFFECTS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_system_audio_effects)

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-setAudioSeparationEffectVolume(type: AudioSeparationVolumeType, volume: double): Promise<void>--><!--Device-AudioEffectManager-setAudioSeparationEffectVolume(type: AudioSeparationVolumeType, volume: double): Promise<void>-End-->

**System capability:** SystemCapability.Multimedia.Audio.Renderer

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | [AudioSeparationVolumeType](arkts-audio-audio-audioseparationvolumetype-e-sys.md) | Yes | The type to set volume. |
| volume | number | Yes | The target volume value. <br>Value range: [0,1]. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. |
| [6800104](../errorcode-audio.md#6800104-unsupported-parameter-value) | Effect is not supported in this device. |
| [6800301](../errorcode-audio.md#6800301-system-error) | Audio service error occurs like service died. |

<!--Del-->
**Examples**

```TypeScript
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';

audioEffectManager.setAudioSeparationEffectVolume(audio.AudioSeparationVolumeType.VOLUME_TYPE_VOCAL, 0.5).then(() => {
  console.info('Succeeded in setting audio separation effect volume.');
}).catch((err: BusinessError) => {
  console.error(`Failed to set audio separation effect volume. Code: ${err.code}, message: ${err.message}`);
});
```

<!--DelEnd-->

## setNoiseReductionMode

```TypeScript
setNoiseReductionMode(clientUid: number, device: AudioDeviceDescriptor, noiseReductionMode: NoiseReductionMode): void
```

Sets noise reduction mode on current device.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.MANAGE_SYSTEM_AUDIO_EFFECTS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_system_audio_effects)

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-setNoiseReductionMode(clientUid: int, device: AudioDeviceDescriptor, noiseReductionMode: NoiseReductionMode): void--><!--Device-AudioEffectManager-setNoiseReductionMode(clientUid: int, device: AudioDeviceDescriptor, noiseReductionMode: NoiseReductionMode): void-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| clientUid | number | Yes | Uid of client app that uses live recording type currently. |
| device | [AudioDeviceDescriptor](arkts-audio-audio-audiodevicedescriptor-i.md) | Yes | Device descriptor selected by recording. |
| noiseReductionMode | [NoiseReductionMode](arkts-audio-audio-noisereductionmode-e.md) | Yes | Noise reduction mode need to set on current device. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. |
| [6800301](../errorcode-audio.md#6800301-system-error) | Live audio capture service exception. Indicates an internal failure in the audio service during live stream creation, start, read, stop, release, or noise reduction handling. |

## updateDeviceNoiseReductionCapability

```TypeScript
updateDeviceNoiseReductionCapability(capability: NoiseReductionCapability): void
```

Updates noise reduction mode ability to audio framework when an external device connected.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.MANAGE_SYSTEM_AUDIO_EFFECTS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_system_audio_effects)

**Model restriction:** This API can be used only in the stage model.

<!--Device-AudioEffectManager-updateDeviceNoiseReductionCapability(capability: NoiseReductionCapability): void--><!--Device-AudioEffectManager-updateDeviceNoiseReductionCapability(capability: NoiseReductionCapability): void-End-->

**System capability:** SystemCapability.Multimedia.Audio.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| capability | [NoiseReductionCapability](arkts-audio-audio-noisereductioncapability-i-sys.md) | Yes | Noise reduction capability of external device, including device descriptor and modes the device supports. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Caller is not a system application. |
| [6800101](../errorcode-audio.md#6800101-invalid-parameter) | Parameter verification failed. |
