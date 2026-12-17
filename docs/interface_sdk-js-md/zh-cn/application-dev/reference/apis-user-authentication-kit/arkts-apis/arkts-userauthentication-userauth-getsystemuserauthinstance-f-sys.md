# getSystemUserAuthInstance（系统接口）

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## getSystemUserAuthInstance

```TypeScript
function getSystemUserAuthInstance(authParam: AuthParam): SystemUserAuthInstance
```

获取[SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md)对象，执行系统用户身份认证。该接口面向不控制认证界面的系统服务：不涉及控件配置，认证弹窗由系统托管并采用默认样式。

> **说明：** 
> 
> 每个SystemUserAuthInstance只能进行一次认证，需要再次认证时，必须重新获取SystemUserAuthInstance。认证完成后（无论成功或失败），该实例将无法再次使用。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ACCESS_USER_AUTH_INTERNAL](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_user_auth_internal)

<!--Device-userAuth-function getSystemUserAuthInstance(authParam: AuthParam): SystemUserAuthInstance--><!--Device-userAuth-function getSystemUserAuthInstance(authParam: AuthParam): SystemUserAuthInstance-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| authParam | [AuthParam](arkts-userauthentication-userauth-authparam-i.md) | 是 | 用户认证相关参数。包含挑战值、认证类型列表、认证可信等级、待签发认证令牌的选项等。authType必须且只能包含一种认证类型，不支持空列表或多种认证类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md) | SystemUserAuthInstance对象。获取实例后，需调用[onResult()](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md#onresult)订阅认证结果，再调用[start()](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md#start)启动认证。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |
| [12500005](../errorcode-useriam.md#12500005-认证类型不支持) | The authentication type is not supported. |
| [12500006](../errorcode-useriam.md#12500006-认证信任等级不支持) | The authentication trust level is not supported. |
| [12500008](../errorcode-useriam.md#12500008-参数校验失败) | The parameter is out of range. |
