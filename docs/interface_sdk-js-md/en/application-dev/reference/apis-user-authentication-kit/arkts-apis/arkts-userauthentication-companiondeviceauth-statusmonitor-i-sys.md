# StatusMonitor (System API)

```TypeScript
interface StatusMonitor
```

Status listener object. Monitors or obtains information such as the template status, continuous authentication status, and device status. Get this object through [getStatusMonitor()](arkts-userauthentication-companiondeviceauth-getstatusmonitor-f-sys.md).

**Since:** 23

<!--Device-companionDeviceAuth-interface StatusMonitor--><!--Device-companionDeviceAuth-interface StatusMonitor-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { companionDeviceAuth } from '@kit.UserAuthenticationKit';
```

## getTemplateStatus

```TypeScript
getTemplateStatus(): Promise<TemplateStatus[]>
```

Obtains the status of the associated device template. This command is used to query the status information about all registered associated device authentication profiles of the current user, including the profile validity, supported service scope, and associated device status. Use Promise asynchronous callbacks. Data source: Memory snapshot of the template status maintained by the system service(UserIAM), which is not queried across devices in real time. Different from onTemplateChange(), getTemplateStatus() is used to obtain the snapshot of the current template status at a time, which is suitable for active query. onTemplateChange() is used to continuously subscribe to template status changes and is suitable for real-time response. Use getTemplateStatus() to obtain the status only once. Use onTemplateChange() to continuously listen to changes.

**Since:** 23

**Required permissions:** [ohos.permission.USE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_idm)

**Model restriction:** This API can be used only in the stage model.

<!--Device-StatusMonitor-getTemplateStatus(): Promise<TemplateStatus[]>--><!--Device-StatusMonitor-getTemplateStatus(): Promise<TemplateStatus[]>-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[TemplateStatus](arkts-userauthentication-companiondeviceauth-templatestatus-i-sys.md)[]&gt; | Promise used to return the status list of all templates of the current user. The status of each template contains the template ID, validity, and device information. If the operation fails, an error code is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [32600001](../errorcode-useriam.md#32600001-system-service-not-working-properly) | The system service is not working properly. Please try again later. |

## offAvailableDeviceChange

```TypeScript
offAvailableDeviceChange(callback?: AvailableDeviceStatusCallback): void
```

Unsubscribes from the available companion device status change. The **callback** parameter specifies the callback to unregister. If no callback is passed, all registered callbacks are unregistered.

**Since:** 23

**Required permissions:** [ohos.permission.USE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_idm)

**Model restriction:** This API can be used only in the stage model.

<!--Device-StatusMonitor-offAvailableDeviceChange(callback?: AvailableDeviceStatusCallback): void--><!--Device-StatusMonitor-offAvailableDeviceChange(callback?: AvailableDeviceStatusCallback): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [AvailableDeviceStatusCallback](arkts-userauthentication-companiondeviceauth-availabledevicestatuscallback-t-sys.md) | No | Callback function previously registered with onAvailableDeviceChange(). When this parameter is specified, only the specified callback is canceled. When this parameter is omitted, all registered callbacks are canceled. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [32600001](../errorcode-useriam.md#32600001-system-service-not-working-properly) | The system service is not working properly. Please try again later. |

## offContinuousAuthChange

```TypeScript
offContinuousAuthChange(callback?: ContinuousAuthStatusCallback): void
```

Unsubscribes from the continuous authentication status change event of the companion device. After unsubscription, the application no longer receives continuous authentication status change notifications. The **callback** parameter specifies the callback to unregister. If no callback is passed, all registered callbacks are unregistered.

**Since:** 23

**Required permissions:** [ohos.permission.USE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_idm)

**Model restriction:** This API can be used only in the stage model.

<!--Device-StatusMonitor-offContinuousAuthChange(callback?: ContinuousAuthStatusCallback): void--><!--Device-StatusMonitor-offContinuousAuthChange(callback?: ContinuousAuthStatusCallback): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [ContinuousAuthStatusCallback](arkts-userauthentication-companiondeviceauth-continuousauthstatuscallback-t-sys.md) | No | Callback function previously registered with onContinuousAuthChange(). When this parameter is specified, only the specified callback is canceled. When this parameter is omitted, all registered callbacks are canceled. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [32600001](../errorcode-useriam.md#32600001-system-service-not-working-properly) | The system service is not working properly. Please try again later. |

## offTemplateChange

```TypeScript
offTemplateChange(callback?: TemplateStatusCallback): void
```

Unsubscribes from template status changes.

**Since:** 23

**Required permissions:** [ohos.permission.USE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_idm)

**Model restriction:** This API can be used only in the stage model.

<!--Device-StatusMonitor-offTemplateChange(callback?: TemplateStatusCallback): void--><!--Device-StatusMonitor-offTemplateChange(callback?: TemplateStatusCallback): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [TemplateStatusCallback](arkts-userauthentication-companiondeviceauth-templatestatuscallback-t-sys.md) | No | Callback for the template status event. If this parameter is specified, only this callback is unregistered; if it is omitted, all registered callbacks are unregistered. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [32600001](../errorcode-useriam.md#32600001-system-service-not-working-properly) | The system service is not working properly. Please try again later. |

## onAvailableDeviceChange

```TypeScript
onAvailableDeviceChange(callback: AvailableDeviceStatusCallback): void
```

Subscribes to the events for status changes of companion devices that can be added. This API uses an asynchronous callback to return the result.

Trigger mechanism: the callback is triggered when the list of companion devices that can be added changes (for example, a new device comes online, a device goes offline, or a device binding relationship changes). The current list is pushed once immediately upon subscription.

**Since:** 23

**Required permissions:** [ohos.permission.USE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_idm)

**Model restriction:** This API can be used only in the stage model.

<!--Device-StatusMonitor-onAvailableDeviceChange(callback: AvailableDeviceStatusCallback): void--><!--Device-StatusMonitor-onAvailableDeviceChange(callback: AvailableDeviceStatusCallback): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [AvailableDeviceStatusCallback](arkts-userauthentication-companiondeviceauth-availabledevicestatuscallback-t-sys.md) | Yes | Callback invoked when the available device status changes. Triggered when the list of addable devices changes (for example, a new device comes online or a device goes offline). The callback parameter is the device status list. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [32600001](../errorcode-useriam.md#32600001-system-service-not-working-properly) | The system service is not working properly. Please try again later. |

## onContinuousAuthChange

```TypeScript
onContinuousAuthChange(param: ContinuousAuthParam, callback: ContinuousAuthStatusCallback): void
```

This interface is used to subscribe to the continuous authentication status of the associated device. Use callback asynchronous callback. Continuous authentication: The continuous authentication state indicates whether the companion device holds a valid authentication token. When the token is issued(authentication is passed), the token times out, the associated device is offline, or the token is revoked, the status changes and a callback is triggered. authTrustLevel is the highest authentication trust level in the current valid token. Notify only when the certification trust level changes. The current status is pushed immediately during subscription.

**Since:** 23

**Required permissions:** [ohos.permission.USE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_idm)

**Model restriction:** This API can be used only in the stage model.

<!--Device-StatusMonitor-onContinuousAuthChange(param: ContinuousAuthParam, callback: ContinuousAuthStatusCallback): void--><!--Device-StatusMonitor-onContinuousAuthChange(param: ContinuousAuthParam, callback: ContinuousAuthStatusCallback): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| param | [ContinuousAuthParam](arkts-userauthentication-companiondeviceauth-continuousauthparam-i-sys.md) | Yes | Subscription parameters, which can specify the target template through the templateId field. |
| callback | [ContinuousAuthStatusCallback](arkts-userauthentication-companiondeviceauth-continuousauthstatuscallback-t-sys.md) | Yes | Callback invoked when the continuous authentication status changes. The callback parameters are the authentication result (**isAuthPassed**) and the authentication trust level (**authTrustLevel**). |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [32600001](../errorcode-useriam.md#32600001-system-service-not-working-properly) | The system service is not working properly. Please try again later. |
| [32600002](../errorcode-useriam.md#32600002-template-not-found) | The template is not found. |

## onTemplateChange

```TypeScript
onTemplateChange(callback: TemplateStatusCallback): void
```

Subscribes to template status change events. This API uses an asynchronous callback to return the result.

Trigger timing: triggered when the template status changes, including changes to the enabled business ID, validity changes, associated device online/offline or status changes, and templates being added to or removed from the IDM. A snapshot of the current status is pushed once immediately upon subscription; no repeated notification is sent when the status remains unchanged.

**Since:** 23

**Required permissions:** [ohos.permission.USE_USER_IDM](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionuse_user_idm)

**Model restriction:** This API can be used only in the stage model.

<!--Device-StatusMonitor-onTemplateChange(callback: TemplateStatusCallback): void--><!--Device-StatusMonitor-onTemplateChange(callback: TemplateStatusCallback): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [TemplateStatusCallback](arkts-userauthentication-companiondeviceauth-templatestatuscallback-t-sys.md) | Yes | Callback invoked when the template status changes (for example, addition, deletion, or validity change). The callback parameter is a list of template statuses. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [32600001](../errorcode-useriam.md#32600001-system-service-not-working-properly) | The system service is not working properly. Please try again later. |
