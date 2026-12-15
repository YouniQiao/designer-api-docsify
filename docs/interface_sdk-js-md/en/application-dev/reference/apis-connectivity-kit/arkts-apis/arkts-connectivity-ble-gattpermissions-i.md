# GattPermissions

```TypeScript
interface GattPermissions
```

Defines the permissions required for GATT characteristic or descriptor read/write operations.

**Since:** 20

<!--Device-ble-interface GattPermissions--><!--Device-ble-interface GattPermissions-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## read

```TypeScript
read?: boolean
```

Whether reading characteristics or descriptors is allowed.

**true** to enable, **false** otherwise. The default value is **true**.

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattPermissions-read?: boolean--><!--Device-GattPermissions-read?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## readEncrypted

```TypeScript
readEncrypted?: boolean
```

Whether the characteristic or descriptor needs to be encrypted before being read.

The value **true** indicates that the characteristic or descriptor needs to be encrypted before being read, and the value **false** indicates the opposite. The default value is **false**.

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattPermissions-readEncrypted?: boolean--><!--Device-GattPermissions-readEncrypted?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## readEncryptedMitm

```TypeScript
readEncryptedMitm?: boolean
```

Whether the characteristic or descriptor to be read needs to be encrypted to prevent man-in-the-middle (MITM) attacks.

Enabling encryption helps to prevent data from being tampered with by a third party. The value **true** means to enable encryption, and the value **false** indicates the opposite. The default value is **false**.

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattPermissions-readEncryptedMitm?: boolean--><!--Device-GattPermissions-readEncryptedMitm?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## write

```TypeScript
write?: boolean
```

Whether writing characteristics or descriptors is allowed.

**true** to enable, **false** otherwise. The default value is **true**.

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattPermissions-write?: boolean--><!--Device-GattPermissions-write?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## writeEncrypted

```TypeScript
writeEncrypted?: boolean
```

Whether the characteristic or descriptor needs to be encrypted before being written.

The value **true** indicates that the characteristic or descriptor needs to be encrypted before being written, and the value **false** indicates the opposite. The default value is **false**.

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattPermissions-writeEncrypted?: boolean--><!--Device-GattPermissions-writeEncrypted?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## writeEncryptedMitm

```TypeScript
writeEncryptedMitm?: boolean
```

Whether the characteristic or descriptor to be written needs to be encrypted to prevent MITM attacks.

The value **true** means to enable encryption, and the value **false** indicates the opposite. The default value is **false**.

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattPermissions-writeEncryptedMitm?: boolean--><!--Device-GattPermissions-writeEncryptedMitm?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## writeSigned

```TypeScript
writeSigned?: boolean
```

Whether the characteristic or descriptor needs to be signed before being written.

The value **true** means to enable encryption, and the value **false** indicates the opposite. The default value is **false**.

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattPermissions-writeSigned?: boolean--><!--Device-GattPermissions-writeSigned?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## writeSignedMitm

```TypeScript
writeSignedMitm?: boolean
```

Whether the characteristic or descriptor to be written needs to be signed to prevent MITM attacks.

The value **true** means to enable encryption, and the value **false** indicates the opposite. The default value is **false**.

**Type:** boolean

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-GattPermissions-writeSignedMitm?: boolean--><!--Device-GattPermissions-writeSignedMitm?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
