# openInputMethodDetail

## 导入模块

```TypeScript
import { settings } from '@kit.BasicServicesKit';
```

## openInputMethodDetail

```TypeScript
function openInputMethodDetail(context: Context, bundleName: string, inputMethodId: string): void
```

跳转打开输入法详情页面

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-settings-function openInputMethodDetail(context: Context, bundleName: string, inputMethodId: string): void--><!--Device-settings-function openInputMethodDetail(context: Context, bundleName: string, inputMethodId: string): void-End-->

**系统能力：** SystemCapability.Applications.Settings.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](../../apis-ability-kit/arkts-apis/arkts-ability-context-c.md) | 是 | 上下文，支持UIAbilityContext，UIExtensionContext，InputMethodExtensionContext类型。 |
| bundleName | string | 是 | 输入法应用的bundleName。 |
| inputMethodId | string | 是 | 输入法ID。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [16900010](../errorcode-settings.md#16900010-参数检查失败) | Parameter error. |

**示例**

```TypeScript
import { settings } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';

// 跳转输入法详情页面。
// 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext。
const context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
let bundleName: string = "target inputMethod bundle name";
let inputMethodId: string = "target inputMethod id";
settings.openInputMethodDetail(context, bundleName, inputMethodId);
```
