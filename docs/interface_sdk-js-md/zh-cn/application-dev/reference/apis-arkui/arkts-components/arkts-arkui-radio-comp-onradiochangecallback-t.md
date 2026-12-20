# OnRadioChangeCallback

```TypeScript
declare type OnRadioChangeCallback = (isChecked: boolean) => void
```

单选框选中状态改变时触发的回调函数类型定义。

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-declare type OnRadioChangeCallback = (isChecked: boolean) => void--><!--Device-unnamed-declare type OnRadioChangeCallback = (isChecked: boolean) => void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isChecked | boolean | 是 | 单选框状态变化后的新选中状态。<br>值为true时，表示从未选中变为选中。值为false时，表示从选中变为未选中。 |
