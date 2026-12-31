# EllipticalMaskCenter（系统接口）

```TypeScript
type EllipticalMaskCenter = [
  number,
  number
]
```

定义椭圆形遮罩的中心点。

椭圆形遮罩的中心点坐标。第一个值表示X轴坐标，取值为正表示在原点右方，取值为负表示在原点左方。第二个值表示Y轴坐标，取值为正表示在原点下方，取值为负表示在原点上方。原点坐标为[0,0]，对应为组件的左上角，[1, 1]对应为组件的右下角。

**类型：** [
  number,
  number
]

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-effectKit-type EllipticalMaskCenter = [  double,  double]--><!--Device-effectKit-type EllipticalMaskCenter = [  double,  double]-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**系统接口：** 此接口为系统接口。
