# UserAuthResult (System API)

```TypeScript
interface UserAuthResult
```

Represents the user authentication result. If the authentication is successful, the authentication type and token information are returned. If the authentication fails, the corresponding error code is returned. This API is used to describe the result information after the authentication is complete. The application can obtain the result through the **onResult** callback of [IAuthCallback](arkts-userauthentication-userauth-iauthcallback-i.md).

**Since:** 10

<!--Device-userAuth-interface UserAuthResult--><!--Device-userAuth-interface UserAuthResult-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## credentialId

```TypeScript
credentialId?: Uint8Array
```

ID of the credential that is successfully matched in the current authentication. Used to associate authentication results with specific credentials.

**Type:** Uint8Array

**Since:** 26.1.0

<!--Device-UserAuthResult-credentialId?: Uint8Array--><!--Device-UserAuthResult-credentialId?: Uint8Array-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## lockoutDuration

```TypeScript
lockoutDuration?: number
```

Authentication lockout duration, in milliseconds. A value of - 1 indicates that authentication is not locked. The value must be an integer.

**Type:** number

**Since:** 26.1.0

<!--Device-UserAuthResult-lockoutDuration?: int--><!--Device-UserAuthResult-lockoutDuration?: int-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## nextPhaseLockoutDuration

```TypeScript
nextPhaseLockoutDuration?: number
```

Locking duration of the next authentication phase, in milliseconds. This parameter is returned when there is a subsequent lock phase. If this parameter is not returned, there is no subsequent lock phase. The value must be an integer.

**Type:** number

**Since:** 26.1.0

<!--Device-UserAuthResult-nextPhaseLockoutDuration?: int--><!--Device-UserAuthResult-nextPhaseLockoutDuration?: int-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## pinValidityPeriod

```TypeScript
pinValidityPeriod?: number
```

Validity period of the screen lock password used for authentication, in milliseconds. This parameter is returned when the screen lock password validity period is configured in the system policy. If this parameter is not returned, the screen lock password validity period is not configured.

**Type:** number

**Since:** 26.1.0

<!--Device-UserAuthResult-pinValidityPeriod?: long--><!--Device-UserAuthResult-pinValidityPeriod?: long-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## remainingAuthAttempts

```TypeScript
remainingAuthAttempts?: number
```

Number of remaining authentication attempts before authentication is frozen. A value of - 1 indicates that the remaining number of times is not applicable to the current authentication. The value must be an integer.

**Type:** number

**Since:** 26.1.0

<!--Device-UserAuthResult-remainingAuthAttempts?: int--><!--Device-UserAuthResult-remainingAuthAttempts?: int-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## userId

```TypeScript
userId?: number
```

ID of the user who completes the authentication. If this parameter is not returned, it indicates the current user. The value must be an integer.

**Type:** number

**Since:** 26.1.0

<!--Device-UserAuthResult-userId?: int--><!--Device-UserAuthResult-userId?: int-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
