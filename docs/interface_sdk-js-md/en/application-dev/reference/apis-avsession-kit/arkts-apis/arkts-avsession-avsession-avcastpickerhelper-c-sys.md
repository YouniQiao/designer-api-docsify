# AVCastPickerHelper (System API)

```TypeScript
class AVCastPickerHelper
```

A helper to enable a picker to select output devices

**Since:** 14

<!--Device-avSession-class AVCastPickerHelper--><!--Device-avSession-class AVCastPickerHelper-End-->

**System capability:** SystemCapability.Multimedia.AVSession.AVCast

## Modules to Import

```TypeScript
import { avSession } from '@kit.AVSessionKit';
```

## closeAll

```TypeScript
static closeAll() : Promise<void>
```

Stop all AVCastPickers created by PickerHelper in this process. If the AVCastPicker needs to be displayed again, call the select interface to start the AVCastPicker again.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-AVCastPickerHelper-static closeAll() : Promise<void>--><!--Device-AVCastPickerHelper-static closeAll() : Promise<void>-End-->

**System capability:** SystemCapability.Multimedia.AVSession.AVCast

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise object. No result is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
