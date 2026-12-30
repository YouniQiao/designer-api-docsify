# requestToolTicket

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## requestToolTicket

```TypeScript
export function requestToolTicket(cliCmdInfos: CliCmdInfo[], ticketParams: TicketParams): Promise<TicketQueryResult>
```

Obtain the execution authentication ticket of the CLI tool. Input the CLI command list. If the user has not authorized the required permissions of the CLI tool, the list of permissions to be authorized and their status are returned. If the user has granted all required permissions, the authenticated ticket is returned. Use Promise asynchronous callbacks.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.EXEC_PUBLIC_CLI_TOOL](../../../security/AccessToken/permissions-for-all.md#ohospermissionexec_public_cli_tool)

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-abilityToolAccessCtrl-export function requestToolTicket(cliCmdInfos: CliCmdInfo[], ticketParams: TicketParams): Promise<TicketQueryResult>--><!--Device-abilityToolAccessCtrl-export function requestToolTicket(cliCmdInfos: CliCmdInfo[], ticketParams: TicketParams): Promise<TicketQueryResult>-End-->

**System capability:** SystemCapability.Security.Asset

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| cliCmdInfos | [CliCmdInfo](arkts-ability-abilitytoolaccessctrl-clicmdinfo-i.md)[] | Yes | Indicates the CLI command list, which specifies the CLI commands and subcommands that need to obtain the authentication ticket. The array contains a maximum of 300 characters. |
| ticketParams | [TicketParams](arkts-ability-abilitytoolaccessctrl-ticketparams-i.md) | Yes | Optional parameter for generating a ticket, including the ticket expiration time. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[TicketQueryResult](arkts-ability-abilitytoolaccessctrl-ticketqueryresult-i.md)&gt; | Promise object, which returns the ticket query result, including the permission status information and ticket character string. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [24010000](../errorcode-abilityToolAccessCtrl-sys.md#24010000-invalid-parameter) | Invalid parameter. TicketExpireTime exceeds 60s, etc. |
| [24010001](../errorcode-abilityToolAccessCtrl-sys.md#24010001-system-service-abnormal) | Service is abnormal. Possible cause: IPC failed. |
| [24010002](../errorcode-abilityToolAccessCtrl-sys.md#24010002-internal-service-error) | Common internal error. Possible cause: dependent service unavailable, resource access failure, etc. |
| [24010006](../errorcode-abilityToolAccessCtrl-sys.md#24010006-operation-not-allowed-while-the-device-is-locked) | The requested operation is not allowed to be executed while the device is locked. |
