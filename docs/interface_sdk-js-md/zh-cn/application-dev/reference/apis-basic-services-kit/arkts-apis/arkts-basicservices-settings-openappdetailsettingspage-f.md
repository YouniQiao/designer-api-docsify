# openAppDetailSettingsPage

## 导入模块

```TypeScript
import { settings } from '@kit.BasicServicesKit';
```

## openAppDetailSettingsPage

```TypeScript
function openAppDetailSettingsPage(context: Context, bundleName: string, appIndex?: number): void
```

打开应用和元服务下的指定应用详情页面。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-settings-function openAppDetailSettingsPage(context: Context, bundleName: string, appIndex?: int): void--><!--Device-settings-function openAppDetailSettingsPage(context: Context, bundleName: string, appIndex?: int): void-End-->

**系统能力：** SystemCapability.Applications.Settings.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](../../apis-ability-kit/arkts-apis/arkts-ability-context-c.md) | 是 | 上下文，仅支持UIAbilityContext和UIExtensionContext 。 |
| bundleName | string | 是 | 应用包名。需遵循域名倒置形式，例如： 'com.example.app'。 |
| appIndex | number | 否 | 分身应用的索引。<br>取值限定为整数。 |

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
  settings.openAppDetailSettingsPage(context, 'com.example');
} catch (err) {
  console.error(`Failed to open the app detail settings page. code: ${err?.code}, message: ${err?.message}`);
}
```
