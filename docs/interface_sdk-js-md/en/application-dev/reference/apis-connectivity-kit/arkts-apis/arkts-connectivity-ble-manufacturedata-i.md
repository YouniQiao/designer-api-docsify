# ManufactureData

```TypeScript
interface ManufactureData
```

Defines the manufacturer data in the BLE advertising packet data.

**Since:** 10

<!--Device-ble-interface ManufactureData--><!--Device-ble-interface ManufactureData-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## manufactureId

```TypeScript
manufactureId: number
```

Manufacturer ID allocated by the Bluetooth Special Interest Group (SIG).

**Type:** number

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ManufactureData-manufactureId: int--><!--Device-ManufactureData-manufactureId: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## manufactureValue

```TypeScript
manufactureValue: ArrayBuffer
```

Manufacturer data.

**Type:** ArrayBuffer

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ManufactureData-manufactureValue: ArrayBuffer--><!--Device-ManufactureData-manufactureValue: ArrayBuffer-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
