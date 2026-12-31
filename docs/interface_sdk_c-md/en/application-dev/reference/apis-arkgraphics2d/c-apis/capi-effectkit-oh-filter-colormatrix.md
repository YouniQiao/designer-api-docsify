# OH_Filter_ColorMatrix

```c
typedef struct OH_Filter_ColorMatrix {...} OH_Filter_ColorMatrixParams
```

## Overview

Defines a 4x5 matrix for creating a filter effect, with elements of floating-point numbers.<br> **Usage scenarios**:<br>

- Filter processing in image editing apps (such as vintage, black and white, warm tone, and other effects)<br>
- Real-time filter effects in video apps<br>
- Beautification and color adjustment features in camera apps<br>
- Image processing scenarios that require custom color transformation effects<br> The color matrix structure is as follows: <br>| R' | | a00 a01 a02 a03 a04 | | R | <br>| G' | = | a10 a11 a12 a13 a14 || G | <br>| B' | | a20 a21 a22 a23 a24 | | B | <br>| A' | | a30 a31 a32 a33 a34 | | A | <br> | 1 |<br> The four rows of the matrix correspond to the output color channels R (red), G (green), B (blue), and A (alpha) in sequence; the first four columns correspond to the transformation coefficients of the input color channels R, G, B, and A in sequence, and the fifth column is the constant offset value.

<!--Device-struct OH_Filter_ColorMatrix {...}--><!--Device-struct OH_Filter_ColorMatrix {...}-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 12

**Related module**: [effectKit](capi-arkgraphics2d-effectkit.md)

**Header file**: [effect_types.h](capi-effect-types-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| float val[20] | Custom color matrix used to implement image color transformation effects. The array contains 20 float elements, stored in row-major order, forming a 4x5 matrix. The first 4 columns correspond to the transformation coefficients of the R, G, B, and A channels, and the 5th column is the constant offset value. It is recommended that the element values be within [-1, 1]. Values outside this range may cause color values to overflow or produce unexpected effects.<br>**Since**: 12<br><!--Device-float val[20]--><!--Device-float val[20]-End--> |


