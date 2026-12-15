# convertUuid

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## convertUuid

```TypeScript
function convertUuid(uuid: string): string
```

Converts the UUID of a specified format to a 128-bit UUID.

The common UUID formats include 16-bit, 32-bit, and 128-bit UUIDs. The 128-bit UUID defined by the Bluetooth protocol is 00000000-0000-1000-8000-00805f9b34fb. If a 16-bit or 32-bit UUID is entered, the UUID is converted based on the Bluetooth UUID. If a 128-bit UUID is entered, the UUID is output without conversion.

<br>- If a 16-bit UUID is entered, for example, 1801, "00001801-0000-1000-8000-00805f9b34fb" is output. <br>- If a 32-bit UUID is entered, for example, 12341801, "12341801-0000-1000-8000-00805f9b34fb" is output. <br>- If a 128-bit UUID is entered, for example, "11112222-3333-4444-5555-666677778888", the UUID is output directly. <br>- If the entered UUID does not meet the preceding format or contains characters that are not in the hexadecimal range, the [401](../../../reference/errorcode-universal.md#401-function-parameter-quantity-or-type-mismatch) error code is returned.

**Since:** 22

<!--Device-access-function convertUuid(uuid: string): string--><!--Device-access-function convertUuid(uuid: string): string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| uuid | string | Yes | 16-bit, 32-bit, or 128-bit UUID. |

**Return value:**

| Type | Description |
| --- | --- |
| string | 128-bit UUID after conversion. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

try {
    let inputUuid: string = '1801';
    let convertedUuid: string = access.convertUuid(inputUuid);
    console.info("convertedUuid: " + convertedUuid);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
