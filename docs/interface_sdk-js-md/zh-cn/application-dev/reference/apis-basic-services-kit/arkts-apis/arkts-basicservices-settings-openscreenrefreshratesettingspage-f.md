# openScreenRefreshRateSettingsPage

## 导入模块

```TypeScript
import { settings } from '@kit.BasicServicesKit';
```

## openScreenRefreshRateSettingsPage

```TypeScript
function openScreenRefreshRateSettingsPage(context: Context): void
```

打开屏幕刷新率设置页面

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-settings-function openScreenRefreshRateSettingsPage(context: Context): void--><!--Device-settings-function openScreenRefreshRateSettingsPage(context: Context): void-End-->

**系统能力：** SystemCapability.Applications.Settings.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](../../apis-ability-kit/arkts-apis/arkts-ability-context-c.md) | 是 | 上下文，仅支持UIAbilityContext和UIExtensionContext 。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [16900010](../errorcode-settings.md#16900010-参数检查失败) | Parameter error. |
| [16900020](../errorcode-settings.md#16900020-打开设置页面失败) | Failed to open the settings page via redirection. |

**示例**

```TypeScript
import { settings } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';

// 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext。
const context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
try {
  settings.openScreenRefreshRateSettingsPage(context);
} catch (err) {
  console.error(`Failed to open the screen refresh rate settings page. code: ${err?.code}, message: ${err?.message}`);
}
```
