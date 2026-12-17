# redeemScheduledAuthToken（系统接口）

## 导入模块

```TypeScript
import { userAccessCtrl } from '@kit.UserAuthenticationKit';
```

## redeemScheduledAuthToken

```TypeScript
function redeemScheduledAuthToken(challenge: Uint8Array, scheduledAuthToken: Uint8Array): Promise<Uint8Array>
```

兑换定时认证令牌，获取实时认证令牌。使用Promise异步回调。

仅当定时认证令牌的完整性校验通过、当前时间处于兑换窗口内、且令牌绑定的凭据仍然有效时，兑换才会成功。兑换得到的认证令牌有效期由系统策略决定，且不超过定时认证令牌的schedule.validEndTime。在一个兑换窗口内可以多次调用本接口，每次兑换返回的令牌有不同的签发时间，独立生效。兑换得到的令牌可通过 [verifyAuthToken](arkts-userauthentication-useraccessctrl-verifyauthtoken-f-sys.md)验证。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.USE_USER_ACCESS_MANAGER](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_access_manager)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-userAccessCtrl-function redeemScheduledAuthToken(challenge: Uint8Array, scheduledAuthToken: Uint8Array): Promise<Uint8Array>--><!--Device-userAccessCtrl-function redeemScheduledAuthToken(challenge: Uint8Array, scheduledAuthToken: Uint8Array): Promise<Uint8Array>-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| challenge | Uint8Array | 是 | 绑定到兑换所得令牌的挑战值。取值不能为空，且不超过32字节。 |
| scheduledAuthToken | Uint8Array | 是 | 待兑换的定时认证令牌。最大长度为1024字节，由用户认证通过后返回。令牌中包含用户身份认证的凭证信息，用于后续的安全操作验证。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;Uint8Array&gt; | Promise对象，返回兑换得到的认证令牌，可传入[verifyAuthToken](arkts-userauthentication-useraccessctrl-verifyauthtoken-f-sys.md)进行验证。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-身份认证系统通用错误码) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-参数校验失败) | The parameter is out of range. |
| [12500015](../errorcode-useriam.md#12500015-authtoken完整性校验失败) | AuthToken integrity check failed. |
| [12500016](../errorcode-useriam.md#12500016-authtoken过期) | AuthToken has expired. |
| [12500018](../errorcode-useriam.md#12500018-当前时间不在定时认证令牌的兑换窗口内) | Current time is not within any schedule window. |
| [12500019](../errorcode-useriam.md#12500019-令牌绑定的凭据已删除) | The credential bound to the token is deleted. |
| [12500020](../errorcode-useriam.md#12500020-兑换调用者与认证调用者不一致) | The caller of the redemption is different from the caller that performed the token authentication. |
