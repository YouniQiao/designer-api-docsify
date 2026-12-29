# XComponentExtraFlag（系统接口）

```TypeScript
declare enum XComponentExtraFlag
```

XComponent额外标志的枚举定义。

**起始版本：** 26.1.0

<!--Device-unnamed-declare enum XComponentExtraFlag--><!--Device-unnamed-declare enum XComponentExtraFlag-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。

## ENABLE_SOLID_COLOR

```TypeScript
ENABLE_SOLID_COLOR = 0x01
```

纯色图层标志。开启该标志后，系统侧会为XComponent创建纯色图层。纯色图层的尺寸与XComponent尺寸一致，颜色由backgroundColor属性决定，默认为黑色。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-XComponentExtraFlag-ENABLE_SOLID_COLOR = 0x01--><!--Device-XComponentExtraFlag-ENABLE_SOLID_COLOR = 0x01-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。
