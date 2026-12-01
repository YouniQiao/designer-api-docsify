# @ohos.arkui.shape(Shape)

The **Shape** module provides multiple shape definitions such as **CircleShape**, **EllipseShape**, **PathShape**,
 and **RectShape**, which can be passed to the
 [clipShape](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md#clipshape-1) and
 [maskShape](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md#maskshape-1) APIs to clip and
 mask components. It is suitable for scenarios where components need to be clipped into specific shapes such as
 circles, ellipses, and rectangles, or where visual effects are achieved through shape masking, such as avatar
 clipping and icon masking.



## Modules to Import

```TypeScript
import { RectShape, AnimatableRectShape, CircleShape, EllipseShape, PathShape } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [AnimatableRectShape](arkts-arkui-arkui-shape-animatablerectshape-c.md) | Represents an animatable rectangle shape used in the [clipShape](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md#clipshape) API. Unlike [RectShape](arkts-arkui-arkui-shape-rectshape-c.md), the width and height of an **AnimatableRectShape** can be animated through [animateTo](arkts-arkui-arkui-uicontext-uicontext-c.md#animateto) or animation. |
| [BaseShape](arkts-arkui-arkui-shape-baseshape-c.md) | This API inherits from [CommonShapeMethod](arkts-arkui-arkui-shape-commonshapemethod-c.md). |
| [CircleShape](arkts-arkui-arkui-shape-circleshape-c.md) | Represents a circle shape used in the **clipShape** and **maskShape** APIs. |
| [CommonShapeMethod](arkts-arkui-arkui-shape-commonshapemethod-c.md) | A base class that provides common methods such as offset, fill, and position settings for shapes. |
| [EllipseShape](arkts-arkui-arkui-shape-ellipseshape-c.md) | Represents an ellipse shape used in the **clipShape** and **maskShape** APIs. |
| [PathShape](arkts-arkui-arkui-shape-pathshape-c.md) | Represents a path shape used for the **clipShape** and **maskShape** APIs. It inherits from [CommonShapeMethod](arkts-arkui-arkui-shape-commonshapemethod-c.md). |
| [RectShape](arkts-arkui-arkui-shape-rectshape-c.md) | Represents a rectangle shape used in the **clipShape** and **maskShape** APIs. |

### Interfaces

| Name | Description |
| --- | --- |
| [PathShapeOptions](arkts-arkui-arkui-shape-pathshapeoptions-i.md) | Represents the parameter of the constructor used to create a **PathShape** object. |
| [RectShapeOptions](arkts-arkui-arkui-shape-rectshapeoptions-i.md) | Represents the parameter of the constructor used to create a **RectShape** object. |
| [RoundRectShapeOptions](arkts-arkui-arkui-shape-roundrectshapeoptions-i.md) | Represents the parameters of the constructor used to create a **RectShape** object with rounded corners. |
| [ShapeSize](arkts-arkui-arkui-shape-shapesize-i.md) | Provides the size parameters of a shape. |
