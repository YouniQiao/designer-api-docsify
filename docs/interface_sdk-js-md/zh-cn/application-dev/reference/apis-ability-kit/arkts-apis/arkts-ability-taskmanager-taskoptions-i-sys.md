# TaskOptions（系统接口）

```TypeScript
export interface TaskOptions
```

任务启动配置。

**起始版本：** 26.1.0

<!--Device-taskManager-export interface TaskOptions--><!--Device-taskManager-export interface TaskOptions-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { taskManager } from '@kit.AbilityKit';
```

## timeout

```TypeScript
timeout?: number
```

任务超时时长，单位秒。取值范围为 [1, 86400]，取值限定为整数。不传入时，任务超时窗口取系统参数（默认600秒）。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-TaskOptions-timeout?: int--><!--Device-TaskOptions-timeout?: int-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。
