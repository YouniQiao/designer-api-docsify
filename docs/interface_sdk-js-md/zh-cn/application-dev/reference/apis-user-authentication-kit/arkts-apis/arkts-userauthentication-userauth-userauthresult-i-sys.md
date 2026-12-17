# UserAuthResult（系统接口）

```TypeScript
interface UserAuthResult
```

用户认证结果。认证通过时，返回认证类型和认证通过的令牌信息；认证不通过时，返回相应的错误码。该接口用于描述认证完成后的结果信息，应用可通过[IAuthCallback](arkts-userauthentication-userauth-iauthcallback-i.md)的onResult()回调获取此结果。

**起始版本：** 10

<!--Device-userAuth-interface UserAuthResult--><!--Device-userAuth-interface UserAuthResult-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## credentialId

```TypeScript
credentialId?: Uint8Array
```

当前认证中匹配成功的凭据ID。用于将认证结果与具体凭据关联。

**类型：** Uint8Array

**起始版本：** 26.1.0

<!--Device-UserAuthResult-credentialId?: Uint8Array--><!--Device-UserAuthResult-credentialId?: Uint8Array-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## lockoutDuration

```TypeScript
lockoutDuration?: number
```

认证的锁定时长，单位为毫秒。值为-1表示认证未被锁定。取值限定为整数。

**类型：** number

**起始版本：** 26.1.0

<!--Device-UserAuthResult-lockoutDuration?: int--><!--Device-UserAuthResult-lockoutDuration?: int-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## nextPhaseLockoutDuration

```TypeScript
nextPhaseLockoutDuration?: number
```

下一认证阶段的锁定时长，单位为毫秒。存在后续锁定阶段时返回该参数；未返回该参数时表示没有后续锁定阶段。取值限定为整数。

**类型：** number

**起始版本：** 26.1.0

<!--Device-UserAuthResult-nextPhaseLockoutDuration?: int--><!--Device-UserAuthResult-nextPhaseLockoutDuration?: int-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## pinValidityPeriod

```TypeScript
pinValidityPeriod?: number
```

认证使用的锁屏密码的有效期，单位为毫秒。系统策略配置了锁屏密码有效期时返回该参数；未返回该参数时表示未配置锁屏密码有效期。

**类型：** number

**起始版本：** 26.1.0

<!--Device-UserAuthResult-pinValidityPeriod?: long--><!--Device-UserAuthResult-pinValidityPeriod?: long-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## remainingAuthAttempts

```TypeScript
remainingAuthAttempts?: number
```

认证冻结前剩余的认证尝试次数。值为-1表示当前认证不适用剩余次数信息。取值限定为整数。

**类型：** number

**起始版本：** 26.1.0

<!--Device-UserAuthResult-remainingAuthAttempts?: int--><!--Device-UserAuthResult-remainingAuthAttempts?: int-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## userId

```TypeScript
userId?: number
```

完成认证的用户ID。未返回该参数时，表示当前用户。取值限定为整数。

**类型：** number

**起始版本：** 26.1.0

<!--Device-UserAuthResult-userId?: int--><!--Device-UserAuthResult-userId?: int-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
