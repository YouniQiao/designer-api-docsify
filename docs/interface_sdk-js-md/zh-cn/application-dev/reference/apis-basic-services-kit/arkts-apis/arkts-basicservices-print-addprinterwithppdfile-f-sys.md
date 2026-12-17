# addPrinterWithPpdFile（系统接口）

## 导入模块

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## addPrinterWithPpdFile

```TypeScript
function addPrinterWithPpdFile(printerId: string, uri: string, ppdFd: number, options?: string): Promise<boolean>
```

使用本地PPD文件添加打印机到系统中，使用Promise异步回调。该接口面向用户手动指定本地PPD驱动文件添加打印机的场景。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.MANAGE_PRINT_JOB](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_print_job)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-print-function addPrinterWithPpdFile(printerId: string, uri: string, ppdFd: int, options?: string): Promise<boolean>--><!--Device-print-function addPrinterWithPpdFile(printerId: string, uri: string, ppdFd: int, options?: string): Promise<boolean>-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| printerId | string | 是 | 待连接的已发现打印机ID。<br>该参数可传空字串。为空时按uri添加打印机（IP添加或自定义队列），非空时按发现记录添加打印机。 |
| uri | string | 是 | 打印机URI。 |
| ppdFd | number | 是 | 本地PPD文件的文件描述符。<br>取值限定为整数。 |
| options | string | 否 | JSON对象字符串，表示打印机选项参数。预留字段，暂未启用。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;boolean&gt; | Promise对象。返回true表示添加打印机成功；返回false表示添加打印机失败。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [13100002](../errorcode-print.md#13100002-rpc失败) | The print service cannot be found. |
| [13100003](../errorcode-print.md#13100003-打印服务异常) | Add the printer to system failed. |
