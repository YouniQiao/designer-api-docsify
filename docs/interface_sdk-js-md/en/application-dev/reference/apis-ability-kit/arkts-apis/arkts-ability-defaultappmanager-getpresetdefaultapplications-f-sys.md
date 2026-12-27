# getPresetDefaultApplications (System API)

## Modules to Import

```TypeScript
import { defaultAppManager } from '@kit.AbilityKit';
```

## getPresetDefaultApplications

```TypeScript
function getPresetDefaultApplications(appType?: ApplicationType): Promise<Map<ApplicationType, BundleInfo>>
```

Obtains the list of system preset default applications. If appType is not passed, all default applications are returned. If appType is passed, only the default applications of that type are returned.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.GET_DEFAULT_APPLICATION](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionget_default_application)

**Model restriction:** This API can be used only in the stage model.

<!--Device-defaultAppManager-function getPresetDefaultApplications(appType?: ApplicationType): Promise<Map<ApplicationType, BundleInfo>>--><!--Device-defaultAppManager-function getPresetDefaultApplications(appType?: ApplicationType): Promise<Map<ApplicationType, BundleInfo>>-End-->

**System capability:** SystemCapability.BundleManager.BundleFramework.DefaultApp

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| appType | [ApplicationType](arkts-ability-defaultappmanager-applicationtype-e.md) | No | Passed [ApplicationType](arkts-ability-defaultappmanager-applicationtype-e.md) enum value. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;Map&lt;[ApplicationType](arkts-ability-defaultappmanager-applicationtype-e.md), [BundleInfo](arkts-ability-bundleinfo-i.md)&gt;&gt; | Promise used to return the list of system preset default applications. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [17700023](../errorcode-bundle.md#17700023-default-application-does-not-exist) | The specified default app does not exist. |
| [17700025](../errorcode-bundle.md#17700025-invalid-type) | The specified type is invalid. |
| [17700101](../errorcode-bundle.md#17700101-bundle-manager-service-abnormal) | Bundle manager service exception. |
