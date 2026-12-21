# @ohos.enterprise.virtualManager(Virtual service management)

The **virtualManager** module provides virtual device management capabilities.

**Since:** 26.1.0

<!--Device-unnamed-declare namespace virtualManager--><!--Device-unnamed-declare namespace virtualManager-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## Modules to Import

```TypeScript
import { virtualManager } from '@kit.MDMKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [addAllowedInstallApps](arkts-mdm-virtualmanager-addallowedinstallapps-f.md#addallowedinstallapps-1) | Adds applications to the installation allowlist. After being added, only applications on the allowlist can be installed. For example, an enterprise can add only approved enterprise applications to the installation allowlist to ensure that only authorized applications are installed on enterprise devices. |
| [addDisallowedInstallApps](arkts-mdm-virtualmanager-adddisallowedinstallapps-f.md#adddisallowedinstallapps-1) | Adds applications to the installation blocklist. After being added, applications in the blocklist cannot be installed. For example, an enterprise can add non-enterprise or unauthorized applications to the installation blocklist to prevent them from being installed on enterprise devices. |
| [addDisallowedRunningApps](arkts-mdm-virtualmanager-adddisallowedrunningapps-f.md#adddisallowedrunningapps-1) | Adds applications to the running blocklist. After being added, applications in the blocklist cannot run. For example, an enterprise can add non-enterprise or unauthorized applications to the running blocklist to prevent them from running on enterprise devices. |
| [addDisallowedUninstallApps](arkts-mdm-virtualmanager-adddisalloweduninstallapps-f.md#adddisalloweduninstallapps-1) | Adds applications to the uninstallation blocklist. After being added, the applications in the blocklist cannot be uninstalled. For example, an enterprise can add necessary enterprise applications to the uninstallation blocklist to prevent them from being uninstalled by mistake, ensuring the security of enterprise device management. |
| [getAllowedInstallApps](arkts-mdm-virtualmanager-getallowedinstallapps-f.md#getallowedinstallapps-1) | Obtains the installation allowlist. |
| [getDisallowedInstallApps](arkts-mdm-virtualmanager-getdisallowedinstallapps-f.md#getdisallowedinstallapps-1) | Obtains the installation blocklist. |
| [getDisallowedRunningApps](arkts-mdm-virtualmanager-getdisallowedrunningapps-f.md#getdisallowedrunningapps-1) | Obtains the applications in the running blocklist. |
| [getDisallowedUninstallApps](arkts-mdm-virtualmanager-getdisalloweduninstallapps-f.md#getdisalloweduninstallapps-1) | Obtains applications in the uninstallation blocklist. |
| [installVirtualApp](arkts-mdm-virtualmanager-installvirtualapp-f.md#installvirtualapp-1) | Install the application on the virtual appliance. For example, an enterprise can install specified enterprise applications on virtual appliances to meet enterprise device management and testing requirements. |
| [removeAllowedInstallApps](arkts-mdm-virtualmanager-removeallowedinstallapps-f.md#removeallowedinstallapps-1) | Removes applications from the installation allowlist. After being removed, the restriction that only applications on the allowlist can be installed is lifted. For example, when an enterprise no longer needs to restrict application installation, it can remove applications from the allowlist. |
| [removeDisallowedInstallApps](arkts-mdm-virtualmanager-removedisallowedinstallapps-f.md#removedisallowedinstallapps-1) | Removes applications from the installation blocklist. After being removed, applications can be installed normally. For example, when an enterprise no longer needs to prevent certain applications from being installed, it can remove them from the blocklist. |
| [removeDisallowedRunningApps](arkts-mdm-virtualmanager-removedisallowedrunningapps-f.md#removedisallowedrunningapps-1) | Removes applications from the running blocklist. After being removed, applications can run normally. For example, an enterprise can remove applications that no longer need to be blocked from the running blocklist. |
| [removeDisallowedUninstallApps](arkts-mdm-virtualmanager-removedisalloweduninstallapps-f.md#removedisalloweduninstallapps-1) | Removes applications from the uninstallation blocklist. After being removed, the applications can be uninstalled normally. For example, when an enterprise no longer needs to protect certain applications, it can remove them from the blocklist to allow normal uninstallation. |
