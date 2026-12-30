# PreviewTextStyle

```TypeScript
export interface PreviewTextStyle
```

预上屏文本的样式。

**起始版本：** 26.1.0

<!--Device-inputMethodEngine-export interface PreviewTextStyle--><!--Device-inputMethodEngine-export interface PreviewTextStyle-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## underlineColor

```TypeScript
underlineColor?: number
```

下划线颜色，格式为0xRRGGBB。透明度通道无效，由编辑框忽略。未设置时默认跟随光标颜色，显式设置0时为黑色。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-PreviewTextStyle-underlineColor?: int--><!--Device-PreviewTextStyle-underlineColor?: int-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## underlineStyle

```TypeScript
underlineStyle: UnderlineStyle
```

下划线样式。

**类型：** [UnderlineStyle](arkts-ime-inputmethodengine-underlinestyle-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-PreviewTextStyle-underlineStyle: UnderlineStyle--><!--Device-PreviewTextStyle-underlineStyle: UnderlineStyle-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework
