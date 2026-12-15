# createBleScanner

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## createBleScanner

```TypeScript
function createBleScanner(): BleScanner
```

Creates a [BleScanner](arkts-connectivity-ble-blescanner-i.md) instance, which can be used to initiate or stop the BLE scan.

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 15.

<!--Device-ble-function createBleScanner(): BleScanner--><!--Device-ble-function createBleScanner(): BleScanner-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Return value:**

| Type | Description |
| --- | --- |
| [BleScanner](arkts-connectivity-ble-blescanner-i.md) | **BleScanner** instance. |

**Examples**

```TypeScript
import { AsyncCallback, BusinessError } from '@kit.BasicServicesKit';
import { ble } from '@kit.ConnectivityKit';
let bleScanner: ble.BleScanner = ble.createBleScanner();
console.info('create bleScanner success');
```
