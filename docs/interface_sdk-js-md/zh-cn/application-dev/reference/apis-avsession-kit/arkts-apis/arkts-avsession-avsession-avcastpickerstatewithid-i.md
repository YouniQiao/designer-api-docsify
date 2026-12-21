# AVCastPickerStateWithId

```TypeScript
interface AVCastPickerStateWithId
```

AVCastPicker状态变化相关属性。此处的AVCastPicker指通过[AVCastPickerHelper](arkts-avsession-avsession-avcastpickerhelper-c.md)创建的投播半模态窗口。

**起始版本：** 26.1.0

<!--Device-avSession-interface AVCastPickerStateWithId--><!--Device-avSession-interface AVCastPickerStateWithId-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

## 导入模块

```TypeScript
import { avSession } from '@kit.AVSessionKit';
```

## id

```TypeScript
id: number
```

AVCastPicker的唯一标识。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AVCastPickerStateWithId-id: int--><!--Device-AVCastPickerStateWithId-id: int-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

## state

```TypeScript
state: AVCastPickerState
```

AVCastPicker半模态窗口状态。

**类型：** [AVCastPickerState](arkts-avsession-multimedia-avcastpickerparam-avcastpickerstate-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AVCastPickerStateWithId-state: AVCastPickerState--><!--Device-AVCastPickerStateWithId-state: AVCastPickerState-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast
