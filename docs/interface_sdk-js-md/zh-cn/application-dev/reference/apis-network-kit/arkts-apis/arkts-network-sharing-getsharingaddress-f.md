# getSharingAddress

## 导入模块

```TypeScript
import { sharing } from '@kit.NetworkKit';
```

## getSharingAddress

```TypeScript
function getSharingAddress(type: SharingIfaceType): Promise<Array<NetAddress>>
```

获取指定网络共享类型的共享IP地址。使用Promise异步回调。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-sharing-function getSharingAddress(type: SharingIfaceType): Promise<Array<NetAddress>>--><!--Device-sharing-function getSharingAddress(type: SharingIfaceType): Promise<Array<NetAddress>>-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetSharing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | [SharingIfaceType](arkts-network-sharing-sharingifacetype-e.md) | 是 | 网络共享状态。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;Array&lt;[NetAddress](arkts-network-sharing-netaddress-t.md)&gt;&gt; | Promise对象，返回${Array<NetAddress>}。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [2200001](../errorcode-net-ethernet.md#2200001-非法参数值) | Invalid parameter value. |
| [2200002](../errorcode-net-ethernet.md#2200002-连接服务失败) | Operation failed. Cannot connect to service. |
| [2200003](../errorcode-net-ethernet.md#2200003-系统内部错误) | System internal error. |
