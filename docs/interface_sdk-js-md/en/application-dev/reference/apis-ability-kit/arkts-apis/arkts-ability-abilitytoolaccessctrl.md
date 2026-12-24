# @ohos.abilityToolAccessCtrl(Tool Access Control Management)

The tool access control module provides permission management capabilities for tools(CLI commands and APIs), including permission query, user authorization, and remote authorization. This module interface is used to query the permission status of CLI commands or APIs, authorize tool permissions, or manage remote devices.

**Since:** 26.0.0

<!--Device-unnamed-declare namespace abilityToolAccessCtrl--><!--Device-unnamed-declare namespace abilityToolAccessCtrl-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [queryControlAppStatus](arkts-ability-abilitytoolaccessctrl-querycontrolappstatus-f.md#querycontrolappstatus-1) | This interface is used to query the control permission status of a specified application. Use Promise asynchronous callback. Check whether each application in the input list is allowed or denied by an external tool. The result list corresponds to the input list in one-to-one order. Use Promise asynchronous callback. |
| [registerControlComponentResultCallback](arkts-ability-abilitytoolaccessctrl-registercontrolcomponentresultcallback-f.md#registercontrolcomponentresultcallback-1) | Registers the control component to simulate the click result callback. After registration, the result of each simulated click of the control component is returned through this callback. Only one callback can be registered in a process. Repeated registration overwrites the previously registered callback. |
| [requestControlAppPermissionFromUser](arkts-ability-abilitytoolaccessctrl-requestcontrolapppermissionfromuser-f.md#requestcontrolapppermissionfromuser-1) | This interface is used to request the control permission of a specified application from a user. The user dialog box is displayed to obtain the control authorization decision of the user for each application. The returned result reflects the user's decision to allow or reject each application and corresponds to the sequence of the input list. Use Promise asynchronous callbacks. |
| [requestToolTicket](arkts-ability-abilitytoolaccessctrl-requesttoolticket-f.md#requesttoolticket-1) | Obtain the execution authentication ticket of the CLI tool. Input the CLI command list. If the user has not authorized the required permissions of the CLI tool, the list of permissions to be authorized and their status are returned. If the user has granted all required permissions, the authenticated ticket is returned. Use Promise asynchronous callbacks. |
| [unregisterControlComponentResultCallback](arkts-ability-abilitytoolaccessctrl-unregistercontrolcomponentresultcallback-f.md#unregistercontrolcomponentresultcallback-1) | Callback of the simulated click result of the deregistration control component. Releases callback resources when a service ends. |

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [generateControlledDevicePackage](arkts-ability-abilitytoolaccessctrl-generatecontrolleddevicepackage-f-sys.md#generatecontrolleddevicepackage-1) | The controlled device generates a remote authorization request packet according to the permission query list. The generated package can be sent to the control device. After the integrity check is complete, the control device initiates user authorization confirmation. Use Promise asynchronous callbacks. |
| [generateControllerDevicePackage](arkts-ability-abilitytoolaccessctrl-generatecontrollerdevicepackage-f-sys.md#generatecontrollerdevicepackage-1) | On the control device, generate a remote authorization result package. The generated package can be sent to the controlled device. After the integrity check is complete, the permission is granted. Use Promise asynchronous callback. |
| [generateTaskChallenge](arkts-ability-abilitytoolaccessctrl-generatetaskchallenge-f-sys.md#generatetaskchallenge-1) | Generate challenge values based on task identity information. Use Promise asynchronous callbacks. |
| [generateTaskIdentity](arkts-ability-abilitytoolaccessctrl-generatetaskidentity-f-sys.md#generatetaskidentity-1) | Generates a task ID for an agent command. The function generates the ID based on the identity of the caller and basic task attributes, such as the task ID and task expiration time. Use Promise asynchronous callbacks. |
| [getRemoteGrantStatus](arkts-ability-abilitytoolaccessctrl-getremotegrantstatus-f-sys.md#getremotegrantstatus-1) | Query the enabling status of the remote authorization function. When this function is enabled, the device can initiate remote authorization. When this function is disabled, remote authorization is not allowed. Use Promise asynchronous callbacks. |
| [grantToolPermissionsByUser](arkts-ability-abilitytoolaccessctrl-granttoolpermissionsbyuser-f-sys.md#granttoolpermissionsbyuser-1) | Grant permissions to tools(CLI commands or API interfaces) based on user authorization results. After the authorization is successful, a ticket that can be used for permission verification is generated. Use Promise asynchronous callback. |
| [requestToolPermissions](arkts-ability-abilitytoolaccessctrl-requesttoolpermissions-f-sys.md#requesttoolpermissions-1) | This interface is used to query tool permissions based on specified operations. Checks the permission status of the CLI command or API specified in the operationInfo attribute of the input parameter permissionQuery, and returns the permission status, authorization status, and whether a user pop-up window is required for each operation. When permissionQuery.needTicket is set to true, a ticket is generated for remote authorization. Use Promise asynchronous callbacks. |
| [revokeTaskIdentity](arkts-ability-abilitytoolaccessctrl-revoketaskidentity-f-sys.md#revoketaskidentity-1) | Task ID of the batch cancellation agent command and the local cache of task attributes are deleted. Use Promise asynchronous callbacks. |
| [updateRemoteGrantStatus](arkts-ability-abilitytoolaccessctrl-updateremotegrantstatus-f-sys.md#updateremotegrantstatus-1) | Updates the status of the remote authorization function, and enables or disables the remote authorization function. When this function is enabled, the device can initiate remote authorization. When this function is disabled, remote authorization is not allowed. Use Promise asynchronous callbacks. |
| [verifyControlledDevicePackage](arkts-ability-abilitytoolaccessctrl-verifycontrolleddevicepackage-f-sys.md#verifycontrolleddevicepackage-1) | Verify the authorization request packet sent by the controlled device and check the message credential to ensure that the authorization request is valid. Use Promise asynchronous callbacks. |
| [verifyControllerDevicePackage](arkts-ability-abilitytoolaccessctrl-verifycontrollerdevicepackage-f-sys.md#verifycontrollerdevicepackage-1) | Verify the remote authorization result packet sent by the control device, and check the message credential and remote device information to ensure that the authorization result is valid. Use Promise asynchronous callbacks. |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [AppInfo](arkts-ability-abilitytoolaccessctrl-appinfo-i.md) | Indicates application information. |
| [CliCmdInfo](arkts-ability-abilitytoolaccessctrl-clicmdinfo-i.md) | Command line interface (CLI) command information. |
| [ControlAppStatusResult](arkts-ability-abilitytoolaccessctrl-controlappstatusresult-i.md) | Indicates the query result of the application control permission status. |
| [ControlComponentClickResult](arkts-ability-abilitytoolaccessctrl-controlcomponentclickresult-i.md) | Simulates the operation result. |
| [PermissionInfo](arkts-ability-abilitytoolaccessctrl-permissioninfo-i.md) | Indicates the permission information. |
| [TicketParams](arkts-ability-abilitytoolaccessctrl-ticketparams-i.md) | Indicates the parameter for generating a ticket. All fields are optional. Use the default values for the fields that are not transferred. |
| [TicketQueryResult](arkts-ability-abilitytoolaccessctrl-ticketqueryresult-i.md) | Indicates the ticket query result. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [AuthStatusInfo](arkts-ability-abilitytoolaccessctrl-authstatusinfo-i-sys.md) | Indicates the authorization status. |
| [OperationInfo](arkts-ability-abilitytoolaccessctrl-operationinfo-i-sys.md) | Indicates the operation information. |
| [PermissionInfo](arkts-ability-abilitytoolaccessctrl-permissioninfo-i-sys.md) | Indicates the permission information. |
| [PermissionQuery](arkts-ability-abilitytoolaccessctrl-permissionquery-i-sys.md) | Indicates the permission query information. |
| [PermissionQueryResult](arkts-ability-abilitytoolaccessctrl-permissionqueryresult-i-sys.md) | Indicates the permission query result. |
| [RemoteAuthPackage](arkts-ability-abilitytoolaccessctrl-remoteauthpackage-i-sys.md) | Indicates a remote authorization package. |
| [RemoteControlParams](arkts-ability-abilitytoolaccessctrl-remotecontrolparams-i-sys.md) | Indicates the remote control interaction parameter. |
| [RemoteInfo](arkts-ability-abilitytoolaccessctrl-remoteinfo-i-sys.md) | Indicates the information about the remote device. |
| [RemoteUserAuthItem](arkts-ability-abilitytoolaccessctrl-remoteuserauthitem-i-sys.md) | Indicates the remote user license. |
| [RemoteUserAuthResults](arkts-ability-abilitytoolaccessctrl-remoteuserauthresults-i-sys.md) | Indicates the authorization result of a remote user. |
| [TaskIdentity](arkts-ability-abilitytoolaccessctrl-taskidentity-i-sys.md) | Task identity. |
| [TaskIdentityInfo](arkts-ability-abilitytoolaccessctrl-taskidentityinfo-i-sys.md) | Input parameter of the task ID, including the task ID, expiration time, and execution type. This parameter is used to generate the challenge value or task ID. |
| [TicketInfo](arkts-ability-abilitytoolaccessctrl-ticketinfo-i-sys.md) | Indicates the ticket information. |
| [UserAuthResult](arkts-ability-abilitytoolaccessctrl-userauthresult-i-sys.md) | Indicates the user authorization result. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [ResultCallback](arkts-ability-abilitytoolaccessctrl-resultcallback-t.md) | Callback function type used to receive the result of each simulated click operation. |

### Enums

| Name | Description |
| --- | --- |
| [ControlAppStatus](arkts-ability-abilitytoolaccessctrl-controlappstatus-e.md) | Indicates the enumeration of application control permission status. |

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [AuthStatus](arkts-ability-abilitytoolaccessctrl-authstatus-e-sys.md) | Enumerated authorization status. |
| [ExecuteType](arkts-ability-abilitytoolaccessctrl-executetype-e-sys.md) | Task execute type. |
| [OperationType](arkts-ability-abilitytoolaccessctrl-operationtype-e-sys.md) | Indicates the operation type enumeration. |
| [RemoteGrantStatus](arkts-ability-abilitytoolaccessctrl-remotegrantstatus-e-sys.md) | Indicates the enumeration of the remote authorization status. |
| [Role](arkts-ability-abilitytoolaccessctrl-role-e-sys.md) | Indicates the enumeration of device roles. |
<!--DelEnd-->
