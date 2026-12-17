# @ohos.userIAM.companionDeviceAuth(Companion Device Authentication)

The **companionDeviceAuth** module is an important part of the OpenHarmony User Identity Authentication System(UserIAM) and is dedicated to accompanying device authentication management. This module provides capabilities such as device query, subscription, and service scope management for system applications. Design logic: Accompanying device authentication adopts the mode in which the host cooperates with the companion device. The primary device adds another device as a companion device through the binding process. During the binding process, the two ends complete key negotiation and distribute the initial authentication token. The authentication mode includes token authentication and delegated authentication. Token authentication calculates the message authentication code(MAC) based on the token issued by the master device to the companion device to complete identity verification. Delegated authentication: The master device entrusts the companion device to perform local authentication and return the result. The token issued by the master device carries the authentication trust level. The life cycle of the token includes issuing, timeout, revocation, and offline of the associated device. The authentication state of the companion device is determined by the token life cycle and the authentication hold state(such as the wearing state and the connected state). An application subscribes to the template status, available device changes, and continuous authentication status through the status listener. The system proactively notifies the changes through callback. This module is mainly used in the following scenarios: - Manage the authentication relationship between the associated equipment and the main equipment. - Query and subscribe to status changes of associated devices. - Manage the scope of services supported by the companion equipment. - Implement continuous authentication. - Handles device selection and registration.

**Since:** 23

