# BrightnessInfo

```TypeScript
interface BrightnessInfo
```

屏幕亮度信息。此类型中的信息均来自底层屏幕信息数据。

**起始版本：** 22

<!--Device-display-interface BrightnessInfo--><!--Device-display-interface BrightnessInfo-End-->

**系统能力：** SystemCapability.Window.SessionManager

## 导入模块

```TypeScript
import { display } from '@kit.ArkUI';
```

## brightnessPosition

```TypeScript
readonly brightnessPosition?: number
```

当前屏幕亮度所对应的亮度条位置，该参数为浮点数，取值范围[0.0, 1.0]，默认值为0.0。0.0表示当前屏幕亮度最低，1.0表示当前屏幕亮度最高。该参数返回的亮度条位置与实际亮度条位置可能存在精度为0.01的误差。0到1。取值范围：[0,1]。默认值：0。

**类型：** number

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-BrightnessInfo-readonly brightnessPosition?: double--><!--Device-BrightnessInfo-readonly brightnessPosition?: double-End-->

**系统能力：** SystemCapability.Window.SessionManager

## currentHeadroom

```TypeScript
readonly currentHeadroom: number
```

当前亮度动态余量，该参数为大于0的浮点数。默认值为1.0。

**类型：** number

**起始版本：** 22

**原子化服务API：** 从API版本22开始，该接口支持在原子化服务中使用。

<!--Device-BrightnessInfo-readonly currentHeadroom: double--><!--Device-BrightnessInfo-readonly currentHeadroom: double-End-->

**系统能力：** SystemCapability.Window.SessionManager

## maxHeadroom

```TypeScript
readonly maxHeadroom: number
```

当前最大亮度余量，该参数为大于0的浮点数。默认值为1.0。

**类型：** number

**起始版本：** 22

**原子化服务API：** 从API版本22开始，该接口支持在原子化服务中使用。

<!--Device-BrightnessInfo-readonly maxHeadroom: double--><!--Device-BrightnessInfo-readonly maxHeadroom: double-End-->

**系统能力：** SystemCapability.Window.SessionManager

## sdrNits

```TypeScript
readonly sdrNits: number
```

屏幕的亮度，单位为nit，该参数为大于0的浮点数。默认值为500.0。

**类型：** number

**起始版本：** 22

**原子化服务API：** 从API版本22开始，该接口支持在原子化服务中使用。

<!--Device-BrightnessInfo-readonly sdrNits: double--><!--Device-BrightnessInfo-readonly sdrNits: double-End-->

**系统能力：** SystemCapability.Window.SessionManager
