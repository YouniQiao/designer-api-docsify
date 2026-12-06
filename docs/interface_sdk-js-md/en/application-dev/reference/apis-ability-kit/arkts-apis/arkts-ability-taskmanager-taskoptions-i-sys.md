# TaskOptions (System API)

```TypeScript
export interface TaskOptions
```

Task startup configuration.

**Since:** 26.1.0

<!--Device-taskManager-export interface TaskOptions--><!--Device-taskManager-export interface TaskOptions-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { taskManager } from '@kit.AbilityKit';
```

## timeout

```TypeScript
timeout?: number
```

Task timeout duration, in seconds. The value ranges from 1 to 86400. The value must be an integer. If this parameter is not transferred, the system parameter is used for the task timeout window. The default value is 600 seconds.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-TaskOptions-timeout?: int--><!--Device-TaskOptions-timeout?: int-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.