<!--Device-unnamed-declare namespace companionDeviceAuth--><!--Device-unnamed-declare namespace companionDeviceAuth-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.CompanionDeviceAuth

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { companionDeviceAuth } from '@kit.UserAuthenticationKit';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [getStatusMonitor](arkts-userauthentication-companiondeviceauth-getstatusmonitor-f-sys.md#getstatusmonitor-1) | Obtains the status monitor. This API is used to obtain the status monitor object of a specified user. The object can be used to query and subscribe to the template status, continuous authentication status, and available device status of the companion device. |
| [registerDeviceSelectCallback](arkts-userauthentication-companiondeviceauth-registerdeviceselectcallback-f-sys.md#registerdeviceselectcallback-1) | Registers a callback for companion device selection. When the system requires the user to select a companion device, this callback is triggered. The application needs to return the information about the selected device in the callback. Through this callback, the application can implement custom device selection logic, for example, displaying a device selection screen for the user to select a device. |
| [registerPasscodePromptCallback](arkts-userauthentication-companiondeviceauth-registerpasscodepromptcallback-f-sys.md#registerpasscodepromptcallback-1) | Registers a passcode request callback. This callback is invoked when the system requests a passcode. If a callback has already been registered, the new callback replaces the original one. |
| [unregisterDeviceSelectCallback](arkts-userauthentication-companiondeviceauth-unregisterdeviceselectcallback-f-sys.md#unregisterdeviceselectcallback-1) | Unregisters a callback for companion device selection. After the callback is unregistered, the system will no longer invoke the device selection callback registered by the application, and the device selection will fall back to the default system behavior. |
| [unregisterPasscodePromptCallback](arkts-userauthentication-companiondeviceauth-unregisterpasscodepromptcallback-f-sys.md#unregisterpasscodepromptcallback-1) | Unregisters the passcode request callback. After unregistration, the system no longer invokes the passcode request callback registered by the application. |
| [updateEnabledBusinessIds](arkts-userauthentication-companiondeviceauth-updateenabledbusinessids-f-sys.md#updateenabledbusinessids-1) | Updates the business scope supported by the specified companion device template. This API is used to modify the list of business IDs enabled for a registered template, thereby controlling the business scenarios in which the template can be used. This API uses a promise to return the result. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [ContinuousAuthParam](arkts-userauthentication-companiondeviceauth-continuousauthparam-i-sys.md) | Defines continuous authentication parameters. They are used to configure parameters related to the subscription to the continuous authentication status, for example, specifying the target template to be subscribed to. |
| [DeviceKey](arkts-userauthentication-companiondeviceauth-devicekey-i-sys.md) | Defines the device identifier. It is used to uniquely identify a device and its user, and contains information such as the device ID type, device ID, device user ID, and device sub-identity credential ID. |
| [DeviceSelectResult](arkts-userauthentication-companiondeviceauth-deviceselectresult-i-sys.md) | Returns the result of companion device selection. It is used to return the device information and extended context selected by the user in the device selection callback. |
| [DeviceStatus](arkts-userauthentication-companiondeviceauth-devicestatus-i-sys.md) | Defines the device status information. It is used to describe the current status of a companion device, including the device service identifier, user name, model information, device name, online status, list of supported business IDs, and device sub-identity credential name. |
| [PasscodePromptParams](arkts-userauthentication-companiondeviceauth-passcodepromptparams-i-sys.md) | Defines the parameters of a passcode input request, used to pass context information such as the challenge value. |
| [StatusMonitor](arkts-userauthentication-companiondeviceauth-statusmonitor-i-sys.md) | Status listener object. Monitors or obtains information such as the template status, continuous authentication status, and device status. Get this object through [getStatusMonitor()](arkts-userauthentication-companiondeviceauth-getstatusmonitor-f-sys.md). |
| [TemplateStatus](arkts-userauthentication-companiondeviceauth-templatestatus-i-sys.md) | Describes the complete status information about a registered companion device authentication template, including the template ID, data confirmation status, validity, user ID, time when the template is added, supported services, and associated device status. |
<!--DelEnd-->

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [AvailableDeviceStatusCallback](arkts-userauthentication-companiondeviceauth-availabledevicestatuscallback-t-sys.md) | Defines the callback triggered for receiving notifications of available device status changes. When the list of available devices changes (for example, a new device goes online or a device goes offline), the system notifies the application through this callback. |
| [ContinuousAuthStatusCallback](arkts-userauthentication-companiondeviceauth-continuousauthstatuscallback-t-sys.md) | Defines the callback triggered for receiving notifications of continuous authentication status changes. When the authentication status of a companion device changes, the system applies the current authentication result and authentication trust level through this callback notification. |
| [DeviceSelectCallback](arkts-userauthentication-companiondeviceauth-deviceselectcallback-t-sys.md) | Defines the callback triggered for the companion device selection. When the system requires the user to select a companion device (for example, when adding a template or performing authentication), this callback is triggered. The application needs to return the information about the selected device. |
| [PasscodePromptCallback](arkts-userauthentication-companiondeviceauth-passcodepromptcallback-t-sys.md) | Defines the callback type for a passcode request. When the system requires the user to enter a passcode, this callback is invoked, and the application needs to submit the passcode entered by the user through the **submit** callback. |
| [PasscodeSubmitCallback](arkts-userauthentication-companiondeviceauth-passcodesubmitcallback-t-sys.md) | Defines the passcode submission callback. The application submits the passcode entered by the user to the system through this callback. |
| [TemplateStatusCallback](arkts-userauthentication-companiondeviceauth-templatestatuscallback-t-sys.md) | Defines the callback triggered for receiving notifications of template status changes. When the template status changes (for example, the template is added, deleted, or its validity changes), the system notifies the application through this callback. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [BusinessId](arkts-userauthentication-companiondeviceauth-businessid-e-sys.md) | Enumerates business IDs. A business ID uniquely identifies a business scenario supported by the companion device. The business scenarios supported by different companion devices vary according to the authentication security. For example, executing voice commands without screen unlocking. |
| [DeviceIdType](arkts-userauthentication-companiondeviceauth-deviceidtype-e-sys.md) | Enumerates device ID types. They are used to define the device service identifier type. System-defined types and vendor-defined types are supported. |
| [SelectPurpose](arkts-userauthentication-companiondeviceauth-selectpurpose-e-sys.md) | Selects the purpose of the companion device. |
<!--DelEnd-->
