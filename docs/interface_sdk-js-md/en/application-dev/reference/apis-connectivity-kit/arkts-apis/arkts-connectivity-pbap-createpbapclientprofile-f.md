# createPbapClientProfile

## Modules to Import

```TypeScript
import { pbap } from '@kit.ConnectivityKit';
```

## createPbapClientProfile

```TypeScript
function createPbapClientProfile(): PbapClientProfile
```

Creates a [PCE](../../../connectivity/bluetooth/terminology.md#pce) instance. Through this instance, you can use the local device as the PCE and implement functions such as obtaining the phone book synchronization state and subscribing to phone book synchronization state change events. Typical use scenarios include the Bluetooth car kit accessing the phone book of a mobile phone as the PCE and cross-device contacts synchronization.

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

<!--Device-pbap-function createPbapClientProfile(): PbapClientProfile--><!--Device-pbap-function createPbapClientProfile(): PbapClientProfile-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Return value:**

| Type | Description |
| --- | --- |
| [PbapClientProfile](arkts-connectivity-pbap-pbapclientprofile-i-sys.md) | PCE instance. <br>- The class is inherited from [BaseProfile](arkts-connectivity-baseprofile-baseprofile-i.md). Therefore, you can use the APIs in its parent class. <br>- The counterpart of the PCE role is the [PSE](../../../connectivity/bluetooth/terminology.md#pse) role. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes:         1. The hardware does not support the capability;         2. The chip does not support the capability;         3. A dependent service feature is not supported. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

try {
    let pbapClientProfile = pbap.createPbapClientProfile();
    console.info('pbapClient success');
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
