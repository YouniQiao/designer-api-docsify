# off

## Modules to Import

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## off('printerChange')

```TypeScript
function off(type: 'printerChange', callback?: PrinterChangeCallback): void
```

Unregisters the callback for printer change events.

**Since:** 18

**Required permissions:** [ohos.permission.PRINT](../../../security/AccessToken/permissions-for-all.md#ohospermissionprint)

<!--Device-print-function off(type: 'printerChange', callback?: PrinterChangeCallback): void--><!--Device-print-function off(type: 'printerChange', callback?: PrinterChangeCallback): void-End-->

**System capability:** SystemCapability.Print.PrintFramework

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'printerChange' | Yes | Printer change event. |
| callback | [PrinterChangeCallback](arkts-basicservices-print-printerchangecallback-t.md) | No | Callback for printer change events to be unregistered. If this parameter is not passed, all registered callbacks of the caller will be unregistered. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified. <br>2. Incorrect parameter types. <br>3. Parameter verification failed. |

**Examples**

```TypeScript
import { print } from '@kit.BasicServicesKit';

// Trigger this callback when an added printer is changed.
let onPrinterChange =
    (event: print.PrinterEvent, printerInformation: print.PrinterInformation) => {
        console.info('printerChange, event: ' + event + ', printerInformation: ' + JSON.stringify(printerInformation));
    };
print.on('printerChange', onPrinterChange);
print.off('printerChange');
```
