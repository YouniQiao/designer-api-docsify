# createHfpHfProfile

## Modules to Import

```TypeScript
import { hfp } from '@kit.ConnectivityKit';
```

## createHfpHfProfile

```TypeScript
function createHfpHfProfile(): HandsFreeHfProfile
```

Creates an [HF](../../../connectivity/bluetooth/terminology.md#hf) instance. Through this instance, you can use the local device as the HF and implement functions such as obtaining the Bluetooth call audio connection status. Typical use scenarios include the hands-free call function of Bluetooth earphones and the in-vehicle hands-free call system. The local device functions as the hands-free (HF) role to receive and process call audio.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-hfp-function createHfpHfProfile(): HandsFreeHfProfile--><!--Device-hfp-function createHfpHfProfile(): HandsFreeHfProfile-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Return value:**

| Type | Description |
| --- | --- |
| [HandsFreeHfProfile](arkts-connectivity-hfp-handsfreehfprofile-i-sys.md) | HF instance, which can be used to obtain the Bluetooth call audio connection status with other devices. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
try {
    let hfProfile = hfp.createHfpHfProfile();
    console.info('hf success');
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```
