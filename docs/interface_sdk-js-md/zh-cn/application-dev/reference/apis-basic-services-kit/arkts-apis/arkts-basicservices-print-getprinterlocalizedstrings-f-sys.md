# getPrinterLocalizedStrings（系统接口）

## 导入模块

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## getPrinterLocalizedStrings

```TypeScript
function getPrinterLocalizedStrings(printerId: string, language: string): Promise<string>
```

查询指定打印机驱动中内嵌的指定语言选项文案，使用Promise异步回调。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.MANAGE_PRINT_JOB](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_print_job)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-print-function getPrinterLocalizedStrings(printerId: string, language: string): Promise<string>--><!--Device-print-function getPrinterLocalizedStrings(printerId: string, language: string): Promise<string>-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| printerId | string | 是 | 表示打印机ID。<br>打印机需已添加到系统。 |
| language | string | 是 | 表示要查询的语言。<br>取值来自打印机能力'options'字段内的'ppdAvailableLanguages'键。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;string&gt; | Promise对象，返回JSON格式的本地化文案。<br>所查询语言完全无译文时，返回空字符串。<br>结果必含'language'与'advanceOptions'键；打印机有对应条目时返回'mediaSizeMap'与'mediaTypeMap'键；'ppdOptionTextMap'为可选键，是否返回随设备而异。'language'的取值为调用方传入的语言标签。<br>选项文案由'default'键与所查询语言的键组成：该语言有译文的条目返回译文，无译文的条目返回空串。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [13100002](../errorcode-print.md#13100002-rpc失败) | The print service cannot be found. |
| [13100003](../errorcode-print.md#13100003-打印服务异常) | The print service is unavailable. |
| [13100005](../errorcode-print.md#13100005-无效的打印机) | Can not find the printer or printer's ppd file in system. |
| 13100007 | Failed to read or parse the PPD file. |
