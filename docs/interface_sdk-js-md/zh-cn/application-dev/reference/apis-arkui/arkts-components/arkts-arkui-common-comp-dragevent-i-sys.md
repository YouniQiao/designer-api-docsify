# DragEvent（系统接口）

```TypeScript
declare interface DragEvent
```

DragEvent用于表示拖拽事件信息，提供拖拽流程中的事件数据和拖拽动画配置能力，适用于在拖拽各阶段获取或设置拖拽行为。

**起始版本：** 7

<!--Device-unnamed-declare interface DragEvent--><!--Device-unnamed-declare interface DragEvent-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## enableInternalDropAnimation

```TypeScript
enableInternalDropAnimation(configuration: string): void
```

使用系统的内置动效，且该动效只有系统应用可使用。仅支持在onDrop阶段使用，适用于系统应用在拖拽释放后需要使用统一内置落位动效的场景。

**系统接口：** 此接口为系统接口。

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-DragEvent-enableInternalDropAnimation(configuration: string): void--><!--Device-DragEvent-enableInternalDropAnimation(configuration: string): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| configuration | string | 是 | 系统内置拖拽动效的配置参数，字符串内容为JSON格式，用于配置系统内置拖拽动效的执行效果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed, application which is not a system application uses system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. |
| [190003](../errorcode-drag-event.md#190003-当前阶段不允许操作) | Operation not allowed for current phase. |

## executeFollowHandMorphDropAnimation

```TypeScript
executeFollowHandMorphDropAnimation(onAnimationFinished: Callback<void>, animationOption?: string): void
```

执行跟手变形落位动效，动效执行完成后触发回调，该回调由系统在拖拽框架动效结束后触发。使用callback异步回调。

> **说明：** 
> 
> 1. 该接口仅在[dragAnimationType](#dragevent系统接口)设置为DragAnimationType.FOLLOW_HAND_MORPH时生效。
> 2. 不要在回调中实现与动效无关的逻辑，避免影响执行效率。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-DragEvent-executeFollowHandMorphDropAnimation(onAnimationFinished: Callback<void>, animationOption?: string): void--><!--Device-DragEvent-executeFollowHandMorphDropAnimation(onAnimationFinished: Callback<void>, animationOption?: string): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| onAnimationFinished | [Callback](arkts-arkui-common-comp-callback-i.md)&lt;void&gt; | 是 | 拖拽框架动效结束后触发的回调。仅在[dragAnimationType](#dragevent系统接口)设置为DragAnimationType.FOLLOW_HAND_MORPH时生效。 |
| animationOption | string | 否 | 落位动效参数。用于在需要自定义跟手变形落位动效的曲线、落位位置或落位尺寸时传入；不传入时，使用系统默认的跟手变形落位动效配置。<br> 参数为JSON字符串格式，包含以下字段：<br> **CubicCurveEnable**: boolean，表示是否启用三次曲线动画。设置为true时启用三次曲线动画，适用于需要自定义贝塞尔曲线控制落位节奏的场景；设置为false时不启用。<br> **SpringEnable**: boolean，表示是否启用弹簧动画。设置为true时启用弹簧动画效果，适用于需要弹性回落效果的场景；设置为false时不启用。 <br> **dropAnimationCurve**: number[]，表示落位动画曲线参数，其含义由SpringEnable和CubicCurveEnable决定（SpringEnable优先级更高）。当SpringEnable为true时，数组长度为3，格式为[response, dampingRatio, blendDuration]，对应[curves.springMotion](../arkts-apis/arkts-arkui-curves-springmotion-f.md)的弹簧曲线参数；当SpringEnable为false且CubicCurveEnable为true时，数组长度为4，格式为[x1, y1, x2, y2]，对应[curves.cubicBezierCurve](../arkts-apis/arkts-arkui-curves-cubicbeziercurve-f.md)的三次贝塞尔曲线控制点参数。<br> **说明：** SpringEnable优先级高于CubicCurveEnable，当两者同时为true时，以弹簧动画为准。当SpringEnable和CubicCurveEnable均未设置为true时，使用默认弹簧动效。<br> **dropPosition**: number[]，落位位置坐标。数组长度为2，格式为[x, y]，单位为px，表示拖拽元素落位时的目标位置坐标，取值范围为(-∞, +∞)。<br> **dropSize**: number[]，落位尺寸。数组长度为2，格式为[width, height]，单位为px，表示拖拽元素落位时的目标尺寸，取值范围为(0, +∞)。 |

## dragAnimationType

```TypeScript
dragAnimationType?: DragAnimationType
```

设置拖拽动画类型。该属性仅支持在[onDragStart](arkts-arkui-common-comp-commonmethod-c.md#ondragstart)阶段设置，可在[onDragStart](arkts-arkui-common-comp-commonmethod-c.md#ondragstart)、[onDragEnter](arkts-arkui-common-comp-commonmethod-c.md#ondragenter)、[onDragMove](arkts-arkui-common-comp-commonmethod-c.md#ondragmove)、[onDragLeave](arkts-arkui-common-comp-commonmethod-c.md#ondragleave)、[onDrop](arkts-arkui-common-comp-commonmethod-c.md#ondrop-1)、[onDragEnd](arkts-arkui-common-comp-commonmethod-c.md#ondragend)回调中获取。

默认值为DEFAULT

**系统接口：** 此接口为系统接口。

**类型：** [DragAnimationType](arkts-arkui-common-comp-draganimationtype-e-sys.md)

**默认值：** DragAnimationType.DEFAULT

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-DragEvent-dragAnimationType?: DragAnimationType--><!--Device-DragEvent-dragAnimationType?: DragAnimationType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。
