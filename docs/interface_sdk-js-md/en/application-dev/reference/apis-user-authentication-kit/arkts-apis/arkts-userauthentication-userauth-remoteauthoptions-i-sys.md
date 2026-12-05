# RemoteAuthOptions (System API)

```TypeScript
interface RemoteAuthOptions
```

Indicates the set of optional parameters for remote authentication.

**Since:** 26.1.0

<!--Device-userAuth-interface RemoteAuthOptions--><!--Device-userAuth-interface RemoteAuthOptions-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## collectorNetworkId

```TypeScript
collectorNetworkId?: string
```

Network ID of the credential collector. The default value is an empty string. The value contains a maximum of 64 characters.

**Type:** string

**Since:** 26.1.0

<!--Device-RemoteAuthOptions-collectorNetworkId?: string--><!--Device-RemoteAuthOptions-collectorNetworkId?: string-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## collectorTokenId

```TypeScript
collectorTokenId?: number
```

Token ID of the credential collector. The default value is undefined. The value must be an integer.

**Type:** number

**Since:** 26.1.0

<!--Device-RemoteAuthOptions-collectorTokenId?: int--><!--Device-RemoteAuthOptions-collectorTokenId?: int-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## verifierNetworkId

```TypeScript
verifierNetworkId?: string
```

Network ID of the credential verifier. The default value is an empty string. The value contains a maximum of 64 characters.

**Type:** string

**Since:** 26.1.0

<!--Device-RemoteAuthOptions-verifierNetworkId?: string--><!--Device-RemoteAuthOptions-verifierNetworkId?: string-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
