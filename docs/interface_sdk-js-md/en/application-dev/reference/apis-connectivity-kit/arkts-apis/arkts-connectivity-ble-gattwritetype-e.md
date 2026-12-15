# GattWriteType

```TypeScript
enum GattWriteType
```

Enumerates GATT characteristic write modes.

**Since:** 10

<!--Device-ble-enum GattWriteType--><!--Device-ble-enum GattWriteType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## WRITE

```TypeScript
WRITE = 1
```

The peer Bluetooth device needs to send a confirmation after the write operation is complete.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-GattWriteType-WRITE = 1--><!--Device-GattWriteType-WRITE = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## WRITE_NO_RESPONSE

```TypeScript
WRITE_NO_RESPONSE = 2
```

The peer Bluetooth device does not need to send a confirmation after the write operation is complete.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-GattWriteType-WRITE_NO_RESPONSE = 2--><!--Device-GattWriteType-WRITE_NO_RESPONSE = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
