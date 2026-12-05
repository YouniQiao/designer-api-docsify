# AuthParam (System API)

```TypeScript
interface AuthParam
```

Defines the user authentication parameters. This API is used to configure user authentication parameters, including the challenge value, authentication type list, authentication trust level, and authentication result reuse configuration. By properly configuring these parameters, you can meet authentication requirements in different service scenarios.

**Since:** 10

<!--Device-userAuth-interface AuthParam--><!--Device-userAuth-interface AuthParam-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## additionalInfo

```TypeScript
additionalInfo?: string
```

Additional information for identity authentication. The default value is undefined. The maximum length is 10000 characters.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AuthParam-additionalInfo?: string--><!--Device-AuthParam-additionalInfo?: string-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## authIntent

```TypeScript
authIntent?: AuthIntent
```

Authentication intention. The default value is undefined.

**Type:** [AuthIntent](arkts-userauthentication-userauth-authintent-e-sys.md)

**Since:** 26.1.0

<!--Device-AuthParam-authIntent?: AuthIntent--><!--Device-AuthParam-authIntent?: AuthIntent-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## credentialIdList

```TypeScript
credentialIdList?: Uint8Array[]
```

Credential ID list, which is used to specify the credentials to be authenticated. This parameter is passed when only specific credentials instead of all credentials of the user need to be authenticated. If this parameter is not passed or an empty array is passed, all credentials of the user are authenticated by default.

**Type:** Uint8Array[]

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-AuthParam-credentialIdList?: Uint8Array[]--><!--Device-AuthParam-credentialIdList?: Uint8Array[]-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## remoteAuthOptions

```TypeScript
remoteAuthOptions?: RemoteAuthOptions
```

Remote authentication option. The default value is undefined. This parameter cannot be specified together with scheduledAuthTokenOptions. This parameter is supported only by system authentication(for example, [getSystemUserAuthInstance](arkts-userauthentication-userauth-getsystemuserauthinstance-f-sys.md)). Specifying in [getUserAuthInstance](arkts-userauthentication-userauth-getuserauthinstance-f.md) results in parameter errors.

**Type:** [RemoteAuthOptions](arkts-userauthentication-userauth-remoteauthoptions-i-sys.md)

**Since:** 26.1.0

<!--Device-AuthParam-remoteAuthOptions?: RemoteAuthOptions--><!--Device-AuthParam-remoteAuthOptions?: RemoteAuthOptions-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## scheduledAuthTokenOptions

```TypeScript
scheduledAuthTokenOptions?: TokenRedemptionSchedule[]
```

Indicates the option for issuing a timed authentication token. The default value is undefined. If this parameter is not specified, a common authentication token is issued. This parameter cannot be specified together with remoteAuthOptions. This parameter is supported only by system authentication(for example, [getSystemUserAuthInstance](arkts-userauthentication-userauth-getsystemuserauthinstance-f-sys.md)). Specifying in [getUserAuthInstance](arkts-userauthentication-userauth-getuserauthinstance-f.md) results in parameter errors.

**Type:** [TokenRedemptionSchedule](arkts-userauthentication-userauth-tokenredemptionschedule-i-sys.md)[]

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AuthParam-scheduledAuthTokenOptions?: TokenRedemptionSchedule[]--><!--Device-AuthParam-scheduledAuthTokenOptions?: TokenRedemptionSchedule[]-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## userId

```TypeScript
userId?: number
```

ID of the target user to be authenticated, which specifies the user to be authenticated. This parameter is passed when a specific user instead of the current login user needs to be authenticated. If this parameter is not passed, the ID of the current login user is used by default. The value is a non-negative integer.

**Type:** number

**Since:** 18

<!--Device-AuthParam-userId?: int--><!--Device-AuthParam-userId?: int-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
