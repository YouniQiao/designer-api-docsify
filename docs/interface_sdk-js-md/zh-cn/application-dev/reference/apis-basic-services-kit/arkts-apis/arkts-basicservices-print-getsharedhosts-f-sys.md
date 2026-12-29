# getSharedHosts（系统接口）

## 导入模块

```TypeScript
import { print } from '@kit.BasicServicesKit';
```

## getSharedHosts

```TypeScript
function getSharedHosts(): Promise<SharedHost[]>
```

获取所有可用的共享主机，使用Promise异步回调。

**起始版本：** 24

**需要权限：** [ohos.permission.MANAGE_PRINT_JOB](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_print_job)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-print-function getSharedHosts(): Promise<SharedHost[]>--><!--Device-print-function getSharedHosts(): Promise<SharedHost[]>-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**系统接口：** 此接口为系统接口。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[SharedHost](arkts-basicservices-print-sharedhost-i.md)[]&gt; | Promise对象，返回所有可用的共享主机列表。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
