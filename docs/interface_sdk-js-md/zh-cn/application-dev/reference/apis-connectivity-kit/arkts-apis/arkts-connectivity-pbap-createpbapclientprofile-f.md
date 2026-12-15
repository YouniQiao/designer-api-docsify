# createPbapClientProfile

## 导入模块

```TypeScript
import { pbap } from '@kit.ConnectivityKit';
```

## createPbapClientProfile

```TypeScript
function createPbapClientProfile(): PbapClientProfile
```

创建蓝牙电话簿访问协议中的[PCE](../../../connectivity/bluetooth/terminology.md#pce)实例。通过该实例可使用本端作为PCE设备时提供的接口，如：获取电话簿同步状态、订阅电话簿同步状态变化事件等。典型使用场景包括：车载蓝牙系统作为PCE访问手机电话簿、跨设备联系人同步等。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-pbap-function createPbapClientProfile(): PbapClientProfile--><!--Device-pbap-function createPbapClientProfile(): PbapClientProfile-End-->

**系统能力：** SystemCapability.Communication.Bluetooth.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PbapClientProfile](arkts-connectivity-pbap-pbapclientprofile-i-sys.md) | 返回PCE实例。<br>- 该类继承于[BaseProfile](arkts-connectivity-baseprofile-baseprofile-i.md)，因此可以使用其父类中的方法。<br>- 和该实例角色相对应的是[PSE](../../../connectivity/bluetooth/terminology.md#pse)角色。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes:         1. The hardware does not support the capability;         2. The chip does not support the capability;         3. A dependent service feature is not supported. |

**示例**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

try {
    let pbapClientProfile = pbap.createPbapClientProfile();
    console.info('pbapClient success');
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
