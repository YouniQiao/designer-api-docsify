# connect（系统接口）

## 导入模块

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## connect

```TypeScript
function connect(socketId: number, connectionConfig: ConnectionConfig[], userData?: ArrayBuffer): Promise<number>
```

使用指定的连接选项通过socket连接到另一台设备。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ACCESS_SOFTBUS_SYS_HAP](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_softbus_sys_hap) and [ohos.permission.DISTRIBUTED_DATASYNC](../../../security/AccessToken/permissions-for-all-user.md#ohospermissiondistributed_datasync)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-softbusBase-function connect(socketId: int, connectionConfig: ConnectionConfig[], userData?: ArrayBuffer): Promise<int>--><!--Device-softbusBase-function connect(socketId: int, connectionConfig: ConnectionConfig[], userData?: ArrayBuffer): Promise<int>-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| socketId | number | 是 | 要连接的socket ID。<br>取值限定为整数。 |
| connectionConfig | [ConnectionConfig](arkts-distributedservice-softbusbase-connectionconfig-i-sys.md)[] | 是 | 包含QoS类型和值的连接选项。 |
| userData | ArrayBuffer | 否 | 连接过程中要发送的用户数据。如果userData为null，则EventCallbackInfo中的数据为null。<br>最大长度为255且不能为空。默认值：该参数为可选参数，最多包含255个字符。<br>。<br>最大长度为255。默认值：该参数为可选参数，最多包含255个字符。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;number&gt; | Promise对象，返回连接结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [203](../../errorcode-universal.md#203-企业管理策略禁止使用此系统功能) | This function is prohibited by enterprise management policies. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2000001](../errorcode-conversation.md#2000001-内部错误) | Internal error. |
| [2000002](../errorcode-softbusBase.md#2000002-调用顺序错误) | Caller error. |
| [2000003](../errorcode-softbusBase.md#2000003-临时错误) | Temporary error, can retry. |
| 2005001 | Remote socket not created, do not retry. |
| 2005002 | Operation cancelled by user. |
