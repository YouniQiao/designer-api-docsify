# Vec2

```TypeScript
export interface Vec2
```

二维向量，由x和y两个分量组成，可用于表示二维空间中的点、方向或纹理坐标。<br>该类型不带固定的坐标系、原点和单位，各分量的具体含义由使用该类型的接口决定。例如作为纹理坐标（UV）使用时，x、y分别对应U、V方向；作为屏幕坐标使用时，原点及方向以对应接口的说明为准。

**起始版本：** 12

<!--Device-unnamed-export interface Vec2--><!--Device-unnamed-export interface Vec2-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## x

```TypeScript
x: number
```

向量在X轴方向的分量，取值范围为实数，具体含义取决于使用该类型的接口。

**类型：** number

**起始版本：** 12

<!--Device-Vec2-x: double--><!--Device-Vec2-x: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## y

```TypeScript
y: number
```

向量在Y轴方向的分量，取值范围为实数，具体含义取决于使用该类型的接口。

**类型：** number

**起始版本：** 12

<!--Device-Vec2-y: double--><!--Device-Vec2-y: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D
