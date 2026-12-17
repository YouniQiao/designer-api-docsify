# RedemptionSchedule (System API)

```TypeScript
interface RedemptionSchedule
```

Indicates the period in which a timed authentication token can be redeemed. Each redemption window contains the start time but does not contain the end time. startTime and recurrence.endTime indicate the local wall clock time of the device. The two values are calculated by adding the Unix timestamp and the UTC offset of the time zone in which the device is located, both in milliseconds. The system determines whether the redemption window is open based on the current local wall clock time of the device. Changing the device time zone or adjusting the system time may change the open status of the redemption window.

**Since:** 26.1.0

<!--Device-userAuth-interface RedemptionSchedule--><!--Device-userAuth-interface RedemptionSchedule-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## recurrence

```TypeScript
recurrence?: RedemptionRecurrence
```

Redemption window repetition rule. When omitted, the window opens only once.

**Type:** [RedemptionRecurrence](arkts-userauthentication-userauth-redemptionrecurrence-i-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RedemptionSchedule-recurrence?: RedemptionRecurrence--><!--Device-RedemptionSchedule-recurrence?: RedemptionRecurrence-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## startTime

```TypeScript
startTime?: number
```

Start time of the first redemption window, in milliseconds. The time is the local wall clock time of the device. If this parameter is omitted, the time when the token is issued is used.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RedemptionSchedule-startTime?: long--><!--Device-RedemptionSchedule-startTime?: long-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## windowDuration

```TypeScript
windowDuration: number
```

The duration of each redemption window, in milliseconds. If recurrence is not specified, the value ranges from 1 to 600000(10 minutes), including both ends. When recurrence is specified, the value ranges from 1 to 600000(10 minutes) and 15% of recurrence.interval.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RedemptionSchedule-windowDuration: long--><!--Device-RedemptionSchedule-windowDuration: long-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
