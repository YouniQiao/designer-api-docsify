# BluetoothTransport

```TypeScript
enum BluetoothTransport
```

Enumerates the device transport types.

**Since:** 10

<!--Device-connection-enum BluetoothTransport--><!--Device-connection-enum BluetoothTransport-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## TRANSPORT_BR_EDR

```TypeScript
TRANSPORT_BR_EDR = 0
```

Transport mode of a classic Bluetooth (Basic Rate/Enhanced Data Rate, BR/EDR) device.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-BluetoothTransport-TRANSPORT_BR_EDR = 0--><!--Device-BluetoothTransport-TRANSPORT_BR_EDR = 0-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## TRANSPORT_DUAL

```TypeScript
TRANSPORT_DUAL = 2
```

Transport mode of a dual-mode device that supports both classic Bluetooth (BR/EDR) and Bluetooth Low Energy (BLE). The device can select either classic Bluetooth (BR/EDR) or Bluetooth Low Energy (BLE) for communication as needed.

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-BluetoothTransport-TRANSPORT_DUAL = 2--><!--Device-BluetoothTransport-TRANSPORT_DUAL = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## TRANSPORT_LE

```TypeScript
TRANSPORT_LE = 1
```

Transport mode of a Bluetooth Low Energy (BLE) device.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-BluetoothTransport-TRANSPORT_LE = 1--><!--Device-BluetoothTransport-TRANSPORT_LE = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## TRANSPORT_UNKNOWN

```TypeScript
TRANSPORT_UNKNOWN = 3
```

Unknown device transport mode.

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-BluetoothTransport-TRANSPORT_UNKNOWN = 3--><!--Device-BluetoothTransport-TRANSPORT_UNKNOWN = 3-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
