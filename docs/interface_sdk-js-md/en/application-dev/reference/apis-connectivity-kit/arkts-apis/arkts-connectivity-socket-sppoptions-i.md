# SppOptions

```TypeScript
interface SppOptions
```

Defines the socket configuration parameters.

**Since:** 10

<!--Device-socket-interface SppOptions--><!--Device-socket-interface SppOptions-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## psm

```TypeScript
psm?: number
```

PSM value, which is used to identify a specific service data transmission channel. If this parameter is not set, the default value **-1** is used.

For the client:

<br>- If **SppType** is set to **SPP_RFCOMM**, this parameter is left empty. <br>- If **SppType** is set to **SPP_L2CAP_BLE** or **SPP_L2CAP**, the value of this parameter must be the same as that of the server.

For the server:

<br>- If **SppType** is set to **SPP_RFCOMM**, this parameter is left empty. <br>- If **SppType** is set to **SPP_L2CAP_BLE**, the value of this parameter must be automatically allocated by the system. The valid value range is [0x01, 0xFF]. <br>- If **SppType** is set to **SPP_L2CAP**, the value of this parameter can be manually set or automatically allocated by the Bluetooth subsystem. If the value is set, the valid value range is [0x01, 0xFEFF], and the least significant bit of the least significant byte must be **1**, and the least significant bit of the most significant byte must be **0**. If the value is allocated by the Bluetooth subsystem, this parameter is left unspecified. You can obtain the value of this parameter by calling [socket.getL2capPsm](arkts-connectivity-socket-getl2cappsm-f.md).

**Type:** number

**Since:** 20

<!--Device-SppOptions-psm?: int--><!--Device-SppOptions-psm?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## secure

```TypeScript
secure: boolean
```

Whether it is a secure channel. The value **true** indicates a secure channel, and the value **false** indicates a non-secure channel.

**Type:** boolean

**Since:** 10

<!--Device-SppOptions-secure: boolean--><!--Device-SppOptions-secure: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## type

```TypeScript
type: SppType
```

Bluetooth socket type.

**Type:** [SppType](arkts-connectivity-socket-spptype-e.md)

**Since:** 10

<!--Device-SppOptions-type: SppType--><!--Device-SppOptions-type: SppType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## uuid

```TypeScript
uuid: string
```

Service UUID of the RFCOMM socket, for example, **00001101-0000-1000-8000-00805F9B34FB**.

<br>- You are advised to use a custom service UUID (which can be generated using the [util.generateRandomUUID](../../apis-arkts/arkts-apis/arkts-arkts-util-generaterandomuuid-f.md)) or the Serial Port UUID (00001101-0000-1000- 8000-00805F9B34FB) defined in the standard protocol. <br>- This parameter is mandatory when **SppType** is set to **SPP_RFCOMM**. <br>- This parameter is set to an empty string when **SppType** is set to **SPP_L2CAP** or **SPP_L2CAP_BLE**.

**Type:** string

**Since:** 10

<!--Device-SppOptions-uuid: string--><!--Device-SppOptions-uuid: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
