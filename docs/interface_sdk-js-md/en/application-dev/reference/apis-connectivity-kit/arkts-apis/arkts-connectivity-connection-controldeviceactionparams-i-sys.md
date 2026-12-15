# ControlDeviceActionParams (System API)

```TypeScript
interface ControlDeviceActionParams
```

Defines the configuration parameters of the control command.

**Since:** 15

<!--Device-connection-interface ControlDeviceActionParams--><!--Device-connection-interface ControlDeviceActionParams-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## controlObject

```TypeScript
controlObject: ControlObject
```

Control object.

**Type:** [ControlObject](arkts-connectivity-connection-controlobject-e-sys.md)

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

<!--Device-ControlDeviceActionParams-controlObject: ControlObject--><!--Device-ControlDeviceActionParams-controlObject: ControlObject-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## deviceId

```TypeScript
deviceId: string
```

Address of the device to be controlled, for example, XX:XX:XX:XX:XX:XX.

**Type:** string

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

<!--Device-ControlDeviceActionParams-deviceId: string--><!--Device-ControlDeviceActionParams-deviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## type

```TypeScript
type: ControlType
```

Control type.

**Type:** [ControlType](arkts-connectivity-connection-controltype-e-sys.md)

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

<!--Device-ControlDeviceActionParams-type: ControlType--><!--Device-ControlDeviceActionParams-type: ControlType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## typeValue

```TypeScript
typeValue: ControlTypeValue
```

Control action.

**Type:** [ControlTypeValue](arkts-connectivity-connection-controltypevalue-e-sys.md)

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

<!--Device-ControlDeviceActionParams-typeValue: ControlTypeValue--><!--Device-ControlDeviceActionParams-typeValue: ControlTypeValue-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
