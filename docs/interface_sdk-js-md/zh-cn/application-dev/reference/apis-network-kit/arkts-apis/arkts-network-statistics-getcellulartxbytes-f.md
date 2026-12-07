# getCellularTxBytes

## 导入模块

```TypeScript
import { statistics } from '@kit.NetworkKit';
```

## getCellularTxBytes

```TypeScript
function getCellularTxBytes(callback: AsyncCallback<number>): void
```

获取蜂窝网络从最近一次开机开始至接口调用时刻的上行流量总和（单位：字节）。使用callback异步回调。

> **说明：** 
> 
> - 在API版本26.1.0之前，请在蜂窝网络处于连接状态时调用本接口，否则将抛出错误码2103012。
> - 从API版本26.1.0开始，蜂窝网络未连接时也可调用本接口，查询已消耗的上行蜂窝网络流量数据。

**起始版本：** 10

<!--Device-statistics-function getCellularTxBytes(callback: AsyncCallback<long>): void--><!--Device-statistics-function getCellularTxBytes(callback: AsyncCallback<long>): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;number&gt; | 是 | 回调函数。当成功获取到流量数据时，error为undefined，否则为错误对象。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
| [2103005](../errorcode-net-statistics.md#2103005-读取系统map失败) | Failed to read the system map. |
| [2103011](../errorcode-net-statistics.md#2103011-系统map创建失败) | Failed to create a system map. |
| [2103012](../errorcode-net-statistics.md#2103012-获取网卡名失败) | Failed to obtain the NIC name.<br>**适用版本：** 10-26.0.1 |

**示例**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
import { statistics } from '@kit.NetworkKit';

statistics.getCellularTxBytes((error: BusinessError, stats: number) => {
   if (error) {
    console.error(`getCellularTxBytes error, ${JSON.stringify(error)}`);
    return;
  }
  console.info(`getCellularTxBytes success, ${JSON.stringify(stats)}`);
});
```


## getCellularTxBytes

```TypeScript
function getCellularTxBytes(): Promise<number>
```

获取蜂窝网络从最近一次开机开始至接口调用时刻的上行流量总和（单位：字节）。使用Promise异步回调。

> **说明：** 
> 
> - 在API版本26.1.0之前，请在蜂窝网络处于连接状态时调用本接口，否则将抛出错误码2103012。
> - 从API版本26.1.0开始，蜂窝网络未连接时也可调用本接口，查询已消耗的上行蜂窝网络流量数据。

**起始版本：** 10

<!--Device-statistics-function getCellularTxBytes(): Promise<long>--><!--Device-statistics-function getCellularTxBytes(): Promise<long>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;number&gt; | Promise对象，返回蜂窝网络从最近一次开机开始至接口调用时刻的上行流量总和（单位：字节）。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
| [2103005](../errorcode-net-statistics.md#2103005-读取系统map失败) | Failed to read the system map. |
| [2103011](../errorcode-net-statistics.md#2103011-系统map创建失败) | Failed to create a system map. |
| [2103012](../errorcode-net-statistics.md#2103012-获取网卡名失败) | Failed to obtain the NIC name.<br>**适用版本：** 10-26.0.1 |

**示例**

```TypeScript
import { statistics } from '@kit.NetworkKit';

statistics.getCellularTxBytes().then((stats: number) => {
  console.info('getCellularTxBytes success', JSON.stringify(stats));
}).catch((error: Error) => {
   console.error('getCellularTxBytes error', JSON.stringify(error));
});
```
