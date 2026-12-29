# MaterialProperty

```TypeScript
export interface MaterialProperty
```

材质属性接口，用于定义材质所使用的纹理、属性因子及纹理采样器信息。

**起始版本：** 20

<!--Device-unnamed-export interface MaterialProperty--><!--Device-unnamed-export interface MaterialProperty-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## factor

```TypeScript
factor: Vec4
```

基于物理渲染（PBR）属性因子，各分量的含义随该属性在材质中的用途不同而不同，具体见下表。<br>factor各分量的含义与默认值如下表所示，各属性名与[MetallicRoughnessMaterial](arkts-arkgraphics3d-sceneresources-metallicroughnessmaterial-i.md)中的属性一致。<br>

| 属性名 | 分量含义 | 默认值 | 
| ---- | ---- | ---- | 
| baseColor | x、y、z为RGB颜色分量，w为透明度（alpha）分量，取值范围均为[0, 1]。 | (1, 1, 1, 1) | 
| normal | x为法线贴图的缩放系数，y、z、w未使用。 | (1, 0, 0, 0) | 
| material | y为粗糙度，z为金属度，w为反射度，x未使用，取值范围均为[0, 1]。 | (0, 1, 1, 0.04) | 
| emissive | x、y、z为自发光颜色的RGB分量，w为自发光强度，最终自发光颜色为RGB分量乘以w。 | (0, 0, 0, 1) | 
| ambientOcclusion | x为环境光遮蔽强度，y、z、w未使用。 | (1, 0, 0, 0) | 
| clearCoat | x为透明图层强度，y、z、w未使用。 | (0, 0, 0, 0) | 
| clearCoatRoughness | y为透明图层粗糙度，x、z、w未使用。 | (0, 0, 0, 0) | 
| clearCoatNormal | x为透明图层法线贴图的缩放系数，y、z、w未使用。 | (1, 0, 0, 0) | 
| sheen | x、y、z为光泽颜色的RGB分量，w为光泽粗糙度。 | (0, 0, 0, 0) | 
| specular | x、y、z为高光颜色的RGB分量，w为高光强度。 | (1, 1, 1, 1) |

**类型：** [Vec4](arkts-arkgraphics3d-scenetypes-vec4-i.md)

**起始版本：** 20

<!--Device-MaterialProperty-factor: Vec4--><!--Device-MaterialProperty-factor: Vec4-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## image

```TypeScript
image: Image | null
```

基于物理渲染（PBR）属性纹理贴图，用于表达材质的纹理信息。

**类型：** [Image](arkts-arkgraphics3d-sceneresources-image-i.md) &#124; null

**起始版本：** 20

<!--Device-MaterialProperty-image: Image | null--><!--Device-MaterialProperty-image: Image | null-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## sampler

```TypeScript
sampler?: Sampler
```

纹理贴图采样器，默认使用放大、缩小和mipmap过滤模式为线性过滤（LINEAR），纹理贴图U、V方向的寻址模式为重复（REPEAT）。

**类型：** [Sampler](arkts-arkgraphics3d-sceneresources-sampler-i.md)

**起始版本：** 20

<!--Device-MaterialProperty-sampler?: Sampler--><!--Device-MaterialProperty-sampler?: Sampler-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D
