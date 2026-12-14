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
| [addDisallowedRunningApps](arkts-mdm-virtualmanager-adddisallowedrunningapps-f.md#adddisallowedrunningapps-1) | Adds applications to the running blocklist. After being added, applications in the blocklist cannot run. For example, an enterprise can add non-enterprise or unauthorized applications to the running blocklist to prevent them from running on enterprise devices. |
| [getDisallowedRunningApps](arkts-mdm-virtualmanager-getdisallowedrunningapps-f.md#getdisallowedrunningapps-1) | Obtains the applications in the running blocklist. |
| [removeDisallowedRunningApps](arkts-mdm-virtualmanager-removedisallowedrunningapps-f.md#removedisallowedrunningapps-1) | Removes applications from the running blocklist. After being removed, applications can run normally. For example, an enterprise can remove applications that no longer need to be blocked from the running blocklist. |
