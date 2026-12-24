# CliCmdInfo

```TypeScript
interface CliCmdInfo
```

Command line interface (CLI) command information.

**Since:** 26.0.0

<!--Device-abilityToolAccessCtrl-interface CliCmdInfo--><!--Device-abilityToolAccessCtrl-interface CliCmdInfo-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## cliCmdName

```TypeScript
cliCmdName: string
```

Specifies the name of a CLI command. Enter the CLI command name supported by the system, for example, ohos-batteryManager. The value contains a maximum of 512 bytes and cannot be empty.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-CliCmdInfo-cliCmdName: string--><!--Device-CliCmdInfo-cliCmdName: string-End-->

**System capability:** SystemCapability.Security.Asset

## subCliCmdName

```TypeScript
subCliCmdName: string
```

Specifies the name of a CLI subcommand. Enter the name of the subcommand supported by the specified CLI command, for example,'total-energy'. The value contains a maximum of 512 bytes and can be an empty string.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-CliCmdInfo-subCliCmdName: string--><!--Device-CliCmdInfo-subCliCmdName: string-End-->

**System capability:** SystemCapability.Security.Asset
