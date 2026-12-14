# HuksHandle

```TypeScript
export interface HuksHandle
```

huks Handle结构体。

> **说明：** 
> 
> 从API version 9开始废弃，建议使用[HuksSessionHandle<sup>9+</sup>](arkts-universalkeystore-huks-hukssessionhandle-i.md)替代。

**起始版本：** 8

**废弃版本：** 9

**替代接口：** [HuksSessionHandle](arkts-universalkeystore-huks-hukssessionhandle-i.md)

<!--Device-huks-export interface HuksHandle--><!--Device-huks-export interface HuksHandle-End-->

**系统能力：** SystemCapability.Security.Huks.Extension

## 导入模块

```TypeScript
import { huks } from '@kit.UniversalKeystoreKit';
```

## errorCode

```TypeScript
errorCode: number
```

表示错误码。

**说明：** 从API version 9开始废弃，无替代接口。

**类型：** number

**起始版本：** 8

**废弃版本：** 9

<!--Device-HuksHandle-errorCode: number--><!--Device-HuksHandle-errorCode: number-End-->

**系统能力：** SystemCapability.Security.Huks.Extension

## handle

```TypeScript
handle: number
```

表示无符号整数类型的handle值。

**说明：** 从API version 9开始废弃，无替代接口。

**类型：** number

**起始版本：** 8

**废弃版本：** 9

<!--Device-HuksHandle-handle: number--><!--Device-HuksHandle-handle: number-End-->

**系统能力：** SystemCapability.Security.Huks.Extension

## token

```TypeScript
token?: Uint8Array
```

表示[init]操作之后获取到的challenge信息。默认为空。

**说明：** 从API version 9开始废弃，无替代接口。

**类型：** Uint8Array

**起始版本：** 8

**废弃版本：** 9

<!--Device-HuksHandle-token?: Uint8Array--><!--Device-HuksHandle-token?: Uint8Array-End-->

**系统能力：** SystemCapability.Security.Huks.Extension
