# Vec4

```TypeScript
export interface Vec4
```

四维向量，由x、y、z和w四个分量组成，可用于表示齐次坐标、RGBA颜色等需要四个分量的数据。<br>x、y、z分别为三个坐标轴方向的分量，w不是坐标轴分量，其含义取决于使用场景：作为齐次坐标使用时为齐次因子，作为RGBA颜色使用时为透明度（alpha）分量，其他场景以具体接口说明为准。

**起始版本：** 12

<!--Device-unnamed-export interface Vec4--><!--Device-unnamed-export interface Vec4-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## w

```TypeScript
w: number
```

第四个分量，不是坐标轴分量，含义取决于使用场景（如齐次坐标的齐次因子、RGBA颜色的透明度分量），取值范围为实数。

**类型：** number

**起始版本：** 12

<!--Device-Vec4-w: double--><!--Device-Vec4-w: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## x

```TypeScript
x: number
```

向量在X轴方向的分量，取值范围为实数。

**类型：** number

**起始版本：** 12

<!--Device-Vec4-x: double--><!--Device-Vec4-x: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## y

```TypeScript
y: number
```

向量在Y轴方向的分量，取值范围为实数。

**类型：** number

**起始版本：** 12

<!--Device-Vec4-y: double--><!--Device-Vec4-y: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## z

```TypeScript
z: number
```

向量在Z轴方向的分量，取值范围为实数。

**类型：** number

**起始版本：** 12

<!--Device-Vec4-z: double--><!--Device-Vec4-z: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D
