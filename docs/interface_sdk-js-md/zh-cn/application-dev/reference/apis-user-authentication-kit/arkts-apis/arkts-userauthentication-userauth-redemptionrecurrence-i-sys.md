# RedemptionRecurrence（系统接口）

```TypeScript
interface RedemptionRecurrence
```

兑换窗口的重复规则。每个后续窗口在上一窗口开始后经过一个interval时开放。

**起始版本：** 26.1.0

<!--Device-userAuth-interface RedemptionRecurrence--><!--Device-userAuth-interface RedemptionRecurrence-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## endTime

```TypeScript
endTime?: number
```

兑换截止时刻（不含该时刻），采用设备本地墙钟时间，单位为毫秒。到达该时刻时，系统关闭当前开放的兑换窗口，此后不再开放新窗口。省略时，兑换窗口无限期重复。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RedemptionRecurrence-endTime?: long--><!--Device-RedemptionRecurrence-endTime?: long-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## interval

```TypeScript
interval: number
```

相邻两个窗口开始时刻之间的间隔，单位为毫秒，最小值为 3600000（1 小时）。指定endTime时，该间隔不能超过endTime与实际开始时间之差。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RedemptionRecurrence-interval: long--><!--Device-RedemptionRecurrence-interval: long-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
