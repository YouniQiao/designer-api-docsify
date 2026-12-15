# createHidDeviceProfile

## Modules to Import

```TypeScript
import { hid } from '@kit.ConnectivityKit';
```

## createHidDeviceProfile

```TypeScript
function createHidDeviceProfile(): HidDeviceProfile
```

Creates a Bluetooth [HID device](../../../connectivity/bluetooth/terminology.md#hid-device) instance. Through this instance, you can use the local device as the HID device and implement functions such as obtaining the Bluetooth HID connection status.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-hid-function createHidDeviceProfile(): HidDeviceProfile--><!--Device-hid-function createHidDeviceProfile(): HidDeviceProfile-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Return value:**

| Type | Description |
| --- | --- |
| [HidDeviceProfile](arkts-connectivity-hid-hiddeviceprofile-i.md) | HidDeviceProfile HID device instance. <br>- The **HidDeviceProfile** class is inherited from [BaseProfile](arkts-connectivity-baseprofile-baseprofile-i.md). Therefore, you can use the APIs in its parent class. <br>- The counterpart of the HID device role is the [HID host](../../../connectivity/bluetooth/terminology.md#hid-host) role. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
try {
    let hidDeviceProfile = hid.createHidDeviceProfile();
    console.info('hidDevice success');
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```
