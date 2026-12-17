# getUidRxBytesByBearType

## 导入模块

```TypeScript
import { statistics } from '@kit.NetworkKit';
```

## getUidRxBytesByBearType

```TypeScript
function getUidRxBytesByBearType(uid: number): Promise<NetBytesByBearType>
```

按网络类型获取指定应用从最近一次开机开始至接口调用时刻的下行流量总和（单位：字节）。使用Promise异步回调。

> **说明：** 
> 
> - 仅当参数uid数值与接口调用方uid不同时需要申请权限，即查询非自身应用流量数据时需要申请。
> - 当前仅支持获取蜂窝网络和Wi-Fi网络两种网络类型的下行流量。返回对象中始终包含蜂窝网络和Wi-Fi网络对应的键，对应网络类型未产生流量时其值为0。
> - 双多卡设备的蜂窝流量会合并计入蜂窝网络对应的键。
> - 各网络类型流量之和可能与[getUidRxBytes()](arkts-network-statistics-getuidrxbytes-f.md)的返回值不同，因为后者统计所有网络类型（如以太网）的流量；同时受内核统计口径差异影响，两者可能存在少量偏差。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.GET_NETWORK_STATS](../../../security/AccessToken/restricted-permissions.md#ohospermissionget_network_stats)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-statistics-function getUidRxBytesByBearType(uid: int): Promise<NetBytesByBearType>--><!--Device-statistics-function getUidRxBytesByBearType(uid: int): Promise<NetBytesByBearType>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 指定查询的应用uid。查询其他应用的流量需要ohos.permission.GET_NETWORK_STATS权限。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[NetBytesByBearType](arkts-network-statistics-netbytesbybeartype-t.md)&gt; | Promise对象，返回以网络类型为键的下行流量集合（单位：字节）。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
