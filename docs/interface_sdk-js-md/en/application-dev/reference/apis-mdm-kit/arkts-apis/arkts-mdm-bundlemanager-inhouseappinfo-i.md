# InhouseAppInfo

```TypeScript
interface InhouseAppInfo
```

Installation information of an in-house application.

**Since:** 26.1.0

<!--Device-bundleManager-interface InhouseAppInfo--><!--Device-bundleManager-interface InhouseAppInfo-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## Modules to Import

```TypeScript
import { bundleManager } from '@kit.MDMKit';
```

## manifest

```TypeScript
manifest: Record<string, Object>
```

Installation manifest of the application, in the JSON5 object format, which is assembled by the developer according to the format defined by the enterprise's own application publishing platform. The bundle name of the application to install is taken from the **app.bundleName** field inside the manifest.

**Type:** Record&lt;string, Object&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-InhouseAppInfo-manifest: Record<string, Object>--><!--Device-InhouseAppInfo-manifest: Record<string, Object>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## moduleInfos

```TypeScript
moduleInfos?: Array<InhouseModuleInfo>
```

Offline package files of the application to be installed. The states of this field are not equivalent to each other: **not specified** means no offline package is provided, and the module package files are obtained from the download URLs in the manifest; **an empty array** means an explicitly empty module list is transmitted to the installation task, which the task handles differently from the case where this field is not specified; **a non-empty array** means the module package files are read from the file descriptors, and the download URLs in the manifest are ignored.

**Type:** Array&lt;[InhouseModuleInfo](arkts-mdm-bundlemanager-inhousemoduleinfo-i.md)&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-InhouseAppInfo-moduleInfos?: Array<InhouseModuleInfo>--><!--Device-InhouseAppInfo-moduleInfos?: Array<InhouseModuleInfo>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager
