# AuthParam（系统接口）

```TypeScript
interface AuthParam
```

用户认证相关参数。该接口用于配置用户认证的各项参数，包括挑战值、认证类型列表、认证信任等级、认证结果复用配置等。通过合理配置这些参数，可以满足不同业务场景下的认证需求。

**起始版本：** 10

<!--Device-userAuth-interface AuthParam--><!--Device-userAuth-interface AuthParam-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## additionalInfo

```TypeScript
additionalInfo?: string
```

身份认证的附加信息，默认为undefined。最大长度为10000字符。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AuthParam-additionalInfo?: string--><!--Device-AuthParam-additionalInfo?: string-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## authIntent

```TypeScript
authIntent?: AuthIntent
```

认证意图，默认为undefined。

**类型：** [AuthIntent](arkts-userauthentication-userauth-authintent-e-sys.md)

**起始版本：** 26.1.0

<!--Device-AuthParam-authIntent?: AuthIntent--><!--Device-AuthParam-authIntent?: AuthIntent-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## credentialIdList

```TypeScript
credentialIdList?: Uint8Array[]
```

凭据ID列表，用于指定需要认证的凭据。当需要只认证特定凭据而非用户的所有凭据时传入此参数；若不传入或传入空数组，则默认认证该用户的所有凭据。

**类型：** Uint8Array[]

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AuthParam-credentialIdList?: Uint8Array[]--><!--Device-AuthParam-credentialIdList?: Uint8Array[]-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## remoteAuthOptions

```TypeScript
remoteAuthOptions?: RemoteAuthOptions
```

远程认证选项，默认为undefined。不能与tokenRedemptionSchedules同时指定。该参数仅系统认证支持（例如[getSystemUserAuthInstance()](arkts-userauthentication-userauth-getsystemuserauthinstance-f-sys.md)）；在[getUserAuthInstance()](arkts-userauthentication-userauth-getuserauthinstance-f.md)中指定会导致参数错误。

**类型：** [RemoteAuthOptions](arkts-userauthentication-userauth-remoteauthoptions-i-sys.md)

**起始版本：** 26.1.0

<!--Device-AuthParam-remoteAuthOptions?: RemoteAuthOptions--><!--Device-AuthParam-remoteAuthOptions?: RemoteAuthOptions-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## tokenRedemptionSchedules

```TypeScript
tokenRedemptionSchedules?: RedemptionSchedule[]
```

待签发定时认证令牌的兑换计划列表。指定时须包含 1 至 5 个计划，省略时签发实时认证令牌。不能与remoteAuthOptions同时指定。该参数仅系统认证支持（例如[getSystemUserAuthInstance()](arkts-userauthentication-userauth-getsystemuserauthinstance-f-sys.md)）；在[getUserAuthInstance()](arkts-userauthentication-userauth-getuserauthinstance-f.md)中指定会导致参数错误。

**类型：** [RedemptionSchedule](arkts-userauthentication-userauth-redemptionschedule-i-sys.md)[]

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AuthParam-tokenRedemptionSchedules?: RedemptionSchedule[]--><!--Device-AuthParam-tokenRedemptionSchedules?: RedemptionSchedule[]-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## userId

```TypeScript
userId?: number
```

待认证的目标用户ID，用于指定需要认证的用户。当需要认证特定用户而非当前登录用户时传入此参数；若不传入则默认使用当前登录用户的ID。取值为非负整数。

**类型：** number

**起始版本：** 18

<!--Device-AuthParam-userId?: int--><!--Device-AuthParam-userId?: int-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
