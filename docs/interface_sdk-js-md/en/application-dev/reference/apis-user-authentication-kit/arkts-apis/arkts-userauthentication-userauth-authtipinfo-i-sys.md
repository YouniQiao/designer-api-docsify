# AuthTipInfo (System API)

```TypeScript
interface AuthTipInfo
```

Represents the intermediate authentication status. This API is used to describe various intermediate states generated during authentication, including the authentication type and specific status code corresponding to each state. The application can obtain these intermediate states through [AuthTipCallback](arkts-userauthentication-userauth-authtipcallback-t.md) to provide more refined user feedback and status awareness during authentication.

**Since:** 20

<!--Device-userAuth-interface AuthTipInfo--><!--Device-userAuth-interface AuthTipInfo-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## extraInfo

```TypeScript
extraInfo?: Uint8Array
```

Extended information corresponding to the intermediate state. This field is returned only through [SystemUserAuthInstance.onAcquireInfo()](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md#onacquireinfo). For the authentication prompt callback of UserAuthInstance, this field is undefined. If the authentication executor does not provide extended information, an empty Uint8Array is returned.

**Type:** Uint8Array

**Since:** 26.1.0

<!--Device-AuthTipInfo-extraInfo?: Uint8Array--><!--Device-AuthTipInfo-extraInfo?: Uint8Array-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
