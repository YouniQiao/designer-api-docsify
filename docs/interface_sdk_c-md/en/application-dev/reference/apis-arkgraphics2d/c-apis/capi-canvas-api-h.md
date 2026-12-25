# canvas_api.h

## Overview

Declares 2D graphics rendering APIs for a canvas.<br> Defines canvas rendering APIs for 2D graphics operations. Provides functions such as canvas creation and destruction, path drawing, shape filling, text rendering, and image processing.

**File to Include**: <slim/canvas_api.h>

**Library**: libnative_drawing_canvas.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Related module**: [Canvas](capi-arkgraphics2d-canvas.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Canvas_TextSize](capi-canvas-oh-canvas-textsize.md) | OH_Canvas_TextSize | Defines the text size.<br> Defines the width and height for text rendering. It is used to obtain the size of the text on the canvas. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) | OH_Canvas_Rect | Defines the rectangle struct for canvas drawing operations. It specifies a rectangular area with a position and size. |
| [OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) | OH_Canvas_ImageInfo | Defines the canvas image information struct.<br> It is used to transfer image data during canvas operations. This struct is opaque. Use **OH_Canvas_LoadImagePath** or **OH_Canvas_CreateImageData**<br>to create an instance and use **OH_Canvas_FreeImageData** to release the instance. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Canvas_ErrorCode](#oh_canvas_errorcode) | OH_Canvas_ErrorCode | Enumerates the error codes returned by canvas APIs. |
| [OH_Canvas_TouchType](#oh_canvas_touchtype) | OH_Canvas_TouchType | Enumerates touch event types.<br> Defines the types of touch events that can be detected on the canvas. It is used to process user touch interactions, such as pressing, moving, and releasing. |
| [OH_Canvas_RotateType](#oh_canvas_rotatetype) | OH_Canvas_RotateType | Enumerates rotating crown event types.<br> Defines the rotating crown event types of a wearable device. It is used to process the rotating input from the watch crown or rotating bezel. |
| [OH_Canvas_LineCapType](#oh_canvas_linecaptype) | OH_Canvas_LineCapType | Enumerates line segment endpoint styles.<br> Defines the endpoint style of a line segment drawn on the canvas. Defines the endpoint style of a line segment drawn on the canvas. Defines the endpoint style of a line segment drawn on the canvas. It is used to control the appearance of the endpoints of a line segment. |
| [OH_Canvas_LineJoinType](#oh_canvas_linejointype) | OH_Canvas_LineJoinType | Enumerates line segment join styles.<br> Defines the style of the joint between two line segments on the canvas. It is used to control the appearance of the corners of a line segment. |
| [OH_Canvas_BlendType](#oh_canvas_blendtype) | OH_Canvas_BlendType | Enumerates the blend modes.<br> Defines the blend mode for image compositing on the canvas. It is used to control how the source color and destination color are combined. |
| [OH_Canvas_TextAlign](#oh_canvas_textalign) | OH_Canvas_TextAlign | Enumerates text alignment modes.<br> Defines the alignment mode of the rendered text on the canvas. It is used to control the horizontal and vertical positioning of the text. |
| [OH_Canvas_CallbackType](#oh_canvas_callbacktype) | OH_Canvas_CallbackType | Enumerates canvas callback types.<br> Defines the callback types that can be triggered by canvas events. It is used to identify different event types and distribute them to the corresponding handler functions. |

### Functions

| Name | Description |
| -- | -- |
| [uint32_t OH_Canvas_CreateHandle(const char \*componentId, const char \*invokeCallbackName, bool offScreenRender)](#oh_canvas_createhandle) | Creates a canvas handle.<br> It allocates and initializes a new canvas rendering context. This function is not thread-safe. Do not use the same canvas handle concurrently in multiple threads. The caller must ensure mutual exclusion when multiple threads access the same canvas handle. |
| [OH_Canvas_ErrorCode OH_Canvas_DestroyHandle(uint32_t canvas)](#oh_canvas_destroyhandle) | Destroys a canvas handle.<br> After this function is called, the canvas handle becomes invalid and cannot be used again. Before calling this function, free the image data obtained by calling **OH_Canvas_GetImageData**<br>(through OH_Canvas_FreeImageData). **FreeImageData** only invalidates the **OH_Canvas_ImageInfo** object. It does not affect the canvas. |
| [OH_Canvas_ErrorCode OH_Canvas_FillStyle_Color(uint32_t canvas, uint32_t color)](#oh_canvas_fillstyle_color) | Sets the fill style to a solid color (in ARGB format). This configuration takes effect for all subsequent fill operations. |
| [OH_Canvas_ErrorCode OH_Canvas_StrokeStyle_Color(uint32_t canvas, uint32_t color)](#oh_canvas_strokestyle_color) | Sets the stroke style to a solid color (in ARGB format). This configuration takes effect for all subsequent stroke operations. |
| [OH_Canvas_ErrorCode OH_Canvas_SetLineWidth(uint32_t canvas, uint16_t width)](#oh_canvas_setlinewidth) | Sets the line width. This configuration takes effect for all subsequent stroke operations. |
| [OH_Canvas_ErrorCode OH_Canvas_SetLineCap(uint32_t canvas, OH_Canvas_LineCapType cap)](#oh_canvas_setlinecap) | Sets the line cap style, which defines the appearance of the endpoints of a line segment in a stroke operation. This configuration takes effect for all subsequent stroke operations. |
| [OH_Canvas_ErrorCode OH_Canvas_SetLineJoin(uint32_t canvas, OH_Canvas_LineJoinType join)](#oh_canvas_setlinejoin) | Sets the line segment join style, which controls the appearance of the corners of a line segment in a stroke operation. This configuration takes effect for all subsequent stroke operations. |
| [OH_Canvas_ErrorCode OH_Canvas_SetMiterLimit(uint32_t canvas, float limit)](#oh_canvas_setmiterlimit) | Sets the miter limit for sharp corner joins. When the angle between line segments exceeds this limit, it will be converted to a bevel corner join. This configuration takes effect for all subsequent stroke operations. |
| [OH_Canvas_ErrorCode OH_Canvas_BuildRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_buildrect) | Builds a rectangle path. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. If filling is required, you must also call the **OH_Canvas_Fill** function. If stroking is required, you must call the **OH_Canvas_Stroke** function. |
| [OH_Canvas_ErrorCode OH_Canvas_FillRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_fillrect) | Draws and fills a specified rectangle using the current fill style. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_StrokeRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_strokerect) | Draws a rectangle outline using the current stroke style. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_ClearRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_clearrect) | Clears a rectangular area. The pixels in the rectangle are set to the background color of the canvas. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_Fill(uint32_t canvas)](#oh_canvas_fill) | Fills the current path.<br> Fills the interior of the current path using the current fill style, including the non-zero and even-odd filling rules. |
| [OH_Canvas_ErrorCode OH_Canvas_Stroke(uint32_t canvas)](#oh_canvas_stroke) | Strokes the current path.<br> Strokes the outline of the current path using the current stroke style. |
| [OH_Canvas_ErrorCode OH_Canvas_BeginPath(uint32_t canvas)](#oh_canvas_beginpath) | Starts a new path and clears all previously accumulated path data. Before constructing a new shape, use this function to reset the current path. |
| [OH_Canvas_ErrorCode OH_Canvas_ClosePath(uint32_t canvas)](#oh_canvas_closepath) | Closes the current path. Closes the current subpath by drawing a straight line back to the start point. |
| [OH_Canvas_ErrorCode OH_Canvas_MoveTo(uint32_t canvas, float x, float y)](#oh_canvas_moveto) | Moves the pen to the specified coordinates without drawing a line. Subsequent drawing operations will start from this point. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_LineTo(uint32_t canvas, float x, float y)](#oh_canvas_lineto) | Draws a straight line from the current point to the specified coordinates. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_QuadraticCurveTo(uint32_t canvas, float cpx, float cpy, float x, float y)](#oh_canvas_quadraticcurveto) | Draws a quadratic Bezier curve.<br> Draws a quadratic Bezier curve from the current pen position to the end point. The curve shape is determined by the specified control point. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_BezierCurveTo(uint32_t canvas, float cp1x, float cp1y, float cp2x, float cp2y, float x, float y)](#oh_canvas_beziercurveto) | Draws a cubic Bezier curve.<br> This function draws a curve from the current pen position to the end point. The curve shape is determined by two specified control points. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_ArcTo(uint32_t canvas, float x1, float y1, float x2, float y2, float radius)](#oh_canvas_arcto) | Draws an arc tangent to the line connecting the current point to two specified points. |
| [OH_Canvas_ErrorCode OH_Canvas_Arc(uint32_t canvas, float x, float y, float r, float start, float end, bool anticlockwise)](#oh_canvas_arc) | Draws an arc with the specified center, radius, and angle range.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_Scale(uint32_t canvas, float scaleX, float scaleY)](#oh_canvas_scale) | Scales the canvas coordinate system. This function affects only subsequent drawing operations and does not change the drawn content. The default scaling center is the origin (0, 0). To change the center, call **OH_Canvas_Translate** first. |
| [OH_Canvas_ErrorCode OH_Canvas_Rotate(uint32_t canvas, float angle)](#oh_canvas_rotate) | Rotates a canvas.<br> Rotates the canvas clockwise by a specified angle. The default rotation center is the canvas origin (0, 0). To change the center, call **OH_Canvas_Translate** first. All subsequent drawing operations are based on this rotated coordinate system. |
| [OH_Canvas_ErrorCode OH_Canvas_Translate(uint32_t canvas, float x, float y)](#oh_canvas_translate) | Translates a canvas.<br> Applies translation transformation to a canvas. In practice, this function is typically used to change the center point of the transformation method. All subsequent drawing operations are based on this translated coordinate system. |
| [OH_Canvas_ErrorCode OH_Canvas_Transform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)](#oh_canvas_transform) | Applies a 2D affine transformation matrix to a canvas.<br> The transformation follows the column vector convention, p' = M * p (matrix left-multiplying the point vector). This function updates the current transformation matrix M_old to M = M_old * M_new(right-multiplication accumulation). Since matrix multiplication acts on points from right to left, M_new is applied first, followed by M_old. When this function is called N times consecutively (with M1, M2, ..., MN passed in sequence), the final matrix is M1 * M2 * ... * MN, with MN applied first and M1 last.<br> Transformation matrix format (row-major order, with parameters filled in the following positions):<br>\| scaleX shearX translateX \|<br>\| shearY scaleY translateY \|<br>\| 0 0 1 \|<br> Example 1 (scaling + translation): The existing translation is x+10, and the new scaling is 2. Therefore, the point where x=0 is finally located at 10 (scaling 0*2=0, then +10).<br> Example 2 (including shear): The existing translation is x+10, and the new shear is shearX=1. Therefore, the point where x=0 and y=1 is first sheared to (1,1) and then translated to (11,1). Shearing and scaling belong to the linear part of M_new and are applied at once within the same matrix. There is no sequence of "scaling before shearing." |
| [OH_Canvas_ErrorCode OH_Canvas_SetTransform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)](#oh_canvas_settransform) | Resets the transformation matrix of a canvas.<br> Unlike **OH_Canvas_Transform**, this function completely resets the existing transformation, whereas **OH_Canvas_Transform** accumulates transformations.<br> Transformation matrix format (row-major order):<br>\| scaleX shearX translateX \|<br>\| shearY scaleY translateY \|<br>\| 0 0 1 \| |
| [OH_Canvas_ErrorCode OH_Canvas_SetFont(uint32_t canvas, const char \*fontName, uint32_t fontSize)](#oh_canvas_setfont) | Sets the font style for a canvas.<br> This function is used to configure the font for subsequent text rendering operations. |
| [OH_Canvas_ErrorCode OH_Canvas_SetTextAlign(uint32_t canvas, OH_Canvas_TextAlign horizontalAlign, OH_Canvas_TextAlign verticalAlign)](#oh_canvas_settextalign) | Sets the text alignment mode.<br> Sets the horizontal and vertical alignment modes for text rendering. |
| [OH_Canvas_ErrorCode OH_Canvas_FillText(uint32_t canvas, const char \*text, int16_t x, int16_t y)](#oh_canvas_filltext) | Renders the filled text at the specified canvas coordinates using the current font and fill style.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_StrokeText(uint32_t canvas, const char \*text, int16_t x, int16_t y)](#oh_canvas_stroketext) | Renders the stroked text at the specified canvas coordinates using the current font and stroke style.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_TextSize OH_Canvas_MeasureText(uint32_t canvas, const char \*text)](#oh_canvas_measuretext) | Measures the text width and height.<br> Calculates the size of the specified text using the current font. |
| [OH_Canvas_ImageInfo \*OH_Canvas_LoadImagePath(uint32_t canvas, const char \*imagePath)](#oh_canvas_loadimagepath) | Loads image data from a specified file path and automatically allocates the required memory space.<br> Read an image file and return an **OH_Canvas_ImageInfo** object. **OH_Canvas_ImageInfo** is an opaque type, and its internal layout is not exposed. Use the corresponding accessor APIs to obtain the image header information and pixel data. |
| [OH_Canvas_ErrorCode OH_Canvas_DrawImage_Position(uint32_t canvas, const OH_Canvas_ImageInfo \*image, int16_t dx, int16_t dy)](#oh_canvas_drawimage_position) | Draws an image. Renders an image at the specified canvas coordinates using the original image size.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_DrawImage_Size(uint32_t canvas, const OH_Canvas_ImageInfo \*image, OH_Canvas_Rect dstRect)](#oh_canvas_drawimage_size) | Renders an image at the specified canvas coordinates and scales the image to fit the target size.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_DrawImage_Area(uint32_t canvas, const OH_Canvas_ImageInfo \*image, OH_Canvas_Rect srcRect, OH_Canvas_Rect dstRect)](#oh_canvas_drawimage_area) | Renders a specified rectangular area of an image in the specified canvas rendering area. The image area is scaled to fit the target size.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ImageInfo \*OH_Canvas_CreateImageData(uint32_t canvas, uint16_t width, uint16_t height)](#oh_canvas_createimagedata) | Creates image data.<br> Allocates a new image data buffer with the specified size. The image data is initialized to transparent black. |
| [OH_Canvas_ErrorCode OH_Canvas_FreeImageData(uint32_t canvas, OH_Canvas_ImageInfo \*image)](#oh_canvas_freeimagedata) | Releases image data.<br> After this function is called, the **OH_Canvas_ImageInfo** struct should no longer be used. |
| [OH_Canvas_ImageInfo \*OH_Canvas_GetImageData(uint32_t canvas, OH_Canvas_Rect srcRect)](#oh_canvas_getimagedata) | Obtains image data from a canvas.<br> Copy the pixel data of a specified canvas area to an image data object. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_PutImageData(uint32_t canvas, const OH_Canvas_ImageInfo \*image, int16_t dx, int16_t dy)](#oh_canvas_putimagedata) | Places the image data at the specified canvas coordinates and renders the canvas.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_PutImageData_Area(uint32_t canvas, const OH_Canvas_ImageInfo \*image, int16_t dx, int16_t dy, OH_Canvas_Rect srcRect)](#oh_canvas_putimagedata_area) | Places the data of a specified area in the image at the specified canvas coordinates and renders the canvas.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_ClipRect(uint32_t canvas, OH_Canvas_Rect rect)](#oh_canvas_cliprect) | Crops a rectangular area on the canvas.<br> Set the cropping area to a specified rectangle. Only the pixels within the cropping area are affected by subsequent drawing operations. If a cropping area already exists, it will be replaced with the new area. If the area exceeds the canvas boundary, it will be cropped to the actual canvas size. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. |
| [OH_Canvas_ErrorCode OH_Canvas_SetGlobalAlpha(uint32_t canvas, uint8_t alpha)](#oh_canvas_setglobalalpha) | Sets the global opacity.<br> This function sets the global opacity for all subsequent drawing operations. |
| [OH_Canvas_ErrorCode OH_Canvas_SetGlobalCompositeOperation(uint32_t canvas, OH_Canvas_BlendType operation)](#oh_canvas_setglobalcompositeoperation) | Sets the global blending operation.<br> Sets the blend mode for image compositing on the canvas. The blend mode determines how the newly drawn image (source) is combined with the existing image (destination). |
| [OH_Canvas_ErrorCode OH_Canvas_SetWidth(uint32_t canvas, uint32_t width)](#oh_canvas_setwidth) | Sets the canvas width. |
| [uint32_t OH_Canvas_GetWidth(uint32_t canvas)](#oh_canvas_getwidth) | Obtains the canvas width.<br> Returns the current width of the canvas rendering surface. |
| [OH_Canvas_ErrorCode OH_Canvas_SetHeight(uint32_t canvas, uint32_t height)](#oh_canvas_setheight) | Sets the canvas height. |
| [uint32_t OH_Canvas_GetHeight(uint32_t canvas)](#oh_canvas_getheight) | Obtains the canvas height.<br> Returns the current height of the canvas rendering surface. |
| [OH_Canvas_ErrorCode OH_Canvas_Save(uint32_t canvas)](#oh_canvas_save) | Saves the current canvas state.<br> The state includes the transformation matrix, cropping region, and style settings. Use **OH_Canvas_Restore** to restore the saved state. Each **OH_Canvas_Save** must be paired with the corresponding **OH_Canvas_Restore**. The state stack dynamically increases and has no fixed depth limit. Number of save times is limited only by the available memory. |
| [OH_Canvas_ErrorCode OH_Canvas_Restore(uint32_t canvas)](#oh_canvas_restore) | Restores the previously saved canvas state.<br> Restores the canvas state saved by the latest unmatched call to **OH_Canvas_Save**. Each **OH_Canvas_Save** must be paired with the corresponding **OH_Canvas_Restore**. Calling **OH_Canvas_Restore** without a matching **OH_Canvas_Save** will have no effect. The restored state includes the transformation matrix, cropping region, and style settings. |
| [OH_Canvas_ErrorCode OH_Canvas_Clear(uint32_t canvas)](#oh_canvas_clear) | Clears the canvas content.<br> Resets the entire canvas to the background color. All drawing content will be removed. This operation does not clear the saved canvas state (such as the transformation matrix, cropping region, and style settings). |

## Enum type description

### OH_Canvas_ErrorCode

```c
enum OH_Canvas_ErrorCode
```

**Description**

Enumerates the error codes returned by canvas APIs.

<!--Device-enum OH_Canvas_ErrorCode--><!--Device-enum OH_Canvas_ErrorCode-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CANVAS_SUCCESS = 0 | The operation is successful. - Used only as a status return value.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_SUCCESS = 0--><!--Device-OH_CANVAS_SUCCESS = 0-End--> |
| OH_CANVAS_ERROR_INVALID_PARAM = 401 | The canvas parameter is invalid.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_ERROR_INVALID_PARAM = 401--><!--Device-OH_CANVAS_ERROR_INVALID_PARAM = 401-End--> |

### OH_Canvas_TouchType

```c
enum OH_Canvas_TouchType
```

**Description**

Enumerates touch event types.<br> Defines the types of touch events that can be detected on the canvas. It is used to process user touch interactions, such as pressing, moving, and releasing.

<!--Device-enum OH_Canvas_TouchType--><!--Device-enum OH_Canvas_TouchType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CANVAS_TOUCH_PRESS = 0 | Touch down event, indicating that a finger has touched the screen.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TOUCH_PRESS = 0--><!--Device-OH_CANVAS_TOUCH_PRESS = 0-End--> |
| OH_CANVAS_TOUCH_LONG_PRESS = 1 | Touch and hold event, indicating that a finger has been pressing on the screen for a period of time.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TOUCH_LONG_PRESS = 1--><!--Device-OH_CANVAS_TOUCH_LONG_PRESS = 1-End--> |
| OH_CANVAS_TOUCH_START = 2 | Touch start event, indicating that the touch interaction has started.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TOUCH_START = 2--><!--Device-OH_CANVAS_TOUCH_START = 2-End--> |
| OH_CANVAS_TOUCH_MOVE = 3 | Touch move event, indicating that a finger is moving on the screen.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TOUCH_MOVE = 3--><!--Device-OH_CANVAS_TOUCH_MOVE = 3-End--> |
| OH_CANVAS_TOUCH_END = 4 | Touch end event, indicating that a finger has left the screen.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TOUCH_END = 4--><!--Device-OH_CANVAS_TOUCH_END = 4-End--> |
| OH_CANVAS_TOUCH_RELEASE = 5 | Touch release event, indicating that the touch interaction has ended.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TOUCH_RELEASE = 5--><!--Device-OH_CANVAS_TOUCH_RELEASE = 5-End--> |
| OH_CANVAS_TOUCH_CANCEL = 6 | Touch cancel event, indicating that the touch interaction has been canceled.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TOUCH_CANCEL = 6--><!--Device-OH_CANVAS_TOUCH_CANCEL = 6-End--> |
| OH_CANVAS_TOUCH_UNKNOWN = 7 | Unknown touch event, which is used when the event type cannot be determined.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TOUCH_UNKNOWN = 7--><!--Device-OH_CANVAS_TOUCH_UNKNOWN = 7-End--> |

### OH_Canvas_RotateType

```c
enum OH_Canvas_RotateType
```

**Description**

Enumerates rotating crown event types.<br> Defines the rotating crown event types of a wearable device. It is used to process the rotating input from the watch crown or rotating bezel.

<!--Device-enum OH_Canvas_RotateType--><!--Device-enum OH_Canvas_RotateType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CANVAS_ROTATE_START = 0 | Rotation start event, indicating that the rotation interaction has started.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_ROTATE_START = 0--><!--Device-OH_CANVAS_ROTATE_START = 0-End--> |
| OH_CANVAS_ROTATE_MOVE = 1 | Rotation movement event, indicating that a rotation movement has been detected.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_ROTATE_MOVE = 1--><!--Device-OH_CANVAS_ROTATE_MOVE = 1-End--> |
| OH_CANVAS_ROTATE_END = 2 | Rotation end event, indicating that the rotation interaction has ended.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_ROTATE_END = 2--><!--Device-OH_CANVAS_ROTATE_END = 2-End--> |
| OH_CANVAS_ROTATE_UNKNOWN = 3 | Unknown rotation event, used when the event type cannot be determined.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_ROTATE_UNKNOWN = 3--><!--Device-OH_CANVAS_ROTATE_UNKNOWN = 3-End--> |

### OH_Canvas_LineCapType

```c
enum OH_Canvas_LineCapType
```

**Description**

Enumerates line segment endpoint styles.<br> Defines the endpoint style of a line segment drawn on the canvas. Defines the endpoint style of a line segment drawn on the canvas. Defines the endpoint style of a line segment drawn on the canvas. It is used to control the appearance of the endpoints of a line segment.

<!--Device-enum OH_Canvas_LineCapType--><!--Device-enum OH_Canvas_LineCapType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CANVAS_LINE_CAP_BUTT = 0 | Flat line cap, with no additional decoration at the endpoints of the line.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_LINE_CAP_BUTT = 0--><!--Device-OH_CANVAS_LINE_CAP_BUTT = 0-End--> |
| OH_CANVAS_LINE_CAP_SQUARE = 1 | Square cap, which extends the endpoints of the line in a square shape.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_LINE_CAP_SQUARE = 1--><!--Device-OH_CANVAS_LINE_CAP_SQUARE = 1-End--> |
| OH_CANVAS_LINE_CAP_ROUND = 2 | Round cap, which extends the endpoints of the line in a round shape.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_LINE_CAP_ROUND = 2--><!--Device-OH_CANVAS_LINE_CAP_ROUND = 2-End--> |
| OH_CANVAS_LINE_CAP_MAX = 3 | Maximum line cap type, used for boundary check. The value is not a valid input parameter.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_LINE_CAP_MAX = 3--><!--Device-OH_CANVAS_LINE_CAP_MAX = 3-End--> |

### OH_Canvas_LineJoinType

```c
enum OH_Canvas_LineJoinType
```

**Description**

Enumerates line segment join styles.<br> Defines the style of the joint between two line segments on the canvas. It is used to control the appearance of the corners of a line segment.

<!--Device-enum OH_Canvas_LineJoinType--><!--Device-enum OH_Canvas_LineJoinType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CANVAS_LINE_JOIN_MITER = 0 | Miter join, where the corners of a line segment are extended to form a sharp corner.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_LINE_JOIN_MITER = 0--><!--Device-OH_CANVAS_LINE_JOIN_MITER = 0-End--> |
| OH_CANVAS_LINE_JOIN_ROUND = 1 | Round join, where the corners of a line segment are filled with arcs.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_LINE_JOIN_ROUND = 1--><!--Device-OH_CANVAS_LINE_JOIN_ROUND = 1-End--> |
| OH_CANVAS_LINE_JOIN_BEVEL = 2 | Bevel join, where the corners of a line segment are filled with flat edges.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_LINE_JOIN_BEVEL = 2--><!--Device-OH_CANVAS_LINE_JOIN_BEVEL = 2-End--> |
| OH_CANVAS_LINE_JOIN_MAX = 3 | Maximum line join type, used for boundary check. The value is not a valid input parameter.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_LINE_JOIN_MAX = 3--><!--Device-OH_CANVAS_LINE_JOIN_MAX = 3-End--> |

### OH_Canvas_BlendType

```c
enum OH_Canvas_BlendType
```

**Description**

Enumerates the blend modes.<br> Defines the blend mode for image compositing on the canvas. It is used to control how the source color and destination color are combined.

<!--Device-enum OH_Canvas_BlendType--><!--Device-enum OH_Canvas_BlendType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CANVAS_BLEND_TYPE_NONE = 0 | No blend mode. No compositing is applied.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_NONE = 0--><!--Device-OH_CANVAS_BLEND_TYPE_NONE = 0-End--> |
| OH_CANVAS_BLEND_TYPE_SRC = 1 | The source color replaces the destination color, ignoring the alpha of the destination color.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_SRC = 1--><!--Device-OH_CANVAS_BLEND_TYPE_SRC = 1-End--> |
| OH_CANVAS_BLEND_TYPE_SRC_OVER = 2 | The source color is composited over the destination color using alpha blending. This is the default blend mode.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_SRC_OVER = 2--><!--Device-OH_CANVAS_BLEND_TYPE_SRC_OVER = 2-End--> |
| OH_CANVAS_BLEND_TYPE_DST_OVER = 3 | The destination color overwrites the source color.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_DST_OVER = 3--><!--Device-OH_CANVAS_BLEND_TYPE_DST_OVER = 3-End--> |
| OH_CANVAS_BLEND_TYPE_SRC_IN = 4 | Only the intersection of the source color and the destination color is displayed.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_SRC_IN = 4--><!--Device-OH_CANVAS_BLEND_TYPE_SRC_IN = 4-End--> |
| OH_CANVAS_BLEND_TYPE_DST_IN = 5 | Only the intersection of the destination color and the source color is displayed.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_DST_IN = 5--><!--Device-OH_CANVAS_BLEND_TYPE_DST_IN = 5-End--> |
| OH_CANVAS_BLEND_TYPE_SRC_OUT = 6 | Only the non-intersection of the source color and the destination color is displayed.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_SRC_OUT = 6--><!--Device-OH_CANVAS_BLEND_TYPE_SRC_OUT = 6-End--> |
| OH_CANVAS_BLEND_TYPE_DST_OUT = 7 | Only the non-intersection of the destination color and the source color is displayed.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_DST_OUT = 7--><!--Device-OH_CANVAS_BLEND_TYPE_DST_OUT = 7-End--> |
| OH_CANVAS_BLEND_TYPE_MAX = 8 | Maximum blend type, used for boundary check. The value is not a valid input parameter.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_BLEND_TYPE_MAX = 8--><!--Device-OH_CANVAS_BLEND_TYPE_MAX = 8-End--> |

### OH_Canvas_TextAlign

```c
enum OH_Canvas_TextAlign
```

**Description**

Enumerates text alignment modes.<br> Defines the alignment mode of the rendered text on the canvas. It is used to control the horizontal and vertical positioning of the text.

<!--Device-enum OH_Canvas_TextAlign--><!--Device-enum OH_Canvas_TextAlign-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CANVAS_TEXT_ALIGN_LEFT = 0 | Left alignment. The text is aligned with the left edge.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_LEFT = 0--><!--Device-OH_CANVAS_TEXT_ALIGN_LEFT = 0-End--> |
| OH_CANVAS_TEXT_ALIGN_RIGHT = 1 | Right alignment. The text is aligned with the right edge.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_RIGHT = 1--><!--Device-OH_CANVAS_TEXT_ALIGN_RIGHT = 1-End--> |
| OH_CANVAS_TEXT_ALIGN_CENTER = 2 | Center alignment. The text is horizontally centered.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_CENTER = 2--><!--Device-OH_CANVAS_TEXT_ALIGN_CENTER = 2-End--> |
| OH_CANVAS_TEXT_ALIGN_TOP = 3 | Top alignment. The text is aligned with the top edge.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_TOP = 3--><!--Device-OH_CANVAS_TEXT_ALIGN_TOP = 3-End--> |
| OH_CANVAS_TEXT_ALIGN_BOTTOM = 4 | Bottom alignment. The text is aligned with the bottom edge.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_BOTTOM = 4--><!--Device-OH_CANVAS_TEXT_ALIGN_BOTTOM = 4-End--> |
| OH_CANVAS_TEXT_ALIGN_MAX = 5 | Maximum text alignment type, used for boundary check. The value is not a valid input parameter.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_TEXT_ALIGN_MAX = 5--><!--Device-OH_CANVAS_TEXT_ALIGN_MAX = 5-End--> |

### OH_Canvas_CallbackType

```c
enum OH_Canvas_CallbackType
```

**Description**

Enumerates canvas callback types.<br> Defines the callback types that can be triggered by canvas events. It is used to identify different event types and distribute them to the corresponding handler functions.

<!--Device-enum OH_Canvas_CallbackType--><!--Device-enum OH_Canvas_CallbackType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CANVAS_CALLBACK_TICK_EVENT = 0 | Defines the callback for tick events.<br> It is triggered as an interrupt callback every 16.67 milliseconds (about 60 Hz). This callback is triggered when the canvas framework needs to notify the application layer of a common status change, trigger the initialization logic, or perform internal status synchronization. All drawing scheduling should be performed in this callback.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_CALLBACK_TICK_EVENT = 0--><!--Device-OH_CANVAS_CALLBACK_TICK_EVENT = 0-End--> |
| OH_CANVAS_CALLBACK_TOUCH = 1 | Defines the callback for touch events. This callback is triggered when a user performs a touch interaction(such as pressing, moving, releasing, or touching and holding) within the canvas area.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_CALLBACK_TOUCH = 1--><!--Device-OH_CANVAS_CALLBACK_TOUCH = 1-End--> |
| OH_CANVAS_CALLBACK_ROTATE = 2 | Defines the callback for rotation events. This callback is triggered when the watch crown or rotating bezel is rotated.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_CALLBACK_ROTATE = 2--><!--Device-OH_CANVAS_CALLBACK_ROTATE = 2-End--> |
| OH_CANVAS_CALLBACK_MAX = 3 | Maximum callback type, used for boundary check. The value is not a valid input parameter.<br>**Since**: 26.1.0<br><!--Device-OH_CANVAS_CALLBACK_MAX = 3--><!--Device-OH_CANVAS_CALLBACK_MAX = 3-End--> |


## Function description

### OH_Canvas_CreateHandle()

```c
uint32_t OH_Canvas_CreateHandle(const char *componentId, const char *invokeCallbackName, bool offScreenRender)
```

**Description**

Creates a canvas handle.<br> It allocates and initializes a new canvas rendering context. This function is not thread-safe. Do not use the same canvas handle concurrently in multiple threads. The caller must ensure mutual exclusion when multiple threads access the same canvas handle.

<!--Device-uint32_t OH_Canvas_CreateHandle(const char *componentId, const char *invokeCallbackName, bool offScreenRender)--><!--Device-uint32_t OH_Canvas_CreateHandle(const char *componentId, const char *invokeCallbackName, bool offScreenRender)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Resource release**: [OH_Canvas_DestroyHandle()](#oh_canvas_destroyhandle)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*componentId | [in] Unique component identifier. It identifies the service component or view instance to which the canvas belongs.<br>     - Encoding: The string must be encoded in UTF-8. - Length limit: The string can contain a maximum of 255 characters (excluding the null terminator '\0'). - Example values: **TextView_01**, **CustomView_Main**, and **Chart_Canvas_1**. - If **NULL** is passed, the framework returns an invalid handle(0). If the length exceeds 255 characters, the framework truncates the string. In both cases, the node may be mounted incorrectly. > **NOTE**<br>> >    The passed string pointer will be copied internally by the framework after this function is called. >    The caller does not need to manage the lifetime of the string. > |
| const char \*invokeCallbackName | [in] Name of the canvas event callback function. - When a canvas event(such as touch or rotation) occurs, the framework uses this function name to call the user-side callback. - The specified function must have been registered on the user side. - Encoding: The string must be encoded in UTF-8. - Length limit: The string can contain a maximum of 255 characters (excluding the null terminator '\0'). - If **NULL** is passed, the framework will not trigger any event callback. > **NOTE**<br>> >    The lifecycle semantics are the same as those of **componentId** (internal copy). > - Name parsing: The function is parsed by name at runtime. It must be exported and visible to the framework. (For example, it must not be declared as static, stripped, or hidden by the linker.) The function name is part of the runtime contract and must remain stable across versions. Renaming or deleting it will break callback delivery. The function signature must match the following: A signature mismatch will result in undefined behavior. - Callback function signature:<br>      int32_t HandleCanvasEvent(uint32_t callbackType, uint32_t eventType, uint8_t *buffer, uint32_t bufferLen); - Callback type parameter (**callbackType**): The value must be **OH_CANVAS_CALLBACK_TICK_EVENT**, **OH_CANVAS_CALLBACK_TOUCH**, or **OH_CANVAS_CALLBACK_ROTATE**. Other values are undefined. - Event type parameter (**eventType**): - **TICK_EVENT**: This parameter is meaningless for periodic events and does not need to be read in the callback implementation. - **TOUCH**: This parameter is an enumeration of touch events. - **ROTATE**: This parameter is an enumeration of rotation events. - Buffer parameter (**buffer**): - **TICK_EVENT**: This parameter is meaningless for this event and does not need to be read in the callback implementation. - **TOUCH**: Data buffer pointer (uint8_t*). The buffer is 4-byte aligned. Each point is represented by two IEEE 754 single-precision floating-point numbers {x, y}, using the native byte order. - When the touch event is **OH_CANVAS_TOUCH_MOVE**, the buffer parameter contains the positions of two points before and after the movement: {previous point, current point}. - For other touch events, the buffer parameter contains only the position of the current point: {current point}. - **ROTATE**: Data buffer pointer(uint8_t*). The buffer is 4-byte aligned. The rotation angle value(int16_t) is stored in the native byte order. > **NOTE**<br>> >    The buffer is managed by the system. No allocation or release is required. >    However, the data is valid only during the callback. If you need to retain the data, >    you must immediately copy the data to your own memory. > - Buffer length parameter (**bufferLen**): - **TICK_EVENT**: This parameter is meaningless for this event and does not need to be read in the callback implementation. - **TOUCH**: Data buffer length. - **ROTATE**: This parameter is meaningless for this event and does not need to be read in the callback implementation. - Return value of the callback function: Currently, the framework does not read this return value, and the control flow is not affected. However, according to the API specifications, the value **0**(indicating normal completion) should be returned to maintain consistency with other callback signatures of the same type and to be compatible with future error reporting. - Canvas instance context: The callback does not receive the user data pointer. To distinguish multiple canvas instances, use the **invokeCallbackName** passed to this function. |
| bool offScreenRender | [in] Whether to use off-screen rendering. - <b>true</b>: Create an off-screen rendering context(off-screen canvas). The content is not directly displayed on the screen. This is usually used for off-screen drawing, image compositing, or screenshot scenarios. - <b>false</b>: Create a common on-screen rendering context(default behavior). The content is directly rendered to the display surface. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | If the operation is successful, the canvas handle is returned. If the operation fails, an invalid handle( 0) is returned. The value **0** here is an invalid handle value, not **OH_Canvas_ErrorCode**. The possible cause is insufficient memory. |

### OH_Canvas_DestroyHandle()

```c
OH_Canvas_ErrorCode OH_Canvas_DestroyHandle(uint32_t canvas)
```

**Description**

Destroys a canvas handle.<br> After this function is called, the canvas handle becomes invalid and cannot be used again. Before calling this function, free the image data obtained by calling **OH_Canvas_GetImageData**<br>(through OH_Canvas_FreeImageData). **FreeImageData** only invalidates the **OH_Canvas_ImageInfo** object. It does not affect the canvas.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_DestroyHandle(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_DestroyHandle(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle to be destroyed. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. You are advised to ensure that the canvas is valid before calling this function. |

**Reference**:

[OH_Canvas_CreateHandle()](capi-canvas-api-h.md#oh_canvas_createhandle)


### OH_Canvas_FillStyle_Color()

```c
OH_Canvas_ErrorCode OH_Canvas_FillStyle_Color(uint32_t canvas, uint32_t color)
```

**Description**

Sets the fill style to a solid color (in ARGB format). This configuration takes effect for all subsequent fill operations.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_FillStyle_Color(uint32_t canvas, uint32_t color)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_FillStyle_Color(uint32_t canvas, uint32_t color)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| uint32_t color | [in] Color in ARGB format, in the format of 0xAARRGGBB. For example, **0xFFFF0000** indicates opaque red. The default fill color is **0xFF000000** (opaque black). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. When the call is successful, the fill style is updated. If **canvas** is set to **0** or invalid, the function behavior is undefined or may trigger an assertion (depending on the underlying implementation constraints). You are advised to ensure that the input canvas handle is valid. |

### OH_Canvas_StrokeStyle_Color()

```c
OH_Canvas_ErrorCode OH_Canvas_StrokeStyle_Color(uint32_t canvas, uint32_t color)
```

**Description**

Sets the stroke style to a solid color (in ARGB format). This configuration takes effect for all subsequent stroke operations.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeStyle_Color(uint32_t canvas, uint32_t color)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeStyle_Color(uint32_t canvas, uint32_t color)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| uint32_t color | [in] Color in ARGB format, in the format of 0xAARRGGBB. For example, **0xFFFF0000** indicates opaque red. The default stroke color is **0xFF000000** (opaque black). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. When the call is successful, the stroke style is updated. If **canvas** is set to **0** or invalid, the function behavior is undefined or may trigger an assertion (depending on the underlying implementation constraints). You are advised to ensure that the input canvas handle is valid. |

### OH_Canvas_SetLineWidth()

```c
OH_Canvas_ErrorCode OH_Canvas_SetLineWidth(uint32_t canvas, uint16_t width)
```

**Description**

Sets the line width. This configuration takes effect for all subsequent stroke operations.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineWidth(uint32_t canvas, uint16_t width)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineWidth(uint32_t canvas, uint16_t width)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| uint16_t width | [in] Line width, in pixels. The default value is **2**. The recommended value range is 1 to 100. Behavior beyond this range is undefined. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. When the call is successful, the stroke width is updated to the specified value. If **canvas** is set to **0** or invalid, the function behavior is undefined or may trigger an assertion (depending on the underlying implementation constraints). You are advised to ensure that the input canvas handle is valid. |

### OH_Canvas_SetLineCap()

```c
OH_Canvas_ErrorCode OH_Canvas_SetLineCap(uint32_t canvas, OH_Canvas_LineCapType cap)
```

**Description**

Sets the line cap style, which defines the appearance of the endpoints of a line segment in a stroke operation. This configuration takes effect for all subsequent stroke operations.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineCap(uint32_t canvas, OH_Canvas_LineCapType cap)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineCap(uint32_t canvas, OH_Canvas_LineCapType cap)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| [OH_Canvas_LineCapType](capi-canvas-api-h.md#oh_canvas_linecaptype) cap | [in] Enumerated value of the line cap style. The default value is **OH_CANVAS_LINE_CAP_BUTT**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. When the call is successful, the line cap style is updated. If **canvas** is set to **0** or invalid, the function behavior is undefined or may trigger an assertion (depending on the underlying implementation constraints). You are advised to ensure that the input canvas handle is valid. |

### OH_Canvas_SetLineJoin()

```c
OH_Canvas_ErrorCode OH_Canvas_SetLineJoin(uint32_t canvas, OH_Canvas_LineJoinType join)
```

**Description**

Sets the line segment join style, which controls the appearance of the corners of a line segment in a stroke operation. This configuration takes effect for all subsequent stroke operations.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineJoin(uint32_t canvas, OH_Canvas_LineJoinType join)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetLineJoin(uint32_t canvas, OH_Canvas_LineJoinType join)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| [OH_Canvas_LineJoinType](capi-canvas-api-h.md#oh_canvas_linejointype) join | [in] Enumerated value of the line segment join style. By default, **OH_CANVAS_LINE_JOIN_ROUND** is used. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. When the call is successful, the line join style is updated. If **canvas** is set to **0** or invalid, the function behavior is undefined or may trigger an assertion (depending on the underlying implementation constraints). You are advised to ensure that the input canvas handle is valid. |

### OH_Canvas_SetMiterLimit()

```c
OH_Canvas_ErrorCode OH_Canvas_SetMiterLimit(uint32_t canvas, float limit)
```

**Description**

Sets the miter limit for sharp corner joins. When the angle between line segments exceeds this limit, it will be converted to a bevel corner join. This configuration takes effect for all subsequent stroke operations.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetMiterLimit(uint32_t canvas, float limit)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetMiterLimit(uint32_t canvas, float limit)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float limit | [in] Miter limit. The recommended value range is 1 to 10. The default value is **10**. Values beyond this range will not be verified and may cause undefined behavior. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. When the call is successful, the miter limit is updated. If **canvas** is set to **0** or invalid, the function behavior is undefined or may trigger an assertion (depending on the underlying implementation constraints). You are advised to ensure that the input canvas handle is valid. |

### OH_Canvas_BuildRect()

```c
OH_Canvas_ErrorCode OH_Canvas_BuildRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**Description**

Builds a rectangle path. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward. If filling is required, you must also call the **OH_Canvas_Fill** function. If stroking is required, you must call the **OH_Canvas_Stroke** function.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_BuildRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_BuildRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] Rectangle structure that contains the coordinates and size of the area to be built. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_FillRect()

```c
OH_Canvas_ErrorCode OH_Canvas_FillRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**Description**

Draws and fills a specified rectangle using the current fill style. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_FillRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_FillRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] Rectangle structure that contains the coordinates and size of the area to be filled. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_StrokeRect()

```c
OH_Canvas_ErrorCode OH_Canvas_StrokeRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**Description**

Draws a rectangle outline using the current stroke style. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] Rectangle structure that contains the coordinates and size of the stroke area. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_ClearRect()

```c
OH_Canvas_ErrorCode OH_Canvas_ClearRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**Description**

Clears a rectangular area. The pixels in the rectangle are set to the background color of the canvas. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_ClearRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_ClearRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] Rectangle structure that contains the coordinates and size of the area to be cleared. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_Fill()

```c
OH_Canvas_ErrorCode OH_Canvas_Fill(uint32_t canvas)
```

**Description**

Fills the current path.<br> Fills the interior of the current path using the current fill style, including the non-zero and even-odd filling rules.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Fill(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Fill(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_BeginPath()](capi-canvas-api-h.md#oh_canvas_beginpath)


### OH_Canvas_Stroke()

```c
OH_Canvas_ErrorCode OH_Canvas_Stroke(uint32_t canvas)
```

**Description**

Strokes the current path.<br> Strokes the outline of the current path using the current stroke style.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Stroke(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Stroke(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_BeginPath()](capi-canvas-api-h.md#oh_canvas_beginpath)


### OH_Canvas_BeginPath()

```c
OH_Canvas_ErrorCode OH_Canvas_BeginPath(uint32_t canvas)
```

**Description**

Starts a new path and clears all previously accumulated path data. Before constructing a new shape, use this function to reset the current path.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_BeginPath(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_BeginPath(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_ClosePath()](capi-canvas-api-h.md#oh_canvas_closepath)
[OH_Canvas_Fill()](capi-canvas-api-h.md#oh_canvas_fill)
[OH_Canvas_Stroke()](capi-canvas-api-h.md#oh_canvas_stroke)


### OH_Canvas_ClosePath()

```c
OH_Canvas_ErrorCode OH_Canvas_ClosePath(uint32_t canvas)
```

**Description**

Closes the current path. Closes the current subpath by drawing a straight line back to the start point.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_ClosePath(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_ClosePath(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_BeginPath()](capi-canvas-api-h.md#oh_canvas_beginpath)


### OH_Canvas_MoveTo()

```c
OH_Canvas_ErrorCode OH_Canvas_MoveTo(uint32_t canvas, float x, float y)
```

**Description**

Moves the pen to the specified coordinates without drawing a line. Subsequent drawing operations will start from this point. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_MoveTo(uint32_t canvas, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_MoveTo(uint32_t canvas, float x, float y)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float x | [in] Target X coordinate, relative to the upper left corner of the canvas. |
| float y | [in] Target Y coordinate, relative to the upper left corner of the canvas. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_LineTo()](capi-canvas-api-h.md#oh_canvas_lineto)


### OH_Canvas_LineTo()

```c
OH_Canvas_ErrorCode OH_Canvas_LineTo(uint32_t canvas, float x, float y)
```

**Description**

Draws a straight line from the current point to the specified coordinates. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_LineTo(uint32_t canvas, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_LineTo(uint32_t canvas, float x, float y)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float x | [in] Target X coordinate, relative to the upper left corner of the canvas. |
| float y | [in] Target Y coordinate, relative to the upper left corner of the canvas. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_MoveTo()](capi-canvas-api-h.md#oh_canvas_moveto)


### OH_Canvas_QuadraticCurveTo()

```c
OH_Canvas_ErrorCode OH_Canvas_QuadraticCurveTo(uint32_t canvas, float cpx, float cpy, float x, float y)
```

**Description**

Draws a quadratic Bezier curve.<br> Draws a quadratic Bezier curve from the current pen position to the end point. The curve shape is determined by the specified control point. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_QuadraticCurveTo(uint32_t canvas, float cpx, float cpy, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_QuadraticCurveTo(uint32_t canvas, float cpx, float cpy, float x, float y)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float cpx | [in] X coordinate of the control point, relative to the upper left corner of the canvas. |
| float cpy | [in] Y coordinate of the control point, relative to the upper left corner of the canvas. |
| float x | [in] X coordinate of the end point, relative to the upper left corner of the canvas. |
| float y | [in] Y coordinate of the end point, relative to the upper left corner of the canvas. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_BezierCurveTo()

```c
OH_Canvas_ErrorCode OH_Canvas_BezierCurveTo(uint32_t canvas, float cp1x, float cp1y, float cp2x, float cp2y, float x, float y)
```

**Description**

Draws a cubic Bezier curve.<br> This function draws a curve from the current pen position to the end point. The curve shape is determined by two specified control points. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_BezierCurveTo(uint32_t canvas, float cp1x, float cp1y, float cp2x, float cp2y, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_BezierCurveTo(uint32_t canvas, float cp1x, float cp1y, float cp2x, float cp2y, float x, float y)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float cp1x | [in] X coordinate of the first control point, relative to the upper left corner of the canvas. |
| float cp1y | [in] Y coordinate of the first control point, relative to the upper left corner of the canvas. |
| float cp2x | [in] X coordinate of the second control point, relative to the upper left corner of the canvas. |
| float cp2y | [in] Y coordinate of the second control point, relative to the upper left corner of the canvas. |
| float x | [in] X coordinate of the end point, relative to the upper left corner of the canvas. |
| float y | [in] Y coordinate of the end point, relative to the upper left corner of the canvas. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_ArcTo()

```c
OH_Canvas_ErrorCode OH_Canvas_ArcTo(uint32_t canvas, float x1, float y1, float x2, float y2, float radius)
```

**Description**

Draws an arc tangent to the line connecting the current point to two specified points.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_ArcTo(uint32_t canvas, float x1, float y1, float x2, float y2, float radius)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_ArcTo(uint32_t canvas, float x1, float y1, float x2, float y2, float radius)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float x1 | [in] X coordinate of the first point, relative to the upper left corner of the canvas. |
| float y1 | [in] Y coordinate of the first point, relative to the upper left corner of the canvas. |
| float x2 | [in] X coordinate of the second point, relative to the upper left corner of the canvas. |
| float y2 | [in] Y coordinate of the second point, relative to the upper left corner of the canvas. |
| float radius | [in] Arc radius, in pixels. The value must be greater than **0** and cannot exceed the canvas height. Otherwise, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_Arc()

```c
OH_Canvas_ErrorCode OH_Canvas_Arc(uint32_t canvas, float x, float y, float r, float start, float end, bool anticlockwise)
```

**Description**

Draws an arc with the specified center, radius, and angle range.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Arc(uint32_t canvas, float x, float y, float r, float start, float end, bool anticlockwise)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Arc(uint32_t canvas, float x, float y, float r, float start, float end, bool anticlockwise)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float x | [in] X coordinate of the center, relative to the upper left corner of the canvas. |
| float y | [in] Y coordinate of the center, relative to the upper left corner of the canvas. |
| float r | [in] Arc radius, in pixels. The value must be greater than **0** and cannot exceed the canvas height. Otherwise, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. |
| float start | [in] Start angle (in radians), measured from the positive direction of the X axis. |
| float end | [in] End angle (in radians), measured from the positive direction of the X axis. |
| bool anticlockwise | [in] Whether to draw the arc counterclockwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_Scale()

```c
OH_Canvas_ErrorCode OH_Canvas_Scale(uint32_t canvas, float scaleX, float scaleY)
```

**Description**

Scales the canvas coordinate system. This function affects only subsequent drawing operations and does not change the drawn content. The default scaling center is the origin (0, 0). To change the center, call **OH_Canvas_Translate** first.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Scale(uint32_t canvas, float scaleX, float scaleY)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Scale(uint32_t canvas, float scaleX, float scaleY)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float scaleX | [in] Scaling factor for the X axis. The value **1.0** indicates no scaling, a value less than **1.0**<br>indicates scaling down, and a value greater than **1.0** indicates scaling up. |
| float scaleY | [in] Scaling factor for the Y axis. The value **1.0** indicates no scaling, a value less than **1.0**<br>indicates scaling down, and a value greater than **1.0** indicates scaling up. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_Rotate()](capi-canvas-api-h.md#oh_canvas_rotate)
[OH_Canvas_Translate()](capi-canvas-api-h.md#oh_canvas_translate)
[OH_Canvas_Transform()](capi-canvas-api-h.md#oh_canvas_transform)


### OH_Canvas_Rotate()

```c
OH_Canvas_ErrorCode OH_Canvas_Rotate(uint32_t canvas, float angle)
```

**Description**

Rotates a canvas.<br> Rotates the canvas clockwise by a specified angle. The default rotation center is the canvas origin (0, 0). To change the center, call **OH_Canvas_Translate** first. All subsequent drawing operations are based on this rotated coordinate system.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Rotate(uint32_t canvas, float angle)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Rotate(uint32_t canvas, float angle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float angle | [in] Rotation angle (in radians), measured clockwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_Scale()](capi-canvas-api-h.md#oh_canvas_scale)
[OH_Canvas_Translate()](capi-canvas-api-h.md#oh_canvas_translate)
[OH_Canvas_Transform()](capi-canvas-api-h.md#oh_canvas_transform)


### OH_Canvas_Translate()

```c
OH_Canvas_ErrorCode OH_Canvas_Translate(uint32_t canvas, float x, float y)
```

**Description**

Translates a canvas.<br> Applies translation transformation to a canvas. In practice, this function is typically used to change the center point of the transformation method. All subsequent drawing operations are based on this translated coordinate system.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Translate(uint32_t canvas, float x, float y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Translate(uint32_t canvas, float x, float y)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| float x | [in] Translation distance on the X axis, in pixels. A positive value indicates a rightward movement, while a negative value indicates a leftward movement. |
| float y | [in] Translation distance on the Y axis, in pixels. A positive value indicates a downward movement, while a negative value indicates an upward movement. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_Scale()](capi-canvas-api-h.md#oh_canvas_scale)
[OH_Canvas_Rotate()](capi-canvas-api-h.md#oh_canvas_rotate)
[OH_Canvas_Transform()](capi-canvas-api-h.md#oh_canvas_transform)


### OH_Canvas_Transform()

```c
OH_Canvas_ErrorCode OH_Canvas_Transform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)
```

**Description**

Applies a 2D affine transformation matrix to a canvas.<br> The transformation follows the column vector convention, p' = M * p (matrix left-multiplying the point vector). This function updates the current transformation matrix M_old to M = M_old * M_new(right-multiplication accumulation). Since matrix multiplication acts on points from right to left, M_new is applied first, followed by M_old. When this function is called N times consecutively (with M1, M2, ..., MN passed in sequence), the final matrix is M1 * M2 * ... * MN, with MN applied first and M1 last.<br> Transformation matrix format (row-major order, with parameters filled in the following positions):

| scaleX shearX translateX |
| shearY scaleY translateY |
| 0 0 1 |

<br> Example 1 (scaling + translation): The existing translation is x+10, and the new scaling is 2. Therefore, the point where x=0 is finally located at 10 (scaling 0*2=0, then +10).<br> Example 2 (including shear): The existing translation is x+10, and the new shear is shearX=1. Therefore, the point where x=0 and y=1 is first sheared to (1,1) and then translated to (11,1). Shearing and scaling belong to the linear part of M_new and are applied at once within the same matrix. There is no sequence of "scaling before shearing."

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Transform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Transform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| float scaleX | [in] Horizontal scaling factor. |
| float shearX | [in] Horizontal shearing factor. |
| float shearY | [in] Vertical shearing factor. |
| float scaleY | [in] Vertical scaling factor. |
| float translateX | [in] Horizontal translation distance. |
| float translateY | [in] Vertical translation distance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_SetTransform()](capi-canvas-api-h.md#oh_canvas_settransform)
[OH_Canvas_Save()](capi-canvas-api-h.md#oh_canvas_save)
[OH_Canvas_Restore()](capi-canvas-api-h.md#oh_canvas_restore)


### OH_Canvas_SetTransform()

```c
OH_Canvas_ErrorCode OH_Canvas_SetTransform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)
```

**Description**

Resets the transformation matrix of a canvas.<br> Unlike **OH_Canvas_Transform**, this function completely resets the existing transformation, whereas **OH_Canvas_Transform** accumulates transformations.<br> Transformation matrix format (row-major order):

| scaleX shearX translateX |
| shearY scaleY translateY |
| 0 0 1 |

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetTransform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetTransform(uint32_t canvas, float scaleX, float shearX, float shearY, float scaleY, float translateX, float translateY)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| float scaleX | [in] Horizontal scaling factor. |
| float shearX | [in] Horizontal shearing factor. |
| float shearY | [in] Vertical shearing factor. |
| float scaleY | [in] Vertical scaling factor. |
| float translateX | [in] Horizontal translation distance. |
| float translateY | [in] Vertical translation distance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_Transform()](capi-canvas-api-h.md#oh_canvas_transform)
[OH_Canvas_Save()](capi-canvas-api-h.md#oh_canvas_save)
[OH_Canvas_Restore()](capi-canvas-api-h.md#oh_canvas_restore)


### OH_Canvas_SetFont()

```c
OH_Canvas_ErrorCode OH_Canvas_SetFont(uint32_t canvas, const char *fontName, uint32_t fontSize)
```

**Description**

Sets the font style for a canvas.<br> This function is used to configure the font for subsequent text rendering operations.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetFont(uint32_t canvas, const char *fontName, uint32_t fontSize)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetFont(uint32_t canvas, const char *fontName, uint32_t fontSize)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| const char \*fontName | [in] Font name. The font can be a system font or a custom font registered in the system. If this parameter is **NULL** or an empty string, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. The following system font names and corresponding languages are supported: - Simplified Chinese and traditional Chinese: HarmonyOSHans-Medium.ttf - English: HarmonyOSCondensed-Regular.ttf - Encoding: The string must be encoded in UTF-8. |
| uint32_t fontSize | [in] Font size, in pixels. The value ranges from 0 to 255. A value greater than 255 will be truncated to 255. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_FillText()](capi-canvas-api-h.md#oh_canvas_filltext)
[OH_Canvas_StrokeText()](capi-canvas-api-h.md#oh_canvas_stroketext)
[OH_Canvas_MeasureText()](capi-canvas-api-h.md#oh_canvas_measuretext)


### OH_Canvas_SetTextAlign()

```c
OH_Canvas_ErrorCode OH_Canvas_SetTextAlign(uint32_t canvas, OH_Canvas_TextAlign horizontalAlign, OH_Canvas_TextAlign verticalAlign)
```

**Description**

Sets the text alignment mode.<br> Sets the horizontal and vertical alignment modes for text rendering.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetTextAlign(uint32_t canvas, OH_Canvas_TextAlign horizontalAlign, OH_Canvas_TextAlign verticalAlign)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetTextAlign(uint32_t canvas, OH_Canvas_TextAlign horizontalAlign, OH_Canvas_TextAlign verticalAlign)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| [OH_Canvas_TextAlign](capi-canvas-api-h.md#oh_canvas_textalign) horizontalAlign | [in] Horizontal alignment mode. The value must be [OH_CANVAS_TEXT_ALIGN_LEFT](capi-canvas-api-h.md#oh_canvas_textalign), [OH_CANVAS_TEXT_ALIGN_CENTER](capi-canvas-api-h.md#oh_canvas_textalign), or [OH_CANVAS_TEXT_ALIGN_RIGHT](capi-canvas-api-h.md#oh_canvas_textalign). If other enumerated values are passed, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. The default mode is left alignment. |
| [OH_Canvas_TextAlign](capi-canvas-api-h.md#oh_canvas_textalign) verticalAlign | [in] Vertical alignment mode. The value must be [OH_CANVAS_TEXT_ALIGN_TOP](capi-canvas-api-h.md#oh_canvas_textalign), [OH_CANVAS_TEXT_ALIGN_CENTER](capi-canvas-api-h.md#oh_canvas_textalign), or [OH_CANVAS_TEXT_ALIGN_BOTTOM](capi-canvas-api-h.md#oh_canvas_textalign). If other enumerated values are passed, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. The default mode is top alignment. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_FillText()

```c
OH_Canvas_ErrorCode OH_Canvas_FillText(uint32_t canvas, const char *text, int16_t x, int16_t y)
```

**Description**

Renders the filled text at the specified canvas coordinates using the current font and fill style.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_FillText(uint32_t canvas, const char *text, int16_t x, int16_t y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_FillText(uint32_t canvas, const char *text, int16_t x, int16_t y)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| const char \*text | [in] Text content to be filled, which cannot be **NULL** or empty. - Length limit: The text string cannot exceed 4,096 bytes. Longer text will be truncated to 4,096 bytes. - Encoding: The string must be encoded in UTF-8. |
| int16_t x | [in] X coordinate of the upper left corner of the text, relative to the upper left corner of the canvas. |
| int16_t y | [in] Y coordinate of the upper left corner of the text, relative to the upper left corner of the canvas. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_SetFont()](capi-canvas-api-h.md#oh_canvas_setfont)
[OH_Canvas_StrokeText()](capi-canvas-api-h.md#oh_canvas_stroketext)


### OH_Canvas_StrokeText()

```c
OH_Canvas_ErrorCode OH_Canvas_StrokeText(uint32_t canvas, const char *text, int16_t x, int16_t y)
```

**Description**

Renders the stroked text at the specified canvas coordinates using the current font and stroke style.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeText(uint32_t canvas, const char *text, int16_t x, int16_t y)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_StrokeText(uint32_t canvas, const char *text, int16_t x, int16_t y)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| const char \*text | [in] Text content to be stroked, which cannot be **NULL** or empty. - Length limit: The text string cannot exceed 4,096 bytes. Longer text will be truncated to 4,096 bytes. - Encoding: The string must be encoded in UTF-8. |
| int16_t x | [in] X coordinate of the upper left corner of the text, relative to the upper left corner of the canvas. |
| int16_t y | [in] Y coordinate of the upper left corner of the text, relative to the upper left corner of the canvas. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_SetFont()](capi-canvas-api-h.md#oh_canvas_setfont)
[OH_Canvas_FillText()](capi-canvas-api-h.md#oh_canvas_filltext)


### OH_Canvas_MeasureText()

```c
OH_Canvas_TextSize OH_Canvas_MeasureText(uint32_t canvas, const char *text)
```

**Description**

Measures the text width and height.<br> Calculates the size of the specified text using the current font.

<!--Device-OH_Canvas_TextSize OH_Canvas_MeasureText(uint32_t canvas, const char *text)--><!--Device-OH_Canvas_TextSize OH_Canvas_MeasureText(uint32_t canvas, const char *text)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| const char \*text | [in] Text content to be measured, which cannot be **NULL** or empty. - Length limit: The length cannot exceed 4,096 bytes. Longer text will be truncated to 4,096 bytes. - Encoding: The string must be encoded in UTF-8. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_TextSize](capi-canvas-oh-canvas-textsize.md) | Measured text size, in pixels. If the parameters are invalid(for example, **canvas** is set to **0**, or **text** is set to **NULL** or is empty), the returned width/height is not specified, it must not be used. |

**Reference**:

[OH_Canvas_TextSize](capi-canvas-oh-canvas-textsize.md)


### OH_Canvas_LoadImagePath()

```c
OH_Canvas_ImageInfo *OH_Canvas_LoadImagePath(uint32_t canvas, const char *imagePath)
```

**Description**

Loads image data from a specified file path and automatically allocates the required memory space.<br> Read an image file and return an **OH_Canvas_ImageInfo** object. **OH_Canvas_ImageInfo** is an opaque type, and its internal layout is not exposed. Use the corresponding accessor APIs to obtain the image header information and pixel data.

<!--Device-OH_Canvas_ImageInfo *OH_Canvas_LoadImagePath(uint32_t canvas, const char *imagePath)--><!--Device-OH_Canvas_ImageInfo *OH_Canvas_LoadImagePath(uint32_t canvas, const char *imagePath)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Resource release**: [OH_Canvas_FreeImageData()](#oh_canvas_freeimagedata)

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| const char \*imagePath | [in] Image file path. The path can be an absolute path. The value cannot be **NULL**. - Length limit: A path longer than 4,096 characters will be truncated to 4,096 characters before being loaded. - Encoding: The string must be encoded in UTF-8. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ImageInfo \*](capi-canvas-oh-canvas-imageinfo.md) | If the operation is successful, the **OH_Canvas_ImageInfo** struct containing image data is returned. If the operation fails, **NULL** is returned. The returned struct belongs to the caller and must be released by calling **OH_Canvas_FreeImageData** with the same canvas. |

### OH_Canvas_DrawImage_Position()

```c
OH_Canvas_ErrorCode OH_Canvas_DrawImage_Position(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)
```

**Description**

Draws an image. Renders an image at the specified canvas coordinates using the original image size.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Position(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Position(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] Image to be drawn. The image must be valid and successfully loaded. It can be drawn only on the canvas where it is created, and cannot be shared across canvases. If this parameter is set to **NULL**, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. |
| int16_t dx | [in] Target X coordinate, relative to the upper left corner of the canvas. |
| int16_t dy | [in] Target Y coordinate, relative to the upper left corner of the canvas. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_DrawImage_Size()](capi-canvas-api-h.md#oh_canvas_drawimage_size)
[OH_Canvas_DrawImage_Area()](capi-canvas-api-h.md#oh_canvas_drawimage_area)


### OH_Canvas_DrawImage_Size()

```c
OH_Canvas_ErrorCode OH_Canvas_DrawImage_Size(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect dstRect)
```

**Description**

Renders an image at the specified canvas coordinates and scales the image to fit the target size.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Size(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect dstRect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Size(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect dstRect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] Image to be drawn. The image must be valid and successfully loaded. It can be drawn only on the canvas where it is created, and cannot be shared across canvases. If this parameter is set to **NULL**, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) dstRect | [in] Destination rectangle, which specifies the position and size. If the area exceeds the canvas boundary, the area will be cropped to the actual canvas size. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_DrawImage_Position()](capi-canvas-api-h.md#oh_canvas_drawimage_position)
[OH_Canvas_DrawImage_Area()](capi-canvas-api-h.md#oh_canvas_drawimage_area)


### OH_Canvas_DrawImage_Area()

```c
OH_Canvas_ErrorCode OH_Canvas_DrawImage_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect srcRect, OH_Canvas_Rect dstRect)
```

**Description**

Renders a specified rectangular area of an image in the specified canvas rendering area. The image area is scaled to fit the target size.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect srcRect, OH_Canvas_Rect dstRect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_DrawImage_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, OH_Canvas_Rect srcRect, OH_Canvas_Rect dstRect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] Image to be drawn. The image must be valid and successfully loaded. It can be drawn only on the canvas where it is created, and cannot be shared across canvases. If this parameter is set to **NULL**, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) srcRect | [in] Source rectangle, which specifies the image area to be drawn. If the area exceeds the image boundary, the area will be cropped to the actual image size. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) dstRect | [in] Destination rectangle, which specifies the position and size of the canvas. If the area exceeds the canvas boundary, the area will be cropped to the actual canvas size. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_DrawImage_Position()](capi-canvas-api-h.md#oh_canvas_drawimage_position)
[OH_Canvas_DrawImage_Size()](capi-canvas-api-h.md#oh_canvas_drawimage_size)


### OH_Canvas_CreateImageData()

```c
OH_Canvas_ImageInfo *OH_Canvas_CreateImageData(uint32_t canvas, uint16_t width, uint16_t height)
```

**Description**

Creates image data.<br> Allocates a new image data buffer with the specified size. The image data is initialized to transparent black.

<!--Device-OH_Canvas_ImageInfo *OH_Canvas_CreateImageData(uint32_t canvas, uint16_t width, uint16_t height)--><!--Device-OH_Canvas_ImageInfo *OH_Canvas_CreateImageData(uint32_t canvas, uint16_t width, uint16_t height)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Resource release**: [OH_Canvas_FreeImageData()](#oh_canvas_freeimagedata)

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| uint16_t width | [in] Image width, in pixels. The recommended value range is 1 to 600. Values outside this range may cause memory allocation failures. |
| uint16_t height | [in] Image height, in pixels. The recommended value range is 1 to 600. Values outside this range may cause memory allocation failures. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ImageInfo \*](capi-canvas-oh-canvas-imageinfo.md) | If the operation is successful, the **OH_Canvas_ImageInfo** struct containing image data is returned. If the operation fails, **NULL** is returned, for example, when the memory is insufficient or the canvas is invalid. |

### OH_Canvas_FreeImageData()

```c
OH_Canvas_ErrorCode OH_Canvas_FreeImageData(uint32_t canvas, OH_Canvas_ImageInfo *image)
```

**Description**

Releases image data.<br> After this function is called, the **OH_Canvas_ImageInfo** struct should no longer be used.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_FreeImageData(uint32_t canvas, OH_Canvas_ImageInfo *image)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_FreeImageData(uint32_t canvas, OH_Canvas_ImageInfo *image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. It must be the same canvas used to obtain the image. Do not use a different canvas to release the image. |
| [OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] Image data to be released. If this parameter is set to **NULL**, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_CreateImageData()](capi-canvas-api-h.md#oh_canvas_createimagedata)


### OH_Canvas_GetImageData()

```c
OH_Canvas_ImageInfo *OH_Canvas_GetImageData(uint32_t canvas, OH_Canvas_Rect srcRect)
```

**Description**

Obtains image data from a canvas.<br> Copy the pixel data of a specified canvas area to an image data object. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ImageInfo *OH_Canvas_GetImageData(uint32_t canvas, OH_Canvas_Rect srcRect)--><!--Device-OH_Canvas_ImageInfo *OH_Canvas_GetImageData(uint32_t canvas, OH_Canvas_Rect srcRect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Resource release**: [OH_Canvas_FreeImageData()](#oh_canvas_freeimagedata)

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) srcRect | [in] Source rectangle, which specifies the canvas area to be read. If the area exceeds the canvas boundary, the area will be cropped to the actual canvas size. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ImageInfo \*](capi-canvas-oh-canvas-imageinfo.md) | If the operation is successful, the **OH_Canvas_ImageInfo** struct containing the image data is returned. If the operation fails, **NULL** is returned. The image size is limited by **srcRect**. |

**Reference**:

[OH_Canvas_PutImageData()](capi-canvas-api-h.md#oh_canvas_putimagedata)


### OH_Canvas_PutImageData()

```c
OH_Canvas_ErrorCode OH_Canvas_PutImageData(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)
```

**Description**

Places the image data at the specified canvas coordinates and renders the canvas.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_PutImageData(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_PutImageData(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] Data of the image to be drawn. The image must be valid and successfully loaded. If this parameter is set to **NULL**, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |
| int16_t dx | [in] Target X coordinate, relative to the upper left corner of the canvas. |
| int16_t dy | [in] Target Y coordinate, relative to the upper left corner of the canvas. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_GetImageData()](capi-canvas-api-h.md#oh_canvas_getimagedata)
[OH_Canvas_PutImageData_Area()](capi-canvas-api-h.md#oh_canvas_putimagedata_area)


### OH_Canvas_PutImageData_Area()

```c
OH_Canvas_ErrorCode OH_Canvas_PutImageData_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy, OH_Canvas_Rect srcRect)
```

**Description**

Places the data of a specified area in the image at the specified canvas coordinates and renders the canvas.<br> The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_PutImageData_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy, OH_Canvas_Rect srcRect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_PutImageData_Area(uint32_t canvas, const OH_Canvas_ImageInfo *image, int16_t dx, int16_t dy, OH_Canvas_Rect srcRect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| [const OH_Canvas_ImageInfo](capi-canvas-oh-canvas-imageinfo.md) \*image | [in] Data of the image to be drawn. The image must be valid and successfully loaded. If this parameter is set to **NULL**, the function returns **OH_CANVAS_ERROR_INVALID_PARAM**. |
| int16_t dx | [in] Target X coordinate, relative to the upper left corner of the canvas. |
| int16_t dy | [in] Target Y coordinate, relative to the upper left corner of the canvas. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) srcRect | [in] Source rectangle, which specifies the image area to be drawn. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_PutImageData()](capi-canvas-api-h.md#oh_canvas_putimagedata)
[OH_Canvas_GetImageData()](capi-canvas-api-h.md#oh_canvas_getimagedata)


### OH_Canvas_ClipRect()

```c
OH_Canvas_ErrorCode OH_Canvas_ClipRect(uint32_t canvas, OH_Canvas_Rect rect)
```

**Description**

Crops a rectangular area on the canvas.<br> Set the cropping area to a specified rectangle. Only the pixels within the cropping area are affected by subsequent drawing operations. If a cropping area already exists, it will be replaced with the new area. If the area exceeds the canvas boundary, it will be cropped to the actual canvas size. The coordinate origin is located at the upper left corner of the canvas, the positive X axis points rightward, and the positive Y axis points downward.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_ClipRect(uint32_t canvas, OH_Canvas_Rect rect)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_ClipRect(uint32_t canvas, OH_Canvas_Rect rect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle, the value of which cannot be **0**. |
| [OH_Canvas_Rect](capi-canvas-oh-canvas-rect.md) rect | [in] Rectangle struct that contains the coordinates and size of the cropping area. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_Save()](capi-canvas-api-h.md#oh_canvas_save)
[OH_Canvas_Restore()](capi-canvas-api-h.md#oh_canvas_restore)


### OH_Canvas_SetGlobalAlpha()

```c
OH_Canvas_ErrorCode OH_Canvas_SetGlobalAlpha(uint32_t canvas, uint8_t alpha)
```

**Description**

Sets the global opacity.<br> This function sets the global opacity for all subsequent drawing operations.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetGlobalAlpha(uint32_t canvas, uint8_t alpha)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetGlobalAlpha(uint32_t canvas, uint8_t alpha)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| uint8_t alpha | [in] Opacity value, ranging from 0 (completely transparent) to 255 (completely opaque). The default value is **255**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

### OH_Canvas_SetGlobalCompositeOperation()

```c
OH_Canvas_ErrorCode OH_Canvas_SetGlobalCompositeOperation(uint32_t canvas, OH_Canvas_BlendType operation)
```

**Description**

Sets the global blending operation.<br> Sets the blend mode for image compositing on the canvas. The blend mode determines how the newly drawn image (source) is combined with the existing image (destination).

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetGlobalCompositeOperation(uint32_t canvas, OH_Canvas_BlendType operation)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetGlobalCompositeOperation(uint32_t canvas, OH_Canvas_BlendType operation)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| [OH_Canvas_BlendType](capi-canvas-api-h.md#oh_canvas_blendtype) operation | [in] Enumerated value of the blending operation. The default value is **OH_CANVAS_BLEND_TYPE_SRC_OVER**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_BlendType](capi-canvas-api-h.md#oh_canvas_blendtype)


### OH_Canvas_SetWidth()

```c
OH_Canvas_ErrorCode OH_Canvas_SetWidth(uint32_t canvas, uint32_t width)
```

**Description**

Sets the canvas width.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetWidth(uint32_t canvas, uint32_t width)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetWidth(uint32_t canvas, uint32_t width)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| uint32_t width | [in] Canvas width, in pixels. The recommended value range is 1 to 600. Values beyond this range will not be verified. They may cause memory allocation failure or undefined behavior in subsequent drawing operations. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. If the value of **width** is beyond the recommended range, the behavior is undefined. |

**Reference**:

[OH_Canvas_GetWidth()](capi-canvas-api-h.md#oh_canvas_getwidth)
[OH_Canvas_SetHeight()](capi-canvas-api-h.md#oh_canvas_setheight)


### OH_Canvas_GetWidth()

```c
uint32_t OH_Canvas_GetWidth(uint32_t canvas)
```

**Description**

Obtains the canvas width.<br> Returns the current width of the canvas rendering surface.

<!--Device-uint32_t OH_Canvas_GetWidth(uint32_t canvas)--><!--Device-uint32_t OH_Canvas_GetWidth(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Canvas width, in pixels. The value **0** is a valid width. The caller must ensure that the value of **canvas** is valid. If **canvas** is set to **0** or is invalid, the behavior is undefined, and the return value must not be used. |

**Reference**:

[OH_Canvas_SetWidth()](capi-canvas-api-h.md#oh_canvas_setwidth)


### OH_Canvas_SetHeight()

```c
OH_Canvas_ErrorCode OH_Canvas_SetHeight(uint32_t canvas, uint32_t height)
```

**Description**

Sets the canvas height.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_SetHeight(uint32_t canvas, uint32_t height)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_SetHeight(uint32_t canvas, uint32_t height)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |
| uint32_t height | [in] Canvas height, in pixels. The recommended value range is 1 to 600. Values beyond this range will not be verified. They may cause memory allocation failure or undefined behavior in subsequent drawing operations. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. If the value of **height** is beyond the recommended range, the behavior is undefined. |

**Reference**:

[OH_Canvas_GetHeight()](capi-canvas-api-h.md#oh_canvas_getheight)
[OH_Canvas_SetWidth()](capi-canvas-api-h.md#oh_canvas_setwidth)


### OH_Canvas_GetHeight()

```c
uint32_t OH_Canvas_GetHeight(uint32_t canvas)
```

**Description**

Obtains the canvas height.<br> Returns the current height of the canvas rendering surface.

<!--Device-uint32_t OH_Canvas_GetHeight(uint32_t canvas)--><!--Device-uint32_t OH_Canvas_GetHeight(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Canvas height, in pixels. The value **0** is a valid height. The caller must ensure that the value of **canvas** is valid. If **canvas** is set to **0** or is invalid, the behavior is undefined, and the return value must not be used. |

**Reference**:

[OH_Canvas_SetHeight()](capi-canvas-api-h.md#oh_canvas_setheight)


### OH_Canvas_Save()

```c
OH_Canvas_ErrorCode OH_Canvas_Save(uint32_t canvas)
```

**Description**

Saves the current canvas state.<br> The state includes the transformation matrix, cropping region, and style settings. Use **OH_Canvas_Restore** to restore the saved state. Each **OH_Canvas_Save** must be paired with the corresponding **OH_Canvas_Restore**. The state stack dynamically increases and has no fixed depth limit. Number of save times is limited only by the available memory.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Save(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Save(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_Restore()](capi-canvas-api-h.md#oh_canvas_restore)


### OH_Canvas_Restore()

```c
OH_Canvas_ErrorCode OH_Canvas_Restore(uint32_t canvas)
```

**Description**

Restores the previously saved canvas state.<br> Restores the canvas state saved by the latest unmatched call to **OH_Canvas_Save**. Each **OH_Canvas_Save** must be paired with the corresponding **OH_Canvas_Restore**. Calling **OH_Canvas_Restore** without a matching **OH_Canvas_Save** will have no effect. The restored state includes the transformation matrix, cropping region, and style settings.

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Restore(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Restore(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |

**Reference**:

[OH_Canvas_Save()](capi-canvas-api-h.md#oh_canvas_save)


### OH_Canvas_Clear()

```c
OH_Canvas_ErrorCode OH_Canvas_Clear(uint32_t canvas)
```

**Description**

Clears the canvas content.<br> Resets the entire canvas to the background color. All drawing content will be removed. This operation does not clear the saved canvas state (such as the transformation matrix, cropping region, and style settings).

<!--Device-OH_Canvas_ErrorCode OH_Canvas_Clear(uint32_t canvas)--><!--Device-OH_Canvas_ErrorCode OH_Canvas_Clear(uint32_t canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t canvas | [in] Canvas handle. The value cannot be **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Canvas_ErrorCode](capi-canvas-api-h.md#oh_canvas_errorcode) | Result code. When the operation is successful, **OH_CANVAS_SUCCESS** is returned. When the parameter is invalid, **OH_CANVAS_ERROR_INVALID_PARAM** is returned. |


