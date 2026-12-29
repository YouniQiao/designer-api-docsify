# Quaternion

```TypeScript
export interface Quaternion
```

用于表示三维空间中旋转的四元数，形式为q = w + xi + yj + zk。与欧拉角相比，四元数在数值稳定性和避免万向节锁方面具有优势。<br>表示旋转时需使用单位四元数，即各分量满足x²+y²+z²+w²=1。默认表示无旋转的四元数为(0, 0, 0, 1)。

**起始版本：** 12

<!--Device-unnamed-export interface Quaternion--><!--Device-unnamed-export interface Quaternion-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## w

```TypeScript
w: number
```

四元数实部，取值范围为实数。

**类型：** number

**起始版本：** 12

<!--Device-Quaternion-w: double--><!--Device-Quaternion-w: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## x

```TypeScript
x: number
```

四元数虚部i的系数，取值范围为实数。

**类型：** number

**起始版本：** 12

<!--Device-Quaternion-x: double--><!--Device-Quaternion-x: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## y

```TypeScript
y: number
```

四元数虚部j的系数，取值范围为实数。

**类型：** number

**起始版本：** 12

<!--Device-Quaternion-y: double--><!--Device-Quaternion-y: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## z

```TypeScript
z: number
```

四元数虚部k的系数，取值范围为实数。

**类型：** number

**起始版本：** 12

<!--Device-Quaternion-z: double--><!--Device-Quaternion-z: double-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D
