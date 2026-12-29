# SceneTypes

本模块提供ArkGraphics 3D中常用的数据类型。



## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [CubeGeometry](arkts-arkgraphics3d-scenetypes-cubegeometry-c.md) | 立方体几何类型，继承自[GeometryDefinition](arkts-arkgraphics3d-scenetypes-geometrydefinition-c.md)。 |
| [CustomGeometry](arkts-arkgraphics3d-scenetypes-customgeometry-c.md) | 自定义几何类型，继承自[GeometryDefinition](arkts-arkgraphics3d-scenetypes-geometrydefinition-c.md)。 |
| [CylinderGeometry](arkts-arkgraphics3d-scenetypes-cylindergeometry-c.md) | 圆柱体几何类型，继承自[GeometryDefinition](arkts-arkgraphics3d-scenetypes-geometrydefinition-c.md)。 |
| [GeometryDefinition](arkts-arkgraphics3d-scenetypes-geometrydefinition-c.md) | 几何类型定义抽象类，用于解释特定几何类型的属性。 |
| [PlaneGeometry](arkts-arkgraphics3d-scenetypes-planegeometry-c.md) | 平面几何类型，继承自[GeometryDefinition](arkts-arkgraphics3d-scenetypes-geometrydefinition-c.md)。 |
| [SphereGeometry](arkts-arkgraphics3d-scenetypes-spheregeometry-c.md) | 球体几何类型，继承自[GeometryDefinition](arkts-arkgraphics3d-scenetypes-geometrydefinition-c.md)。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [Aabb](arkts-arkgraphics3d-scenetypes-aabb-i.md) | 轴对齐边界盒，主要用于判断空间中的物体是否重叠。 |
| [Color](arkts-arkgraphics3d-scenetypes-color-i.md) | 用于表示RGBA格式的颜色，包含四个分量，依次为红色、绿色、蓝色和透明度。 |
| [Mat4x4](arkts-arkgraphics3d-scenetypes-mat4x4-i.md) | 4x4矩阵类型，可用于坐标变换。 |
| [Quaternion](arkts-arkgraphics3d-scenetypes-quaternion-i.md) | 用于表示三维空间中旋转的四元数，形式为q = w + xi + yj + zk。与欧拉角相比，四元数在数值稳定性和避免万向节锁方面具有优势。<br>表示旋转时需使用单位四元数，即各分量满足x²+y²+z²+w²=1。默认表示无旋转的四元数为(0, 0, 0, 1)。 |
| [Rect](arkts-arkgraphics3d-scenetypes-rect-i.md) | 用于表示平面中的矩形。 |
| [Vec2](arkts-arkgraphics3d-scenetypes-vec2-i.md) | 二维向量，由x和y两个分量组成，可用于表示二维空间中的点、方向或纹理坐标。<br>该类型不带固定的坐标系、原点和单位，各分量的具体含义由使用该类型的接口决定。例如作为纹理坐标（UV）使用时，x、y分别对应U、V方向；作为屏幕坐标使用时，原点及方向以对应接口的说明为准。 |
| [Vec3](arkts-arkgraphics3d-scenetypes-vec3-i.md) | 三维向量，由x、y和z三个分量组成，可用于表示三维空间中的点、方向或缩放。<br>坐标系采用右手坐标系，Y轴向上。作为位置使用时，单位为世界坐标系下的场景单位（比如cm、m、km等）；作为方向或缩放使用时，各分量为无量纲值。 |
| [Vec4](arkts-arkgraphics3d-scenetypes-vec4-i.md) | 四维向量，由x、y、z和w四个分量组成，可用于表示齐次坐标、RGBA颜色等需要四个分量的数据。<br>x、y、z分别为三个坐标轴方向的分量，w不是坐标轴分量，其含义取决于使用场景：作为齐次坐标使用时为齐次因子，作为RGBA颜色使用时为透明度（alpha）分量，其他场景以具体接口说明为准。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [Position3](arkts-arkgraphics3d-position3-t.md) | 用于表示3维空间中物体的位置。类型为三维向量，单位为世界坐标系下的场景单位（比如cm、m、km等），可取任意值。 |
| [Rotation3](arkts-arkgraphics3d-rotation3-t.md) | 用于表示3维空间中物体的旋转。类型为三维向量，单位为弧度（rad），可取任意值。三个分量依次表示绕X、Y、Z轴的旋转角，正值方向遵循右手定则。 |
| [Scale3](arkts-arkgraphics3d-scale3-t.md) | 用于表示3维空间中物体的缩放。类型为三维向量，可取任意值。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [GeometryType](arkts-arkgraphics3d-scenetypes-geometrytype-e.md) | 几何类型枚举，用于指定不同的几何类型。 |
| [PrimitiveTopology](arkts-arkgraphics3d-scenetypes-primitivetopology-e.md) | 图元拓扑枚举，在顶点处理过程中，指定顶点的不同处理方式。 |
| [RenderingPipelineType](arkts-arkgraphics3d-scenetypes-renderingpipelinetype-e.md) | 渲染管线类型枚举。 |
| [ShadowAlgorithmType](arkts-arkgraphics3d-scenetypes-shadowalgorithmtype-e.md) | 阴影算法的枚举类型。 |
