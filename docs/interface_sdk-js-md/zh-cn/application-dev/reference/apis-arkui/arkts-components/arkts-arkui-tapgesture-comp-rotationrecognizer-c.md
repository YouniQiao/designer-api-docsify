# RotationRecognizer

```TypeScript
declare class RotationRecognizer extends GestureRecognizer
```

旋转手势识别器对象，继承于[GestureRecognizer](arkts-arkui-tapgesture-comp-gesturerecognizer-c.md)，支持查询触发旋转手势的最小角度阈值，适用于旋转交互的手势识别配置查询场景。

**继承/实现关系：** RotationRecognizer extends [GestureRecognizer](arkts-arkui-tapgesture-comp-gesturerecognizer-c.md)

**起始版本：** 18

<!--Device-unnamed-declare class RotationRecognizer extends GestureRecognizer--><!--Device-unnamed-declare class RotationRecognizer extends GestureRecognizer-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## getAngle

```TypeScript
getAngle(): number
```

返回预设旋转手势识别器触发旋转手势最小改变度数阈值。

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-RotationRecognizer-getAngle(): number--><!--Device-RotationRecognizer-getAngle(): number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 预设旋转手势识别器触发旋转手势最小改变度数阈值，单位为deg。<br>取值范围：(0, 360]<br>**说明：** <br>当输入的改变度数的值小于等于0或大于360时，会被转化为默认值，默认值为1。 |
