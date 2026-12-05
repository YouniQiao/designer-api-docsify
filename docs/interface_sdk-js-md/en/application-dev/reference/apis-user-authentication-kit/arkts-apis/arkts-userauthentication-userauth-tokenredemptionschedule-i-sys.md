# TokenRedemptionSchedule (System API)

```TypeScript
interface TokenRedemptionSchedule
```

Indicates the scheduled authentication token redemption plan. The overall validity period is[S, E), where S is the value of validStartTime and E is the value of validEndTime. If validStartTime is not specified, the plan starts from the time when the token is issued. If validEndTime is not specified, there is no time limit for the plan. If windowConfig is not specified, the whole[S, E) is a convertible window. When windowConfig is specified, the token is redeemable only in windows whose start point is S + n * windowConfig.repeatInterval(n is a non-negative integer) and length windowConfig.windowDuration. Each window is truncated at E.

**Since:** 26.1.0

<!--Device-userAuth-interface TokenRedemptionSchedule--><!--Device-userAuth-interface TokenRedemptionSchedule-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## validEndTime

```TypeScript
validEndTime?: number
```

End time of the overall validity period, in epoch milliseconds. The value is of the long(64-bit) type, excluding the time point. The value must be greater than the value of validStartTime. The default value is undefined, indicating that the schedule has no time limit.

**Type:** number

**Since:** 26.1.0

<!--Device-TokenRedemptionSchedule-validEndTime?: long--><!--Device-TokenRedemptionSchedule-validEndTime?: long-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## validStartTime

```TypeScript
validStartTime?: number
```

Start time of the overall validity period, in epoch milliseconds. The value is of the long(64-bit) type and is the anchor point of the first redemption window. The default value is undefined, indicating that the plan starts from the time when the token is issued.

**Type:** number

**Since:** 26.1.0

<!--Device-TokenRedemptionSchedule-validStartTime?: long--><!--Device-TokenRedemptionSchedule-validStartTime?: long-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## windowConfig

```TypeScript
windowConfig?: RedemptionWindow
```

Configuration of the recurring exchange window. The default value is undefined. If this parameter is not specified, the entire[validStartTime, validEndTime) is a redemption window.

**Type:** [RedemptionWindow](arkts-userauthentication-userauth-redemptionwindow-i-sys.md)

**Since:** 26.1.0

<!--Device-TokenRedemptionSchedule-windowConfig?: RedemptionWindow--><!--Device-TokenRedemptionSchedule-windowConfig?: RedemptionWindow-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
