# CanvasPath

```TypeScript
declare class CanvasPath
```

路径对象，提供基本的路径绘制方法。路径相关API的详细说明请参见CanvasRenderingContext2D中的描述。

**起始版本：** 8

<!--Device-unnamed-declare class CanvasPath--><!--Device-unnamed-declare class CanvasPath-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## arc

```TypeScript
arc(x: number, y: number, radius: number, startAngle: number, endAngle: number, counterclockwise?: boolean): void
```

绘制弧线路径。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-arc(x: number, y: number, radius: number, startAngle: number, endAngle: number, counterclockwise?: boolean): void--><!--Device-CanvasPath-arc(x: number, y: number, radius: number, startAngle: number, endAngle: number, counterclockwise?: boolean): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 弧线圆心的x坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| y | number | 是 | 弧线圆心的y坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| radius | number | 是 | 弧线的圆半径。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| startAngle | number | 是 | 弧线的起始弧度。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：弧度 |
| endAngle | number | 是 | 弧线的终止弧度。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：弧度 |
| counterclockwise | boolean | 否 | 是否逆时针绘制弧线。<br> true：逆时针绘制弧线；false：顺时针绘制弧线。<br>默认值：false，设置null或undefined按默认值处理。 |

## arcTo

```TypeScript
arcTo(x1: number, y1: number, x2: number, y2: number, radius: number): void
```

依据给定的控制点和圆弧半径创建圆弧路径。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-arcTo(x1: number, y1: number, x2: number, y2: number, radius: number): void--><!--Device-CanvasPath-arcTo(x1: number, y1: number, x2: number, y2: number, radius: number): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x1 | number | 是 | 第一个控制点的x坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| y1 | number | 是 | 第一个控制点的y坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| x2 | number | 是 | 第二个控制点的x坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| y2 | number | 是 | 第二个控制点的y坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| radius | number | 是 | 圆弧的圆半径值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |

## bezierCurveTo

```TypeScript
bezierCurveTo(cp1x: number, cp1y: number, cp2x: number, cp2y: number, x: number, y: number): void
```

创建三次贝塞尔曲线的路径。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-bezierCurveTo(cp1x: number, cp1y: number, cp2x: number, cp2y: number, x: number, y: number): void--><!--Device-CanvasPath-bezierCurveTo(cp1x: number, cp1y: number, cp2x: number, cp2y: number, x: number, y: number): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cp1x | number | 是 | 第一个贝塞尔参数的x坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| cp1y | number | 是 | 第一个贝塞尔参数的y坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| cp2x | number | 是 | 第二个贝塞尔参数的x坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| cp2y | number | 是 | 第二个贝塞尔参数的y坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| x | number | 是 | 路径结束时的x坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| y | number | 是 | 路径结束时的y坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |

## closePath

```TypeScript
closePath(): void
```

结束当前路径形成一个封闭路径。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-closePath(): void--><!--Device-CanvasPath-closePath(): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## ellipse

```TypeScript
ellipse(
    x: number,
    y: number,
    radiusX: number,
    radiusY: number,
    rotation: number,
    startAngle: number,
    endAngle: number,
    counterclockwise?: boolean,
  ): void
```

在规定的矩形区域绘制一个椭圆。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-ellipse(    x: number,    y: number,    radiusX: number,    radiusY: number,    rotation: number,    startAngle: number,    endAngle: number,    counterclockwise?: boolean,  ): void--><!--Device-CanvasPath-ellipse(    x: number,    y: number,    radiusX: number,    radiusY: number,    rotation: number,    startAngle: number,    endAngle: number,    counterclockwise?: boolean,  ): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 椭圆圆心的x轴坐标。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| y | number | 是 | 椭圆圆心的y轴坐标。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| radiusX | number | 是 | 椭圆x轴的半径长度。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| radiusY | number | 是 | 椭圆y轴的半径长度。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| rotation | number | 是 | 椭圆的旋转角度。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>单位为弧度。 |
| startAngle | number | 是 | 椭圆绘制的起始点角度。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>单位为弧度。 |
| endAngle | number | 是 | 椭圆绘制的结束点角度。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>单位为弧度。 |
| counterclockwise | boolean | 否 | 是否以逆时针方向绘制椭圆。<br> true：逆时针方向绘制椭圆。<br> false：顺时针方向绘制椭圆。<br>默认值：false，设置null或undefined按默认值处理。 |

## lineTo

```TypeScript
lineTo(x: number, y: number): void
```

从当前点到指定点进行路径连接。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-lineTo(x: number, y: number): void--><!--Device-CanvasPath-lineTo(x: number, y: number): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定位置的x坐标。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| y | number | 是 | 指定位置的y坐标。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |

## moveTo

```TypeScript
moveTo(x: number, y: number): void
```

路径从当前点移动到指定点。

> **说明：** 
> 
> API版本18之前，若未执行moveTo接口或moveTo接口传入无效参数，路径以(0,0)为起点。
> 
> API版本18及以后，若未执行moveTo接口或moveTo接口传入无效参数，路径以初次调用的lineTo、arcTo、
> bezierCurveTo或quadraticCurveTo接口中的起始点为起点。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-moveTo(x: number, y: number): void--><!--Device-CanvasPath-moveTo(x: number, y: number): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定位置的x坐标。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| y | number | 是 | 指定位置的y坐标。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |

## quadraticCurveTo

```TypeScript
quadraticCurveTo(cpx: number, cpy: number, x: number, y: number): void
```

创建二次贝塞尔曲线的路径。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-quadraticCurveTo(cpx: number, cpy: number, x: number, y: number): void--><!--Device-CanvasPath-quadraticCurveTo(cpx: number, cpy: number, x: number, y: number): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cpx | number | 是 | 贝塞尔参数的x坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| cpy | number | 是 | 贝塞尔参数的y坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| x | number | 是 | 路径结束时的x坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| y | number | 是 | 路径结束时的y坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |

## rect

```TypeScript
rect(x: number, y: number, w: number, h: number): void
```

创建矩形路径。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-rect(x: number, y: number, w: number, h: number): void--><!--Device-CanvasPath-rect(x: number, y: number, w: number, h: number): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定矩形的左上角x坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| y | number | 是 | 指定矩形的左上角y坐标值。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| w | number | 是 | 指定矩形的宽度。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |
| h | number | 是 | 指定矩形的高度。<br> API版本18之前，设置NaN或Infinity时，整条路径不显示；设置null或undefined时，当前接口不生效。API版本18及以后，设置NaN、Infinity、null或undefined时当前接口不生效，其他传入有效参数的路径方法正常绘制。<br>默认单位：vp |

## roundRect

```TypeScript
roundRect(x: number, y: number, w: number, h: number, radii?: number | Array<number>): void
```

创建圆角矩形路径，此方法不会直接渲染内容，如需将圆角矩形绘制到画布上，可以使用fill或stroke方法。

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本20开始，该接口支持在ArkTS卡片中使用。

<!--Device-CanvasPath-roundRect(x: number, y: number, w: number, h: number, radii?: number | Array<number>): void--><!--Device-CanvasPath-roundRect(x: number, y: number, w: number, h: number, radii?: number | Array<number>): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定矩形的左上角x坐标值。<br> null按0处理，undefined按无效值处理，不进行绘制。<br>如需绘制完整矩形，取值范围：[0, Canvas宽度)。<br>默认单位：vp @param { number } y - 指定矩形的左上角y坐标值。<br> null按0处理，undefined按无效值处理，不进行绘制。<br>如需绘制完整矩形，取值范围：[0, Canvas高度)。<br>默认单位：vp @param { number } w - 指定矩形的宽度，设置负值为向左绘制。<br> null按0处理，undefined按无效值处理，不进行绘制。<br>如需绘制完整矩形，取值范围：[-x, Canvas宽度 - x]。<br>默认单位：vp @param { number } h - 指定矩形的高度，设置负值为向上绘制。<br> null按0处理，undefined按无效值处理，不进行绘制。<br>如需绘制完整矩形，取值范围：[-y, Canvas高度 - y]。<br>默认单位：vp @param { number &#124; Array<number> } [radii] - 指定用于矩形角的圆弧半径的数字或列表。<br>参数类型为number时，所有矩形角的圆弧半径按该数字执行。<br>参数类型为Array\<number>时，数目为1-4个按下面执行：<br>  1. [所有矩形角的圆弧半径]<br>  2. [左上及右下矩形角的圆弧半径, 右上及左下矩形角的圆弧半径]<br>  3. [左上矩形角的圆弧半径, 右上及左下矩形角的圆弧半径, 右下矩形角的圆弧半径]<br>  4. [左上矩形角的圆弧半径, 右上矩形角的圆弧半径, 右下矩形角的圆弧半径, 左下矩形角的圆弧半径]<br> radii存在负数或列表的数目不在[1,4]内时抛出异常，错误码：103701。<br>默认值：0，null和undefined按默认值处理。<br>圆弧半径超过矩形宽高时会等比例缩放到宽高的长度。<br>默认单位：vp |
| y | number | 是 |  |
| w | number | 是 |  |
| h | number | 是 |  |
| radii | number &#124; Array&lt;number&gt; | 否 |  |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [103701](../errorcode-canvas.md#103701-参数错误) | Parameter error. Possible causes: <br> 1. The param radii is a list that has zero or more than four elements. <br> 2. The param radii contains negative value. |
