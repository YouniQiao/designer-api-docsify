# Shader

```TypeScript
export interface Shader extends SceneResource
```

着色器，继承自[SceneResource](arkts-arkgraphics3d-sceneresources-sceneresource-i.md)。

**继承/实现关系：** Shader extends [SceneResource](arkts-arkgraphics3d-sceneresources-sceneresource-i.md)

**起始版本：** 12

<!--Device-unnamed-export interface Shader extends SceneResource--><!--Device-unnamed-export interface Shader extends SceneResource-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## setShaderInputs

```TypeScript
setShaderInputs(inputs: Record<string, number | Vec2 | Vec3 | Vec4 | Image>): void
```

设置Shader的输入，该接口性能优于直接设置inputs属性。

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-Shader-setShaderInputs(inputs: Record<string, double | Vec2 | Vec3 | Vec4 | Image>): void--><!--Device-Shader-setShaderInputs(inputs: Record<string, double | Vec2 | Vec3 | Vec4 | Image>): void-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inputs | Record&lt;string, number &#124; [Vec2](arkts-arkgraphics3d-scenetypes-vec2-i.md) &#124; [Vec3](arkts-arkgraphics3d-scenetypes-vec3-i.md) &#124; [Vec4](arkts-arkgraphics3d-scenetypes-vec4-i.md) &#124; [Image](arkts-arkgraphics3d-sceneresources-image-i.md)&gt; | 是 | 一个字符串到值的映射，用于设置着色器输入。number、Vec2、Vec3、Vec4类型的值对应着色器文件中[`customProperties`](../../../graphics3d/arkgraphics3D-shader-resource.md#customproperties)声明的自定义属性，键需与该属性的[`name`](../../../graphics3d/arkgraphics3D-shader-resource.md#name)一致；number对应float，Vec2、Vec3、Vec4分别对应vec2、vec3、vec4。Image类型的值用于设置纹理，键需为纹理槽名称与`_Image`组合的字符串（如`BASE_COLOR_Image`）。键与声明不一致时该输入将被忽略；类型不匹配时该输入不生效并输出警告日志。自定义属性的类型取值详见[.shader资源文件格式要求](../../../graphics3d/arkgraphics3D-shader-resource.md)。 |

**示例**

```TypeScript
import { Image, MaterialType, Scene, SceneResourceFactory, Shader, ShaderMaterial } from '@kit.ArkGraphics3D';

function setinputs(): void {
  // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
  let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
  scene.then(async (result: Scene) => {
    if (result) {
      let rf : SceneResourceFactory | null = await result.getResourceFactory();
      if (!rf) {
        return;
      }
      // 创建材质和shader
      let material: ShaderMaterial | null = await rf.createMaterial({name: "CustomMaterial"}, MaterialType.SHADER);
      let shader : Shader | null = await rf.createShader(
        {name: "CustomShader", uri: $rawfile("shaders/custom_shader/custom_material_sample.shader")});
      if (!material || !shader) {
        return;
      }
      // 加载纹理资源
      let image : Image | null = await rf.createImage({name: "envImg", uri: $rawfile("custom_image.jpg")});
      if (!image) {
        return;
      }
      // 设置材质的着色器
      material.colorShader = shader;
      // 设置shader输入
      material.colorShader.setShaderInputs({
        "uTime": 1.0,
        "uVelocity": {x: 1.0, y: 1.0, z:-1.0, w:-1.0},
        "uTexture": image
      });
    }
  });
}
```

## inputs

```TypeScript
readonly inputs: Record<string, number | Vec2 | Vec3 | Vec4 | Image>
```

着色器输入。键为着色器文件中自定义属性的名称或纹理槽名称，值为要设置的输入数据。具体类型对应关系及约束见[setShaderInputs()](#setshaderinputs)的inputs参数说明。

**类型：** Record&lt;string, number &#124; [Vec2](arkts-arkgraphics3d-scenetypes-vec2-i.md) &#124; [Vec3](arkts-arkgraphics3d-scenetypes-vec3-i.md) &#124; [Vec4](arkts-arkgraphics3d-scenetypes-vec4-i.md) &#124; [Image](arkts-arkgraphics3d-sceneresources-image-i.md)&gt;

**起始版本：** 12

<!--Device-Shader-readonly inputs: Record<string, double | Vec2 | Vec3 | Vec4 | Image>--><!--Device-Shader-readonly inputs: Record<string, double | Vec2 | Vec3 | Vec4 | Image>-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D
