# RedemptionRecurrence (System API)

```TypeScript
interface RedemptionRecurrence
```

Redemption window repetition rule. Each subsequent window opens after an interval has elapsed since the start of the previous window.

**Since:** 26.1.0

<!--Device-userAuth-interface RedemptionRecurrence--><!--Device-userAuth-interface RedemptionRecurrence-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## endTime

```TypeScript
endTime?: number
```

Redemption end time(excluding this time). The local wall clock time is used. The unit is millisecond. At this time, the system closes the current open exchange window and no new window will be opened thereafter. When omitted, the redemption window repeats indefinitely.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RedemptionRecurrence-endTime?: long--><!--Device-RedemptionRecurrence-endTime?: long-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

## interval

```TypeScript
interval: number
```

Interval between the start time of two adjacent windows, in milliseconds. The minimum value is 3600000(1 hour). When endTime is specified, the interval cannot exceed the difference between endTime and the actual start time.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-RedemptionRecurrence-interval: long--><!--Device-RedemptionRecurrence-interval: long-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.
