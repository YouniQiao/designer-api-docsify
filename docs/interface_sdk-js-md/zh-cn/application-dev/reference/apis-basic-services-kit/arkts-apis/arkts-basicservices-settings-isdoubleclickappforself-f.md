# isDoubleClickAppForSelf

## 导入模块

```TypeScript
import { settings } from '@kit.BasicServicesKit';
```

## isDoubleClickAppForSelf

```TypeScript
function isDoubleClickAppForSelf(): Promise<boolean>
```

1.判断双击下键设置的拉起的应用是否为自身2.查询是否双击下键设置的拉起的应用是否为自身时调用

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-settings-function isDoubleClickAppForSelf(): Promise<boolean>--><!--Device-settings-function isDoubleClickAppForSelf(): Promise<boolean>-End-->

**系统能力：** SystemCapability.Applications.Settings.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;boolean&gt; | If the set double-click application is the application itself, `true` is returned. Otherwise, `false` is returned. |

**示例**

```TypeScript
import { settings } from '@kit.BasicServicesKit';

settings.isDoubleClickAppForSelf().then((result: boolean) => {
  console.info(`isDoubleClickAppForSelf result: ${result}`);
})
```
