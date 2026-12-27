# GestureModifier

```TypeScript
declare interface GestureModifier
```

GestureModifier用于封装组件手势的动态设置逻辑。开发者需自定义class实现GestureModifier接口，并在applyGesture中根据需要设置或切换组件绑定的手势。

**起始版本：** 12

<!--Device-unnamed-declare interface GestureModifier--><!--Device-unnamed-declare interface GestureModifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## applyGesture

```TypeScript
applyGesture(event: UIGestureEvent): void
```

手势应用函数，适用于需要根据组件状态或用户操作动态切换手势绑定的场景。

开发者可根据需要自定义实现该方法，通过调用UIGestureEvent的[addGesture()](arkts-arkui-common-comp-uigestureevent-i.md#addgesture)方法对组件设置需要绑定的手势，支持使用if/else语法进行动态设置。若在当次手势操作过程中触发了组件上的手势动态切换，该切换效果在当次手势结束（所有手指抬起）后的下一次手势操作中生效。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-GestureModifier-applyGesture(event: UIGestureEvent): void--><!--Device-GestureModifier-applyGesture(event: UIGestureEvent): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [UIGestureEvent](arkts-arkui-common-comp-uigestureevent-i.md) | 是 | 手势事件对象，用于设置组件需要绑定的手势。 |
