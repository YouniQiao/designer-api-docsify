# getPrinterDefaultPreferences（系统接口）

## 导入模块

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## getPrinterDefaultPreferences

```TypeScript
function getPrinterDefaultPreferences(printerId: string): Promise<PrinterPreferences>
```

按打印机ID获取默认首选项，使用Promise异步回调。

**起始版本：** 24

**需要权限：** [ohos.permission.MANAGE_PRINT_JOB](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_print_job)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-print-function getPrinterDefaultPreferences(printerId: string): Promise<PrinterPreferences>--><!--Device-print-function getPrinterDefaultPreferences(printerId: string): Promise<PrinterPreferences>-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| printerId | string | 是 | 系统中已添加的打印机ID。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[PrinterPreferences](arkts-basicservices-print-printerpreferences-i.md)&gt; | Promise对象，返回打印机的默认首选项。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [13100005](../errorcode-print.md#13100005-无效的打印机) | Can not find the printer or printer's ppd file in system. |
