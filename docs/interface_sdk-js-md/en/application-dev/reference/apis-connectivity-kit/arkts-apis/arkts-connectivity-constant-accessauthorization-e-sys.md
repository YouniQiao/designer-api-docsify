# AccessAuthorization (System API)

```TypeScript
export enum AccessAuthorization
```

Enumerates the Bluetooth access authorization states. This method can be used to indicate the authorization state for a peer Bluetooth device to access the local Bluetooth profile (such as contacts and messages), which can be used in Bluetooth data access authorization scenarios.

**Since:** 11

<!--Device-constant-export enum AccessAuthorization--><!--Device-constant-export enum AccessAuthorization-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## ALLOWED

```TypeScript
ALLOWED = 1
```

Access allowed.

**Since:** 11

<!--Device-AccessAuthorization-ALLOWED = 1--><!--Device-AccessAuthorization-ALLOWED = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## REJECTED

```TypeScript
REJECTED = 2
```

Access rejected.

**Since:** 11

<!--Device-AccessAuthorization-REJECTED = 2--><!--Device-AccessAuthorization-REJECTED = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## UNKNOWN

```TypeScript
UNKNOWN = 0
```

Unknown.

**Since:** 11

<!--Device-AccessAuthorization-UNKNOWN = 0--><!--Device-AccessAuthorization-UNKNOWN = 0-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
