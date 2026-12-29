# startVpnExtensionAbility

## 导入模块

```TypeScript
import { vpnExtension } from '@kit.NetworkKit';
```

## startVpnExtensionAbility

```TypeScript
function startVpnExtensionAbility(want: Want): Promise<void>
```

启动新的三方VPN功能。使用Promise异步回调。

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-vpnExtension-function startVpnExtensionAbility(want: Want): Promise<void>--><!--Device-vpnExtension-function startVpnExtensionAbility(want: Want): Promise<void>-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-want-want-c.md) | 是 | 指示要启动的信息。<br> **说明：** 从API version 22开始，支持在VPN首次启动时传递want中的parameters字段。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](../../errorcode-universal.md#401-函数参数数量或参数类型不匹配) | If the input parameter is not valid parameter. |
| [16000001](../../apis-ability-kit/errorcode-ability.md#16000001-指定的ability名称不存在) | The specified ability does not exist. |
| [16000002](../../apis-ability-kit/errorcode-ability.md#16000002-接口调用ability类型错误) | Incorrect ability type. |
| [16000006](../../apis-ability-kit/errorcode-ability.md#16000006-不允许跨用户操作) | Cross-user operations are not allowed. |
| [16000008](../../apis-ability-kit/errorcode-ability.md#16000008-众测应用到期) | The crowdtesting application expires. |
| [16000011](../../apis-ability-kit/errorcode-ability.md#16000011-上下文对象不存在) | The context does not exist. |
| [16000050](../../apis-ability-kit/errorcode-ability.md#16000050-内部错误) | Internal error. |
| [16200001](../../apis-ability-kit/errorcode-ability.md#16200001-通用组件客户端caller已回收) | The caller has been released. |


## startVpnExtensionAbility

```TypeScript
function startVpnExtensionAbility(want: Want, systemProxyKeepalive?: boolean): Promise<void>
```

启动VPN扩展能力，可选择启用系统代理保活。使用Promise异步返回结果。

> **说明：** 
> 
> 当启用系统代理保活且存在VPN连接时，VPN扩展能力不会随应用主进程退出而停止。<br>
> 若要使用系统代理保活能力，请确保应用内存在用户可以主动关闭VPN连接的方式，否则可能出现用户无法关闭VPN连接的场景，影响用户上网体验。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-vpnExtension-function startVpnExtensionAbility(want: Want, systemProxyKeepalive?: boolean): Promise<void>--><!--Device-vpnExtension-function startVpnExtensionAbility(want: Want, systemProxyKeepalive?: boolean): Promise<void>-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](../../apis-ability-kit/arkts-apis/arkts-ability-app-ability-want-want-c.md) | 是 | 指定要启动的VPN扩展能力。 |
| systemProxyKeepalive | boolean | 否 | 是否启用系统代理保活。true表示启用，false表示不启用，默认值为false。<br>- 不配置systemProxyKeepalive或配置为false时，与[vpnExtension.startVpnExtensionAbility()] [startVpnExtensionAbility](#startvpnextensionability-1)接口行为一致。<br>- systemProxyKeepalive配置为true（启用保活），当应用主进程退出时，如果VPN扩展仍有已建立的VPN连接，扩展可以继续运行。主进程退出后，如果VPN扩展已没有VPN连接，系统会停止该扩展；若主进程仍在运行时，VPN扩展的VPN连接数变为零不会触发扩展停止。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [2200002](../errorcode-net-ethernet.md#2200002-连接服务失败) | Operation failed. Cannot connect to service. |
| [2200003](../errorcode-net-ethernet.md#2200003-系统内部错误) | System internal error. |
| [16000001](../../apis-ability-kit/errorcode-ability.md#16000001-指定的ability名称不存在) | The specified ability does not exist. |
| [16000002](../../apis-ability-kit/errorcode-ability.md#16000002-接口调用ability类型错误) | Incorrect ability type. |
| [16000006](../../apis-ability-kit/errorcode-ability.md#16000006-不允许跨用户操作) | Cross-user operations are not allowed. |
| [16000008](../../apis-ability-kit/errorcode-ability.md#16000008-众测应用到期) | The crowdtesting application expires. |
| [16000011](../../apis-ability-kit/errorcode-ability.md#16000011-上下文对象不存在) | The context does not exist. |
| [16000050](../../apis-ability-kit/errorcode-ability.md#16000050-内部错误) | Internal error. |
| [16200001](../../apis-ability-kit/errorcode-ability.md#16200001-通用组件客户端caller已回收) | The caller has been released. |
