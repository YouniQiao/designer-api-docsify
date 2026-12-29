# stopDiscoverPrinter

## 导入模块

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## stopDiscoverPrinter

```TypeScript
function stopDiscoverPrinter(callback: AsyncCallback<void>): void
```

停止发现打印机，使用callback异步回调。

**起始版本：** 20

**需要权限：** 
- API版本20+：ohos.permission.MANAGE_PRINT_JOB(仅面向系统应用开放) or [ohos.permission.PRINT](../../../security/AccessToken/permissions-for-all.md#ohospermissionprint)
- API版本10-19：N/A

<!--Device-print-function stopDiscoverPrinter(callback: AsyncCallback<void>): void--><!--Device-print-function stopDiscoverPrinter(callback: AsyncCallback<void>): void-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [AsyncCallback](arkts-basicservices-base-asynccallback-i.md)&lt;void&gt; | 是 | 停止发现打印机的异步回调。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |

**示例**

```TypeScript
import { print } from '@kit.BasicServicesKit';
import { BusinessError } from '@kit.BasicServicesKit';

print.stopDiscoverPrinter((error: BusinessError) => {
    if (error) {
        console.error(`Failed to stopDiscoverPrinter. Code: ${error.code}, message: ${error.message}`);
    } else {
        console.info('stop Discover Printer success');
    }
})
```


## stopDiscoverPrinter

```TypeScript
function stopDiscoverPrinter(): Promise<void>
```

停止发现打印机，使用Promise异步回调。

**起始版本：** 20

**需要权限：** 
- API版本20+：ohos.permission.MANAGE_PRINT_JOB(仅面向系统应用开放) or [ohos.permission.PRINT](../../../security/AccessToken/permissions-for-all.md#ohospermissionprint)
- API版本10-19：N/A

<!--Device-print-function stopDiscoverPrinter(): Promise<void>--><!--Device-print-function stopDiscoverPrinter(): Promise<void>-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |

**示例**

```TypeScript
import { print } from '@kit.BasicServicesKit';
import { BusinessError } from '@kit.BasicServicesKit';

print.stopDiscoverPrinter().then(() => {
    console.info('stop Discovery success');
}).catch((error: BusinessError) => {
    console.error(`Failed to stopDiscoverPrinter. Code: ${error.code}, message: ${error.message}`);
})
```
