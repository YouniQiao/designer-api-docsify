# @ohos.enterprise.virtualManager(虚拟服务管理)

**virtualManager**模块提供虚拟设备管理能力。

**起始版本：** 26.1.0

<!--Device-unnamed-declare namespace virtualManager--><!--Device-unnamed-declare namespace virtualManager-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

## 导入模块

```TypeScript
import { virtualManager } from '@kit.MDMKit';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| [addDisallowedRunningApps](arkts-mdm-virtualmanager-adddisallowedrunningapps-f.md#adddisallowedrunningapps-1) | 将应用添加至运行禁止名单。添加后，名单中的应用无法运行。例如，企业可将非企业应用或未授权应用添加至运行禁止名单，防止其在企业设备上运行。 |
| [addDisallowedUninstallApps](arkts-mdm-virtualmanager-adddisalloweduninstallapps-f.md#adddisalloweduninstallapps-1) | 将应用添加至应用卸载禁止名单。添加后，名单中的应用无法被卸载。例如，企业可将必要的企业应用添加至卸载禁止名单，防止其被误卸载，保障企业设备管理的安全。 |
| [getDisallowedRunningApps](arkts-mdm-virtualmanager-getdisallowedrunningapps-f.md#getdisallowedrunningapps-1) | 获取应用运行禁止名单。 |
| [getDisallowedUninstallApps](arkts-mdm-virtualmanager-getdisalloweduninstallapps-f.md#getdisalloweduninstallapps-1) | 获取应用卸载禁止名单。 |
| [installVirtualApp](arkts-mdm-virtualmanager-installvirtualapp-f.md#installvirtualapp-1) | 在虚拟设备上安装应用。例如，企业可在虚拟设备上安装指定的企业应用，以满足企业设备管理和测试的需求。 |
| [removeDisallowedRunningApps](arkts-mdm-virtualmanager-removedisallowedrunningapps-f.md#removedisallowedrunningapps-1) | 将应用从运行禁止名单中移除。移除后，应用可正常运行。例如，当企业不再需要禁止某些应用运行时，可将其从禁止名单中移除。 |
| [removeDisallowedUninstallApps](arkts-mdm-virtualmanager-removedisalloweduninstallapps-f.md#removedisalloweduninstallapps-1) | 将应用从应用卸载禁止名单中移除。移除后，应用可正常卸载。例如，当企业不再需要保护某些应用时，可将其从禁止名单中移除，以允许正常卸载。 |
