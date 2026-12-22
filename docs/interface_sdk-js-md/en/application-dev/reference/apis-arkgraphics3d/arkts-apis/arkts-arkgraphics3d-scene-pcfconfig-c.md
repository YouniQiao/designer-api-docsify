# PCFConfig

```TypeScript
export declare class PCFConfig extends SoftShadowConfig
```

Defines the PCF (Percentage-Closer Filtering) soft shadow configuration class, which inherits from [SoftShadowConfig](arkts-arkgraphics3d-scene-softshadowconfig-c.md).

**Inheritance/Implementation:** PCFConfig extends [SoftShadowConfig](arkts-arkgraphics3d-scene-softshadowconfig-c.md)

**Since:** 26.0.0

<!--Device-unnamed-export declare class PCFConfig extends SoftShadowConfig--><!--Device-unnamed-export declare class PCFConfig extends SoftShadowConfig-End-->

**System capability:** SystemCapability.ArkUi.Graphics3D

## shadowSampleCount

```TypeScript
get shadowSampleCount(): number | undefined
```

Number of samples, which determines how many times the shadow map is sampled per pixel. A larger number produces higher shadow quality but incurs greater performance overhead. The default value is 16. Value range: 0 to 64. <br>- A value beyond this range is automatically clamped to the nearest valid boundary value (for example, 65 is processed as 64). <br>- If this parameter is set to 0, PCF sampling is not performed and no shadow effect is produced. <br>- If this parameter is set to undefined, the default value 16 is restored for rendering.

**Type:** number

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PCFConfig-get shadowSampleCount(): int | undefined--><!--Device-PCFConfig-get shadowSampleCount(): int | undefined-End-->

**System capability:** SystemCapability.ArkUi.Graphics3D

```TypeScript
set shadowSampleCount(value: number | undefined)
```

Number of samples, which determines how many times the shadow map is sampled per pixel. A larger number produces higher shadow quality but incurs greater performance overhead. The default value is 16. Value range: 0 to 64. <br>- A value beyond this range is automatically clamped to the nearest valid boundary value (for example, 65 is processed as 64). <br>- If this parameter is set to 0, PCF sampling is not performed and no shadow effect is produced. <br>- If this parameter is set to undefined, the default value 16 is restored for rendering.

**Type:** number

**Default:** 16

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PCFConfig-set shadowSampleCount(value: int | undefined)--><!--Device-PCFConfig-set shadowSampleCount(value: int | undefined)-End-->

**System capability:** SystemCapability.ArkUi.Graphics3D

## shadowSampleRadius

```TypeScript
get shadowSampleRadius(): number | undefined
```

Sampling radius, which determines the blur range of the shadow edge. A larger radius produces a softer shadow edge. An excessively large sampling radius causes the shadow to be overly blurred and lose its shape characteristics. The default value is 5.0. Value range: &gt;= 0. <br>- If this parameter is set to 0, PCF sampling is not performed and no shadow effect is produced. <br>- If this parameter is set to undefined, the default value 5.0 is restored for rendering.

**Type:** number

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PCFConfig-get shadowSampleRadius(): double | undefined--><!--Device-PCFConfig-get shadowSampleRadius(): double | undefined-End-->

**System capability:** SystemCapability.ArkUi.Graphics3D

```TypeScript
set shadowSampleRadius(value: number | undefined)
```

Sampling radius, which determines the blur range of the shadow edge. A larger radius produces a softer shadow edge. An excessively large sampling radius causes the shadow to be overly blurred and lose its shape characteristics. The default value is 5.0. Value range: &gt;= 0. <br>- If this parameter is set to 0, PCF sampling is not performed and no shadow effect is produced. <br>- If this parameter is set to undefined, the default value 5.0 is restored for rendering.

**Type:** number

**Default:** 5.0

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-PCFConfig-set shadowSampleRadius(value: double | undefined)--><!--Device-PCFConfig-set shadowSampleRadius(value: double | undefined)-End-->

**System capability:** SystemCapability.ArkUi.Graphics3D
