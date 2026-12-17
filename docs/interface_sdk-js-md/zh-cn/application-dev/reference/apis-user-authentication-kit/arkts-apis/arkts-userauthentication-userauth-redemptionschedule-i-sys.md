# RedemptionSchedule（系统接口）

```TypeScript
interface RedemptionSchedule
```

表示定时认证令牌的可兑换时间段。每个兑换窗口包含开始时刻，不包含结束时刻。

startTime和recurrence.endTime表示设备本地墙钟时间。计算这两个值时，将Unix时间戳与设备所在时区的UTC偏移量相加，两者均以毫秒为单位。

系统根据设备当前的本地墙钟时间判断兑换窗口是否开放。更改设备时区或调整系统时间可能改变兑换窗口的开放状态。

**起始版本：** 26.1.0

<!--Device-userAuth-interface RedemptionSchedule--><!--Device-userAuth-interface RedemptionSchedule-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## recurrence

```TypeScript
recurrence?: RedemptionRecurrence
```

兑换窗口的重复规则。省略时，窗口只开放一次。

**类型：** [RedemptionRecurrence](arkts-userauthentication-userauth-redemptionrecurrence-i-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RedemptionSchedule-recurrence?: RedemptionRecurrence--><!--Device-RedemptionSchedule-recurrence?: RedemptionRecurrence-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## startTime

```TypeScript
startTime?: number
```

首个兑换窗口的开始时刻，采用设备本地墙钟时间，单位为毫秒。省略时取令牌签发时刻。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RedemptionSchedule-startTime?: long--><!--Device-RedemptionSchedule-startTime?: long-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## windowDuration

```TypeScript
windowDuration: number
```

每个兑换窗口的持续时间，单位为毫秒。未指定recurrence时，取值范围为 1 至 600000（10 分钟），含两端。指定recurrence时，取值范围为 1 至 600000（10 分钟）和recurrence.interval的15%的最小值，含两端。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RedemptionSchedule-windowDuration: long--><!--Device-RedemptionSchedule-windowDuration: long-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
