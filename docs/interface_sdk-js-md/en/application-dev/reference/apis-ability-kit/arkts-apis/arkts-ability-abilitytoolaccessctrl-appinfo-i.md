# AppInfo

```TypeScript
interface AppInfo
```

Indicates application information.

**Since:** 26.1.0

<!--Device-abilityToolAccessCtrl-interface AppInfo--><!--Device-abilityToolAccessCtrl-interface AppInfo-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## bundleName

```TypeScript
bundleName: string
```

Application package name, which uniquely identifies an application.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-AppInfo-bundleName: string--><!--Device-AppInfo-bundleName: string-End-->

**System capability:** SystemCapability.Security.Asset

## index

```TypeScript
index: number
```

Application twin index. The value 0 indicates the main application, and a value greater than 0 indicates the corresponding twin application.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-AppInfo-index: number--><!--Device-AppInfo-index: number-End-->

**System capability:** SystemCapability.Security.Asset
