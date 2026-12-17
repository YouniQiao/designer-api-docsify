# InhouseAppInfo

```TypeScript
interface InhouseAppInfo
```

In-house应用的安装信息。

**起始版本：** 26.1.0

<!--Device-bundleManager-interface InhouseAppInfo--><!--Device-bundleManager-interface InhouseAppInfo-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

## 导入模块

```TypeScript
import { bundleManager } from '@kit.MDMKit';
```

## manifest

```TypeScript
manifest: Record<string, Object>
```

待安装应用的安装清单，JSON5对象格式，由开发者按企业自有应用发布平台约定的格式自行组装。待安装应用的包名取自清单内部的app.bundleName字段。

**类型：** Record&lt;string, Object&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-InhouseAppInfo-manifest: Record<string, Object>--><!--Device-InhouseAppInfo-manifest: Record<string, Object>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

## moduleInfos

```TypeScript
moduleInfos?: Array<InhouseModuleInfo>
```

待安装应用的模块离线包体文件。该字段的三种写法语义互不等价：**不传入该字段**表示不带离线包，模块包体文件从安装清单中的下载链接获取；**传入空数组**表示显式声明模块列表为空，与不传入该字段按不同情况处理；**传入非空数组**表示从文件描述符读取模块包体文件，忽略安装清单中的下载链接。

**类型：** Array&lt;[InhouseModuleInfo](arkts-mdm-bundlemanager-inhousemoduleinfo-i.md)&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-InhouseAppInfo-moduleInfos?: Array<InhouseModuleInfo>--><!--Device-InhouseAppInfo-moduleInfos?: Array<InhouseModuleInfo>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager
