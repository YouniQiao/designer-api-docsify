# canvas_api.h

## 概述

画布2D图形渲染API。<br> 定义用于2D图形操作的画布渲染API。 提供画布创建与销毁、路径绘制、形状填充、 文本渲染、图像处理等功能。

**引用文件：** <slim/canvas_api.h>

**库：** libnative_drawing_canvas.so

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**相关模块：** [Canvas](capi-arkgraphics2d-canvas.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Canvas_TextSize](capi-canvas-oh-canvas-textsize.md) | OH_Canvas_TextSize | 定义文本尺寸。<br> 定义用于文本渲染的宽度和高度。 用于获取文本在画布上占据的尺寸。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) | OH_Canvas_Rect | 用于画布绘制操作的矩形结构体。 用于指定具有位置和尺寸的矩形区域。 |
| [OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) | OH_Canvas_ImageInfo | 定义画布图像信息结构体。<br> 用于在画布操作中传递图像数据。 此结构体是不透明的。使用OH_Canvas_LoadImagePath或OH_Canvas_CreateImageData 创建实例，并使用OH_Canvas_FreeImageData释放实例。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Canvas_ErrorCode](#oh_canvas_errorcode) | OH_Canvas_ErrorCode | 画布API返回的错误码枚举。 |
| [OH_Canvas_TouchType](#oh_canvas_touchtype) | OH_Canvas_TouchType | 触摸事件类型枚举。<br> 定义可在画布上检测到的触摸事件类型。 用于处理用户触摸交互，如按下、移动和释放。 |
| [OH_Canvas_RotateType](#oh_canvas_rotatetype) | OH_Canvas_RotateType | 旋转表冠事件类型枚举。<br> 定义可穿戴设备的旋转表冠事件类型。 用于处理来自手表表冠或旋转表圈的旋转输入。 |
| [OH_Canvas_LineCapType](#oh_canvas_linecaptype) | OH_Canvas_LineCapType | 线段端点样式枚举。<br> 定义画布上绘制线段的端点样式。 定义画布上绘制线段的端点样式。 定义画布上绘制线段的端点样式。 用于控制线段端点的外观。 |
| [OH_Canvas_LineJoinType](#oh_canvas_linejointype) | OH_Canvas_LineJoinType | 线段连接样式枚举。<br> 定义画布上两条线段连接的样式。 用于控制线段拐角的外观。 |
| [OH_Canvas_BlendType](#oh_canvas_blendtype) | OH_Canvas_BlendType | 混合模式枚举。<br> 定义画布上图像合成的混合模式。 用于控制源颜色和目标颜色的组合方式。 |
| [OH_Canvas_TextAlign](#oh_canvas_textalign) | OH_Canvas_TextAlign | 文本对齐枚举。<br> 定义在画布上渲染文本的对齐方式。 用于控制文本的水平和垂直定位。 |
| [OH_Canvas_CallbackType](#oh_canvas_callbacktype) | OH_Canvas_CallbackType | 画布回调类型枚举。<br> 定义可由画布事件触发的回调类型。 用于识别不同的事件类型并将其分发给相应的处理函数。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [uint32_t OH_Canvas_CreateHandle(const char \*componentId, const char \*invokeCallbackName, bool offScreenRender)](#oh_canvas_createhandle) | 创建画布句柄。<br> 分配并初始化一个新的画布渲染上下文。 此函数非线程安全；不应在多个线程中并发使用同一个画布句柄。 调用者在多线程访问同一个画布句柄时必须确保互斥。 |
| [OH_Canvas_ErrorCode OH_Canvas_DestroyHandle(uint32_t canvas)](#oh_canvas_destroyhandle) | 销毁画布句柄。<br> 调用后，画布句柄变为无效，不得再次使用。 在调用此函数之前，应先释放通过OH_Canvas_GetImageData获取的图像数据 （通过OH_Canvas_FreeImageData）。FreeImageData仅使 OH_Canvas_ImageInfo对象失效；它不会影响画布。 |
| [OH_Canvas_ErrorCode OH_Canvas_FillStyle_Color(uint32_t canvas, uint32_t color)](#oh_canvas_fillstyle_color) | 将填充样式设置为指定颜色值（ARGB格式）的纯色。 此配置对所有后续填充操作生效。 |
| [OH_Canvas_ErrorCode OH_Canvas_StrokeStyle_Color(uint32_t canvas, uint32_t color)](#oh_canvas_strokestyle_color) | 将描边样式设置为指定颜色值（ARGB格式）的纯色。 此配置对所有后续描边操作生效。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetLineWidth(uint32_t canvas, uint16_t width)](#oh_canvas_setlinewidth) | 设置线宽。此配置对所有后续描边操作生效。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetLineCap(uint32_t canvas, OH_Canvas_LineCapType cap)](#oh_canvas_setlinecap) | 设置线帽样式，定义描边操作中线段端点的外观。 此配置对所有后续描边操作生效。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetLineJoin(uint32_t canvas, OH_Canvas_LineJoinType join)](#oh_canvas_setlinejoin) | 设置线段连接样式，控制描边操作中线段拐角的外观。 此配置对所有后续描边操作生效。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetMiterLimit(uint32_t canvas, float limit)](#oh_canvas_setmiterlimit) | 配置尖角连接的斜接限制值。当线段连接的角度 超过此限制值时，将转换为斜角连接。 此配置对所有后续描边操作生效。 |
| [OH_Canvas_ErrorCode OH_Canvas_BuildRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_buildrect) | 构建矩形路径。 坐标原点位于画布左上角，X轴向右为正，Y轴向下为正。 如果需要填充，还必须调用OH_Canvas_Fill函数； 如果需要描边，必须调用OH_Canvas_Stroke函数。 |
| [OH_Canvas_ErrorCode OH_Canvas_FillRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_fillrect) | 使用当前填充样式绘制并填充指定的矩形区域。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_StrokeRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_strokerect) | 使用当前描边样式绘制矩形轮廓。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_ClearRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_clearrect) | 清除矩形区域。将矩形内的像素设置为画布背景色。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_Fill(uint32_t canvas)](#oh_canvas_fill) | 填充当前路径。<br> 使用当前填充样式填充当前路径的内部，包括 非零填充规则和奇偶填充规则。 |
| [OH_Canvas_ErrorCode OH_Canvas_Stroke(uint32_t canvas)](#oh_canvas_stroke) | 描边当前路径。<br> 使用当前描边样式描边当前路径的轮廓。 |
| [OH_Canvas_ErrorCode OH_Canvas_BeginPath(uint32_t canvas)](#oh_canvas_beginpath) | 开始新路径，清除之前累积的所有路径数据。 在构建新形状之前，使用此函数重置当前路径。 |
| [OH_Canvas_ErrorCode OH_Canvas_ClosePath(uint32_t canvas)](#oh_canvas_closepath) | 关闭当前路径。 通过绘制一条直线回到起点来关闭当前子路径。 |
| [OH_Canvas_ErrorCode OH_Canvas_MoveTo(uint32_t canvas, float x, float y)](#oh_canvas_moveto) | 将画笔移动到指定坐标，而不绘制线段。 后续绘制操作将从此点开始。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_LineTo(uint32_t canvas, float x, float y)](#oh_canvas_lineto) | 从当前点绘制一条直线到指定坐标。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_QuadraticCurveTo(uint32_t canvas, float cpx, float cpy, float x, float y)](#oh_canvas_quadraticcurveto) | 绘制二次贝塞尔曲线。<br> 从当前画笔位置绘制一条二次贝塞尔曲线到终点。 曲线形状由指定的控制点决定。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_BezierCurveTo(uint32_t canvas, float cp1x, float cp1y, float cp2x, float cp2y, float x, float y)](#oh_canvas_beziercurveto) | 绘制三次贝塞尔曲线。<br> 此函数从当前画笔位置绘制一条曲线到终点。曲线形状由 两个指定的控制点决定。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_ArcTo(uint32_t canvas, float x1, float y1, float x2, float y2, float radius)](#oh_canvas_arcto) | 绘制一条与当前点到两个指定点连线相切的弧线。 |
| [OH_Canvas_ErrorCode OH_Canvas_Arc(uint32_t canvas, float x, float y, float r, float start, float end, bool anticlockwise)](#oh_canvas_arc) | 使用指定的圆心、半径和角度范围绘制圆弧。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_Scale(uint32_t canvas, float scaleX, float scaleY)](#oh_canvas_scale) | 缩放画布坐标系。 此函数仅影响后续绘制操作，不会改变已绘制的内容。 默认缩放中心为原点 (0, 0)。如需更改中心，请先调用OH_Canvas_Translate。 |
| [OH_Canvas_ErrorCode OH_Canvas_Rotate(uint32_t canvas, float angle)](#oh_canvas_rotate) | 旋转画布。<br> 按指定角度顺时针旋转画布。默认旋转中心为画布原点 (0, 0)。 如需更改中心，请先调用OH_Canvas_Translate。 所有后续绘制操作都基于此旋转后的坐标系。 |
| [OH_Canvas_ErrorCode OH_Canvas_Translate(uint32_t canvas, float x, float y)](#oh_canvas_translate) | 平移画布。<br> 对画布应用平移变换。在实际使用中，通常用于更改变换方法的中心点。 所有后续绘制操作都基于此平移后的坐标系。 |
| [OH_Canvas_ErrorCode OH_Canvas_Transform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)](#oh_canvas_transform) | 对画布应用2D仿射变换矩阵。<br> 变换遵循列向量约定，p' = M * p（矩阵左乘点向量）。 本函数将当前变换矩阵 M_old 更新为 M = M_old * M_new（右乘累积）， 由于矩阵乘法从右向左作用于点，故 M_new 先作用，M_old 后作用。 连续调用 N 次（依次传入 M1, M2, ..., MN）时，最终矩阵为 M1 * M2 * ... * MN，作用顺序为：MN 最先，M1 最后。<br> 变换矩阵格式（行主序，参数按下列位置填入）：<br>\| scaleX shearX translateX \|<br>\| shearY scaleY translateY \|<br>\| 0 0 1 \|<br> 示例1（缩放+平移）：现有平移 x+10，新缩放为2， 则 x=0 的点最终位于10（先缩放 0*2=0，再 +10）。<br> 示例2（含剪切）：现有平移 x+10，新剪切 shearX=1， 则 x=0,y=1 的点先经剪切变为 (1,1)，再平移为 (11,1)。 剪切与缩放同属 M_new 的线性部分，在同一矩阵内一次性作用， 不存在"先缩放后剪切"的先后之分。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetTransform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)](#oh_canvas_settransform) | 重置画布变换矩阵。<br> 与OH_Canvas_Transform不同，此函数会完全重置现有变换， 而OH_Canvas_Transform会累积变换。<br> 变换矩阵格式（行主序）：<br>\| scaleX shearX translateX \|<br>\| shearY scaleY translateY \|<br>\| 0 0 1 \| |
| [OH_Canvas_ErrorCode OH_Canvas_SetFont(uint32_t canvas, const char \*fontName, uint32_t fontSize)](#oh_canvas_setfont) | 设置画布的字体样式。<br> 此函数用于为后续文本渲染操作配置字体。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetTextAlign(uint32_t canvas, OH_Canvas_TextAlign horizontalAlign, OH_Canvas_TextAlign verticalAlign)](#oh_canvas_settextalign) | 设置文本对齐方式。<br> 为文本渲染配置水平和垂直对齐方式。 |
| [OH_Canvas_ErrorCode OH_Canvas_FillText(uint32_t canvas, const char \*text, int16_t x, int16_t y)](#oh_canvas_filltext) | 使用当前字体和填充样式在指定画布坐标处渲染填充文本。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_StrokeText(uint32_t canvas, const char \*text, int16_t x, int16_t y)](#oh_canvas_stroketext) | 使用当前字体和描边样式在指定画布坐标处渲染描边文本。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_TextSize OH_Canvas_MeasureText(uint32_t canvas, const char \*text)](#oh_canvas_measuretext) | 测量文本的宽度和高度。<br> 使用当前字体计算指定文本的尺寸。 |
| [OH_Canvas_ImageInfo \*OH_Canvas_LoadImagePath(uint32_t canvas, const char \*imagePath)](#oh_canvas_loadimagepath) | 从指定文件路径加载图像数据，并自动分配所需的内存空间。<br> 读取图像文件并返回OH_Canvas_ImageInfo对象。 OH_Canvas_ImageInfo是不透明类型；其内部布局不暴露。 使用相应的访问器API获取图像头信息和像素数据。 |
| [OH_Canvas_ErrorCode OH_Canvas_DrawImage_Position(uint32_t canvas, const OH_Canvas_ImageInfo \*image, int16_t dx, int16_t dy)](#oh_canvas_drawimage_position) | 绘制图像。使用图像的原始尺寸在指定画布坐标处渲染图像。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_DrawImage_Size(uint32_t canvas, const OH_Canvas_ImageInfo \*image, OH_Canvas_Rect dstRect)](#oh_canvas_drawimage_size) | 在指定画布坐标处渲染图像，并缩放以适应目标尺寸。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_DrawImage_Area(uint32_t canvas, const OH_Canvas_ImageInfo \*image, OH_Canvas_Rect srcRect, OH_Canvas_Rect dstRect)](#oh_canvas_drawimage_area) | 在指定的画布渲染区域渲染图像的指定矩形区域， 将图像区域缩放以适应目标尺寸。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ImageInfo \*OH_Canvas_CreateImageData(uint32_t canvas, uint16_t width, uint16_t height)](#oh_canvas_createimagedata) | 创建图像数据。<br> 分配具有指定尺寸的新图像数据缓冲区。 图像数据初始化为透明黑色。 |
| [OH_Canvas_ErrorCode OH_Canvas_FreeImageData(uint32_t canvas, OH_Canvas_ImageInfo \*image)](#oh_canvas_freeimagedata) | 释放图像数据。<br> 调用此函数后，不应再使用OH_Canvas_ImageInfo结构体。 |
| [OH_Canvas_ImageInfo \*OH_Canvas_GetImageData(uint32_t canvas, OH_Canvas_Rect srcRect)](#oh_canvas_getimagedata) | 从画布获取图像数据。<br> 将指定画布区域的像素数据复制到图像数据对象中。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_PutImageData(uint32_t canvas, const OH_Canvas_ImageInfo \*image, int16_t dx, int16_t dy)](#oh_canvas_putimagedata) | 将图像数据放置到指定的画布坐标并渲染画布。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_PutImageData_Area(uint32_t canvas, const OH_Canvas_ImageInfo \*image, int16_t dx, int16_t dy, OH_Canvas_Rect srcRect)](#oh_canvas_putimagedata_area) | 将图像指定区域的数据放置到指定的画布坐标并渲染画布。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_ClipRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_cliprect) | 裁剪画布的矩形区域。<br> 将裁剪区域设置为指定的矩形。 只有裁剪区域内的像素会受到后续绘制操作的影响。 如果裁剪区域已存在，则直接替换为新区域。 如果区域超出画布边界，会被裁剪到实际画布尺寸。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetGlobalAlpha(uint32_t canvas, uint8_t alpha)](#oh_canvas_setglobalalpha) | 设置全局透明度。<br> 此函数为所有后续绘制操作设置全局透明度。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetGlobalCompositeOperation(uint32_t canvas, OH_Canvas_BlendType operation)](#oh_canvas_setglobalcompositeoperation) | 设置全局合成操作。<br> 配置在画布上合成图像的混合模式。 混合模式决定新绘制的图像（源）如何与已有图像（目标）组合。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetWidth(uint32_t canvas, uint32_t width)](#oh_canvas_setwidth) | 设置画布宽度。 |
| [uint32_t OH_Canvas_GetWidth(uint32_t canvas)](#oh_canvas_getwidth) | 获取画布宽度。<br> 返回画布渲染表面的当前宽度。 |
| [OH_Canvas_ErrorCode OH_Canvas_SetHeight(uint32_t canvas, uint32_t height)](#oh_canvas_setheight) | 设置画布高度。 |
| [uint32_t OH_Canvas_GetHeight(uint32_t canvas)](#oh_canvas_getheight) | 获取画布高度。<br> 返回画布渲染表面的当前高度。 |
| [OH_Canvas_ErrorCode OH_Canvas_Save(uint32_t canvas)](#oh_canvas_save) | 保存当前画布状态。<br> 状态包括变换矩阵、裁剪区域和样式设置。 使用OH_Canvas_Restore恢复保存的状态。每个OH_Canvas_Save必须与对应的OH_Canvas_Restore配对。 状态栈动态增长，没有固定深度限制；保存次数 仅受可用内存限制。 |
| [OH_Canvas_ErrorCode OH_Canvas_Restore(uint32_t canvas)](#oh_canvas_restore) | 恢复之前保存的画布状态。<br> 恢复由最近一次未配对的OH_Canvas_Save调用保存的画布状态。每个OH_Canvas_Save必须与对应的OH_Canvas_Restore配对。 在没有匹配的OH_Canvas_Save的情况下调用OH_Canvas_Restore不会产生任何效果。 恢复的状态包括变换矩阵、裁剪区域和样式设置。 |
| [OH_Canvas_ErrorCode OH_Canvas_Clear(uint32_t canvas)](#oh_canvas_clear) | 清除画布内容。<br> 将整个画布重置为画布背景色。 所有绘图内容将被移除。 此操作不会清除已保存的画布状态（如变换矩阵、裁剪区域 和样式设置）。 |

## 枚举类型说明

### OH_Canvas_ErrorCode

```c
enum OH_Canvas_ErrorCode
```

**描述：**

画布API返回的错误码枚举。

<!--Device-enum OH_Canvas_ErrorCode--><!--Device-enum OH_Canvas_ErrorCode-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CANVAS_SUCCESS = 0 | 操作成功。 - 仅用作状态返回值。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_SUCCESS = 0--><!--Device-OH_CANVAS_SUCCESS = 0-End--> |
| OH_CANVAS_ERROR_INVALID_PARAM = 401 | 画布参数无效。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_ERROR_INVALID_PARAM = 401--><!--Device-OH_CANVAS_ERROR_INVALID_PARAM = 401-End--> |

### OH_Canvas_TouchType

```c
enum OH_Canvas_TouchType
```

**描述：**

触摸事件类型枚举。<br> 定义可在画布上检测到的触摸事件类型。 用于处理用户触摸交互，如按下、移动和释放。

<!--Device-enum OH_Canvas_TouchType--><!--Device-enum OH_Canvas_TouchType-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CANVAS_TOUCH_PRESS = 0 | 触摸按下事件，表示手指已触摸屏幕。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TOUCH_PRESS = 0--><!--Device-OH_CANVAS_TOUCH_PRESS = 0-End--> |
| OH_CANVAS_TOUCH_LONG_PRESS = 1 | 触摸长按事件，表示手指已在屏幕上持续按压一段时间。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TOUCH_LONG_PRESS = 1--><!--Device-OH_CANVAS_TOUCH_LONG_PRESS = 1-End--> |
| OH_CANVAS_TOUCH_START = 2 | 触摸开始事件，表示触摸交互已开始。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TOUCH_START = 2--><!--Device-OH_CANVAS_TOUCH_START = 2-End--> |
| OH_CANVAS_TOUCH_MOVE = 3 | 触摸移动事件，表示手指正在屏幕上移动。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TOUCH_MOVE = 3--><!--Device-OH_CANVAS_TOUCH_MOVE = 3-End--> |
| OH_CANVAS_TOUCH_END = 4 | 触摸结束事件，表示手指已离开屏幕。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TOUCH_END = 4--><!--Device-OH_CANVAS_TOUCH_END = 4-End--> |
| OH_CANVAS_TOUCH_RELEASE = 5 | 触摸释放事件，表示触摸交互已结束。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TOUCH_RELEASE = 5--><!--Device-OH_CANVAS_TOUCH_RELEASE = 5-End--> |
| OH_CANVAS_TOUCH_CANCEL = 6 | 触摸取消事件，表示触摸交互已被取消。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TOUCH_CANCEL = 6--><!--Device-OH_CANVAS_TOUCH_CANCEL = 6-End--> |
| OH_CANVAS_TOUCH_UNKNOWN = 7 | 未知触摸事件，用于无法确定事件类型的情况。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TOUCH_UNKNOWN = 7--><!--Device-OH_CANVAS_TOUCH_UNKNOWN = 7-End--> |

### OH_Canvas_RotateType

```c
enum OH_Canvas_RotateType
```

**描述：**

旋转表冠事件类型枚举。<br> 定义可穿戴设备的旋转表冠事件类型。 用于处理来自手表表冠或旋转表圈的旋转输入。

<!--Device-enum OH_Canvas_RotateType--><!--Device-enum OH_Canvas_RotateType-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CANVAS_ROTATE_START = 0 | 旋转开始事件，表示旋转交互已开始。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_ROTATE_START = 0--><!--Device-OH_CANVAS_ROTATE_START = 0-End--> |
| OH_CANVAS_ROTATE_MOVE = 1 | 旋转移动事件，表示已检测到旋转运动。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_ROTATE_MOVE = 1--><!--Device-OH_CANVAS_ROTATE_MOVE = 1-End--> |
| OH_CANVAS_ROTATE_END = 2 | 旋转结束事件，表示旋转交互已结束。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_ROTATE_END = 2--><!--Device-OH_CANVAS_ROTATE_END = 2-End--> |
| OH_CANVAS_ROTATE_UNKNOWN = 3 | 未知旋转事件，用于无法确定事件类型的情况。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_ROTATE_UNKNOWN = 3--><!--Device-OH_CANVAS_ROTATE_UNKNOWN = 3-End--> |

### OH_Canvas_LineCapType

```c
enum OH_Canvas_LineCapType
```

**描述：**

线段端点样式枚举。<br> 定义画布上绘制线段的端点样式。 定义画布上绘制线段的端点样式。 定义画布上绘制线段的端点样式。 用于控制线段端点的外观。

<!--Device-enum OH_Canvas_LineCapType--><!--Device-enum OH_Canvas_LineCapType-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CANVAS_LINE_CAP_BUTT = 0 | 平头线帽，线端点无额外装饰。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_LINE_CAP_BUTT = 0--><!--Device-OH_CANVAS_LINE_CAP_BUTT = 0-End--> |
| OH_CANVAS_LINE_CAP_SQUARE = 1 | 方形线帽，线端点以方形延伸。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_LINE_CAP_SQUARE = 1--><!--Device-OH_CANVAS_LINE_CAP_SQUARE = 1-End--> |
| OH_CANVAS_LINE_CAP_ROUND = 2 | 圆形线帽，线端点以圆形延伸。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_LINE_CAP_ROUND = 2--><!--Device-OH_CANVAS_LINE_CAP_ROUND = 2-End--> |
| OH_CANVAS_LINE_CAP_MAX = 3 | 最大线帽类型，用于边界检查。 该值不是有效的输入参数。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_LINE_CAP_MAX = 3--><!--Device-OH_CANVAS_LINE_CAP_MAX = 3-End--> |

### OH_Canvas_LineJoinType

```c
enum OH_Canvas_LineJoinType
```

**描述：**

线段连接样式枚举。<br> 定义画布上两条线段连接的样式。 用于控制线段拐角的外观。

<!--Device-enum OH_Canvas_LineJoinType--><!--Device-enum OH_Canvas_LineJoinType-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CANVAS_LINE_JOIN_MITER = 0 | 尖角连接，线段拐角延伸为尖角。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_LINE_JOIN_MITER = 0--><!--Device-OH_CANVAS_LINE_JOIN_MITER = 0-End--> |
| OH_CANVAS_LINE_JOIN_ROUND = 1 | 圆角连接，线段拐角以圆弧填充。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_LINE_JOIN_ROUND = 1--><!--Device-OH_CANVAS_LINE_JOIN_ROUND = 1-End--> |
| OH_CANVAS_LINE_JOIN_BEVEL = 2 | 斜角连接，线段拐角以平边填充。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_LINE_JOIN_BEVEL = 2--><!--Device-OH_CANVAS_LINE_JOIN_BEVEL = 2-End--> |
| OH_CANVAS_LINE_JOIN_MAX = 3 | 最大线段连接类型，用于边界检查。 该值不是有效的输入参数。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_LINE_JOIN_MAX = 3--><!--Device-OH_CANVAS_LINE_JOIN_MAX = 3-End--> |

### OH_Canvas_BlendType

```c
enum OH_Canvas_BlendType
```

**描述：**

混合模式枚举。<br> 定义画布上图像合成的混合模式。 用于控制源颜色和目标颜色的组合方式。

<!--Device-enum OH_Canvas_BlendType--><!--Device-enum OH_Canvas_BlendType-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CANVAS_BLEND_TYPE_NONE = 0 | 无混合模式，不应用任何合成。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_NONE = 0--><!--Device-OH_CANVAS_BLEND_TYPE_NONE = 0-End--> |
| OH_CANVAS_BLEND_TYPE_SRC = 1 | 源颜色替换目标颜色，忽略目标颜色的alpha。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_SRC = 1--><!--Device-OH_CANVAS_BLEND_TYPE_SRC = 1-End--> |
| OH_CANVAS_BLEND_TYPE_SRC_OVER = 2 | 源颜色通过alpha混合合成到目标颜色之上。 这是默认的混合模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_SRC_OVER = 2--><!--Device-OH_CANVAS_BLEND_TYPE_SRC_OVER = 2-End--> |
| OH_CANVAS_BLEND_TYPE_DST_OVER = 3 | 目标颜色覆盖源颜色。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_DST_OVER = 3--><!--Device-OH_CANVAS_BLEND_TYPE_DST_OVER = 3-End--> |
| OH_CANVAS_BLEND_TYPE_SRC_IN = 4 | 仅显示源颜色与目标的交集部分。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_SRC_IN = 4--><!--Device-OH_CANVAS_BLEND_TYPE_SRC_IN = 4-End--> |
| OH_CANVAS_BLEND_TYPE_DST_IN = 5 | 仅显示目标颜色与源颜色的交集部分。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_DST_IN = 5--><!--Device-OH_CANVAS_BLEND_TYPE_DST_IN = 5-End--> |
| OH_CANVAS_BLEND_TYPE_SRC_OUT = 6 | 仅显示源颜色与目标的非交集部分。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_SRC_OUT = 6--><!--Device-OH_CANVAS_BLEND_TYPE_SRC_OUT = 6-End--> |
| OH_CANVAS_BLEND_TYPE_DST_OUT = 7 | 仅显示目标与源颜色的非交集部分。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_DST_OUT = 7--><!--Device-OH_CANVAS_BLEND_TYPE_DST_OUT = 7-End--> |
| OH_CANVAS_BLEND_TYPE_MAX = 8 | 最大混合类型，用于边界检查。 该值不是有效的输入参数。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_MAX = 8--><!--Device-OH_CANVAS_BLEND_TYPE_MAX = 8-End--> |

### OH_Canvas_TextAlign

```c
enum OH_Canvas_TextAlign
```

**描述：**

文本对齐枚举。<br> 定义在画布上渲染文本的对齐方式。 用于控制文本的水平和垂直定位。

<!--Device-enum OH_Canvas_TextAlign--><!--Device-enum OH_Canvas_TextAlign-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CANVAS_TEXT_ALIGN_LEFT = 0 | 左对齐，文本与左边缘对齐。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_LEFT = 0--><!--Device-OH_CANVAS_TEXT_ALIGN_LEFT = 0-End--> |
| OH_CANVAS_TEXT_ALIGN_RIGHT = 1 | 右对齐，文本与右边缘对齐。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_RIGHT = 1--><!--Device-OH_CANVAS_TEXT_ALIGN_RIGHT = 1-End--> |
| OH_CANVAS_TEXT_ALIGN_CENTER = 2 | 居中对齐，文本水平居中。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_CENTER = 2--><!--Device-OH_CANVAS_TEXT_ALIGN_CENTER = 2-End--> |
| OH_CANVAS_TEXT_ALIGN_TOP = 3 | 顶部对齐，文本与上边缘对齐。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_TOP = 3--><!--Device-OH_CANVAS_TEXT_ALIGN_TOP = 3-End--> |
| OH_CANVAS_TEXT_ALIGN_BOTTOM = 4 | 底部对齐，文本与下边缘对齐。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_BOTTOM = 4--><!--Device-OH_CANVAS_TEXT_ALIGN_BOTTOM = 4-End--> |
| OH_CANVAS_TEXT_ALIGN_MAX = 5 | 最大文本对齐类型，用于边界检查。 该值不是有效的输入参数。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_MAX = 5--><!--Device-OH_CANVAS_TEXT_ALIGN_MAX = 5-End--> |

### OH_Canvas_CallbackType

```c
enum OH_Canvas_CallbackType
```

**描述：**

画布回调类型枚举。<br> 定义可由画布事件触发的回调类型。 用于识别不同的事件类型并将其分发给相应的处理函数。

<!--Device-enum OH_Canvas_CallbackType--><!--Device-enum OH_Canvas_CallbackType-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CANVAS_CALLBACK_TICK_EVENT = 0 | Tick事件回调。<br> 每16.67毫秒（约60Hz）作为中断回调触发。 当画布框架需要通知应用层通用状态变更、触发初始化逻辑或执行内部状态同步时触发。 所有绘制调度都应在此回调中执行。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_CALLBACK_TICK_EVENT = 0--><!--Device-OH_CANVAS_CALLBACK_TICK_EVENT = 0-End--> |
| OH_CANVAS_CALLBACK_TOUCH = 1 | 触摸事件回调。 当用户在画布区域内产生触摸交互（如按下、移动、释放和长按）时触发。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_CALLBACK_TOUCH = 1--><!--Device-OH_CANVAS_CALLBACK_TOUCH = 1-End--> |
| OH_CANVAS_CALLBACK_ROTATE = 2 | 旋转事件回调。 当旋转表冠或旋转表圈被旋转时触发。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_CALLBACK_ROTATE = 2--><!--Device-OH_CANVAS_CALLBACK_ROTATE = 2-End--> |
| OH_CANVAS_CALLBACK_MAX = 3 | 最大回调类型，用于边界检查。 该值不是有效的输入参数。<br>**起始版本：** 26.1.0<br><!--Device-OH_CANVAS_CALLBACK_MAX = 3--><!--Device-OH_CANVAS_CALLBACK_MAX = 3-End--> |


## 函数说明

### OH_Canvas_CreateHandle()

```c
uint32_t OH_Canvas_CreateHandle(const char *componentId, const char *invokeCallbackName, bool offScreenRender)
```

**描述：**

创建画布句柄。<br> 分配并初始化一个新的画布渲染上下文。 此函数非线程安全；不应在多个线程中并发使用同一个画布句柄。 调用者在多线程访问同一个画布句柄时必须确保互斥。

<!--Device-uint32_t OH_Canvas_CreateHandle(const char *componentId, const char *invokeCallbackName, bool offScreenRender)--><!--Device-uint32_t OH_Canvas_CreateHandle(const char *componentId, const char *invokeCallbackName, bool offScreenRender)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**资源释放：** [OH_Canvas_DestroyHandle()](#oh_canvas_destroyhandle)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*componentId | [in] 唯一组件标识符字符串。 用于标识画布所属的业务组件或视图实例。<br>     - 编码：必须为UTF-8编码字符串。 - 长度限制：该字符串的最大有效长度不得超过255个字符（不包括空终止符 '\0'）。 - 示例值："TextView_01"、"CustomView_Main" 和 "Chart_Canvas_1"。 - 如果传入NULL，框架返回无效句柄（0）；如果超过255个字符的长度限制，框架将进行截断。 以上两种情况均可能导致节点挂载不正确。 > **注意：**<br>> >    传入的字符串指针在调用此函数后会被框架内部拷贝。 >    调用者之后无需维护该字符串的生命周期。 > |
| const char \*invokeCallbackName | [in] 画布事件回调的函数名。 - 当画布事件（如触摸和旋转）发生时，框架将使用该函数名调用用户侧回调。 - 指定的函数必须在用户侧已注册。 - 编码：必须为UTF-8编码字符串。 - 长度限制：该字符串的最大有效长度不得超过 255个字符（不包括空终止符 '\0'）。 - 如果传入NULL，框架将不会触发任何事件回调。 > **注意：**<br>> >    生命周期语义与componentId相同（内部拷贝）。 > - 名称解析：函数在运行时按名称解析。它必须导出且对框架可见 （例如，不得声明为static、被剥离或被链接器隐藏）。函数名是 运行时契约的一部分，必须在各版本间保持稳定；重命名或删除 它会破坏回调投递。函数签名必须与下述一致； 签名不匹配将导致未定义行为。 - 回调函数签名：<br>      int32_t HandleCanvasEvent(uint32_t callbackType, uint32_t eventType, uint8_t *buffer, uint32_t bufferLen); - 回调类型参数（callbackType）：必须是 <b>OH_CANVAS_CALLBACK_TICK_EVENT</b>、 <b>OH_CANVAS_CALLBACK_TOUCH</b>、<b>OH_CANVAS_CALLBACK_ROTATE</b> 之一。其他值为未定义。 - 事件类型参数（eventType）： - TICK_EVENT：周期事件下此参数无有效含义，回调实现无需读取。 - TOUCH: 触摸事件下此参数为触摸事件枚举。 - ROTATE：旋转事件下此参数为旋转事件枚举。 - 缓冲区参数（buffer）： - TICK_EVENT：该事件下此参数无有效含义，回调实现无需读取。 - TOUCH：数据缓冲区指针（uint8_t*）。缓冲区按4字节对齐。 每个点为两个IEEE 754单精度浮点数 {x, y}，采用本机字节序。 - 当触摸事件为OH_CANVAS_TOUCH_MOVE时，缓冲区参数包含移动前后的2个点的位置{前一个点, 当前点}。 - 其他触摸事件，缓冲区参数仅包含当前点位置{当前点}。 - ROTATE：数据缓冲区指针（uint8_t*）。缓冲区按4字节对齐。存储旋转角度值（int16_t），采用本机字节序。 > **注意：**<br>> >    缓冲区由系统管理。用户无需分配或释放。 >    但数据仅在回调期间有效。如需保留数据， >    必须立即拷贝到自己的内存中。 > - 缓冲区长度参数（bufferLen）： - TICK_EVENT：该事件下此参数无有效含义，回调实现无需读取。 - TOUCH：数据缓冲区长度 - ROTATE：该事件下此参数无有效含义，回调实现无需读取。 - 回调函数返回值：框架当前不读取该返回值，不影响控制流 但按接口约定应返回 0（表示正常完成），以便与同类回调签名保持一致并兼容未来可能的错误上报。 - canvas实例上下文：回调不接收用户数据指针。要区分 多个画布实例，请使用传给此函数的invokeCallbackName。 |
| bool offScreenRender | [in] 是否使用离屏渲染。 - <b>true</b>：创建离屏渲染上下文（离屏画布），内容不直接显示在屏幕上， 通常用于离屏绘制、图像合成或截图场景。 - <b>false</b>：创建普通在屏渲染上下文（默认行为），内容直接渲染到显示表面。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| uint32_t | 成功时返回画布句柄，失败时返回无效句柄（0）。此处的0是无效句柄值，不是OH_Canvas_ErrorCode。可能的失败原因包括内存不足。 |

### OH_Canvas_DestroyHandle()

```c
OH_Canvas_ErrorCode OH_Canvas_DestroyHandle(uint32_t canvas)
```

**描述：**

销毁画布句柄。<br> 调用后，画布句柄变为无效，不得再次使用。 在调用此函数之前，应先释放通过OH_Canvas_GetImageData获取的图像数据 （通过OH_Canvas_FreeImageData）。FreeImageData仅使 OH_Canvas_ImageInfo对象失效；它不会影响画布。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_DestroyHandle(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_DestroyHandle(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 要销毁的画布句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。建议在调用此函数前确保canvas有效。 |

**参考：**

[OH_Canvas_CreateHandle()](capi-canvas-api-h.md#oh_canvas_createhandle)


### OH_Canvas_FillStyle_Color()

```c
OH_Canvas_ErrorCode OH_Canvas_FillStyle_Color(uint32_t canvas, uint32_t color)
```

**描述：**

将填充样式设置为指定颜色值（ARGB格式）的纯色。 此配置对所有后续填充操作生效。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_FillStyle_Color(uint32_t canvas, uint32_t color)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_FillStyle_Color(uint32_t canvas, uint32_t color)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| uint32_t color | [in] ARGB格式颜色值，格式为0xAARRGGBB。例如0xFFFF0000表示不透明 红色。默认填充颜色为0xFF000000（不透明黑色）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。调用成功时，填充样式将被更新。如果canvas为0或无效，函数行为未定义或可能触发断言（取决于底层实现约束）。建议确保传入有效的画布句柄。 |

### OH_Canvas_StrokeStyle_Color()

```c
OH_Canvas_ErrorCode OH_Canvas_StrokeStyle_Color(uint32_t canvas, uint32_t color)
```

**描述：**

将描边样式设置为指定颜色值（ARGB格式）的纯色。 此配置对所有后续描边操作生效。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeStyle_Color(uint32_t canvas, uint32_t color)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeStyle_Color(uint32_t canvas, uint32_t color)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| uint32_t color | [in] ARGB格式颜色值，格式为0xAARRGGBB。例如0xFFFF0000表示不透明 红色。默认描边颜色为0xFF000000（不透明黑色）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。调用成功时，描边样式将被更新。如果canvas为0或无效，函数行为未定义或可能触发断言（取决于底层实现约束）。建议确保传入有效的画布句柄。 |

### OH_Canvas_SetLineWidth()

```c
OH_Canvas_ErrorCode OH_Canvas_SetLineWidth(uint32_t canvas, uint16_t width)
```

**描述：**

设置线宽。此配置对所有后续描边操作生效。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineWidth(uint32_t canvas, uint16_t width)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineWidth(uint32_t canvas, uint16_t width)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| uint16_t width | [in] 线宽，以像素为单位。默认值为2。推荐范围为1到100。 超出此范围的行为未定义。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。调用成功时，描边线宽将更新为指定值。如果canvas为0或无效，函数行为未定义或可能触发断言（取决于底层实现约束）。建议确保传入有效的画布句柄。 |

### OH_Canvas_SetLineCap()

```c
OH_Canvas_ErrorCode OH_Canvas_SetLineCap(uint32_t canvas, OH_Canvas_LineCapType cap)
```

**描述：**

设置线帽样式，定义描边操作中线段端点的外观。 此配置对所有后续描边操作生效。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineCap(uint32_t canvas, OH_Canvas_LineCapType cap)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineCap(uint32_t canvas, OH_Canvas_LineCapType cap)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| [OH_Canvas_LineCapType](capi-canvas-api-h.md#oh_canvas_linecaptype) cap | [in] 线帽样式枚举值。默认值为OH_CANVAS_LINE_CAP_BUTT。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。调用成功时，线帽样式会被更新。如果canvas为0或无效，函数行为未定义或可能触发断言（取决于底层实现约束）。建议确保传入有效的画布句柄。 |

### OH_Canvas_SetLineJoin()

```c
OH_Canvas_ErrorCode OH_Canvas_SetLineJoin(uint32_t canvas, OH_Canvas_LineJoinType join)
```

**描述：**

设置线段连接样式，控制描边操作中线段拐角的外观。 此配置对所有后续描边操作生效。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineJoin(uint32_t canvas, OH_Canvas_LineJoinType join)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineJoin(uint32_t canvas, OH_Canvas_LineJoinType join)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| [OH_Canvas_LineJoinType](capi-canvas-api-h.md#oh_canvas_linejointype) join | [in] 线段连接样式枚举值。默认使用OH_CANVAS_LINE_JOIN_ROUND连接。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。调用成功时，线段连接样式会被更新。如果canvas为0或无效，函数行为未定义或可能触发断言（取决于底层实现约束）。建议确保传入有效的画布句柄。 |

### OH_Canvas_SetMiterLimit()

```c
OH_Canvas_ErrorCode OH_Canvas_SetMiterLimit(uint32_t canvas, float limit)
```

**描述：**

配置尖角连接的斜接限制值。当线段连接的角度 超过此限制值时，将转换为斜角连接。 此配置对所有后续描边操作生效。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetMiterLimit(uint32_t canvas, float limit)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetMiterLimit(uint32_t canvas, float limit)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float limit | [in] 斜接限制值。推荐范围为1到10。默认值为10。 超出此范围的值不会被校验，可能导致未定义行为。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。调用成功时，斜接限制值会被更新。如果canvas为0或无效，函数行为未定义或可能触发断言（取决于底层实现约束）。建议确保传入有效的画布句柄。 |

### OH_Canvas_BuildRect()

```c
OH_Canvas_ErrorCode OH_Canvas_BuildRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**描述：**

构建矩形路径。 坐标原点位于画布左上角，X轴向右为正，Y轴向下为正。 如果需要填充，还必须调用OH_Canvas_Fill函数； 如果需要描边，必须调用OH_Canvas_Stroke函数。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_BuildRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_BuildRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] 包含构建区域坐标和尺寸的矩形结构。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_FillRect()

```c
OH_Canvas_ErrorCode OH_Canvas_FillRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**描述：**

使用当前填充样式绘制并填充指定的矩形区域。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_FillRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_FillRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] 包含填充区域坐标和尺寸的矩形结构。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_StrokeRect()

```c
OH_Canvas_ErrorCode OH_Canvas_StrokeRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**描述：**

使用当前描边样式绘制矩形轮廓。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] 包含描边区域坐标和尺寸的矩形结构。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_ClearRect()

```c
OH_Canvas_ErrorCode OH_Canvas_ClearRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**描述：**

清除矩形区域。将矩形内的像素设置为画布背景色。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_ClearRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_ClearRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] 包含清除区域坐标和尺寸的矩形结构。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_Fill()

```c
OH_Canvas_ErrorCode OH_Canvas_Fill(uint32_t canvas)
```

**描述：**

填充当前路径。<br> 使用当前填充样式填充当前路径的内部，包括 非零填充规则和奇偶填充规则。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Fill(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Fill(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_BeginPath()](capi-canvas-api-h.md#oh_canvas_beginpath)


### OH_Canvas_Stroke()

```c
OH_Canvas_ErrorCode OH_Canvas_Stroke(uint32_t canvas)
```

**描述：**

描边当前路径。<br> 使用当前描边样式描边当前路径的轮廓。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Stroke(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Stroke(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_BeginPath()](capi-canvas-api-h.md#oh_canvas_beginpath)


### OH_Canvas_BeginPath()

```c
OH_Canvas_ErrorCode OH_Canvas_BeginPath(uint32_t canvas)
```

**描述：**

开始新路径，清除之前累积的所有路径数据。 在构建新形状之前，使用此函数重置当前路径。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_BeginPath(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_BeginPath(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_ClosePath()](capi-canvas-api-h.md#oh_canvas_closepath)
[OH_Canvas_Fill()](capi-canvas-api-h.md#oh_canvas_fill)
[OH_Canvas_Stroke()](capi-canvas-api-h.md#oh_canvas_stroke)


### OH_Canvas_ClosePath()

```c
OH_Canvas_ErrorCode OH_Canvas_ClosePath(uint32_t canvas)
```

**描述：**

关闭当前路径。 通过绘制一条直线回到起点来关闭当前子路径。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_ClosePath(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_ClosePath(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_BeginPath()](capi-canvas-api-h.md#oh_canvas_beginpath)


### OH_Canvas_MoveTo()

```c
OH_Canvas_ErrorCode OH_Canvas_MoveTo(uint32_t canvas, float x, float y)
```

**描述：**

将画笔移动到指定坐标，而不绘制线段。 后续绘制操作将从此点开始。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_MoveTo(uint32_t canvas, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_MoveTo(uint32_t canvas, float x, float y)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float x | [in] 目标X坐标，相对于画布左上角。 |
| float y | [in] 目标Y坐标，相对于画布左上角。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_LineTo()](capi-canvas-api-h.md#oh_canvas_lineto)


### OH_Canvas_LineTo()

```c
OH_Canvas_ErrorCode OH_Canvas_LineTo(uint32_t canvas, float x, float y)
```

**描述：**

从当前点绘制一条直线到指定坐标。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_LineTo(uint32_t canvas, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_LineTo(uint32_t canvas, float x, float y)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float x | [in] 目标X坐标，相对于画布左上角。 |
| float y | [in] 目标Y坐标，相对于画布左上角。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_MoveTo()](capi-canvas-api-h.md#oh_canvas_moveto)


### OH_Canvas_QuadraticCurveTo()

```c
OH_Canvas_ErrorCode OH_Canvas_QuadraticCurveTo(uint32_t canvas, float cpx, float cpy, float x, float y)
```

**描述：**

绘制二次贝塞尔曲线。<br> 从当前画笔位置绘制一条二次贝塞尔曲线到终点。 曲线形状由指定的控制点决定。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_QuadraticCurveTo(uint32_t canvas, float cpx, float cpy, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_QuadraticCurveTo(uint32_t canvas, float cpx, float cpy, float x, float y)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float cpx | [in] 控制点X坐标，相对于画布左上角。 |
| float cpy | [in] 控制点Y坐标，相对于画布左上角。 |
| float x | [in] 终点X坐标，相对于画布左上角。 |
| float y | [in] 终点Y坐标，相对于画布左上角。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_BezierCurveTo()

```c
OH_Canvas_ErrorCode OH_Canvas_BezierCurveTo(uint32_t canvas, float cp1x, float cp1y, float cp2x, float cp2y, float x, float y)
```

**描述：**

绘制三次贝塞尔曲线。<br> 此函数从当前画笔位置绘制一条曲线到终点。曲线形状由 两个指定的控制点决定。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_BezierCurveTo(uint32_t canvas, float cp1x, float cp1y, float cp2x, float cp2y, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_BezierCurveTo(uint32_t canvas, float cp1x, float cp1y, float cp2x, float cp2y, float x, float y)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float cp1x | [in] 第一个控制点X坐标，相对于画布左上角。 |
| float cp1y | [in] 第一个控制点Y坐标，相对于画布左上角。 |
| float cp2x | [in] 第二个控制点X坐标，相对于画布左上角。 |
| float cp2y | [in] 第二个控制点Y坐标，相对于画布左上角。 |
| float x | [in] 终点X坐标，相对于画布左上角。 |
| float y | [in] 终点Y坐标，相对于画布左上角。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_ArcTo()

```c
OH_Canvas_ErrorCode OH_Canvas_ArcTo(uint32_t canvas, float x1, float y1, float x2, float y2, float radius)
```

**描述：**

绘制一条与当前点到两个指定点连线相切的弧线。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_ArcTo(uint32_t canvas, float x1, float y1, float x2, float y2, float radius)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_ArcTo(uint32_t canvas, float x1, float y1, float x2, float y2, float radius)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float x1 | [in] 第一个点的X坐标，相对于画布左上角。 |
| float y1 | [in] 第一个点的Y坐标，相对于画布左上角。 |
| float x2 | [in] 第二个点的X坐标，相对于画布左上角。 |
| float y2 | [in] 第二个点的Y坐标，相对于画布左上角。 |
| float radius | [in] 弧线半径，以像素为单位。值必须大于0且不得超过 画布高度。否则，函数返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_Arc()

```c
OH_Canvas_ErrorCode OH_Canvas_Arc(uint32_t canvas, float x, float y, float r, float start, float end, bool anticlockwise)
```

**描述：**

使用指定的圆心、半径和角度范围绘制圆弧。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Arc(uint32_t canvas, float x, float y, float r, float start, float end, bool anticlockwise)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Arc(uint32_t canvas, float x, float y, float r, float start, float end, bool anticlockwise)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float x | [in] 圆心X坐标，相对于画布左上角。 |
| float y | [in] 圆心Y坐标，相对于画布左上角。 |
| float r | [in] 弧线半径，以像素为单位。值必须大于0且不得超过 画布高度。否则，函数返回OH_CANVAS_ERROR_INVALID_PARAM。 |
| float start | [in] 起始角度（弧度），从X轴正方向开始测量。 |
| float end | [in] 结束角度（弧度），从X轴正方向开始测量。 |
| bool anticlockwise | [in] 是否逆时针绘制弧线。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_Scale()

```c
OH_Canvas_ErrorCode OH_Canvas_Scale(uint32_t canvas, float scaleX, float scaleY)
```

**描述：**

缩放画布坐标系。 此函数仅影响后续绘制操作，不会改变已绘制的内容。 默认缩放中心为原点 (0, 0)。如需更改中心，请先调用OH_Canvas_Translate。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Scale(uint32_t canvas, float scaleX, float scaleY)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Scale(uint32_t canvas, float scaleX, float scaleY)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float scaleX | [in] X轴缩放因子。值1.0表示不缩放，小于1.0 表示缩小，大于1.0表示放大。 |
| float scaleY | [in] Y轴缩放因子。值1.0表示不缩放，小于1.0 表示缩小，大于1.0表示放大。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_Rotate()](capi-canvas-api-h.md#oh_canvas_rotate)
[OH_Canvas_Translate()](capi-canvas-api-h.md#oh_canvas_translate)
[OH_Canvas_Transform()](capi-canvas-api-h.md#oh_canvas_transform)


### OH_Canvas_Rotate()

```c
OH_Canvas_ErrorCode OH_Canvas_Rotate(uint32_t canvas, float angle)
```

**描述：**

旋转画布。<br> 按指定角度顺时针旋转画布。默认旋转中心为画布原点 (0, 0)。 如需更改中心，请先调用OH_Canvas_Translate。 所有后续绘制操作都基于此旋转后的坐标系。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Rotate(uint32_t canvas, float angle)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Rotate(uint32_t canvas, float angle)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float angle | [in] 旋转角度（弧度），顺时针方向。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_Scale()](capi-canvas-api-h.md#oh_canvas_scale)
[OH_Canvas_Translate()](capi-canvas-api-h.md#oh_canvas_translate)
[OH_Canvas_Transform()](capi-canvas-api-h.md#oh_canvas_transform)


### OH_Canvas_Translate()

```c
OH_Canvas_ErrorCode OH_Canvas_Translate(uint32_t canvas, float x, float y)
```

**描述：**

平移画布。<br> 对画布应用平移变换。在实际使用中，通常用于更改变换方法的中心点。 所有后续绘制操作都基于此平移后的坐标系。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Translate(uint32_t canvas, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Translate(uint32_t canvas, float x, float y)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| float x | [in] X轴平移距离，以像素为单位。正值向右移动，负值向左移动。 |
| float y | [in] Y轴平移距离，以像素为单位。正值向下移动，负值向上移动。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_Scale()](capi-canvas-api-h.md#oh_canvas_scale)
[OH_Canvas_Rotate()](capi-canvas-api-h.md#oh_canvas_rotate)
[OH_Canvas_Transform()](capi-canvas-api-h.md#oh_canvas_transform)


### OH_Canvas_Transform()

```c
OH_Canvas_ErrorCode OH_Canvas_Transform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)
```

**描述：**

对画布应用2D仿射变换矩阵。<br> 变换遵循列向量约定，p' = M * p（矩阵左乘点向量）。 本函数将当前变换矩阵 M_old 更新为 M = M_old * M_new（右乘累积）， 由于矩阵乘法从右向左作用于点，故 M_new 先作用，M_old 后作用。 连续调用 N 次（依次传入 M1, M2, ..., MN）时，最终矩阵为 M1 * M2 * ... * MN，作用顺序为：MN 最先，M1 最后。<br> 变换矩阵格式（行主序，参数按下列位置填入）：

| scaleX shearX translateX |
| shearY scaleY translateY |
| 0 0 1 |

<br> 示例1（缩放+平移）：现有平移 x+10，新缩放为2， 则 x=0 的点最终位于10（先缩放 0*2=0，再 +10）。<br> 示例2（含剪切）：现有平移 x+10，新剪切 shearX=1， 则 x=0,y=1 的点先经剪切变为 (1,1)，再平移为 (11,1)。 剪切与缩放同属 M_new 的线性部分，在同一矩阵内一次性作用， 不存在"先缩放后剪切"的先后之分。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Transform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Transform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| float scaleX | [in] 水平缩放因子。 |
| float shearX | [in] 水平剪切因子。 |
| float shearY | [in] 垂直剪切因子。 |
| float scaleY | [in] 垂直缩放因子。 |
| float translateX | [in] 水平平移距离。 |
| float translateY | [in] 垂直平移距离。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_SetTransform()](capi-canvas-api-h.md#oh_canvas_settransform)
[OH_Canvas_Save()](capi-canvas-api-h.md#oh_canvas_save)
[OH_Canvas_Restore()](capi-canvas-api-h.md#oh_canvas_restore)


### OH_Canvas_SetTransform()

```c
OH_Canvas_ErrorCode OH_Canvas_SetTransform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)
```

**描述：**

重置画布变换矩阵。<br> 与OH_Canvas_Transform不同，此函数会完全重置现有变换， 而OH_Canvas_Transform会累积变换。<br> 变换矩阵格式（行主序）：

| scaleX shearX translateX |
| shearY scaleY translateY |
| 0 0 1 |

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetTransform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetTransform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| float scaleX | [in] 水平缩放因子。 |
| float shearX | [in] 水平剪切因子。 |
| float shearY | [in] 垂直剪切因子。 |
| float scaleY | [in] 垂直缩放因子。 |
| float translateX | [in] 水平平移距离。 |
| float translateY | [in] 垂直平移距离。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_Transform()](capi-canvas-api-h.md#oh_canvas_transform)
[OH_Canvas_Save()](capi-canvas-api-h.md#oh_canvas_save)
[OH_Canvas_Restore()](capi-canvas-api-h.md#oh_canvas_restore)


### OH_Canvas_SetFont()

```c
OH_Canvas_ErrorCode OH_Canvas_SetFont(uint32_t canvas, const char *fontName, uint32_t fontSize)
```

**描述：**

设置画布的字体样式。<br> 此函数用于为后续文本渲染操作配置字体。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetFont(uint32_t canvas, const char *fontName, uint32_t fontSize)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetFont(uint32_t canvas, const char *fontName, uint32_t fontSize)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| const char \*fontName | [in] 字体名称。可以是系统字体或在系统中注册的自定义字体。如果此 参数为NULL或空字符串，函数返回OH_CANVAS_ERROR_INVALID_PARAM。 支持的系统字体名称及对应语言： - 简体中文和繁体中文：HarmonyOSHans-Medium.ttf - 英文：HarmonyOSCondensed-Regular.ttf - 编码：必须为UTF-8编码字符串。 |
| uint32_t fontSize | [in] 字体大小，以像素为单位。取值范围为0到255。 大于255的值会被截断为255。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_FillText()](capi-canvas-api-h.md#oh_canvas_filltext)
[OH_Canvas_StrokeText()](capi-canvas-api-h.md#oh_canvas_stroketext)
[OH_Canvas_MeasureText()](capi-canvas-api-h.md#oh_canvas_measuretext)


### OH_Canvas_SetTextAlign()

```c
OH_Canvas_ErrorCode OH_Canvas_SetTextAlign(uint32_t canvas, OH_Canvas_TextAlign horizontalAlign, OH_Canvas_TextAlign verticalAlign)
```

**描述：**

设置文本对齐方式。<br> 为文本渲染配置水平和垂直对齐方式。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetTextAlign(uint32_t canvas, OH_Canvas_TextAlign horizontalAlign, OH_Canvas_TextAlign verticalAlign)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetTextAlign(uint32_t canvas, OH_Canvas_TextAlign horizontalAlign, OH_Canvas_TextAlign verticalAlign)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| [OH_Canvas_TextAlign](capi-canvas-api-h.md#oh_canvas_textalign) horizontalAlign | [in] 水平对齐方式。必须是 [OH_CANVAS_TEXT_ALIGN_LEFT](capi-canvas-api-h.md#oh_canvas_textalign)、[OH_CANVAS_TEXT_ALIGN_CENTER](capi-canvas-api-h.md#oh_canvas_textalign) 或 [OH_CANVAS_TEXT_ALIGN_RIGHT](capi-canvas-api-h.md#oh_canvas_textalign) 之一。传入其他枚举值会导致函数返回OH_CANVAS_ERROR_INVALID_PARAM。 默认方式为左对齐。 |
| [OH_Canvas_TextAlign](capi-canvas-api-h.md#oh_canvas_textalign) verticalAlign | [in] 垂直对齐方式。必须是 [OH_CANVAS_TEXT_ALIGN_TOP](capi-canvas-api-h.md#oh_canvas_textalign)、[OH_CANVAS_TEXT_ALIGN_CENTER](capi-canvas-api-h.md#oh_canvas_textalign) 或 [OH_CANVAS_TEXT_ALIGN_BOTTOM](capi-canvas-api-h.md#oh_canvas_textalign) 之一。传入其他枚举值会导致函数返回OH_CANVAS_ERROR_INVALID_PARAM。 默认方式为顶部对齐。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_FillText()

```c
OH_Canvas_ErrorCode OH_Canvas_FillText(uint32_t canvas, const char *text, int16_t x, int16_t y)
```

**描述：**

使用当前字体和填充样式在指定画布坐标处渲染填充文本。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_FillText(uint32_t canvas, const char *text, int16_t x, int16_t y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_FillText(uint32_t canvas, const char *text, int16_t x, int16_t y)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| const char \*text | [in] 要填充的文本内容，不能为NULL或空。 - 长度限制：文本字符串不能超过4,096字节。更长的文本会被截断为4,096字节。 - 编码：必须为UTF-8编码字符串。 |
| int16_t x | [in] 文本左上角的X坐标，相对于画布左上角。 |
| int16_t y | [in] 文本左上角的Y坐标，相对于画布左上角。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_SetFont()](capi-canvas-api-h.md#oh_canvas_setfont)
[OH_Canvas_StrokeText()](capi-canvas-api-h.md#oh_canvas_stroketext)


### OH_Canvas_StrokeText()

```c
OH_Canvas_ErrorCode OH_Canvas_StrokeText(uint32_t canvas, const char *text, int16_t x, int16_t y)
```

**描述：**

使用当前字体和描边样式在指定画布坐标处渲染描边文本。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeText(uint32_t canvas, const char *text, int16_t x, int16_t y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeText(uint32_t canvas, const char *text, int16_t x, int16_t y)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| const char \*text | [in] 要描边的文本内容，不能为NULL或空。 - 长度限制：文本字符串不能超过4,096字节。更长的文本会被截断为4,096字节。 - 编码：必须为UTF-8编码字符串。 |
| int16_t x | [in] 文本左上角的X坐标，相对于画布左上角。 |
| int16_t y | [in] 文本左上角的Y坐标，相对于画布左上角。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_SetFont()](capi-canvas-api-h.md#oh_canvas_setfont)
[OH_Canvas_FillText()](capi-canvas-api-h.md#oh_canvas_filltext)


### OH_Canvas_MeasureText()

```c
OH_Canvas_TextSize OH_Canvas_MeasureText(uint32_t canvas, const char *text)
```

**描述：**

测量文本的宽度和高度。<br> 使用当前字体计算指定文本的尺寸。

<!--Device-OH_Canvas_TextSize OH_Canvas_MeasureText(uint32_t canvas, const char *text)--><!--Device-OH_Canvas_TextSize OH_Canvas_MeasureText(uint32_t canvas, const char *text)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| const char \*text | [in] 要测量的文本内容，不能为NULL或空。 - 长度限制：不能超过4,096字节。更长的文本会被截断为4,096字节。 - 编码：必须为UTF-8编码字符串。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_TextSize](capi-canvas-oh-canvas-textsize.md) | 测量得到的文本尺寸，以像素为单位。如果参数无效（例如canvas为0，或text为NULL或空），返回的宽度/高度未指定，不得使用。 |

**参考：**

[OH_Canvas_TextSize](capi-canvas-oh-canvas-textsize.md)


### OH_Canvas_LoadImagePath()

```c
OH_Canvas_ImageInfo *OH_Canvas_LoadImagePath(uint32_t canvas, const char *imagePath)
```

**描述：**

从指定文件路径加载图像数据，并自动分配所需的内存空间。<br> 读取图像文件并返回OH_Canvas_ImageInfo对象。 OH_Canvas_ImageInfo是不透明类型；其内部布局不暴露。 使用相应的访问器API获取图像头信息和像素数据。

<!--Device-OH_Canvas_ImageInfo *OH_Canvas_LoadImagePath(uint32_t canvas, const char *imagePath)--><!--Device-OH_Canvas_ImageInfo *OH_Canvas_LoadImagePath(uint32_t canvas, const char *imagePath)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**资源释放：** [OH_Canvas_FreeImageData()](#oh_canvas_freeimagedata)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| const char \*imagePath | [in] 图像文件路径。路径可以是绝对路径。值不能为NULL。 - 长度限制：超过4096个字符的路径在加载前会被截断为4096个字符。 - 编码：必须为UTF-8编码字符串。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ImageInfo \*](capi-canvas-oh-canvas-imageinfo.md) | 操作成功时返回包含图像数据的OH_Canvas_ImageInfo结构体；操作失败时返回NULL。返回的结构体归调用者所有，必须使用同一个画布通过OH_Canvas_FreeImageData释放。 |

### OH_Canvas_DrawImage_Position()

```c
OH_Canvas_ErrorCode OH_Canvas_DrawImage_Position(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)
```

**描述：**

绘制图像。使用图像的原始尺寸在指定画布坐标处渲染图像。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Position(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Position(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] 要绘制的图像。必须有效且已成功加载。只能在创建它的画布上绘制， 不能跨画布共享。如果此参数为NULL，函数返回 OH_CANVAS_ERROR_INVALID_PARAM。 |
| int16_t dx | [in] 目标X坐标，相对于画布左上角。 |
| int16_t dy | [in] 目标Y坐标，相对于画布左上角。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_DrawImage_Size()](capi-canvas-api-h.md#oh_canvas_drawimage_size)
[OH_Canvas_DrawImage_Area()](capi-canvas-api-h.md#oh_canvas_drawimage_area)


### OH_Canvas_DrawImage_Size()

```c
OH_Canvas_ErrorCode OH_Canvas_DrawImage_Size(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect dstRect)
```

**描述：**

在指定画布坐标处渲染图像，并缩放以适应目标尺寸。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Size(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect dstRect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Size(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect dstRect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] 要绘制的图像。必须有效且已成功加载。只能在创建它的画布上绘制， 不能跨画布共享。如果此参数为NULL，函数返回 OH_CANVAS_ERROR_INVALID_PARAM。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) dstRect | [in] 目标矩形，指定位置和尺寸。如果区域超出 画布边界，会被裁剪到实际画布尺寸。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_DrawImage_Position()](capi-canvas-api-h.md#oh_canvas_drawimage_position)
[OH_Canvas_DrawImage_Area()](capi-canvas-api-h.md#oh_canvas_drawimage_area)


### OH_Canvas_DrawImage_Area()

```c
OH_Canvas_ErrorCode OH_Canvas_DrawImage_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect srcRect, OH_Canvas_Rect dstRect)
```

**描述：**

在指定的画布渲染区域渲染图像的指定矩形区域， 将图像区域缩放以适应目标尺寸。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect srcRect, OH_Canvas_Rect dstRect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect srcRect, OH_Canvas_Rect dstRect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] 要绘制的图像。必须有效且已成功加载。只能在创建它的画布上绘制， 不能跨画布共享。如果此参数为NULL，函数返回 OH_CANVAS_ERROR_INVALID_PARAM。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) srcRect | [in] 源矩形，指定要绘制的图像区域。如果区域超出 图像边界，会被裁剪到实际图像尺寸。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) dstRect | [in] 目标矩形，指定画布位置和尺寸。如果区域超出 画布边界，会被裁剪到实际画布尺寸。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_DrawImage_Position()](capi-canvas-api-h.md#oh_canvas_drawimage_position)
[OH_Canvas_DrawImage_Size()](capi-canvas-api-h.md#oh_canvas_drawimage_size)


### OH_Canvas_CreateImageData()

```c
OH_Canvas_ImageInfo *OH_Canvas_CreateImageData(uint32_t canvas, uint16_t width, uint16_t height)
```

**描述：**

创建图像数据。<br> 分配具有指定尺寸的新图像数据缓冲区。 图像数据初始化为透明黑色。

<!--Device-OH_Canvas_ImageInfo *OH_Canvas_CreateImageData(uint32_t canvas, uint16_t width, uint16_t height)--><!--Device-OH_Canvas_ImageInfo *OH_Canvas_CreateImageData(uint32_t canvas, uint16_t width, uint16_t height)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**资源释放：** [OH_Canvas_FreeImageData()](#oh_canvas_freeimagedata)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| uint16_t width | [in] 图像宽度，以像素为单位。推荐范围为1到600。 超出此范围可能导致内存分配失败。 |
| uint16_t height | [in] 图像高度，以像素为单位。推荐范围为1到600。 超出此范围可能导致内存分配失败。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ImageInfo \*](capi-canvas-oh-canvas-imageinfo.md) | 操作成功时返回包含图像数据的OH_Canvas_ImageInfo结构体；操作失败时返回NULL，例如内存不足或画布无效。 |

### OH_Canvas_FreeImageData()

```c
OH_Canvas_ErrorCode OH_Canvas_FreeImageData(uint32_t canvas, OH_Canvas_ImageInfo *image)
```

**描述：**

释放图像数据。<br> 调用此函数后，不应再使用OH_Canvas_ImageInfo结构体。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_FreeImageData(uint32_t canvas, OH_Canvas_ImageInfo *image)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_FreeImageData(uint32_t canvas, OH_Canvas_ImageInfo *image)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。必须与用于获取图像的是同一个画布。 不能使用不同的画布释放该图像。 |
| [OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] 要释放的图像数据。如果此参数为NULL，函数返回 OH_CANVAS_ERROR_INVALID_PARAM。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_CreateImageData()](capi-canvas-api-h.md#oh_canvas_createimagedata)


### OH_Canvas_GetImageData()

```c
OH_Canvas_ImageInfo *OH_Canvas_GetImageData(uint32_t canvas, OH_Canvas_Rect srcRect)
```

**描述：**

从画布获取图像数据。<br> 将指定画布区域的像素数据复制到图像数据对象中。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ImageInfo *OH_Canvas_GetImageData(uint32_t canvas, OH_Canvas_Rect srcRect)--><!--Device-OH_Canvas_ImageInfo *OH_Canvas_GetImageData(uint32_t canvas, OH_Canvas_Rect srcRect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**资源释放：** [OH_Canvas_FreeImageData()](#oh_canvas_freeimagedata)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) srcRect | [in] 源矩形，指定要读取的画布区域。如果区域超出 画布边界，会被裁剪到实际画布尺寸。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ImageInfo \*](capi-canvas-oh-canvas-imageinfo.md) | 成功时返回包含图像数据的OH_Canvas_ImageInfo * 结构体；失败时返回NULL。图像尺寸受srcRect限制。 |

**参考：**

[OH_Canvas_PutImageData()](capi-canvas-api-h.md#oh_canvas_putimagedata)


### OH_Canvas_PutImageData()

```c
OH_Canvas_ErrorCode OH_Canvas_PutImageData(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)
```

**描述：**

将图像数据放置到指定的画布坐标并渲染画布。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_PutImageData(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_PutImageData(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] 要绘制的图像数据。图像必须有效且已成功加载。如果此参数 为NULL，函数返回OH_CANVAS_ERROR_INVALID_PARAM。 |
| int16_t dx | [in] 目标X坐标，相对于画布左上角。 |
| int16_t dy | [in] 目标Y坐标，相对于画布左上角。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_GetImageData()](capi-canvas-api-h.md#oh_canvas_getimagedata)
[OH_Canvas_PutImageData_Area()](capi-canvas-api-h.md#oh_canvas_putimagedata_area)


### OH_Canvas_PutImageData_Area()

```c
OH_Canvas_ErrorCode OH_Canvas_PutImageData_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy, OH_Canvas_Rect srcRect)
```

**描述：**

将图像指定区域的数据放置到指定的画布坐标并渲染画布。<br> 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_PutImageData_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy, OH_Canvas_Rect srcRect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_PutImageData_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy, OH_Canvas_Rect srcRect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] 要绘制的图像数据。必须有效且已成功加载。如果此参数为NULL， 函数返回OH_CANVAS_ERROR_INVALID_PARAM。 |
| int16_t dx | [in] 目标X坐标，相对于画布左上角。 |
| int16_t dy | [in] 目标Y坐标，相对于画布左上角。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) srcRect | [in] 源矩形，指定要绘制的图像区域。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_PutImageData()](capi-canvas-api-h.md#oh_canvas_putimagedata)
[OH_Canvas_GetImageData()](capi-canvas-api-h.md#oh_canvas_getimagedata)


### OH_Canvas_ClipRect()

```c
OH_Canvas_ErrorCode OH_Canvas_ClipRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**描述：**

裁剪画布的矩形区域。<br> 将裁剪区域设置为指定的矩形。 只有裁剪区域内的像素会受到后续绘制操作的影响。 如果裁剪区域已存在，则直接替换为新区域。 如果区域超出画布边界，会被裁剪到实际画布尺寸。 坐标原点位于画布左上角，X 轴向右为正，Y 轴向下为正。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_ClipRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_ClipRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，不能为0。 |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] 包含裁剪区域坐标和尺寸的矩形结构体。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_Save()](capi-canvas-api-h.md#oh_canvas_save)
[OH_Canvas_Restore()](capi-canvas-api-h.md#oh_canvas_restore)


### OH_Canvas_SetGlobalAlpha()

```c
OH_Canvas_ErrorCode OH_Canvas_SetGlobalAlpha(uint32_t canvas, uint8_t alpha)
```

**描述：**

设置全局透明度。<br> 此函数为所有后续绘制操作设置全局透明度。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetGlobalAlpha(uint32_t canvas, uint8_t alpha)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetGlobalAlpha(uint32_t canvas, uint8_t alpha)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| uint8_t alpha | [in] 透明度值，范围0（完全透明）到255（完全不透明）。 默认值为255。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

### OH_Canvas_SetGlobalCompositeOperation()

```c
OH_Canvas_ErrorCode OH_Canvas_SetGlobalCompositeOperation(uint32_t canvas, OH_Canvas_BlendType operation)
```

**描述：**

设置全局合成操作。<br> 配置在画布上合成图像的混合模式。 混合模式决定新绘制的图像（源）如何与已有图像（目标）组合。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetGlobalCompositeOperation(uint32_t canvas, OH_Canvas_BlendType operation)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetGlobalCompositeOperation(uint32_t canvas, OH_Canvas_BlendType operation)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| [OH_Canvas_BlendType](capi-canvas-api-h.md#oh_canvas_blendtype) operation | [in] 合成操作枚举值。 默认值为OH_CANVAS_BLEND_TYPE_SRC_OVER。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_BlendType](capi-canvas-api-h.md#oh_canvas_blendtype)


### OH_Canvas_SetWidth()

```c
OH_Canvas_ErrorCode OH_Canvas_SetWidth(uint32_t canvas, uint32_t width)
```

**描述：**

设置画布宽度。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetWidth(uint32_t canvas, uint32_t width)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetWidth(uint32_t canvas, uint32_t width)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| uint32_t width | [in] 画布宽度，以像素为单位。推荐范围为1到600。 超出此范围的值不会被校验。它们可能导致内存 分配失败或导致后续绘制出现未定义行为。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。如果width超出推荐范围，行为未定义。 |

**参考：**

[OH_Canvas_GetWidth()](capi-canvas-api-h.md#oh_canvas_getwidth)
[OH_Canvas_SetHeight()](capi-canvas-api-h.md#oh_canvas_setheight)


### OH_Canvas_GetWidth()

```c
uint32_t OH_Canvas_GetWidth(uint32_t canvas)
```

**描述：**

获取画布宽度。<br> 返回画布渲染表面的当前宽度。

<!--Device-uint32_t OH_Canvas_GetWidth(uint32_t canvas)--><!--Device-uint32_t OH_Canvas_GetWidth(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| uint32_t | 画布宽度，以像素为单位。值0是有效宽度。调用者必须确保canvas有效。如果canvas为0或无效，行为未定义，返回值不得使用。 |

**参考：**

[OH_Canvas_SetWidth()](capi-canvas-api-h.md#oh_canvas_setwidth)


### OH_Canvas_SetHeight()

```c
OH_Canvas_ErrorCode OH_Canvas_SetHeight(uint32_t canvas, uint32_t height)
```

**描述：**

设置画布高度。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetHeight(uint32_t canvas, uint32_t height)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetHeight(uint32_t canvas, uint32_t height)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |
| uint32_t height | [in] 画布高度，以像素为单位。推荐范围为1到600。 超出此范围的值不会被校验。它们可能导致内存 分配失败或导致后续绘制出现未定义行为。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。如果height超出推荐范围，行为未定义。 |

**参考：**

[OH_Canvas_GetHeight()](capi-canvas-api-h.md#oh_canvas_getheight)
[OH_Canvas_SetWidth()](capi-canvas-api-h.md#oh_canvas_setwidth)


### OH_Canvas_GetHeight()

```c
uint32_t OH_Canvas_GetHeight(uint32_t canvas)
```

**描述：**

获取画布高度。<br> 返回画布渲染表面的当前高度。

<!--Device-uint32_t OH_Canvas_GetHeight(uint32_t canvas)--><!--Device-uint32_t OH_Canvas_GetHeight(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| uint32_t | 画布高度，以像素为单位。值0是有效高度。调用者必须确保canvas有效。如果canvas为0或无效，行为未定义，返回值不得使用。 |

**参考：**

[OH_Canvas_SetHeight()](capi-canvas-api-h.md#oh_canvas_setheight)


### OH_Canvas_Save()

```c
OH_Canvas_ErrorCode OH_Canvas_Save(uint32_t canvas)
```

**描述：**

保存当前画布状态。<br> 状态包括变换矩阵、裁剪区域和样式设置。 使用OH_Canvas_Restore恢复保存的状态。每个OH_Canvas_Save必须与对应的OH_Canvas_Restore配对。 状态栈动态增长，没有固定深度限制；保存次数 仅受可用内存限制。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Save(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Save(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_Restore()](capi-canvas-api-h.md#oh_canvas_restore)


### OH_Canvas_Restore()

```c
OH_Canvas_ErrorCode OH_Canvas_Restore(uint32_t canvas)
```

**描述：**

恢复之前保存的画布状态。<br> 恢复由最近一次未配对的OH_Canvas_Save调用保存的画布状态。每个OH_Canvas_Save必须与对应的OH_Canvas_Restore配对。 在没有匹配的OH_Canvas_Save的情况下调用OH_Canvas_Restore不会产生任何效果。 恢复的状态包括变换矩阵、裁剪区域和样式设置。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Restore(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Restore(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |

**参考：**

[OH_Canvas_Save()](capi-canvas-api-h.md#oh_canvas_save)


### OH_Canvas_Clear()

```c
OH_Canvas_ErrorCode OH_Canvas_Clear(uint32_t canvas)
```

**描述：**

清除画布内容。<br> 将整个画布重置为画布背景色。 所有绘图内容将被移除。 此操作不会清除已保存的画布状态（如变换矩阵、裁剪区域 和样式设置）。

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Clear(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Clear(uint32_t canvas)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t canvas | [in] 画布句柄，其值不能为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | 返回结果代码：当操作成功时，返回OH_CANVAS_SUCCESS；当参数无效时，返回OH_CANVAS_ERROR_INVALID_PARAM。 |


