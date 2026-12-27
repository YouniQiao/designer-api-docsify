# 常量

## GestureGroup

```TypeScript
declare const GestureGroup: GestureGroupInterface
```

手势识别组合，即两种及以上手势组合为复合手势，支持顺序识别、并发识别和互斥识别，适用于需要在同一组件上组合多个基础手势并控制其识别顺序、并行关系或互斥关系的场景，可帮助开发者实现更复杂的手势交互逻辑。

> **说明：** 
> 
> 从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-declare const GestureGroup: GestureGroupInterface--><!--Device-unnamed-declare const GestureGroup: GestureGroupInterface-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## LongPressGesture

```TypeScript
declare const LongPressGesture: LongPressGestureInterface
```

用于触发长按手势事件，触发长按手势的最少手指数为1，默认最短长按时间为500毫秒。可配置duration参数控制最短长按时长，适用于需要通过用户长按操作触发组件交互的场景。

> **说明：** 
> 
> - 本模块首批接口从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> - 从API version 18开始，在优先响应系统双指长按手势的设备上，应用的双指长按手势不生效。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-declare const LongPressGesture: LongPressGestureInterface--><!--Device-unnamed-declare const LongPressGesture: LongPressGestureInterface-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## PanGesture

```TypeScript
declare const PanGesture: PanGestureInterface
```

当滑动距离达到设定的最小值时，触发滑动手势事件。

以下场景可以触发滑动手势：

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-declare const PanGesture: PanGestureInterface--><!--Device-unnamed-declare const PanGesture: PanGestureInterface-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## PinchGesture

```TypeScript
declare const PinchGesture: PinchGestureInterface
```

用于触发捏合手势，常用于实现图片、页面内容等对象的缩放交互。默认使用2指，可通过fingers参数设置参与手势计算的手指数，取值范围为2至5；实际触发手势的手指数量可以多于fingers参数值，但只有最先落下的与fingers相同数目的手指参与手势计算。最小识别距离为5vp。在支持鼠标和键盘输入的设备上，通过“Ctrl+鼠标滚轮”也可以触发捏合手势。

> **说明：** 
> 
> 从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> 捏合手势触发成功后，抬起手指直至不再满足触发条件。再次满足条件时，可重新触发捏合手势。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-declare const PinchGesture: PinchGestureInterface--><!--Device-unnamed-declare const PinchGesture: PinchGestureInterface-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## RotationGesture

```TypeScript
declare const RotationGesture: RotationGestureInterface
```

用于触发旋转手势，最少需要2指，最多5指，默认最小角度变化为1度，适用于需要识别用户多指旋转操作并实现旋转类交互的场景。该手势不支持通过触控板双指旋转操作触发。

> **说明：** 
> 
> 从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-declare const RotationGesture: RotationGestureInterface--><!--Device-unnamed-declare const RotationGesture: RotationGestureInterface-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## SwipeGesture

```TypeScript
declare const SwipeGesture: SwipeGestureInterface
```

用于触发快滑手势，适用于快速翻页、轮播图切换、列表项快速切换等需要识别快速滑动操作的场景，滑动速度需大于速度阈值，默认最小速度为100vp/s。

> **说明：** 
> 
> 从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-declare const SwipeGesture: SwipeGestureInterface--><!--Device-unnamed-declare const SwipeGesture: SwipeGestureInterface-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
