# Privilege

```TypeScript
enum Privilege
```

枚举所有可授权的特权。在请求对这些特权授权前，确保当前应用和运行环境满足授权策略要求。有关每个特权的详细定义（包括授权策略），请参见 [特权附录]（../../../reference/apis-basic-services-kit/appendix-osAccount-authorization-privileges.md）。

**起始版本：** 26.0.1

<!--Device-authorization-enum Privilege--><!--Device-authorization-enum Privilege-End-->

**系统能力：** SystemCapability.Account.OsAccount

## PRIVILEGE_MONITOR_RAW_BLUETOOTH_PACKETS

```TypeScript
PRIVILEGE_MONITOR_RAW_BLUETOOTH_PACKETS = 'ohos.privilege.monitor_raw_bluetooth_packets'
```

监控原始蓝牙报文的特权。

授权后，允许应用直接监听本机蓝牙数据包的收发，包括读取蓝牙端点数据、监控蓝牙总线流量。该能力可用于蓝牙抓包、协议分析和性能测试。

> **说明：** 
> 该特权允许应用读取本机全部蓝牙设备的通信数据，请谨慎授权。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-Privilege-PRIVILEGE_MONITOR_RAW_BLUETOOTH_PACKETS = 'ohos.privilege.monitor_raw_bluetooth_packets'--><!--Device-Privilege-PRIVILEGE_MONITOR_RAW_BLUETOOTH_PACKETS = 'ohos.privilege.monitor_raw_bluetooth_packets'-End-->

**系统能力：** SystemCapability.Account.OsAccount

## PRIVILEGE_OPERATE_RAW_NET_PACKETS

```TypeScript
PRIVILEGE_OPERATE_RAW_NET_PACKETS = 'ohos.privilege.operate_raw_net_packets'
```

操作原始网络包的特权。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-Privilege-PRIVILEGE_OPERATE_RAW_NET_PACKETS = 'ohos.privilege.operate_raw_net_packets'--><!--Device-Privilege-PRIVILEGE_OPERATE_RAW_NET_PACKETS = 'ohos.privilege.operate_raw_net_packets'-End-->

**系统能力：** SystemCapability.Account.OsAccount
