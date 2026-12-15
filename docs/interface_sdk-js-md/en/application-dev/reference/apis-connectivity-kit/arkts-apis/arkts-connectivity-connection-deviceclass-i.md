# DeviceClass

```TypeScript
interface DeviceClass
```

Describes the type of a Bluetooth device.

**Since:** 10

<!--Device-connection-interface DeviceClass--><!--Device-connection-interface DeviceClass-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## classOfDevice

```TypeScript
classOfDevice: number
```

Class of the Bluetooth device. This is a standard field in the Bluetooth protocol. It includes the [MajorClass](arkts-connectivity-constant-majorclass-e.md), [MajorMinorClass](arkts-connectivity-constant-majorminorclass-e.md), and supported major services.

**Type:** number

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-DeviceClass-classOfDevice: int--><!--Device-DeviceClass-classOfDevice: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## majorClass

```TypeScript
majorClass: MajorClass
```

Main class. This is a standard field in the Bluetooth protocol.

**Type:** [MajorClass](arkts-connectivity-connection-majorclass-t.md)

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-DeviceClass-majorClass: MajorClass--><!--Device-DeviceClass-majorClass: MajorClass-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## majorMinorClass

```TypeScript
majorMinorClass: MajorMinorClass
```

Subclass, which is further classified based on the major class. This is a standard field in the Bluetooth protocol.

**Type:** [MajorMinorClass](arkts-connectivity-connection-majorminorclass-t.md)

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-DeviceClass-majorMinorClass: MajorMinorClass--><!--Device-DeviceClass-majorMinorClass: MajorMinorClass-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
