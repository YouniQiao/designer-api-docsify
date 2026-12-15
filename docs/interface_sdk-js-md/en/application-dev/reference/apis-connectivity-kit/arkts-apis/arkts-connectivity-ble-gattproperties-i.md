# GattProperties

```TypeScript
interface GattProperties
```

Describes the properties supported by a GATT characteristic. The properties determine how the characteristic and its descriptors are used and accessed.

**Since:** 10

<!--Device-ble-interface GattProperties--><!--Device-ble-interface GattProperties-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## authenticatedSignedWrite

```TypeScript
authenticatedSignedWrite?: boolean
```

Whether the characteristic can be written with a signature.

The value **true** indicates that the characteristic can be written with a signature, and the value **false** indicates the opposite. Set this parameter to **true** if you want to replace the encryption process with signature verification. Ensure that **writeSigned** or **writeSignedMitm** in [GattPermissions](arkts-connectivity-ble-gattpermissions-i.md) is also set to **true**. Otherwise, this parameter does not take effect. false

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattProperties-authenticatedSignedWrite?: boolean--><!--Device-GattProperties-authenticatedSignedWrite?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## broadcast

```TypeScript
broadcast?: boolean
```

Whether the characteristic can be sent by the server in advertising packets.

The value **true** indicates that the characteristic can be sent by the server as [ServiceData](arkts-connectivity-ble-servicedata-i.md) in advertising packets, and the value **false** indicates the opposite. false

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattProperties-broadcast?: boolean--><!--Device-GattProperties-broadcast?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## extendedProperties

```TypeScript
extendedProperties?: boolean
```

Whether the characteristic has extended attributes.

The value **true** indicates that the characteristic has extended attributes, and the value **false** indicates the opposite. false

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattProperties-extendedProperties?: boolean--><!--Device-GattProperties-extendedProperties?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## indicate

```TypeScript
indicate?: boolean
```

Whether the indication operation is supported.

The value **true** indicates that the indication operation is supported with requiring a confirmation response, and the value **false** indicates the indication operation is not supported. false

**Type:** boolean

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-GattProperties-indicate?: boolean--><!--Device-GattProperties-indicate?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## notify

```TypeScript
notify?: boolean
```

Whether the notification operation is supported.

The value **true** indicates that the notification operation is supported without requiring a confirmation response, and the value **false** indicates the notification operation is not supported. false

**Type:** boolean

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-GattProperties-notify?: boolean--><!--Device-GattProperties-notify?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## read

```TypeScript
read?: boolean
```

Whether the read operation is supported.

**true** if supported; **false** otherwise. The default value is **true**.

**Type:** boolean

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-GattProperties-read?: boolean--><!--Device-GattProperties-read?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## write

```TypeScript
write?: boolean
```

Whether the write operation is supported.

The value **true** indicates that the write operation is supported and a response is required, and the value **false** indicates that the write operation is not supported. The default value is **true**.

**Type:** boolean

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-GattProperties-write?: boolean--><!--Device-GattProperties-write?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## writeNoResponse

```TypeScript
writeNoResponse?: boolean
```

Whether the write operation is supported.

The value **true** indicates that the write operation is supported without requiring a response, and the value **false** indicates that the write operation is not supported. The default value is **true**.

**Type:** boolean

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-GattProperties-writeNoResponse?: boolean--><!--Device-GattProperties-writeNoResponse?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
