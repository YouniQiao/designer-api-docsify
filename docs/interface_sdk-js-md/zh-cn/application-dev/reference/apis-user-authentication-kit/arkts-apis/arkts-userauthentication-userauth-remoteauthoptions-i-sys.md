# RemoteAuthOptions（系统接口）

```TypeScript
interface RemoteAuthOptions
```

表示远程认证的可选参数集合。

**起始版本：** 26.1.0

<!--Device-userAuth-interface RemoteAuthOptions--><!--Device-userAuth-interface RemoteAuthOptions-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## collectorNetworkId

```TypeScript
collectorNetworkId?: string
```

凭据采集方的网络ID，默认为空字符串。最大长度为64字符。

**类型：** string

**起始版本：** 26.1.0

<!--Device-RemoteAuthOptions-collectorNetworkId?: string--><!--Device-RemoteAuthOptions-collectorNetworkId?: string-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## collectorTokenId

```TypeScript
collectorTokenId?: number
```

凭据采集方的令牌ID，默认为undefined。取值限定为整数。

**类型：** number

**起始版本：** 26.1.0

<!--Device-RemoteAuthOptions-collectorTokenId?: int--><!--Device-RemoteAuthOptions-collectorTokenId?: int-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。

## verifierNetworkId

```TypeScript
verifierNetworkId?: string
```

凭据校验方的网络ID，默认为空字符串。最大长度为64字符。

**类型：** string

**起始版本：** 26.1.0

<!--Device-RemoteAuthOptions-verifierNetworkId?: string--><!--Device-RemoteAuthOptions-verifierNetworkId?: string-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
