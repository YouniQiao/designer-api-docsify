# HttpResponseMetadata

```TypeScript
export interface HttpResponseMetadata
```

HTTP响应元数据，包含响应状态码和响应头，不包含响应体。

**起始版本：** 26.1.0

<!--Device-http-export interface HttpResponseMetadata--><!--Device-http-export interface HttpResponseMetadata-End-->

**系统能力：** SystemCapability.Communication.NetStack

## 导入模块

```TypeScript
import { http } from '@kit.NetworkKit';
```

## header

```TypeScript
header: Record<string, string>
```

当前完整响应头。响应头名称均为小写；多个Set-Cookie使用`\r\n`拼接为一个字符串；解析后值为空的响应头字段不返回。

**类型：** Record&lt;string, string&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-HttpResponseMetadata-header: Record<string, string>--><!--Device-HttpResponseMetadata-header: Record<string, string>-End-->

**系统能力：** SystemCapability.Communication.NetStack

## responseCode

```TypeScript
responseCode: ResponseCode | number
```

当前响应状态码。

**类型：** [ResponseCode](arkts-network-http-responsecode-e.md) &#124; number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-HttpResponseMetadata-responseCode: ResponseCode | int--><!--Device-HttpResponseMetadata-responseCode: ResponseCode | int-End-->

**系统能力：** SystemCapability.Communication.NetStack
