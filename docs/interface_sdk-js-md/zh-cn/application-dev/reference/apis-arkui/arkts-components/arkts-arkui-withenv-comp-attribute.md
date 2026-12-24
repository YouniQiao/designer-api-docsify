# WithEnv属性/事件

```TypeScript
export declare class WithEnvAttribute
```

定义WithEnv组件的属性功能。

不支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)。

不支持[通用事件](arkts-arkui-common-comp-commonmethod-c.md)。

**起始版本：** 26.0.0

<!--Device-unnamed-export declare class WithEnvAttribute--><!--Device-unnamed-export declare class WithEnvAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { WithEnv, WithEnvAttribute} from '@kit.ArkUI';
```

## customEnv

```TypeScript
customEnv<T>(key: CustomEnvKey<T>, value: T)
```

设置作用域内可被后代自定义组件读取的自定义环境变量。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-WithEnvAttribute-customEnv<T>(key: CustomEnvKey<T>, value: T): WithEnvAttribute--><!--Device-WithEnvAttribute-customEnv<T>(key: CustomEnvKey<T>, value: T): WithEnvAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | [CustomEnvKey](arkts-arkui-common-comp-customenvkey-c.md)&lt;T&gt; | 是 | 自定义环境变量的键。 |
| value | T | 是 | 自定义环境变量的值。value的类型T对应CustomEnvKey&lt;T&gt;的类型T。 |

## env

```TypeScript
env<T>(key: WritableSystemEnvKey<T>, value: T)
```

设置作用域内的系统环境变量。当前正式支持的系统环境变量键为WritableEnvKey.FONT_SCALE、WritableEnvKey.DIRECTION。

> **说明：** 
> 
> - `WithEnv.env(WritableEnvKey.FONT_SCALE, value)`用于为尾随闭包里的作用域内组件提供局部字体缩放比例，`value`为number类型，表示字体缩放倍数。设置的`value`小于0时按0处理。
> - WithEnv尾随闭包里的作用域内组件实际生效的字体缩放值同时受env属性通过键WritableEnvKey.FONT_SCALE设置的值与组件自身的字体缩放限制共同作用。该限制可通过组件的`minFontScale`和`maxFontScale`属性设置，也可通过应用配置中的fontSizeMaxScale等全局配置生效。最终生效值为WritableEnvKey.FONT_SCALE设置值在各限制范围内的取值。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-WithEnvAttribute-env<T>(key: WritableSystemEnvKey<T>, value: T): WithEnvAttribute--><!--Device-WithEnvAttribute-env<T>(key: WritableSystemEnvKey<T>, value: T): WithEnvAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | [WritableSystemEnvKey](arkts-arkui-common-comp-writablesystemenvkey-c.md)&lt;T&gt; | 是 | 系统环境变量键。当前正式支持WritableEnvKey.FONT_SCALE和WritableEnvKey.DIRECTION。 |
| value | T | 是 | 系统环境变量值。value的类型T对应WritableSystemEnvKey&lt;T&gt;中的类型T。当`key`为`WritableEnvKey.FONT_SCALE`时，`value`类型为number。当`key`为`WritableEnvKey.DIRECTION`时，`value`类型为Direction。 |
