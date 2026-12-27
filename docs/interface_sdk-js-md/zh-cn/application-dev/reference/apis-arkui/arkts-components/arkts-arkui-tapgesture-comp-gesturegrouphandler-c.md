# GestureGroupHandler

```TypeScript
declare class GestureGroupHandler extends GestureHandler<GestureGroupHandler>
```

手势组处理器对象类型，用于将多个手势组合后统一绑定到组件，适用于需要协调单击、双击、长按等多种手势识别顺序或并发关系的场景。

**继承/实现关系：** GestureGroupHandler extends GestureHandler&lt;GestureGroupHandler&gt;

**起始版本：** 12

<!--Device-unnamed-declare class GestureGroupHandler extends GestureHandler<GestureGroupHandler>--><!--Device-unnamed-declare class GestureGroupHandler extends GestureHandler<GestureGroupHandler>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## constructor

```TypeScript
constructor(options?: GestureGroupGestureHandlerOptions)
```

手势组处理器的构造函数。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-GestureGroupHandler-constructor(options?: GestureGroupGestureHandlerOptions)--><!--Device-GestureGroupHandler-constructor(options?: GestureGroupGestureHandlerOptions)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [GestureGroupGestureHandlerOptions](arkts-arkui-tapgesture-comp-gesturegroupgesturehandleroptions-i.md) | 否 | 手势组处理器配置参数。 |

## onCancel

```TypeScript
onCancel(event: Callback<void>): GestureGroupHandler
```

设置手势组处理器取消回调。顺序组合手势（[GestureMode](arkts-arkui-tapgesture-comp-gesturemode-e.md).Sequence）取消后触发回调。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-GestureGroupHandler-onCancel(event: Callback<void>): GestureGroupHandler--><!--Device-GestureGroupHandler-onCancel(event: Callback<void>): GestureGroupHandler-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [Callback](arkts-arkui-common-comp-callback-i.md)&lt;void&gt; | 是 | 手势组处理器取消回调，该回调无入参，用于在顺序组合手势取消后接收通知。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [GestureGroupHandler](arkts-arkui-tapgesture-comp-gesturegrouphandler-c.md) | 返回当前手势组处理器对象。 |
