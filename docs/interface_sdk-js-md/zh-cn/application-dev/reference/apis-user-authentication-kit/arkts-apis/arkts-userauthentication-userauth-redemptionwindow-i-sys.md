# RedemptionWindow（系统接口）

```TypeScript
interface RedemptionWindow
```

表示定时认证令牌可兑换的周期性窗口。TokenRedemptionSchedule的validStartTime为第一个窗口的锚点，每个窗口在validEndTime处截断。

**起始版本：** 26.1.0

<!--Device-userAuth-interface RedemptionWindow--><!--Device-userAuth-interface RedemptionWindow-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## repeatInterval

```TypeScript
repeatInterval: number
```

相邻两个窗口起点之间的间隔，单位为毫秒。取值必须大于0，且不小于windowDuration，也不小于1小时（3600000毫秒）。

**类型：** number

**起始版本：** 26.1.0

<!--Device-RedemptionWindow-repeatInterval: long--><!--Device-RedemptionWindow-repeatInterval: long-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## windowDuration

```TypeScript
windowDuration: number
```

每个兑换窗口的时长，单位为毫秒。取值必须大于0，且不大于repeatInterval。

**类型：** number

**起始版本：** 26.1.0

<!--Device-RedemptionWindow-windowDuration: long--><!--Device-RedemptionWindow-windowDuration: long-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
