# CanvasPattern

```TypeScript
declare interface CanvasPattern
```

CanvasPattern对象，使用[createPattern](arkts-arkui-canvas-comp-canvasrenderer-c.md#createpattern)方法创建，通过指定图像和重复方式生成图片填充的模板，适用于需要在Canvas中实现图案填充或背景纹理的场景，可简化图案填充的实现并提高绘制效率。

**起始版本：** 8

<!--Device-unnamed-declare interface CanvasPattern--><!--Device-unnamed-declare interface CanvasPattern-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## setTransform

```TypeScript
setTransform(transform?: Matrix2D): void
```

使用Matrix2D对象作为参数，对当前CanvasPattern进行矩阵变换。适用于需要对图案填充进行平移、缩放、旋转等几何变换的场景。不传参时，不对CanvasPattern做矩阵变换处理。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPattern-setTransform(transform?: Matrix2D): void--><!--Device-CanvasPattern-setTransform(transform?: Matrix2D): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| transform | [Matrix2D](../arkts-apis/arkts-arkui-matrix2d-c.md) | 否 | 转换矩阵，用于对CanvasPattern进行平移、缩放、旋转等几何变换。<br>说明：参数为undefined或null时不做矩阵变换处理。<br>默认值：null |
