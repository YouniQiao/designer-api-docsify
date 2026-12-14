# ScrollJankPolicy

```TypeScript
interface ScrollJankPolicy
```

滑动卡顿事件配置策略。

**起始版本：** 26.1.0

<!--Device-hiAppEvent-interface ScrollJankPolicy--><!--Device-hiAppEvent-interface ScrollJankPolicy-End-->

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

## 导入模块

```TypeScript
import { hiAppEvent } from '@kit.PerformanceAnalysisKit';
```

## scrollJankThreshold

```TypeScript
scrollJankThreshold?: number
```

滑动卡顿检测上报阈值。单位为：毫秒。取值范围：[33,500]。默认值：50。超过取值范围无法生效，会继承上一次设置的值。若无上一次，则为默认值50。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ScrollJankPolicy-scrollJankThreshold?: int--><!--Device-ScrollJankPolicy-scrollJankThreshold?: int-End-->

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent
