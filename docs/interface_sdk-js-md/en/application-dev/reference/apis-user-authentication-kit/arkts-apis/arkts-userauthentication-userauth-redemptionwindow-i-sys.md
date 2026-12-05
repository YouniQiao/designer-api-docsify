# RedemptionWindow (System API)

```TypeScript
interface RedemptionWindow
```

Indicates the periodic window in which a timed authentication token can be redeemed. The validStartTime of TokenRedemptionSchedule is the anchor of the first window. Each window is truncated at the validEndTime.

**Since:** 26.1.0

<!--Device-userAuth-interface RedemptionWindow--><!--Device-userAuth-interface RedemptionWindow-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## repeatInterval

```TypeScript
repeatInterval: number
```

Interval between the start points of two adjacent windows, in milliseconds. The value must be greater than 0, not less than windowDuration, and not less than 1 hour(3600000 ms).

**Type:** number

**Since:** 26.1.0

<!--Device-RedemptionWindow-repeatInterval: long--><!--Device-RedemptionWindow-repeatInterval: long-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## windowDuration

```TypeScript
windowDuration: number
```

Duration of each redemption window, in milliseconds. The value must be greater than 0 and not greater than repeatInterval.

**Type:** number

**Since:** 26.1.0

<!--Device-RedemptionWindow-windowDuration: long--><!--Device-RedemptionWindow-windowDuration: long-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
