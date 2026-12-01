# @ohos.arkui.shape(形状)

@ohos.arkui.shape模块提供了CircleShape、EllipseShape、PathShape、RectShape等多种形状定义，用于在
 [clipShape](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md#clipshape-1)和
 [maskShape](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md#maskshape-1)接口中传入对应的形状，实现对组件的
 裁剪和遮罩效果。适用于需要将组件裁剪为圆形、椭圆、矩形等特定形状，或通过形状遮罩实现视觉效果的场景，如头像裁剪、图标遮罩等。



## 导入模块

```TypeScript
import { RectShape, AnimatableRectShape, CircleShape, EllipseShape, PathShape } from '@kit.ArkUI';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [AnimatableRectShape](arkts-arkui-arkui-shape-animatablerectshape-c.md) | 表示用于[clipShape](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md#clipshape)接口的可动画矩形形状。与[RectShape](arkts-arkui-arkui-shape-rectshape-c.md)不同，AnimatableRectShape的宽高可以通过[animateTo](arkts-arkui-arkui-uicontext-uicontext-c.md#animateto)或animation产生动画。 |
| [BaseShape](arkts-arkui-arkui-shape-baseshape-c.md) | 继承自[CommonShapeMethod](arkts-arkui-arkui-shape-commonshapemethod-c.md)。 |
| [CircleShape](arkts-arkui-arkui-shape-circleshape-c.md) | 用于clipShape和maskShape接口的圆形形状。 |
| [CommonShapeMethod](arkts-arkui-arkui-shape-commonshapemethod-c.md) | 提供形状的偏移、填充和位置设置等通用方法的基类。 |
| [EllipseShape](arkts-arkui-arkui-shape-ellipseshape-c.md) | 用于clipShape和maskShape接口的椭圆形状。 |
| [PathShape](arkts-arkui-arkui-shape-pathshape-c.md) | 用于clipShape和maskShape接口的路径形状，继承自[CommonShapeMethod](arkts-arkui-arkui-shape-commonshapemethod-c.md)。 |
| [RectShape](arkts-arkui-arkui-shape-rectshape-c.md) | 用于clipShape和maskShape接口的矩形形状。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [PathShapeOptions](arkts-arkui-arkui-shape-pathshapeoptions-i.md) | PathShape的构造函数参数。 |
| [RectShapeOptions](arkts-arkui-arkui-shape-rectshapeoptions-i.md) | RectShape 的构造函数参数。 |
| [RoundRectShapeOptions](arkts-arkui-arkui-shape-roundrectshapeoptions-i.md) | RectShape 带有圆角半径的构造函数参数。 |
| [ShapeSize](arkts-arkui-arkui-shape-shapesize-i.md) | 形状的大小参数。 |
