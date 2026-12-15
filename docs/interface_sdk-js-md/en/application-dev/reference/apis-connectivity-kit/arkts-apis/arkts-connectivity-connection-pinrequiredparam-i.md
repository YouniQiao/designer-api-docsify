# PinRequiredParam

```TypeScript
interface PinRequiredParam
```

Describes the parameter structure of a pairing request.

**Since:** 10

<!--Device-connection-interface PinRequiredParam--><!--Device-connection-interface PinRequiredParam-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## deviceId

```TypeScript
deviceId: string
```

Address of the peer device to pair.

**Type:** string

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-PinRequiredParam-deviceId: string--><!--Device-PinRequiredParam-deviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## pinCode

```TypeScript
pinCode: string
```

PIN code used in the pairing process.

**Type:** string

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-PinRequiredParam-pinCode: string--><!--Device-PinRequiredParam-pinCode: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
