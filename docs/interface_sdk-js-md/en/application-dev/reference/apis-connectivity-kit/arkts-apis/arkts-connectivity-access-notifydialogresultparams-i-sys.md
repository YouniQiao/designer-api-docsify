# NotifyDialogResultParams (System API)

```TypeScript
interface NotifyDialogResultParams
```

Defines the user's action in operating the Bluetooth switch dialog.

**Since:** 20

<!--Device-access-interface NotifyDialogResultParams--><!--Device-access-interface NotifyDialogResultParams-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## dialogResult

```TypeScript
dialogResult: boolean
```

User's action in operating the Bluetooth switch dialog. The value **true** means to enable Bluetooth, and the value **false** means the opposite.

**Type:** boolean

**Since:** 20

<!--Device-NotifyDialogResultParams-dialogResult: boolean--><!--Device-NotifyDialogResultParams-dialogResult: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## dialogType

```TypeScript
dialogType: DialogType
```

Dialog type.

**Type:** [DialogType](arkts-connectivity-access-dialogtype-e-sys.md)

**Since:** 20

<!--Device-NotifyDialogResultParams-dialogType: DialogType--><!--Device-NotifyDialogResultParams-dialogType: DialogType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
