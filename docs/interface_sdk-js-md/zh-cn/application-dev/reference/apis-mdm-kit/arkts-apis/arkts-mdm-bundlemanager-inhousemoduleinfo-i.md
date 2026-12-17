# InhouseModuleInfo

```TypeScript
interface InhouseModuleInfo
```

In-house应用的模块信息。

**起始版本：** 26.1.0

<!--Device-bundleManager-interface InhouseModuleInfo--><!--Device-bundleManager-interface InhouseModuleInfo-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

## 导入模块

```TypeScript
import { bundleManager } from '@kit.MDMKit';
```

## fd

```TypeScript
fd: number
```

模块包体文件的文件描述符，由调用方在自身沙箱内以只读方式打开包体文件获取，可以通过file.fs的[openSync](../../apis-core-file-kit/arkts-apis/arkts-corefile-file-fs-opensync-f.md)接口获取。取值应大于等于0。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-InhouseModuleInfo-fd: number--><!--Device-InhouseModuleInfo-fd: number-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

## name

```TypeScript
name: string
```

模块名称，为安装清单中约定的模块名，不是应用的包名或应用标识。取值不能为空字符串。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-InhouseModuleInfo-name: string--><!--Device-InhouseModuleInfo-name: string-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager
