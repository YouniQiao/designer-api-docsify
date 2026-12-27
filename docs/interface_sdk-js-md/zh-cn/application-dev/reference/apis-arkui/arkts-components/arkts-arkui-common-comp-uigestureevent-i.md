# UIGestureEvent

```TypeScript
declare interface UIGestureEvent
```

用于设置组件绑定的手势，支持为组件动态添加普通手势或并行手势，并可按手势标志移除或清除已绑定的手势，适用于运行时调整组件手势交互的场景。

**起始版本：** 12

<!--Device-unnamed-declare interface UIGestureEvent--><!--Device-unnamed-declare interface UIGestureEvent-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## addGesture

```TypeScript
addGesture<T>(gesture: GestureHandler<T>, priority?: GesturePriority, mask?: GestureMask): void
```

添加手势。与addParallelGesture相比，addGesture用于为组件添加普通手势；当需要绑定可与子组件手势同时触发的手势时，建议使用addParallelGesture。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-UIGestureEvent-addGesture<T>(gesture: GestureHandler<T>, priority?: GesturePriority, mask?: GestureMask): void--><!--Device-UIGestureEvent-addGesture<T>(gesture: GestureHandler<T>, priority?: GesturePriority, mask?: GestureMask): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| gesture | [GestureHandler](arkts-arkui-tapgesture-comp-gesturehandler-c.md)&lt;T&gt; | 是 | 要添加到当前组件的手势处理器对象，用于定义绑定到当前组件的普通手势行为。 |
| priority | [GesturePriority](arkts-arkui-tapgesture-comp-gesturepriority-e.md) | 否 | 绑定手势的优先级。GesturePriority.NORMAL表示普通优先级，适用于按默认手势识别顺序处理的场景；GesturePriority.PRIORITY表示高优先级，适用于需要当前组件手势优先识别的场景。不传入时默认值为GesturePriority.NORMAL。 |
| mask | [GestureMask](arkts-arkui-tapgesture-comp-gesturemask-e.md) | 否 | 事件响应设置。GestureMask.Normal表示按默认事件响应策略处理，适用于当前组件手势按默认规则响应的场景；GestureMask.IgnoreInternal表示忽略内部或子组件手势响应，适用于需要避免子组件手势参与响应的场景。不传入时默认值为GestureMask.Normal。 |

## addParallelGesture

```TypeScript
addParallelGesture<T>(gesture: GestureHandler<T>, mask?: GestureMask): void
```

绑定可与子组件手势同时触发的手势。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-UIGestureEvent-addParallelGesture<T>(gesture: GestureHandler<T>, mask?: GestureMask): void--><!--Device-UIGestureEvent-addParallelGesture<T>(gesture: GestureHandler<T>, mask?: GestureMask): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| gesture | [GestureHandler](arkts-arkui-tapgesture-comp-gesturehandler-c.md)&lt;T&gt; | 是 | 要绑定到当前组件的手势处理器对象，用于定义可与子组件手势同时触发的手势行为。 |
| mask | [GestureMask](arkts-arkui-tapgesture-comp-gesturemask-e.md) | 否 | 是否屏蔽子组件手势。GestureMask.Normal表示不屏蔽子组件的手势，按照默认手势识别顺序进行识别；GestureMask.IgnoreInternal表示屏蔽子组件的手势，包括子组件上系统内置的手势，适用于绑定并行手势时需要避免子组件手势参与识别的场景。不传入时默认值为GestureMask.Normal。 |

## clearGestures

```TypeScript
clearGestures(): void
```

清除该组件上通过modifier绑定的所有手势，适用于组件交互模式切换或需要禁用全部动态手势的场景。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-UIGestureEvent-clearGestures(): void--><!--Device-UIGestureEvent-clearGestures(): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## removeGestureByTag

```TypeScript
removeGestureByTag(tag: string): void
```

移除该组件上通过modifier绑定且设置了指定标志的手势，适用于组件交互模式切换或业务状态变化时取消某个已标记手势的场景。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-UIGestureEvent-removeGestureByTag(tag: string): void--><!--Device-UIGestureEvent-removeGestureByTag(tag: string): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| tag | string | 是 | 要移除的手势处理器标志，用于匹配并移除当前组件上通过 modifier 绑定且设置了该标志的手势。 |
