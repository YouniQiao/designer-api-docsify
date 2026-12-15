# isBluetoothSupported

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## isBluetoothSupported

```TypeScript
function isBluetoothSupported(): boolean
```

Check whether a device supports Bluetooth.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-access-function isBluetoothSupported(): boolean--><!--Device-access-function isBluetoothSupported(): boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Whether a device supports Bluetooth. The value **true** indicates that the device supports Bluetooth, and the value **false** indicates the opposite. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
try {
    let isSupported: boolean = access.isBluetoothSupported();
    console.info("isSupported: " + isSupported);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```
