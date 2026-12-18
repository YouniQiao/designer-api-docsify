# @ohos.account.osAccount.authorization

提供操作系统本地账号的授权管理能力。本命名空间下的接口用于请求对指定[特权](arkts-basicservices-authorization-privilege-e.md)的授权，特权的授予需同时满足系统授权策略要求与用户同意。

> **说明：** 
> 授权请求的结果通过两类通道返回：
> - 抛出的[BusinessError](arkts-basicservices-base-businesserror-i.md)表示请求未被受理，即请求本身未能进入授权流程。例如：201 表示调用方缺少 API 权限 ohos.permission.REQUEST_LOCAL_ACCOUNT_AUTHORIZATION；12300302 表示当前场景需要用户交互但被禁止（如应用不在前台或传入的 UIAbilityContext 无效）。
> - 返回结果中的[AuthorizationResultCode](arkts-basicservices-authorization-authorizationresultcode-e.md)表示请求已被受理，并给出最终结果：
> - [AUTHORIZATION_CANCELED](arkts-basicservices-authorization-authorizationresultcode-e.md#authorization_canceled)：用户取消了授权请求；
> - [AUTHORIZATION_DENIED](arkts-basicservices-authorization-authorizationresultcode-e.md#authorization_denied)：不满足授权策略；
> - [AUTHORIZATION_NOT_SUPPORTED](arkts-basicservices-authorization-authorizationresultcode-e.md#authorization_not_supported)：该特权未在当前系统版本中部署。

**起始版本：** 26.0.1

<!--Device-unnamed-declare namespace authorization--><!--Device-unnamed-declare namespace authorization-End-->

**系统能力：** SystemCapability.Account.OsAccount

## 导入模块

```TypeScript
import { authorization } from '@kit.BasicServicesKit';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| [getAuthorizationManager](arkts-basicservices-authorization-getauthorizationmanager-f.md#getauthorizationmanager-1) | 获取[AuthorizationManager](arkts-basicservices-authorization-authorizationmanager-i.md)实例。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [AuthorizationManager](arkts-basicservices-authorization-authorizationmanager-i.md) | 定义授权管理器，用于请求和检查授权。 |
| [AuthorizationResult](arkts-basicservices-authorization-authorizationresult-i.md) | 定义授权结果。目前，所有[特权](arkts-basicservices-authorization-privilege-e.md) 的授权有效期均与调用进程的生命周期相绑定（随进程销毁而失效）。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [AuthorizationResultCode](arkts-basicservices-authorization-authorizationresultcode-e.md) | 枚举授权结果码。 |
| [Privilege](arkts-basicservices-authorization-privilege-e.md) | 枚举所有可授权的特权。在请求对这些特权授权前，确保当前应用和运行环境满足授权策略要求。有关每个特权的详细定义（包括授权策略），请参见 [特权附录]（../../../reference/apis-basic-services-kit/appendix-osAccount-authorization-privileges.md）。 |
