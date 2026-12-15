# createPanProfile

## Modules to Import

```TypeScript
import { pan } from '@kit.ConnectivityKit';
```

## createPanProfile

```TypeScript
function createPanProfile(): PanProfile
```

Creates a Bluetooth [PAN](../../../connectivity/bluetooth/terminology.md#pan) instance. Through this instance, you can use the local devices as the [NAP](../../../connectivity/bluetooth/terminology.md#nap) and [PANU](../../../connectivity/bluetooth/terminology.md#panu) and implement functions such as obtaining the PAN service connection status.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-pan-function createPanProfile(): PanProfile--><!--Device-pan-function createPanProfile(): PanProfile-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Return value:**

| Type | Description |
| --- | --- |
| [PanProfile](arkts-connectivity-pan-panprofile-i.md) | PAN instance. The **PanProfile** class is inherited from [BaseProfile](arkts-connectivity-baseprofile-baseprofile-i.md). Therefore, you can use the APIs in its parent class. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
try {
    let panProfile : pan.PanProfile= pan.createPanProfile();
    console.info('pan success');
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
