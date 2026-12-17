# SystemUserAuthInstance（系统接口）

```TypeScript
interface SystemUserAuthInstance
```

表示系统用户身份认证实例，供系统服务在无控件配置的情况下执行用户身份认证。认证弹窗由系统托管并采用默认样式。

**起始版本：** 26.1.0

<!--Device-userAuth-interface SystemUserAuthInstance--><!--Device-userAuth-interface SystemUserAuthInstance-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## cancel

```TypeScript
cancel(): void
```

取消本次认证。

> **说明：** 
> 
> 需要使用正在认证的[SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md)实例调用该接口。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ACCESS_USER_AUTH_INTERNAL](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_user_auth_internal)

<!--Device-SystemUserAuthInstance-cancel(): void--><!--Device-SystemUserAuthInstance-cancel(): void-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |

## offAcquireInfo

```TypeScript
offAcquireInfo(callback?: AuthTipCallback): void
```

取消订阅标准化的认证中间信息。

> **说明：** 
> 
> 需要使用订阅事件时的[SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md)实例调用该接口进行取消订阅。

**起始版本：** 26.1.0

<!--Device-SystemUserAuthInstance-offAcquireInfo(callback?: AuthTipCallback): void--><!--Device-SystemUserAuthInstance-offAcquireInfo(callback?: AuthTipCallback): void-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [AuthTipCallback](arkts-userauthentication-userauth-authtipcallback-t.md) | 否 | 需要取消订阅的回调函数。不传该参数时，取消通过[onAcquireInfo()](#onacquireinfo)注册的所有回调。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |

## offResult

```TypeScript
offResult(callback?: AuthCallbackOnResultFunc): void
```

取消订阅用户身份认证结果。

> **说明：** 
> 
> 需要使用订阅事件时的[SystemUserAuthInstance](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md)实例调用该接口进行取消订阅。

**起始版本：** 26.1.0

<!--Device-SystemUserAuthInstance-offResult(callback?: AuthCallbackOnResultFunc): void--><!--Device-SystemUserAuthInstance-offResult(callback?: AuthCallbackOnResultFunc): void-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [AuthCallbackOnResultFunc](arkts-userauthentication-userauth-authcallbackonresultfunc-t.md) | 否 | 需要取消订阅的回调函数。不传该参数时，取消通过[onResult()](#onresult)注册的所有回调。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |

## onAcquireInfo

```TypeScript
onAcquireInfo(callback: AuthTipCallback): void
```

订阅标准化的认证中间信息。仅返回可由[UserAuthType](arkts-userauthentication-userauth-userauthtype-e.md)和[UserAuthTipCode](arkts-userauthentication-userauth-userauthtipcode-e.md)表示的信息；无法映射到这两个枚举的执行器特定取值不会通过该接口返回。

**起始版本：** 26.1.0

<!--Device-SystemUserAuthInstance-onAcquireInfo(callback: AuthTipCallback): void--><!--Device-SystemUserAuthInstance-onAcquireInfo(callback: AuthTipCallback): void-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [AuthTipCallback](arkts-userauthentication-userauth-authtipcallback-t.md) | 是 | 用于返回标准化认证中间信息的回调函数。认证类型、提示码和扩展信息由AuthTipInfo承载。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |

## onResult

```TypeScript
onResult(callback: AuthCallbackOnResultFunc): void
```

订阅用户身份认证结果。仅最终的认证结果（成功或失败）会通过该回调返回。如需感知认证中间信息，请使用[onAcquireInfo()](#onacquireinfo)。

**起始版本：** 26.1.0

<!--Device-SystemUserAuthInstance-onResult(callback: AuthCallbackOnResultFunc): void--><!--Device-SystemUserAuthInstance-onResult(callback: AuthCallbackOnResultFunc): void-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [AuthCallbackOnResultFunc](arkts-userauthentication-userauth-authcallbackonresultfunc-t.md) | 是 | 用于返回用户身份认证结果的回调函数。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |

## start

```TypeScript
start(): void
```

发起系统用户身份认证。认证弹窗由系统托管并采用默认样式。

> **说明：** 
> 
> 每个SystemUserAuthInstance实例只能用于一次认证。需要再次认证时，必须重新获取SystemUserAuthInstance实例。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ACCESS_USER_AUTH_INTERNAL](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_user_auth_internal)

<!--Device-SystemUserAuthInstance-start(): void--><!--Device-SystemUserAuthInstance-start(): void-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |
| [12500003](../errorcode-useriam.md#12500003-认证被取消) | Authentication canceled. |
| [12500005](../errorcode-useriam.md#12500005-认证类型不支持) | The authentication type is not supported. |
| [12500006](../errorcode-useriam.md#12500006-认证信任等级不支持) | The authentication trust level is not supported. |
| [12500009](../errorcode-useriam.md#12500009-认证被锁定) | Authentication is locked out. |
| [12500010](../errorcode-useriam.md#12500010-该类型的凭据没有录入) | The type of credential has not been enrolled. |
| [12500013](../errorcode-useriam.md#12500013-密码过期) | Operation failed because of PIN expired. |
