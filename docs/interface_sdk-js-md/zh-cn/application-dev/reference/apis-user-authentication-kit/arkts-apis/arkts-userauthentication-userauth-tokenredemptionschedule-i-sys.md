# TokenRedemptionSchedule（系统接口）

```TypeScript
interface TokenRedemptionSchedule
```

表示定时认证令牌的兑换计划。整体有效期为[S, E)，其中S为validStartTime的值，E为validEndTime的值。不指定validStartTime时，计划从令牌签发时刻开始；不指定validEndTime时，计划无时间限制。不指定windowConfig时，整个[S, E)为一个可兑换窗口；指定windowConfig时，令牌仅在起点为S + n * windowConfig.repeatInterval（n为非负整数）、长度为windowConfig.windowDuration的窗口内可兑换，每个窗口在E处截断。

**起始版本：** 26.1.0

<!--Device-userAuth-interface TokenRedemptionSchedule--><!--Device-userAuth-interface TokenRedemptionSchedule-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## validEndTime

```TypeScript
validEndTime?: number
```

整体有效期的结束时间，epoch毫秒，long（64位）类型，不含该时间点。取值必须大于validStartTime。默认为undefined，表示计划无时间限制。

**类型：** number

**起始版本：** 26.1.0

<!--Device-TokenRedemptionSchedule-validEndTime?: long--><!--Device-TokenRedemptionSchedule-validEndTime?: long-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## validStartTime

```TypeScript
validStartTime?: number
```

整体有效期的开始时间，epoch毫秒，long（64位）类型，同时是第一个兑换窗口的锚点。默认为undefined，表示计划从令牌签发时刻开始。

**类型：** number

**起始版本：** 26.1.0

<!--Device-TokenRedemptionSchedule-validStartTime?: long--><!--Device-TokenRedemptionSchedule-validStartTime?: long-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## windowConfig

```TypeScript
windowConfig?: RedemptionWindow
```

周期性兑换窗口的配置，默认为undefined。不指定时，整个[validStartTime, validEndTime)为一个兑换窗口。

**类型：** [RedemptionWindow](arkts-userauthentication-userauth-redemptionwindow-i-sys.md)

**起始版本：** 26.1.0

<!--Device-TokenRedemptionSchedule-windowConfig?: RedemptionWindow--><!--Device-TokenRedemptionSchedule-windowConfig?: RedemptionWindow-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
