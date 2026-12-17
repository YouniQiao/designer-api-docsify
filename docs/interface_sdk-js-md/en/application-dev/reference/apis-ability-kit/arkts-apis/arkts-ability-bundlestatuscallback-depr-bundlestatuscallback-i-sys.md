# BundleStatusCallback (System API)

```TypeScript
export interface BundleStatusCallback
```

The module provides callbacks for bundle status changes. The changes can be obtained through on.

> **NOTE:** 
> 
> The initial APIs of this module are supported since API version 8. Newly added APIs will be
> marked with a superscript to indicate their earliest API version.
> 
> The APIs of this module have been deprecated since API version 9. No substitute is provided.
> 
> This is a system API.

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [bundleMonitor/bundleMonitor](arkts-ability-bundle-bundlemonitor.md)

**Required permissions:** [ohos.permission.LISTEN_BUNDLE_CHANGE](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionlisten_bundle_change)

<!--Device-unnamed-export interface BundleStatusCallback--><!--Device-unnamed-export interface BundleStatusCallback-End-->

**System capability:** SystemCapability.BundleManager.BundleFramework

**System API:** This is a system API.

## add

```TypeScript
add: (bundleName: string, userId: number) => void
```

Used to obtain information when a bundle is installed.

**Type:** (bundleName: string, userId: number) =&gt; void

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| bundleName | string | Yes |  |
| userId | number | Yes |  |

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [BundleChangedInfo](arkts-ability-bundlemonitor-bundlechangedinfo-i-sys.md)

**Required permissions:** [ohos.permission.LISTEN_BUNDLE_CHANGE](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionlisten_bundle_change)

<!--Device-BundleStatusCallback-add: (bundleName: string, userId: number) => void--><!--Device-BundleStatusCallback-add: (bundleName: string, userId: number) => void-End-->

**System capability:** SystemCapability.BundleManager.BundleFramework

**System API:** This is a system API.

## remove

```TypeScript
remove: (bundleName: string, userId: number) => void
```

Used to obtain information when a bundle is uninstalled.

**Type:** (bundleName: string, userId: number) =&gt; void

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| bundleName | string | Yes |  |
| userId | number | Yes |  |

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [BundleChangedInfo](arkts-ability-bundlemonitor-bundlechangedinfo-i-sys.md)

**Required permissions:** [ohos.permission.LISTEN_BUNDLE_CHANGE](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionlisten_bundle_change)

<!--Device-BundleStatusCallback-remove: (bundleName: string, userId: number) => void--><!--Device-BundleStatusCallback-remove: (bundleName: string, userId: number) => void-End-->

**System capability:** SystemCapability.BundleManager.BundleFramework

**System API:** This is a system API.

## update

```TypeScript
update: (bundleName: string, userId: number) => void
```

Used to obtain information when a bundle is updated.

**Type:** (bundleName: string, userId: number) =&gt; void

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| bundleName | string | Yes |  |
| userId | number | Yes |  |

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [BundleChangedInfo](arkts-ability-bundlemonitor-bundlechangedinfo-i-sys.md)

**Required permissions:** [ohos.permission.LISTEN_BUNDLE_CHANGE](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionlisten_bundle_change)

<!--Device-BundleStatusCallback-update: (bundleName: string, userId: number) => void--><!--Device-BundleStatusCallback-update: (bundleName: string, userId: number) => void-End-->

**System capability:** SystemCapability.BundleManager.BundleFramework

**System API:** This is a system API.
