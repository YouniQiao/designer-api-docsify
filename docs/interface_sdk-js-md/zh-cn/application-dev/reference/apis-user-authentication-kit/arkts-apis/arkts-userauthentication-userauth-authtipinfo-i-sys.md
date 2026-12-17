# AuthTipInfo（系统接口）

```TypeScript
interface AuthTipInfo
```

用户认证中间状态。该接口用于描述认证过程中产生的各种中间状态信息，包括状态对应的认证类型和具体的状态码。应用可通过[AuthTipCallback](arkts-userauthentication-userauth-authtipcallback-t.md)获取这些中间状态，以便在认证过程中提供更精细的用户反馈和状态感知。

**起始版本：** 20

<!--Device-userAuth-interface AuthTipInfo--><!--Device-userAuth-interface AuthTipInfo-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

## 导入模块

```TypeScript
import { userAuth } from '@kit.UserAuthenticationKit';
```

## extraInfo

```TypeScript
extraInfo?: Uint8Array
```

中间状态对应的扩展信息。该字段仅通过[SystemUserAuthInstance.onAcquireInfo()](arkts-userauthentication-userauth-systemuserauthinstance-i-sys.md#onacquireinfo)返回；对于UserAuthInstance的认证提示回调，该字段为undefined。认证执行器未提供扩展信息时，返回空的Uint8Array。

**类型：** Uint8Array

**起始版本：** 26.1.0

<!--Device-AuthTipInfo-extraInfo?: Uint8Array--><!--Device-AuthTipInfo-extraInfo?: Uint8Array-End-->

**系统能力：** SystemCapability.UserIAM.UserAuth.Core

**系统接口：** 此接口为系统接口。
