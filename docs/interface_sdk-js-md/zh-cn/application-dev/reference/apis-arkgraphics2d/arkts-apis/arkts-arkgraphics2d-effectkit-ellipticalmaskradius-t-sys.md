# EllipticalMaskRadius（系统接口）

```TypeScript
type EllipticalMaskRadius = [
  number,
  number
]
```

定义椭圆形遮罩的半径，取值为相对于组件宽和高的比例值。

椭圆形遮罩在X轴和Y轴方向上的半径，单位分别为相对于组件宽和高的比例，取值均需大于0。例如：[0.5, 1]表示遮罩的X轴半径等于组件宽的一半，Y轴半径等于组件高。

**类型：** [
  number,
  number
]

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-effectKit-type EllipticalMaskRadius = [  double,  double]--><!--Device-effectKit-type EllipticalMaskRadius = [  double,  double]-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。
