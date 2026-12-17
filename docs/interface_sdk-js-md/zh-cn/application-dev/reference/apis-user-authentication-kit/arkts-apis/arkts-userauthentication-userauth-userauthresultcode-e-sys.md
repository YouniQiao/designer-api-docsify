# UserAuthResultCode（系统接口）

```TypeScript
enum UserAuthResultCode
```

表示返回码的枚举。该枚举定义了用户认证操作可能返回的所有结果码，包括成功码和各类错误码。应用可根据返回码判断认证结果，并采取相应的处理措施。

**起始版本：** 9

<!--Device-userAuth-enum UserAuthResultCode--><!--Device-userAuth-enum UserAuthResultCode-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

## AUTH_TOKEN_CALLER_MISMATCH

```TypeScript
AUTH_TOKEN_CALLER_MISMATCH = 12500020
```

兑换调用者与执行认证的调用者不一致。redeemScheduledAuthToken()系统接口错误码，表示兑换操作不是由发起认证获取定制认证令牌的应用触发的。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-UserAuthResultCode-AUTH_TOKEN_CALLER_MISMATCH = 12500020--><!--Device-UserAuthResultCode-AUTH_TOKEN_CALLER_MISMATCH = 12500020-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## AUTH_TOKEN_CHECK_FAILED

```TypeScript
AUTH_TOKEN_CHECK_FAILED = 12500015
```

AuthToken校验失败。verifyAuthToken()和redeemScheduledAuthToken()系统接口错误码，表示令牌完整性校验失败，令牌可能被篡改或损坏。

**起始版本：** 18

<!--Device-UserAuthResultCode-AUTH_TOKEN_CHECK_FAILED = 12500015--><!--Device-UserAuthResultCode-AUTH_TOKEN_CHECK_FAILED = 12500015-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## AUTH_TOKEN_CREDENTIAL_INVALID

```TypeScript
AUTH_TOKEN_CREDENTIAL_INVALID = 12500019
```

定时认证令牌绑定的凭据已删除或变更。verifyAuthToken()和redeemScheduledAuthToken()系统接口错误码，表示令牌绑定的凭据与已录入的凭据不再匹配。

**起始版本：** 26.1.0

<!--Device-UserAuthResultCode-AUTH_TOKEN_CREDENTIAL_INVALID = 12500019--><!--Device-UserAuthResultCode-AUTH_TOKEN_CREDENTIAL_INVALID = 12500019-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## AUTH_TOKEN_EXPIRED

```TypeScript
AUTH_TOKEN_EXPIRED = 12500016
```

AuthToken已过期。verifyAuthToken()和redeemScheduledAuthToken()系统接口错误码。对于verifyAuthToken()，令牌从签发到验证的时长超过allowableDuration时也会返回此错误。

**起始版本：** 18

<!--Device-UserAuthResultCode-AUTH_TOKEN_EXPIRED = 12500016--><!--Device-UserAuthResultCode-AUTH_TOKEN_EXPIRED = 12500016-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## AUTH_TOKEN_NOT_IN_WINDOW

```TypeScript
AUTH_TOKEN_NOT_IN_WINDOW = 12500018
```

当前时间不在定时认证令牌声明的任何兑换窗口内。redeemScheduledAuthToken()系统接口错误码。

**起始版本：** 26.1.0

<!--Device-UserAuthResultCode-AUTH_TOKEN_NOT_IN_WINDOW = 12500018--><!--Device-UserAuthResultCode-AUTH_TOKEN_NOT_IN_WINDOW = 12500018-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## REUSE_AUTH_RESULT_FAILED

```TypeScript
REUSE_AUTH_RESULT_FAILED = 12500017
```

复用认证结果失败。queryReusableAuthResult()系统接口错误码，表示查询可复用的身份认证结果失败，可能原因包括：不存在满足复用条件的认证结果、认证结果已失效或凭据已变更。

**起始版本：** 20

<!--Device-UserAuthResultCode-REUSE_AUTH_RESULT_FAILED = 12500017--><!--Device-UserAuthResultCode-REUSE_AUTH_RESULT_FAILED = 12500017-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
