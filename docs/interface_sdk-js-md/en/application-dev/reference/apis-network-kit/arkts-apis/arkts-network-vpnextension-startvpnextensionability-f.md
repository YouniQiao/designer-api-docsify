# startVpnExtensionAbility

## Modules to Import

```TypeScript
import { vpnExtension } from '@kit.NetworkKit';
```

## startVpnExtensionAbility

```TypeScript
function startVpnExtensionAbility(want: Want): Promise<void>
```

Enables the VPN extension ability. This API uses a promise to return the result.

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-vpnExtension-function startVpnExtensionAbility(want: Want): Promise<void>--><!--Device-vpnExtension-function startVpnExtensionAbility(want: Want): Promise<void>-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| want | [Want](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-want-want-c.md) | Yes | Want information. <br> Note: From API version 22, the **parameters** field in **want** can be passed when the VPN is started for the first time. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | If the input parameter is not valid parameter. |
| [16000001](../../apis-ability-kit/errorcode-ability.md#16000001-ability-name-does-not-exist) | The specified ability does not exist. |
| [16000002](../../apis-ability-kit/errorcode-ability.md#16000002-incorrect-ability-type) | Incorrect ability type. |
| [16000006](../../apis-ability-kit/errorcode-ability.md#16000006-cross-user-operation-is-not-allowed) | Cross-user operations are not allowed. |
| [16000008](../../apis-ability-kit/errorcode-ability.md#16000008-crowdtesting-application-expires) | The crowdtesting application expires. |
| [16000011](../../apis-ability-kit/errorcode-ability.md#16000011-context-does-not-exist) | The context does not exist. |
| [16000050](../../apis-ability-kit/errorcode-ability.md#16000050-internal-error) | Internal error. |
| [16200001](../../apis-ability-kit/errorcode-ability.md#16200001-caller-released) | The caller has been released. |


## startVpnExtensionAbility

```TypeScript
function startVpnExtensionAbility(want: Want, systemProxyKeepalive?: boolean): Promise<void>
```

Enables the VPN extension ability, with the option to enable system proxy keepalive. This API uses a promise to return the result.

> **Note:** 
> 
> When system proxy keep-alive is enabled and a VPN connection is active, VPN extension ability do not stop when the main app process exits.<br>
> If you use the system proxy keep-alive feature, make sure the app provides a way for users to manually disconnect the VPN; otherwise, users may be unable to turn off the VPN connection, negatively affecting their browsing experience.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-vpnExtension-function startVpnExtensionAbility(want: Want, systemProxyKeepalive?: boolean): Promise<void>--><!--Device-vpnExtension-function startVpnExtensionAbility(want: Want, systemProxyKeepalive?: boolean): Promise<void>-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| want | [Want](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-want-want-c.md) | Yes | Information identifying the VPN extension ability to start. |
| systemProxyKeepalive | boolean | No | Whether to enable system proxy keepalive. `true` means to enable it, `false` means not to enable it, and the default value is `false`. <br>- If `systemProxyKeepalive` is not configured or is set to `false`, the behavior is the same as that of [vpnExtension.startVpnExtensionAbility()] [startVpnExtensionAbility](#startvpnextensionability-1). <br>- If `systemProxyKeepalive` is set to `true` (keepalive enabled), the extension can continue to run when the app's main process exits, provided that established VPN connections still exist. If no VPN connection exists after the main process exits, the system stops the extension. When the main process is still running, the extension is not stopped even if the number of VPN connections drops to zero. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [2200002](../errorcode-net-ethernet.md#2200002-service-connection-failure) | Operation failed. Cannot connect to service. |
| [2200003](../errorcode-net-ethernet.md#2200003-system-internal-error) | System internal error. |
| [16000001](../../apis-ability-kit/errorcode-ability.md#16000001-ability-name-does-not-exist) | The specified ability does not exist. |
| [16000002](../../apis-ability-kit/errorcode-ability.md#16000002-incorrect-ability-type) | Incorrect ability type. |
| [16000006](../../apis-ability-kit/errorcode-ability.md#16000006-cross-user-operation-is-not-allowed) | Cross-user operations are not allowed. |
| [16000008](../../apis-ability-kit/errorcode-ability.md#16000008-crowdtesting-application-expires) | The crowdtesting application expires. |
| [16000011](../../apis-ability-kit/errorcode-ability.md#16000011-context-does-not-exist) | The context does not exist. |
| [16000050](../../apis-ability-kit/errorcode-ability.md#16000050-internal-error) | Internal error. |
| [16200001](../../apis-ability-kit/errorcode-ability.md#16200001-caller-released) | The caller has been released. |
