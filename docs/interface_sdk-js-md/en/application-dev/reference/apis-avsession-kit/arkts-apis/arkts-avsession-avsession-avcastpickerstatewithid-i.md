# AVCastPickerStateWithId

```TypeScript
interface AVCastPickerStateWithId
```

Attributes related to AVCastPicker status changes. AVCastPicker here refers to the projection half-modal window created by [AVCastPickerHelper](arkts-avsession-avsession-avcastpickerhelper-c.md).

**Since:** 26.1.0

<!--Device-avSession-interface AVCastPickerStateWithId--><!--Device-avSession-interface AVCastPickerStateWithId-End-->

**System capability:** SystemCapability.Multimedia.AVSession.AVCast

## Modules to Import

```TypeScript
import { avSession } from '@kit.AVSessionKit';
```

## id

```TypeScript
id: number
```

Unique ID of the AVCastPicker.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-AVCastPickerStateWithId-id: int--><!--Device-AVCastPickerStateWithId-id: int-End-->

**System capability:** SystemCapability.Multimedia.AVSession.AVCast

## state

```TypeScript
state: AVCastPickerState
```

AVCastPicker half-modal window status.

**Type:** [AVCastPickerState](arkts-avsession-multimedia-avcastpickerparam-avcastpickerstate-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-AVCastPickerStateWithId-state: AVCastPickerState--><!--Device-AVCastPickerStateWithId-state: AVCastPickerState-End-->

**System capability:** SystemCapability.Multimedia.AVSession.AVCast
