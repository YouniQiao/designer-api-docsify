# InhouseModuleInfo

```TypeScript
interface InhouseModuleInfo
```

Information about a module of an in-house application.

**Since:** 26.1.0

<!--Device-bundleManager-interface InhouseModuleInfo--><!--Device-bundleManager-interface InhouseModuleInfo-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## Modules to Import

```TypeScript
import { bundleManager } from '@kit.MDMKit';
```

## fd

```TypeScript
fd: number
```

File descriptor of the module package file, which is obtained by the caller by opening the package file in the read-only mode in its own sandbox, and can be obtained via the [openSync](../../apis-core-file-kit/arkts-apis/arkts-corefile-file-fs-opensync-f.md) API of file.fs. The value must be greater than or equal to 0.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-InhouseModuleInfo-fd: number--><!--Device-InhouseModuleInfo-fd: number-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## name

```TypeScript
name: string
```

Name of the module, which is the module name specified in the installation manifest, instead of the bundle name or app identifier of the application. The value must not be an empty string.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-InhouseModuleInfo-name: string--><!--Device-InhouseModuleInfo-name: string-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager
