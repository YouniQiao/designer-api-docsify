# CustomBuilderT

```TypeScript
declare type CustomBuilderT<T> = (t: T) => void
```

自定义UI描述，相比于CustomBuilder，本接口支持传入一个参数。

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本23开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本23开始，该接口支持在ArkTS卡片中使用。

<!--Device-unnamed-declare type CustomBuilderT<T> = (t: T) => void--><!--Device-unnamed-declare type CustomBuilderT<T> = (t: T) => void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| t | T | 是 | 生成用户自定义组件，在使用时结合[@Builder](../../../ui/state-management/arkts-builder.md)使用，并允许传入一个参数。 |
