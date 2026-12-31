# openDoubleClickSettingsPage

## 导入模块

```TypeScript
import { settings } from '@kit.BasicServicesKit';
```

## openDoubleClickSettingsPage

```TypeScript
function openDoubleClickSettingsPage(context: Context): void
```

1.打开双击下键设置页面2.配置双击下键默认拉起应用时填写

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-settings-function openDoubleClickSettingsPage(context: Context): void--><!--Device-settings-function openDoubleClickSettingsPage(context: Context): void-End-->

**系统能力：** SystemCapability.Applications.Settings.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](../../apis-ability-kit/arkts-apis/arkts-ability-context-c.md) | 是 | 1.应用上下文2.准备配置双击下键默认拉起应用时填写 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [16900010](../errorcode-settings.md#16900010-参数检查失败) | 1. The parameter is incorrect.  2. The parameter is not transferred or the transferred parameter is invalid. |
| [16900020](../errorcode-settings.md#16900020-打开设置页面失败) | 1. The setting page cannot be opened through redirection.  2. Internal error |

**示例**

```TypeScript
import { settings } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';

// 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext。
const context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
try {
  settings.openDoubleClickSettingsPage(context);
} catch (err) {
  console.error(`Failed to open the DoubleClick settings page. code: ${err?.code}, message: ${err?.message}`);
}
```
