# requestDeleteForms（系统接口）

## 导入模块

```TypeScript
import { formAgent } from '@kit.FormKit';
```

## requestDeleteForms

```TypeScript
function requestDeleteForms(formIds: Array<string>): Promise<number>
```

删除所属应用的已加桌的卡片

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-formAgent-function requestDeleteForms(formIds: Array<string>): Promise<number>--><!--Device-formAgent-function requestDeleteForms(formIds: Array<string>): Promise<number>-End-->

**系统能力：** SystemCapability.Ability.Form

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| formIds | Array&lt;string&gt; | 是 | 要把删除的卡片id列表。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;number&gt; | Promise对象，返回删除成功的卡片数量 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [16500050](../errorcode-form.md#16500050-进程间通信失败) | Possible cause IPC connection error. Such as the remote object does not exist. |
| [16501000](../errorcode-form.md#16501000-内部功能错误) | Possible cause internal functional error. |
| [16501001](../errorcode-form.md#16501001-卡片id不存在) | Some Id of the forms to be operated does not exist. |
| [16501003](../errorcode-form.md#16501003-无法操作指定卡片) | Some form not belong to the current application. |
